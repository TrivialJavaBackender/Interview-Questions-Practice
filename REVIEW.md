# Restaurant Reservation — Code Review

## Теория вынесена в отдельные файлы

- [Concurrency (Java)](theory/concurrency.md)
- [Транзакции и изоляция (PostgreSQL)](theory/database_transactions.md)
- [Индексы (PostgreSQL)](theory/database_indexes.md)
- [Распределённые системы](theory/distributed_systems.md)
- [Тестирование — JUnit, Mockito, пирамида](theory/testing.md)
- [Microservice Patterns — System Design](theory/microservice_patterns.md)

## Содержание
1. [Разбор кода](#разбор-кода)
2. [Concurrency](#concurrency) → см. [theory/concurrency.md](theory/concurrency.md)
3. [Транзакции и изоляция](#транзакции-и-изоляция--теория) → см. [theory/database_transactions.md](theory/database_transactions.md)
4. [Индексы в PostgreSQL](#индексы-в-postgresql) → см. [theory/database_indexes.md](theory/database_indexes.md)
5. [Распределённые системы](#распределённые-системы) → см. [theory/distributed_systems.md](theory/distributed_systems.md)

---

## Разбор кода

### Баги

**1. `removeReservation` — несовместимые типы**
```java
// ReservationRepository.java:19
public void removeReservation(Integer id) {           // принимает Integer
    reservations.removeIf(r -> r.getId().equals(id)); // getId() возвращает UUID — никогда не совпадёт
}
```
Метод всегда молча ничего не удаляет.

**2. Пустые TimeSlot'ы не фильтруются**

`splitTimeSlot` возвращает `TimeSlot(09:00, 09:00)` если резервация начинается ровно в 09:00.
Нулевые слоты попадают в результат и показываются клиенту как доступные.

**3. Запутанное имя переменной в lambda**
```java
// ReservationService.java:26
.filter(table -> tablesIds.contains(table.getTableId())) // table — это Reservation, не стол
```

**4. Неверная семантика параметра**

`getAvailableTimeSlotsForDateAndPersons(date, maxPersons)` — параметр называется `maxPersons`,
но фильтр `>= maxPersons` означает минимально нужное количество мест.
Правильное имя: `requiredPersons` или `minPersons`.

**5. Неиспользуемый импорт**
```java
import java.util.function.Function; // не используется
```

### Проблемы дизайна

**`Stack` — легаси-класс**

`Stack` наследует синхронизированный `Vector` — лишний overhead.
Замена: `ArrayDeque` или просто `List`.

```java
// Было:
Stack<TimeSlot> stack = new Stack<>();
// Стало:
Deque<TimeSlot> stack = new ArrayDeque<>();
```

**`Reservation` избыточно мутабельный**

Объект создаётся через конструктор и не должен меняться после создания,
но имеет публичные сеттеры на все поля. Лучше сделать `record` или убрать сеттеры.

**`splitTimeSlotsByReservations` — публичный метод**

Это внутренняя логика сервиса, должна быть `private`.

**`defaultTimeSlot` хардкод**
```java
return new TimeSlot(LocalTime.of(9, 0), LocalTime.of(23, 0)); // хардкод часов работы
```
Должно приходить из конфигурации ресторана.

**`RuntimeException` без контекста**
```java
throw new RuntimeException("No available time slots"); // теряется тип ошибки
```
Нужны кастомные исключения: `NoAvailableTimeSlotException`, `TableNotFoundException`.

---

## Concurrency

### Главная проблема: TOCTOU Race Condition

`makeReservation` содержит классический **check-then-act**:

```java
// Thread 1 и Thread 2 одновременно:
boolean hasAvailable = ...anyMatch(...); // оба видят слот свободным → true
// оба делают:
reservationRepository.saveReservation(...); // двойное бронирование
```

### `ArrayList` не thread-safe

Конкурентные `add` / `removeIf` дают `ConcurrentModificationException`.

### Решение для in-memory

```java
// Быстрый поиск по дате + thread-safe:
private final ConcurrentHashMap<LocalDate, CopyOnWriteArrayList<Reservation>> byDate =
    new ConcurrentHashMap<>();
```

Устранение TOCTOU — гранулярная блокировка per-table:

```java
private final ConcurrentHashMap<Integer, Object> tableLocks = new ConcurrentHashMap<>();

public void makeReservation(LocalDate date, TimeSlot slot, Integer tableId, Integer persons) {
    Object lock = tableLocks.computeIfAbsent(tableId, k -> new Object());
    synchronized (lock) {
        // check + save атомарно, блокировка только на один стол
    }
}
```

`computeIfAbsent` атомарен — два потока не создадут два разных lock-объекта для одного tableId.

### Сравнение concurrent-коллекций

| Коллекция | Когда использовать |
|---|---|
| `CopyOnWriteArrayList` | Много чтений, редкие записи (список резерваций за день) |
| `ConcurrentHashMap` | Часто читаемый map с редкими обновлениями |
| `Collections.synchronizedList` | Прост, но блокирует весь список целиком |
| `LinkedBlockingQueue` | Producer-consumer, очередь задач |

---

## Транзакции и изоляция — теория

### Аномалии, от которых защищают уровни изоляции

**Dirty Read** — чтение незакоммиченных данных другой транзакции.
```
T1: UPDATE balance = 0 (не закоммичено)
T2: SELECT balance → читает 0  ← грязное чтение
T1: ROLLBACK
T2: работает с данными, которых никогда не было
```

**Non-Repeatable Read** — одна и та же строка читается дважды с разным результатом.
```
T1: SELECT price FROM products WHERE id=1 → 100
T2: UPDATE products SET price=200 WHERE id=1; COMMIT
T1: SELECT price FROM products WHERE id=1 → 200  ← другой результат
```
Одна транзакция, одна строка, два разных значения.

**Phantom Read** — повторный диапазонный запрос возвращает новые строки.
```
T1: SELECT COUNT(*) FROM reservations WHERE table_id=1 → 3
T2: INSERT INTO reservations (table_id=1 ...); COMMIT
T1: SELECT COUNT(*) FROM reservations WHERE table_id=1 → 4  ← фантомная строка
```
Не строка изменилась — появилась новая строка в диапазоне запроса.

**Lost Update** — две транзакции читают одно значение и обе записывают поверх.
```
T1: SELECT seats_left → 1
T2: SELECT seats_left → 1
T1: UPDATE seats_left = 0; COMMIT
T2: UPDATE seats_left = 0; COMMIT  ← обе думали, что занимают последнее место
```

**Write Skew** — каждая транзакция читает корректные данные, но вместе они нарушают инвариант.
```
Инвариант: хотя бы один доктор должен быть на дежурстве.
T1: SELECT count(on_call) → 2; UPDATE doctor_1 SET on_call=false; COMMIT
T2: SELECT count(on_call) → 2; UPDATE doctor_2 SET on_call=false; COMMIT
Результат: 0 докторов на дежурстве — инвариант нарушен
```
Каждая транзакция по отдельности корректна. Write Skew не предотвращается `REPEATABLE READ`.

---

## Уровни изоляции в PostgreSQL — практика

### Таблица уровней и аномалий

| Уровень | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
|---|---|---|---|---|
| READ UNCOMMITTED | возможен* | возможен | возможен | возможен |
| READ COMMITTED | нет | возможен | возможен | возможен |
| REPEATABLE READ | нет | нет | нет** | возможен |
| SERIALIZABLE | нет | нет | нет | нет |

\* В PostgreSQL `READ UNCOMMITTED` ведёт себя как `READ COMMITTED` — грязных чтений нет никогда.

\*\* PostgreSQL `REPEATABLE READ` защищает от фантомов за счёт snapshot isolation — это строже стандарта SQL.

### READ COMMITTED (default в PostgreSQL)

Каждый отдельный SQL-запрос видит снимок данных на момент **своего** старта, не транзакции.

```sql
-- Сессия 1
BEGIN;
SELECT balance FROM accounts WHERE id=1; -- читает 1000

-- Сессия 2 (в это время)
UPDATE accounts SET balance=500 WHERE id=1; COMMIT;

-- Сессия 1 продолжает
SELECT balance FROM accounts WHERE id=1; -- читает 500 (non-repeatable read!)
COMMIT;
```

**Применение:** большинство OLTP-запросов — отчёты, чтение справочников, простые UPDATE.

**Ловушка:**
```sql
-- Классический lost update при READ COMMITTED:
BEGIN;
SELECT qty FROM stock WHERE id=1; -- qty=1
-- приложение проверяет: qty > 0 → true
UPDATE stock SET qty = qty - 1 WHERE id=1; -- qty=0
COMMIT;
-- Если два потока сделают это одновременно — qty станет -1
```

### REPEATABLE READ

Транзакция видит снимок данных на момент **старта транзакции**. Все запросы внутри транзакции видят одинаковую картину.

```sql
-- Сессия 1
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id=1; -- 1000

-- Сессия 2
UPDATE accounts SET balance=500 WHERE id=1; COMMIT;

-- Сессия 1
SELECT balance FROM accounts WHERE id=1; -- всё ещё 1000 (snapshot)
COMMIT;
```

**UPDATE в REPEATABLE READ:** если T1 пытается обновить строку, изменённую T2, PostgreSQL **выкидывает ошибку** `ERROR: could not serialize access due to concurrent update` и откатывает T1. Нужен retry.

**Применение:** финансовые отчёты, аналитика на конец дня, любые read-heavy транзакции где важна консистентность snapshot.

### SERIALIZABLE (SSI — Serializable Snapshot Isolation)

PostgreSQL использует алгоритм **SSI**, а не классическое 2PL (two-phase locking). Транзакции не блокируют друг друга, но система отслеживает **зависимости чтения/записи** между ними.

Если обнаруживается цикл зависимостей (что означало бы нарушение сериализуемости) — одна из транзакций откатывается.

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT * FROM reservations WHERE table_id=1 AND date='2026-04-05';
-- Конкурирующая транзакция делает INSERT в тот же диапазон
INSERT INTO reservations ...;
COMMIT;
-- Возможный результат: ERROR: could not serialize access due to read/write dependencies
```

**SSI vs 2PL:**
- 2PL (классика): блокирует строки, высокий риск дедлоков, низкий concurrency
- SSI (PostgreSQL): оптимистичный, не блокирует, но требует retry при конфликте

**Применение:** сложные бизнес-инварианты, write skew недопустим (медицина, финансы, бронирования).

**Цена:** снижение throughput ~10-30%, обязательна retry-логика.

### SELECT FOR UPDATE — пессимистичная блокировка

Это не уровень изоляции, а явная блокировка строк. Работает внутри любого уровня изоляции.

```sql
BEGIN; -- READ COMMITTED достаточно
SELECT * FROM restaurant_tables WHERE id = 1 FOR UPDATE;
-- T2 пытается то же самое → ЖДЁТ (не падает)
SELECT * FROM reservations WHERE table_id = 1 AND date = '2026-04-05';
INSERT INTO reservations ...;
COMMIT; -- T2 разблокируется и видит актуальные данные
```

**Ключевой момент:** блокируется **существующая строка** стола, а не несуществующие строки резерваций. Поэтому FOR UPDATE на таблице `reservations` не спасает при первой резервации — строк ещё нет, блокировать нечего. Правильно блокировать строку ресурса (`restaurant_tables`).

**Варианты:**
```sql
FOR UPDATE          -- эксклюзивная блокировка, другие UPDATE/DELETE ждут
FOR SHARE           -- разделяемая, блокирует только UPDATE/DELETE, не SELECT FOR SHARE
FOR UPDATE NOWAIT   -- если строка занята → сразу ERROR, не ждёт
FOR UPDATE SKIP LOCKED -- пропускает занятые строки (полезно для очередей задач)
```

`SKIP LOCKED` — паттерн для job queue:
```sql
SELECT * FROM tasks WHERE status='pending' FOR UPDATE SKIP LOCKED LIMIT 1;
-- Каждый воркер забирает незанятую задачу, без конкуренции
```

### EXCLUDE constraint — атомарная проверка пересечений

Для резерваций ни один из выше описанных подходов не защищает от **пересечения временных диапазонов** на уровне данных. `UNIQUE (table_id, date, start_time)` не работает — у пересекающихся броней разный `start_time`.

Решение — `EXCLUDE` constraint с range-типами:

```sql
CREATE TABLE reservations (
    id          UUID PRIMARY KEY,
    table_id    INTEGER REFERENCES restaurant_tables(id),
    res_date    DATE NOT NULL,
    time_range  TSRANGE NOT NULL,

    EXCLUDE USING GIST (
        table_id  WITH =,
        res_date  WITH =,
        time_range WITH &&    -- && = оператор пересечения диапазонов
    )
);
```

```sql
INSERT INTO reservations VALUES (gen_random_uuid(), 1, '2026-04-05', '[10:00, 12:00)'); -- OK
INSERT INTO reservations VALUES (gen_random_uuid(), 1, '2026-04-05', '[10:30, 11:30)'); -- ERROR: conflicting key
INSERT INTO reservations VALUES (gen_random_uuid(), 1, '2026-04-05', '[12:00, 13:00)'); -- OK
```

Полуоткрытый интервал `[start, end)` означает: 10:00–12:00 и 12:00–13:00 **не пересекаются** — правильная семантика для броней "встык".

Проверка происходит **атомарно при INSERT** через GiST-индекс — не нужны ни `SELECT FOR UPDATE`, ни `SERIALIZABLE`. Два конкурентных INSERT не смогут оба пройти.

### Практическое применение для резерваций

```sql
-- Схема
CREATE TABLE restaurant_tables (
    id         SERIAL PRIMARY KEY,
    max_persons INTEGER NOT NULL
);

CREATE TABLE reservations (
    id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    table_id    INTEGER REFERENCES restaurant_tables(id),
    res_date    DATE NOT NULL,
    time_range  TSRANGE NOT NULL,
    persons     INTEGER NOT NULL,

    EXCLUDE USING GIST (
        table_id  WITH =,
        res_date  WITH =,
        time_range WITH &&
    )
);

-- Доступные слоты: вся таблица слотов минус занятые диапазоны
-- Логика вычисления остаётся на уровне приложения или оконных функций
```

**Итоговая стратегия:**

| Операция | Уровень | Дополнительно |
|---|---|---|
| `getAvailableTimeSlots` | READ COMMITTED | Только чтение, snapshot не нужен |
| `makeReservation` | READ COMMITTED | EXCLUDE constraint делает INSERT атомарным |
| Финансовые операции | REPEATABLE READ | + FOR UPDATE на строке счёта |
| Инварианты между несколькими строками | SERIALIZABLE | + retry-логика |

---

## MVCC и VACUUM

### MVCC — Multi-Version Concurrency Control

Механизм, при котором каждая транзакция работает со своей версией строки, не блокируя другие транзакции.

При каждом `UPDATE` PostgreSQL **не перезаписывает строку**, а создаёт новую версию — **tuple**. Старая версия остаётся на диске.

```
UPDATE accounts SET balance = 500 WHERE id = 1;

До:   [id=1, balance=1000, xmin=100, xmax=0  ]  ← старый tuple
После:[id=1, balance=1000, xmin=100, xmax=200]  ← помечен как удалённый транзакцией 200
      [id=1, balance=500,  xmin=200, xmax=0  ]  ← новый tuple
```

- `xmin` — ID транзакции, которая создала tuple
- `xmax` — ID транзакции, которая его "удалила" (обновила/удалила)

Каждая транзакция видит только те tuple'ы, у которых `xmin` закоммичен **до её старта** и `xmax` ещё не закоммичен — это и есть её **snapshot**.

Поэтому читающие транзакции **никогда не блокируют** пишущие — каждый читает свою версию без локов. Именно на MVCC строятся все уровни изоляции в PostgreSQL.

### Связь с уровнями изоляции

| Уровень | Какой snapshot видит |
|---|---|
| READ COMMITTED | Новый snapshot на каждый отдельный SQL-запрос |
| REPEATABLE READ | Один snapshot на всю транзакцию (момент первого запроса) |
| SERIALIZABLE | Один snapshot + отслеживание rw-зависимостей (SSI) |

### Мёртвые tuple'ы и VACUUM

Мёртвые tuple'ы (старые версии строк) накапливаются на диске. `VACUUM` их убирает.

**VACUUM (обычный)**
- Помечает мёртвые tuple'ы как доступные для переиспользования
- **Не возвращает** место операционной системе — страницы остаются за таблицей
- Не блокирует чтение и запись, работает параллельно
- Запускается автоматически через `autovacuum`

**VACUUM FULL**
- Полностью перезаписывает таблицу, физически освобождает место → возвращает OS
- Берёт **`ACCESS EXCLUSIVE` lock** — блокирует всё: чтение, запись, любые запросы к таблице
- Нужен только при реально раздутой таблице (bloat)

```
Обычная жизнь таблицы:
[live][dead][dead][live][dead]
  ↓ VACUUM
[live][free][free][live][free]  ← место не вернулось OS, но переиспользуется при INSERT

  ↓ VACUUM FULL
[live][live]  ← компактная таблица, место вернулось OS
              (но таблица была заблокирована на всё время операции)
```

### Transaction ID Wraparound

MVCC хранит `xmin`/`xmax` как 32-bit счётчик — максимум ~2 млрд транзакций. При переполнении старые транзакции становятся "будущими" и PostgreSQL перестаёт видеть данные — катастрофа.

`VACUUM` также **замораживает** старые tuple'ы (`FREEZE`), помечая их видимыми для всех транзакций независимо от `xmin`. Это защита от wraparound.

Если autovacuum не успевает — PostgreSQL сам переходит в аварийный режим, отклоняя **все запросы**, кроме `VACUUM`.

### Итог

| | VACUUM | VACUUM FULL |
|---|---|---|
| Мёртвые tuple'ы | Помечает свободными | Физически удаляет |
| Место → OS | Нет | Да |
| Блокировка | Нет | ACCESS EXCLUSIVE |
| Когда использовать | Автоматически / регулярно | Только при сильном bloat |
| Аналог | GC в Java | Дефрагментация диска |

MVCC — причина, почему `DELETE` и `UPDATE` в PostgreSQL **никогда не освобождают место сразу**. Всегда нужен VACUUM.

---

## MVCC и уровни изоляции — глубокая связь

### Как устроен Snapshot

Каждая транзакция при старте получает **snapshot** — мгновенный снимок состояния всех транзакций в системе. Snapshot состоит из трёх полей:

```
xmin    — наименьший ID активной транзакции (все ниже — точно закоммичены или отменены)
xmax    — следующий ID, который будет выдан (все >= xmax ещё не стартовали)
xip     — список ID транзакций, которые стартовали, но ещё не завершились
```

Tuple виден транзакции, если выполняются **оба** условия:

```
Tuple создан (xmin):
  - xmin < snapshot.xmin  →  транзакция точно закоммичена до snapshot
  - ИЛИ xmin между xmin и xmax, НО не в xip  →  закоммичена до snapshot

Tuple не удалён (xmax):
  - xmax = 0  →  строка не удалялась
  - ИЛИ xmax >= snapshot.xmax  →  удаление ещё не стартовало
  - ИЛИ xmax есть в xip  →  удаление ещё не закоммичено
```

Посмотреть текущий snapshot в PostgreSQL:

```sql
SELECT pg_current_snapshot();
-- Результат: 100:105:101,103
-- xmin=100, xmax=105, xip={101,103}
-- Транзакции 100,102,104 — закоммичены и видны
-- Транзакции 101,103 — ещё активны, их изменения не видны
-- Транзакции 105+ — ещё не стартовали

SELECT pg_current_xact_id(); -- ID текущей транзакции
```

---

### READ COMMITTED — новый snapshot на каждый statement

```sql
-- Сессия 1
BEGIN; -- isolation = READ COMMITTED (default)
-- snapshot #1: xmin=100, xmax=103, xip={}

SELECT balance FROM accounts WHERE id = 1;
-- видит: balance = 1000

-- В это время Сессия 2 делает UPDATE и COMMIT (xid=103)

SELECT balance FROM accounts WHERE id = 1;
-- PostgreSQL берёт НОВЫЙ snapshot #2: xmin=103, xmax=104, xip={}
-- теперь транзакция 103 видна → balance = 500
-- ← Non-Repeatable Read: два SELECT в одной транзакции вернули разные значения

COMMIT;
```

**Почему это опасно в бизнес-логике:**

```sql
BEGIN; -- READ COMMITTED
SELECT qty FROM stock WHERE product_id = 1;     -- qty = 1, snapshot #1
-- application: qty > 0, разрешаем покупку
-- Другой поток купил этот товар и COMMIT
UPDATE stock SET qty = qty - 1 WHERE product_id = 1 AND qty > 0;
-- snapshot #2 — видит qty=0, WHERE qty > 0 → 0 строк обновлено (молча!)
-- приложение думает, что всё ок — qty стал -1 в его логике
COMMIT;
```

Именно поэтому проверка и обновление должны быть **атомарными**:

```sql
-- Безопасный вариант: проверка внутри UPDATE
UPDATE stock SET qty = qty - 1
WHERE product_id = 1 AND qty > 0
RETURNING qty;
-- Если RETURNING вернул 0 строк → товара нет, откатываем
```

---

### REPEATABLE READ — один snapshot на всю транзакцию

```sql
-- Сессия 1
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- snapshot берётся при ПЕРВОМ запросе транзакции (не при BEGIN)

SELECT balance FROM accounts WHERE id = 1; -- 1000, snapshot зафиксирован

-- Сессия 2: UPDATE balance=500; COMMIT

SELECT balance FROM accounts WHERE id = 1; -- всё ещё 1000 (старый snapshot)
-- Non-Repeatable Read устранён
COMMIT;
```

**Конфликт UPDATE — "first updater wins":**

Это главная особенность REPEATABLE READ в PostgreSQL. Когда T1 пытается обновить строку, уже обновлённую T2:

```sql
-- Начальное состояние: balance = 1000

-- Сессия 1 (xid=200)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1; -- 1000

    -- Сессия 2 (xid=201)
    BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
    UPDATE accounts SET balance = 500 WHERE id = 1;
    COMMIT; -- T2 победила, tuple: xmin=201, xmax=0, balance=500

-- Сессия 1 пытается обновить ту же строку
UPDATE accounts SET balance = 200 WHERE id = 1;
-- PostgreSQL видит: строка изменена транзакцией 201, которая закоммичена
-- НО 201 > snapshot.xmax у T1 → строка "невидима" для T1 по её snapshot
-- Правило: если строка заблокирована/обновлена закоммиченной транзакцией → ABORT

-- ERROR:  could not serialize access due to concurrent update
-- SQLSTATE: 40001
```

**Важно:** при REPEATABLE READ PostgreSQL не ждёт, если конкурирующая транзакция уже закоммичена. Если она ещё активна — T1 ждёт её завершения, затем получает ошибку.

```sql
-- Сессия 1
UPDATE accounts SET balance = 200 WHERE id = 1;
-- Сессия 2 ещё не закоммичена → T1 ЖДЁТ
-- Сессия 2 делает ROLLBACK → T1 продолжает, применяет UPDATE к строке
-- Сессия 2 делает COMMIT  → T1 получает ERROR 40001
```

---

### SERIALIZABLE — SSI и предикатные блокировки

PostgreSQL реализует SERIALIZABLE через **SSI (Serializable Snapshot Isolation)** — не через классические 2PL-локи.

SSI не блокирует, а **отслеживает rw-зависимости** (read-write conflicts) между транзакциями. Если обнаруживается цикл зависимостей → одна транзакция принудительно откатывается.

**Типы зависимостей:**
- **rw-dependency**: T1 читала строки, которые T2 потом изменила
- Если есть цикл T1→T2→T1 по rw-зависимостям → нарушение сериализуемости

**Пример: Write Skew**

```sql
-- Инвариант: хотя бы один доктор должен быть on_call
-- doctors: {alice: on_call=true, bob: on_call=true}

-- T1 (xid=300)
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM doctors WHERE on_call = true; -- 2
UPDATE doctors SET on_call = false WHERE name = 'alice';

    -- T2 (xid=301)
    BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
    SELECT count(*) FROM doctors WHERE on_call = true; -- 2 (snapshot T2 не видит T1)
    UPDATE doctors SET on_call = false WHERE name = 'bob';
    COMMIT;

COMMIT;
-- ERROR: could not serialize access due to read/write dependencies among transactions
-- SQLSTATE: 40001
-- PostgreSQL обнаружил цикл: T1 читал строки, изменённые T2; T2 читал строки T1
```

**SSI-локи (predicate locks / siread locks)** — невидимые блокировки на **диапазон прочитанных данных**. Не блокируют другие транзакции, но отслеживаются для детекции конфликтов.

```sql
-- Посмотреть активные предикатные локи
SELECT * FROM pg_locks WHERE locktype = 'relation' OR locktype = 'page' OR locktype = 'tuple';

-- Посмотреть все конфликты и ожидания
SELECT
    blocked.pid,
    blocked.query AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
    ON blocking.pid = ANY(pg_blocking_pids(blocked.pid));
```

---

### Deadlock — отдельная категория ошибок

Дедлок не связан с уровнем изоляции — возможен при любом. PostgreSQL автоматически детектирует и убивает одну из транзакций.

```sql
-- T1                                    -- T2
BEGIN;                                   BEGIN;
UPDATE accounts SET bal=1 WHERE id=1;   UPDATE accounts SET bal=2 WHERE id=2;
-- ждёт T2                               -- ждёт T1
UPDATE accounts SET bal=3 WHERE id=2;   UPDATE accounts SET bal=4 WHERE id=1;

-- PostgreSQL обнаруживает цикл ожидания через deadlock_timeout (default 1s)
-- Одна из транзакций получает:
-- ERROR:  deadlock detected
-- DETAIL: Process 123 waits for ShareLock on transaction 456
-- HINT:   See server log for query details.
-- SQLSTATE: 40P01
```

**Как избежать дедлоков:** всегда обновлять строки в **одинаковом порядке**:

```sql
-- Всегда блокируем строки в порядке возрастания id
SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
```

---

### Таблица ошибок и их коды

| Ошибка | SQLSTATE | Когда возникает | Что делать |
|---|---|---|---|
| `could not serialize access due to concurrent update` | `40001` | REPEATABLE READ / SERIALIZABLE: строка изменена конкурирующей закоммиченной транзакцией | Retry |
| `could not serialize access due to read/write dependencies` | `40001` | SERIALIZABLE: SSI обнаружил цикл rw-зависимостей | Retry |
| `deadlock detected` | `40P01` | Любой уровень: цикл ожидания блокировок | Retry (с паузой) |
| `lock timeout` | `55P03` | Истёк `lock_timeout` при ожидании блокировки | Retry или вернуть ошибку клиенту |
| `statement timeout` | `57014` | Истёк `statement_timeout` | Не retry, это настройка |

Оба кода `40001` и `40P01` — **транзиентные ошибки**, всегда подлежат retry.

---

### Обработка на уровне приложения

**JDBC / чистая Java:**

```java
public static final Set<String> RETRYABLE_STATES = Set.of(
    "40001", // serialization_failure
    "40P01"  // deadlock_detected
);

public void executeWithRetry(DataSource ds, int maxAttempts, Runnable txBody) {
    int attempt = 0;
    while (true) {
        try (Connection conn = ds.getConnection()) {
            conn.setAutoCommit(false);
            conn.setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE);
            try {
                txBody.run();
                conn.commit();
                return;
            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        } catch (SQLException e) {
            if (RETRYABLE_STATES.contains(e.getSQLState()) && ++attempt < maxAttempts) {
                long backoff = (long) (100 * Math.pow(2, attempt) + Math.random() * 100);
                Thread.sleep(backoff); // jitter предотвращает thundering herd
                continue;
            }
            throw new RuntimeException("Transaction failed after " + attempt + " attempts", e);
        }
    }
}
```

**Spring + @Retryable:**

```java
@Configuration
@EnableRetry
public class RetryConfig {}

// ---

@Service
public class ReservationService {

    @Retryable(
        retryFor = {
            CannotSerializeTransactionException.class,  // 40001
            DeadlockLoserDataAccessException.class       // 40P01
        },
        maxAttempts = 3,
        backoff = @Backoff(delay = 100, multiplier = 2, random = true)
    )
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void makeReservation(LocalDate date, TimeSlot slot, Integer tableId, Integer persons) {
        // логика
    }

    @Recover
    public void recoverFromSerializationFailure(
            CannotSerializeTransactionException e,
            LocalDate date, TimeSlot slot, Integer tableId, Integer persons) {
        // вызывается если все attempts исчерпаны
        throw new ReservationConflictException("Could not reserve after retries", e);
    }
}
```

**Маппинг Spring исключений на SQLState:**

```
PSQLException(40001)  →  CannotSerializeTransactionException
PSQLException(40P01)  →  DeadlockLoserDataAccessException
PSQLException(55P03)  →  QueryTimeoutException
```

Spring DataAccessException-иерархия перехватывает `PSQLException` и оборачивает в типизированные исключения. Логировать стоит оригинальный `getSQLState()` для диагностики.

**Настройки таймаутов на уровне сессии:**

```sql
-- Максимальное время ожидания блокировки (после → 55P03)
SET lock_timeout = '3s';

-- Максимальное время выполнения запроса
SET statement_timeout = '10s';

-- Максимальное время простоя транзакции
SET idle_in_transaction_session_timeout = '30s';
```

Или через JDBC URL / Spring DataSource:

```yaml
spring:
  datasource:
    hikari:
      connection-init-sql: >
        SET lock_timeout = '3s';
        SET statement_timeout = '10s';
```

---

### Полная картина: какой уровень что использует

```
READ COMMITTED
  ├─ Snapshot: новый на каждый statement
  ├─ Конфликт UPDATE: ждёт завершения конкурирующей транзакции, потом применяет к актуальной строке
  ├─ Phantom Read: возможен
  └─ Ошибки: только deadlock (40P01)

REPEATABLE READ
  ├─ Snapshot: один на всю транзакцию (с первого statement)
  ├─ Конфликт UPDATE: ждёт → если конкурент COMMIT → ERROR 40001
  │                         если конкурент ROLLBACK → продолжает
  ├─ Phantom Read: устранён (PostgreSQL строже стандарта)
  └─ Ошибки: 40001 (concurrent update), 40P01 (deadlock)

SERIALIZABLE
  ├─ Snapshot: один на всю транзакцию
  ├─ Конфликт UPDATE: аналогично REPEATABLE READ + ERROR 40001
  ├─ SSI: отслеживает rw-зависимости → ERROR 40001 при цикле
  ├─ Write Skew: устранён
  └─ Ошибки: 40001 (concurrent update / rw-conflict), 40P01 (deadlock)
```

---

### Отладка конфликтов в production

```sql
-- Активные транзакции и их состояние
SELECT pid, usename, state, wait_event_type, wait_event,
       now() - xact_start AS duration, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;

-- Кто кого блокирует
SELECT
    blocked_locks.pid         AS blocked_pid,
    blocked_activity.query    AS blocked_query,
    blocking_locks.pid        AS blocking_pid,
    blocking_activity.query   AS blocking_query,
    now() - blocked_activity.xact_start AS blocked_duration
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks
    ON blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
    AND blocking_locks.granted = true
    AND blocked_locks.granted = false
    AND blocking_locks.pid != blocked_locks.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid;

-- Статистика serialization failures и deadlocks по таблицам
SELECT relname, n_deadlocks, n_conflicts
FROM pg_stat_user_tables
ORDER BY n_deadlocks + n_conflicts DESC;
```

---

## Индексы в PostgreSQL

### Почему нет кластерных индексов

В SQL Server / MySQL InnoDB **кластерный индекс** — это физическое хранение строк на диске в порядке ключа индекса.

В PostgreSQL это невозможно из-за MVCC: `UPDATE` не перезаписывает строку на месте, а пишет новый tuple **туда, где есть свободное место** в heap. После первого же обновления физический порядок нарушается. Поддерживать кластеризацию автоматически невозможно.

Команда `CLUSTER` существует, но это одноразовая физическая сортировка (аналог `VACUUM FULL` + сортировка). Требует `ACCESS EXCLUSIVE` lock, и порядок сразу деградирует после любого `UPDATE`/`INSERT`. На практике почти не используется.

PostgreSQL компенсирует это через **Index-Only Scan** и **covering indexes** (см. ниже).

---

### B-tree (по умолчанию)

Самый распространённый тип. `CREATE INDEX` без указания типа создаёт B-tree.

**Структура:** сбалансированное дерево. Все листовые узлы на одной глубине, каждый указывает на физическое расположение tuple (ctid = страница + смещение).

**Поддерживаемые операторы:** `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `IN`, `IS NULL`, `LIKE 'foo%'` (только prefix).

```sql
CREATE INDEX ON reservations(res_date);
CREATE UNIQUE INDEX ON users(email);

-- Составной индекс — порядок колонок важен
-- Используется для (table_id), (table_id, res_date), но НЕ для (res_date) отдельно
CREATE INDEX ON reservations(table_id, res_date);
```

**Index-Only Scan:** если запрос запрашивает только колонки, входящие в индекс, PostgreSQL не обращается к heap вообще. Самый быстрый вариант чтения.

```sql
-- Индекс покрывает запрос целиком — heap не нужен
CREATE INDEX ON orders(user_id, created_at);
SELECT user_id, created_at FROM orders WHERE user_id = 42;
```

**INCLUDE — covering index:** добавить колонки в индекс только для покрытия запроса, без участия в условии поиска.

```sql
-- user_id — ключ поиска, total — просто "везём" с собой
CREATE INDEX ON orders(user_id) INCLUDE (total_amount);
SELECT total_amount FROM orders WHERE user_id = 42; -- Index-Only Scan
```

Разница с составным `(user_id, total_amount)`: `INCLUDE`-колонки не влияют на порядок сортировки и не участвуют в `WHERE`.

---

### Hash

Индекс на основе хеш-таблицы. Поддерживает **только `=`**.

```sql
CREATE INDEX ON sessions USING hash(session_token);
```

**Когда быстрее B-tree:** при очень длинных ключах (UUID, длинные строки) — хранит фиксированный хеш вместо самого значения, индекс компактнее.

**Ограничения:**
- Только равенство, никакого `<`, `>`, `BETWEEN`
- Не поддерживает составные индексы
- Не поддерживает сортировку
- До PostgreSQL 10 не был WAL-логируемым (crash unsafe) — сейчас исправлено

На практике B-tree на коротких ключах не медленнее, поэтому Hash используется редко.

---

### GIN (Generalized Inverted Index)

Инвертированный индекс: для каждого **элемента** составного значения хранится список строк, в которых он встречается.

**Применение:** `jsonb`, массивы, полнотекстовый поиск (`tsvector`).

```sql
-- Массивы
CREATE INDEX ON products USING gin(tags);
SELECT * FROM products WHERE tags @> ARRAY['sale', 'new']; -- содержит все

-- JSONB
CREATE INDEX ON events USING gin(payload);
SELECT * FROM events WHERE payload @> '{"type": "click"}';
SELECT * FROM events WHERE payload ? 'user_id'; -- ключ существует

-- Полнотекстовый поиск
CREATE INDEX ON articles USING gin(to_tsvector('english', body));
SELECT * FROM articles WHERE to_tsvector('english', body) @@ to_tsquery('postgres & index');
```

**Поддерживаемые операторы:** `@>`, `<@`, `?`, `?|`, `?&`, `@@`.

**Характеристики:**
- Быстрые запросы, медленные обновления (обновление инвертированного индекса дорого)
- Большой размер индекса
- `fastupdate` — буферизует обновления, применяет батчами (по умолчанию включён)

---

### GiST (Generalized Search Tree)

Расширяемый фреймворк для нестандартных типов данных. Используется там, где нужна **близость**, **пересечение**, **вхождение**.

```sql
-- Геометрические типы (PostGIS)
CREATE INDEX ON locations USING gist(coordinates);
SELECT * FROM locations WHERE coordinates && ST_MakeEnvelope(30, 50, 32, 52);

-- Range types — именно это используется для EXCLUDE constraint
CREATE INDEX ON reservations USING gist(time_range);
EXCLUDE USING gist(table_id WITH =, time_range WITH &&);

-- Полнотекстовый поиск (альтернатива GIN)
CREATE INDEX ON articles USING gist(to_tsvector('english', body));

-- Inet / cidr
CREATE INDEX ON access_log USING gist(ip_address inet_ops);
SELECT * FROM access_log WHERE ip_address << '192.168.0.0/16';
```

**GiST vs GIN для полнотекста:**

|| GIN | GiST |
|-|---|---|
| Скорость запросов | Быстрее | Медленнее |
| Скорость обновлений | Медленнее | Быстрее |
| Размер | Больше | Меньше |
| Lossy (recheck) | Нет | Да |

GiST может быть **lossy** — возвращать false positives, которые PostgreSQL дополнительно перепроверяет по heap. GIN всегда точен.

---

### BRIN (Block Range INdex)

Хранит **min/max значений** для диапазона физических страниц (block range), а не для отдельных строк.

```sql
-- pages_per_range=128 по умолчанию
CREATE INDEX ON events USING brin(created_at);
CREATE INDEX ON events USING brin(created_at) WITH (pages_per_range = 64);
```

**Работает хорошо только если** данные физически упорядочены по индексируемой колонке — то есть новые строки всегда вставляются в конец (append-only таблицы: логи, события, временные ряды).

```
Block range 1-128:   created_at от 2026-01-01 до 2026-01-15
Block range 129-256: created_at от 2026-01-15 до 2026-01-30
...
```

При запросе `WHERE created_at > '2026-03-01'` PostgreSQL просматривает только нужные ranges, пропуская большую часть таблицы.

**Характеристики:**
- Размер индекса в **сотни раз меньше** B-tree
- Создаётся мгновенно
- Бесполезен для таблиц с произвольными вставками (корреляция нарушена)
- Проверить корреляцию: `SELECT correlation FROM pg_stats WHERE tablename='...' AND attname='...'` — значение близкое к 1.0 или -1.0 означает хорошую корреляцию

---

### SP-GiST (Space-Partitioned GiST)

Для несбалансированных пространственных структур: quad-tree, k-d tree, radix tree. Подходит для данных с естественным разбиением на непересекающиеся области.

```sql
-- Точки на плоскости (quad-tree)
CREATE INDEX ON locations USING spgist(point_column);

-- IP-адреса (radix tree)
CREATE INDEX ON logs USING spgist(ip_address inet_ops);

-- Текстовые префиксы (radix tree)
CREATE INDEX ON urls USING spgist(url text_ops);
SELECT * FROM urls WHERE url ^@ 'https://example'; -- prefix match
```

Менее универсален чем GiST, но эффективнее по памяти для подходящих типов данных.

---

### Partial Index

Индекс строится только по **подмножеству строк** — тех, что удовлетворяют условию `WHERE`.

```sql
-- Индексируем только незакрытые заказы — их мало, индекс маленький и быстрый
CREATE INDEX ON orders(user_id) WHERE status != 'completed';

-- Только не-NULL значения
CREATE INDEX ON reservations(cancelled_at) WHERE cancelled_at IS NOT NULL;

-- Уникальность только для активных записей
CREATE UNIQUE INDEX ON users(email) WHERE deleted_at IS NULL;
```

Запрос должен содержать то же условие `WHERE`, иначе индекс не будет использован.

**Главное преимущество:** индекс на 10% строк работает в 10 раз быстрее и занимает в 10 раз меньше места.

---

### Expression Index

Индекс строится по **результату выражения**, а не по значению колонки.

```sql
-- Поиск без учёта регистра
CREATE INDEX ON users(lower(email));
SELECT * FROM users WHERE lower(email) = lower('User@Example.com');

-- Индекс по части строки
CREATE INDEX ON logs(substring(message, 1, 10));

-- Индекс по вычисленному значению из jsonb
CREATE INDEX ON events((payload->>'user_id'));
SELECT * FROM events WHERE payload->>'user_id' = '42';

-- Индекс по дате из timestamp
CREATE INDEX ON orders((created_at::date));
SELECT * FROM orders WHERE created_at::date = '2026-04-05';
```

PostgreSQL использует expression index только если запрос содержит **точно такое же выражение**.

---

### Выбор типа индекса — шпаргалка

| Тип данных / запрос | Индекс |
|---|---|
| Числа, даты, строки, `=` `<` `>` `LIKE 'x%'` | **B-tree** (по умолчанию) |
| Только `=` на длинных ключах (UUID, токены) | **Hash** |
| `jsonb`, массивы, `@>`, `?`, `&&` | **GIN** |
| Полнотекстовый поиск, высокая запись | **GiST** |
| Полнотекстовый поиск, быстрые запросы | **GIN** |
| Геометрия, ranges, пересечения | **GiST** |
| Временные ряды, логи, append-only | **BRIN** |
| IP-адреса, точки, префиксы строк | **SP-GiST** |
| Только часть строк (`WHERE status='active'`) | **Partial B-tree** |
| Поиск по `lower(col)`, выражениям | **Expression B-tree** |
| Покрыть запрос без обращения к heap | **Covering / INCLUDE** |

---

## Распределённые системы

### Distributed Lock (Redis / Redisson)

In-memory блокировки не работают при нескольких инстансах. Решение — распределённый lock:

```java
RLock lock = redisson.getLock("reservation:table:" + tableId + ":date:" + date);
try {
    if (lock.tryLock(3, 5, TimeUnit.SECONDS)) { // ждём 3с, держим 5с
        // check + save
    } else {
        throw new NoAvailableTimeSlotException("System busy, retry");
    }
} finally {
    lock.unlock();
}
```

Ключ `reservation:table:1:date:2026-04-05` — гранулярность на уровне стол+дата.
Разные столы не блокируют друг друга.

**Проблема Redlock:** при network partition возможно два процесса одновременно считают себя владельцами лока. Для большинства бизнес-задач это допустимо при наличии EXCLUDE constraint как страховки.

### Idempotency Key

Клиент генерирует уникальный `idempotencyKey` (UUID) и передаёт с каждым запросом.
Сервис хранит `(idempotencyKey → result)` в Redis с TTL.

```
Client → POST /reservations {idempotencyKey: "uuid-123", ...}
Server: ключ есть в Redis? → вернуть сохранённый результат
Server: ключа нет? → создать резервацию, сохранить результат в Redis
```

Защищает от дублей при retry после network timeout — клиент не знает, дошёл ли запрос.

### Outbox Pattern

Проблема: INSERT в БД и публикация события в Kafka — две отдельные операции. Сбой между ними = потеря события или дубль.

```
Без outbox:
INSERT reservation; -- успех
publish to Kafka;   -- сбой → событие потеряно

С outbox:
BEGIN;
INSERT INTO reservations ...;
INSERT INTO outbox_events (type='RESERVATION_CREATED', payload=...); -- в той же транзакции
COMMIT; -- атомарно
-- Отдельный процесс читает outbox и публикует в Kafka (at-least-once)
```

Outbox + idempotent consumer = exactly-once семантика.

### CQRS

```
Write side:  POST /reservations → PostgreSQL (строгая консистентность, блокировки)
Read side:   GET /availability  → Redis cache (денормализованный, быстро, eventual consistency)
```

Запись инвалидирует или обновляет кэш. Чтение никогда не идёт в основную БД.

### Clock Skew

`LocalDate.now()` на разных инстансах в разных таймзонах или при рассинхронизации часов может вернуть разное значение.

Решение: дата всегда приходит **от клиента**, сервер её не генерирует. Или используется централизованное время через NTP + monotonic clock.
