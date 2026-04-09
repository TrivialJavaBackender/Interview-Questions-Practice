# Concurrency — Java

## Race Condition и TOCTOU

**TOCTOU (Time-Of-Check Time-Of-Use)** — проверяешь одно, используешь другое. Между check и act другой поток мог изменить состояние.

```java
// Плохо — TOCTOU:
boolean hasAvailable = list.stream().anyMatch(...); // check
if (hasAvailable) {
    repo.save(...); // act — уже может быть занято
}

// Хорошо — атомарный check-then-act под блокировкой:
synchronized (lock) {
    boolean hasAvailable = list.stream().anyMatch(...);
    if (hasAvailable) repo.save(...);
}
```

---

## Стратегии блокировки

### Pessimistic Locking

Предполагает конфликты — блокирует ресурс заранее.

```java
// Гранулярная блокировка per-resource (лучше чем глобальная):
private final ConcurrentHashMap<Integer, Object> tableLocks = new ConcurrentHashMap<>();

public void makeReservation(Integer tableId, ...) {
    Object lock = tableLocks.computeIfAbsent(tableId, k -> new Object());
    synchronized (lock) {
        // check + save атомарно, блокируем только один стол
    }
}
```

`computeIfAbsent` атомарен — два потока не создадут два разных lock-объекта для одного ключа.

**Плюсы:** простота, не нужны retry.
**Минусы:** блокирует другие потоки, риск дедлоков при нескольких ресурсах.

### Optimistic Locking

Предполагает, что конфликты редки — проверяет версию при записи.

```java
// Account хранит version:
public Account update(UUID id, Account account) {
    accounts.compute(id, (key, value) -> {
        if (account.getVersion() != value.getVersion()) {
            throw new OptimisticLockException(id, account.getVersion());
        }
        account.incrementVersion();
        return account;
    });
}

// Сервис делает retry:
int attempts = 0;
while (attempts++ < MAX_RETRY) {
    try {
        doTransfer(fromId, toId, amount);
        return;
    } catch (OptimisticLockException e) {
        if (attempts >= MAX_RETRY) throw e;
        Thread.sleep(backoff(attempts));
    }
}
```

**Плюсы:** высокий throughput при редких конфликтах, нет блокировок.
**Минусы:** retry-логика обязательна, при высокой конкуренции — деградация.

### Нельзя смешивать

OptimisticLockException внутри `synchronized`-блока **невозможен** — блокировка уже исключила конкурентный доступ. Retry-цикл становится мёртвым кодом.

---

## Deadlock при нескольких ресурсах

Если поток A блокирует ресурс 1 потом ресурс 2, а поток B — ресурс 2 потом ресурс 1 → взаимная блокировка.

**Решение:** всегда блокировать ресурсы в одинаковом порядке (например, по возрастанию ID):

```java
UUID firstId  = fromId.compareTo(toId) < 0 ? fromId : toId;  // min
UUID secondId = fromId.compareTo(toId) < 0 ? toId : fromId;  // max
Object first  = accountLocks.computeIfAbsent(firstId,  k -> new Object());
Object second = accountLocks.computeIfAbsent(secondId, k -> new Object());

synchronized (first) {
    synchronized (second) {
        // безопасно — оба потока берут локи в одном порядке
    }
}
```

---

## Double-Checked Locking (Idempotency)

Паттерн для идемпотентных операций — быстрая проверка без блокировки, затем блокировка и повторная проверка:

```java
// 1. Быстрая проверка без блокировки
if (transactionStore.containsKey(idempotencyKey)) {
    return transactionStore.get(idempotencyKey);
}
// 2. Берём лок
Object lock = idempotencyLocks.computeIfAbsent(idempotencyKey, k -> new Object());
synchronized (lock) {
    // 3. Повторная проверка внутри блокировки
    if (transactionStore.containsKey(idempotencyKey)) {
        return transactionStore.get(idempotencyKey);
    }
    // 4. Выполняем операцию
    Transaction tx = doTransfer(...);
    transactionStore.put(idempotencyKey, tx);
    return tx;
}
```

---

## Thread-safe коллекции

| Коллекция | Когда использовать |
|---|---|
| `CopyOnWriteArrayList` | Много чтений, редкие записи |
| `ConcurrentHashMap` | Часто читаемый map с редкими обновлениями |
| `Collections.synchronizedList` | Прост, но блокирует весь список целиком |
| `LinkedBlockingQueue` | Producer-consumer, очередь задач |

`ArrayList`, `HashMap` — не thread-safe. Конкурентные `add`/`removeIf` дают `ConcurrentModificationException`.

---

## Разделение Map по ответственности

Нельзя хранить в одной Map разные концептуальные ключи (например, idempotency-ключи и account-ключи) — даже если коллизии невозможны, это архитектурная ошибка:

```java
// Плохо:
private final ConcurrentMap<UUID, Object> lockStore = new ConcurrentHashMap<>();
lockStore.compute(idempotencyKey, ...); // смешано с:
lockStore.compute(accountId, ...);

// Хорошо — разные Map с понятными именами:
private final ConcurrentMap<UUID, Object> accountLocks      = new ConcurrentHashMap<>();
private final ConcurrentMap<UUID, Object> idempotencyLocks  = new ConcurrentHashMap<>();
```
