# Bank Task — Code Review

> Теория по concurrency (pessimistic/optimistic locking, deadlock, double-checked locking): [theory/concurrency.md](theory/concurrency.md)

## Главная проблема: Смешение двух стратегий блокировки

В коде одновременно применяются **pessimistic locking** (`lockStore` + `synchronized`) и **optimistic locking** (`version` + `updateWithVersionCheck`). Это противоречие: они решают одну задачу разными способами, и вместе работают некорректно.

**Выбери одно:**

### Вариант A — Pessimistic locking (проще, подходит для задания)
- Оставить `lockStore` + `synchronized(first) { synchronized(second) {} }`
- Убрать `version` из `Account`, убрать `updateWithVersionCheck`, убрать `OptimisticLockException`
- В репозитории использовать обычный `update(account)`

### Вариант B — Optimistic locking (без synchronized на аккаунтах)
- Убрать `lockStore` и все `synchronized` на account-объектах
- Оставить idempotency lock (`synchronized(idempotencyLock)`) — он нужен для double-checked locking
- Оставить retry-цикл с `OptimisticLockException`
- Читать аккаунты → менять баланс → `updateWithVersionCheck` → при конфликте retry

---

## Критические баги

### 1. OptimisticLockException внутри synchronized-блока невозможен

```java
synchronized (first) {
    synchronized (second) {
        // Здесь нет конкурентного доступа — другие потоки ждут снаружи.
        // updateWithVersionCheck НИКОГДА не бросит OptimisticLockException.
        accountRepository.updateWithVersionCheck(fromAccount);  // всегда успех
        accountRepository.updateWithVersionCheck(toAccount);    // всегда успех
    }
}
```

Retry-цикл — мёртвый код. `OptimisticLockException` может возникнуть только при отсутствии pessimistic-блокировки.

### 2. Неверное условие в updateWithVersionCheck (AccountRepository.java:47)

```java
// Текущий код — неверно:
if (account.getVersion() < value.getVersion()) {
    throw new OptimisticLockException(id, account.getVersion());
}
```

Условие `<` пропускает случай `account.version > value.version` (теоретически невозможный, но защита должна быть надёжной). Оптимистичная блокировка срабатывает когда версии **не совпадают**:

```java
// Правильно:
if (account.getVersion() != value.getVersion()) {
    throw new OptimisticLockException(id, account.getVersion());
}
```

### 3. Порядок блокировок обратен комментариям (BankServiceImpl.java:67–74)

Комментарий в `BankService.java` говорит: `first = min(fromId, toId), second = max(fromId, toId)`.
Код делает наоборот — `first = max, second = min` (swap происходит когда fromId < toId).

Оба подхода избегают deadlock (главное — консистентный порядок), но комментарии вводят в заблуждение. Нужно привести код в соответствие с комментарием:

```java
// Вместо swap-логики — сразу вычислить правильный порядок:
UUID firstId  = fromId.compareTo(toId) < 0 ? fromId : toId;  // min
UUID secondId = fromId.compareTo(toId) < 0 ? toId : fromId;  // max
Object first  = lockStore.compute(firstId,  (k, v) -> v == null ? new Object() : v);
Object second = lockStore.compute(secondId, (k, v) -> v == null ? new Object() : v);
```

---

## Важные проблемы

### 4. lockStore смешивает idempotency-ключи и account-ключи (BankServiceImpl.java:56–68)

```java
// idempotencyKey (ключ от клиента) и fromId (accountId) — в одной Map:
Object idempotencyLock = lockStore.compute(idempotencyKey, ...);
Object first = lockStore.compute(fromId, ...);
```

Это разные концепции. UUID случайно совпасть не могут на практике, но архитектурно это ошибка. Используй отдельные Map:

```java
private final ConcurrentMap<UUID, Object> accountLocks = new ConcurrentHashMap<>();
private final ConcurrentMap<UUID, Object> idempotencyLocks = new ConcurrentHashMap<>();
```

### 5. amount == 0 не проверяется (BankServiceImpl.java:46)

По контракту в `BankService.java`: `amount должна быть > 0`. Но код проверяет только `< 0`:

```java
// Текущий код — пропускает нулевой перевод:
if (amount.compareTo(BigDecimal.ZERO) < 0) { ... }

// Правильно:
if (amount.compareTo(BigDecimal.ZERO) <= 0) {
    throw new IllegalArgumentException("Transfer amount must be positive");
}
```

### 6. `accounts` в AccountRepository имеет package-private доступ (AccountRepository.java:18)

```java
// Текущий код — виден всем классам пакета:
Map<UUID, Account> accounts = new ConcurrentHashMap<>();

// Должен быть:
private final Map<UUID, Account> accounts = new ConcurrentHashMap<>();
```

### 7. save() возвращает внутренний объект без копирования (AccountRepository.java:24–34)

`findById` возвращает `Account.copy()`, а `save()` — прямую ссылку на объект в Map. Это асимметрия: caller от `save()` держит изменяемую ссылку на внутреннее состояние. Нужно вернуть копию:

```java
public Account save(Account account) {
    UUID id = account.getId();
    accounts.compute(id, (key, value) -> {
        if (value != null) throw new RuntimeException("Account already exists: " + id);
        return account;
    });
    return Account.copy(account);
}
```

---

## Средние проблемы

### 8. getBalance бросает RuntimeException вместо IllegalArgumentException (BankServiceImpl.java:121)

Контракт в `BankService.java`: `@throws IllegalArgumentException если счёт не найден`.
Реализация бросает `RuntimeException`. Нужно привести в соответствие:

```java
return account.orElseThrow(() -> new IllegalArgumentException("Account not found: " + accountId))
        .getBalance();
```

### 9. createAccount бросает RuntimeException вместо IllegalArgumentException (BankServiceImpl.java:128)

```java
// Текущий код:
throw new RuntimeException("Insufficient negative balance for new account");

// Правильно:
throw new IllegalArgumentException("Initial balance cannot be negative");
```

Сообщение "Insufficient negative balance" — бессмысленная фраза.

### 10. Сообщение об ошибке для отрицательной суммы (BankServiceImpl.java:47)

```java
// Текущий код — misleading:
throw new IllegalArgumentException("Insufficient transfer amount");

// Правильно:
throw new IllegalArgumentException("Transfer amount must be positive, got: " + amount);
```

### 11. Account.setBalance() и Account.incrementVersion() публичные (Account.java:38–39)

Эти методы — детали реализации репозитория, не API для внешних клиентов. В идеале Account должен быть иммутабельным, а репозиторий создавал бы новый объект при обновлении. Или как минимум `incrementVersion()` — package-private:

```java
void incrementVersion() { this.version++; }  // package-private
```

`setBalance()` лучше заменить на методы `debit(amount)` / `credit(amount)` в Account с проверками.

---

## Итоговая таблица

| # | Файл | Серьёзность | Описание |
|---|------|-------------|----------|
| 1 | BankServiceImpl | КРИТИЧЕСКИЙ | Pessimistic + optimistic locking одновременно — выбрать одно |
| 2 | BankServiceImpl | КРИТИЧЕСКИЙ | OptimisticLockException внутри synchronized невозможен — retry мёртвый код |
| 3 | AccountRepository | КРИТИЧЕСКИЙ | Условие `<` вместо `!=` в проверке версии |
| 4 | BankServiceImpl | ВАЖНЫЙ | Порядок блокировок обратен документации |
| 5 | BankServiceImpl | ВАЖНЫЙ | lockStore смешивает idempotency и account ключи |
| 6 | BankServiceImpl | ВАЖНЫЙ | amount == 0 не отклоняется |
| 7 | AccountRepository | ВАЖНЫЙ | `accounts` не private |
| 8 | AccountRepository | СРЕДНИЙ | save() возвращает внутренний объект без копии |
| 9 | BankServiceImpl | СРЕДНИЙ | getBalance бросает RuntimeException вместо IllegalArgumentException |
| 10 | BankServiceImpl | СРЕДНИЙ | createAccount бросает RuntimeException вместо IllegalArgumentException |
| 11 | BankServiceImpl | СРЕДНИЙ | Некорректные сообщения об ошибках |
| 12 | Account | МАЛЫЙ | setBalance/incrementVersion публичные — нарушение инкапсуляции |

---

## Рекомендуемая архитектура (pessimistic, как проще для задачи)

```
transfer():
  1. Проверить amount > 0
  2. Быстрая проверка transactionStore (без блокировки)
  3. Взять idempotencyLock из idempotencyLocks
  4. synchronized(idempotencyLock):
       a. Double-check transactionStore
       b. Вычислить firstId = min(fromId, toId), secondId = max(fromId, toId)
       c. Взять first/second из accountLocks (отдельная Map!)
       d. synchronized(first): synchronized(second):
            - findById(fromId), findById(toId)
            - Проверить баланс
            - Обновить балансы через простой update() (без version)
            - Создать Transaction(COMPLETED)
            - Сохранить в transactionStore
  5. Вернуть транзакцию

AccountRepository:
  - findById() → Account.copy()
  - save() → хранить, вернуть Account.copy()
  - update() → accounts.put() (без version check, т.к. защищено synchronized снаружи)
  - Убрать updateWithVersionCheck, version из Account
```
