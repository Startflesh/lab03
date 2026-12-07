# Звіт з лабораторної роботи 3. Модифікація даних та транзакції

**Виконав:** Остапчук Богдан  
**Група:** ІПЗ-31  
**Варіант:** Система управління бібліотекою  
**Обраний рівень складності:** 2  

## Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

---

## Виконання роботи

### Рівень 1. Базові операції модифікації

#### Крок 1. Створення структури бази даних

Створено базу даних для системи управління бібліотекою з чотирма основними таблицями.

```sql
CREATE DATABASE library_lab3;
```

Таблиця авторів з обмеженнями:

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Обмеження таблиці `authors`:
- `PRIMARY KEY` на `author_id` забезпечує унікальність кожного автора.
- `NOT NULL` на іменах запобігає створенню анонімних авторів.
- `CHECK` на `birth_year` обмежує діапазон коректних років народження.

Таблиця книг з розширеними обмеженнями:

```sql
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(17) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre VARCHAR(50),
    total_copies INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);
```

Ключові обмеження:
- `UNIQUE` на `isbn` гарантує відсутність дублікатів книг.
- `FOREIGN KEY` з `ON DELETE RESTRICT` запобігає видаленню авторів, у яких є книги.
- `CHECK` для `available_copies <= total_copies` забезпечує логічну консистентність.

Таблиця читачів:

```sql
CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);
```

Таблиця видач:

```sql
CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);
```

**Результат створення структури:**

![Рівень 1. Крок 1 — Створення структури БД](<screenshots/screen (1).png>)

---

#### Крок 2. Додавання тестових даних

Виконано вставку початкових даних у всі створені таблиці.

```sql
-- Додавання авторів
INSERT INTO authors (first_name, last_name, birth_year, country) VALUES
    ('Тарас', 'Шевченко', 1814, 'Україна'),
    ('Іван', 'Франко', 1856, 'Україна'),
    ('Леся', 'Українка', 1871, 'Україна'),
    ('Михайло', 'Коцюбинський', 1864, 'Україна'),
    ('Панас', 'Мирний', 1849, 'Україна');

-- Додавання книг
INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies) VALUES
    ('978-966-03-4561-2', 'Кобзар', 1, 1840, 'Поезія', 10, 8),
    ('978-966-03-4562-9', 'Захар Беркут', 2, 1883, 'Історична проза', 5, 4),
    ('978-966-03-4563-6', 'Лісова пісня', 3, 1911, 'Драма', 7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків', 4, 1911, 'Повість', 6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні', 5, 1880, 'Повість', 4, 4);

-- Додавання читачів
INSERT INTO readers (first_name, last_name, email, phone, library_card_number, status) VALUES
    ('Олена', 'Петренко', 'olena.petrenko@email.com', '+380501234567', 'LIB-2024-001', 'Active'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002', 'Active'),
    ('Марія', 'Сидоренко', 'maria.sydorenko@email.com', '+380503456789', 'LIB-2024-003', 'Inactive'),
    ('Іван', 'Мельник', 'ivan.melnyk@email.com', '+380504567890', 'LIB-2024-004', 'Active');
```

**Результат виконання:**

![Рівень 1. Крок 2 — Додавання тестових даних](<screenshots/screen (2).png>)

---

#### Крок 3. Безпечне оновлення записів

Продемонстровано важливість попередньої перевірки запису через `SELECT` та використання умови `WHERE` під час оновлення.

```sql
-- Перевірка поточного стану
SELECT book_id, title, total_copies, available_copies
FROM books
WHERE book_id = 1;

-- Безпечне оновлення з умовою та поверненням результату
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0
RETURNING book_id, title, available_copies;
```

**Результат виконання:**

![Рівень 1. Крок 3 — Безпечне оновлення записів](<screenshots/screen (3).png>)

**Аналіз:** Умова `WHERE` гарантує, що змінюється лише конкретна книга з `book_id = 1`, а додаткова перевірка `available_copies > 0` захищає від порушення обмеження `CHECK (available_copies >= 0)`. Без умови `WHERE` запит оновив би всі записи в таблиці `books`.

---

#### Крок 4. Операції з транзакціями

Реалізовано процес видачі книги читачу як єдину атомарну транзакцію (`BEGIN` ... `COMMIT`).

```sql
BEGIN;

-- Додаємо запис про видачу
INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (1, 1, CURRENT_DATE + INTERVAL '14 days');

-- Зменшуємо кількість доступних примірників
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

COMMIT;

-- Перевірка коректності операцій
SELECT * FROM lendings ORDER BY lending_id DESC LIMIT 1;
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;
```

**Результат виконання:**

![Рівень 1. Крок 4 — Транзакція видачі книги](<screenshots/screen (4).png>)

**Аналіз транзакції:** Транзакція забезпечила атомарність операції видачі книги. Обидві дії (створення запису в `lendings` та зменшення `available_copies` у `books`) виконалися як єдине ціле.

---

#### Крок 5. Демонстрація ROLLBACK

Показано роботу обмеження посилальної цілісності `ON DELETE RESTRICT` та відкат транзакції за допомогою `ROLLBACK`.

```sql
BEGIN;

-- Спроба видалення автора, у якого є книги в каталозі
DELETE FROM authors WHERE author_id = 1;

-- Відкат транзакції після помилки
ROLLBACK;

-- Перевірка, що дані не змінилися
SELECT author_id, first_name, last_name
FROM authors
WHERE author_id = 1;
```

**Результат виконання:**

![Рівень 1. Крок 5 — Демонстрація ROLLBACK](<screenshots/screen (5).png>)

**Висновок:** Обмеження `ON DELETE RESTRICT` блокує видалення автора, на якого посилаються книги, а команда `ROLLBACK` повертає базу даних до стану до початку транзакції.

---

#### Крок 6. Безпечне видалення

Виконано видалення неактивних читачів із попередньою перевіркою відсутності у них неповернутих книг.

```sql
-- Перевірка перед видаленням
SELECT *
FROM readers
WHERE status = 'Inactive'
  AND reader_id NOT IN (
      SELECT DISTINCT reader_id FROM lendings WHERE return_date IS NULL
  );

-- Безпечне видалення неактивних читачів без боргів
DELETE FROM readers
WHERE status = 'Inactive'
  AND reader_id NOT IN (
      SELECT DISTINCT reader_id FROM lendings WHERE return_date IS NULL
  );
```

**Результат виконання:**

![Рівень 1. Крок 6 — Безпечне видалення](<screenshots/screen (6).png>)

---

### Рівень 2. Розширена функціональність

#### Крок 1. Додавання нових таблиць

Створено таблицю бронювань `reservations` із каскадним видаленням та таблицю журналу аудиту `audit_log` зі збереженням даних у форматі `JSONB`.

```sql
-- Таблиця бронювань
CREATE TABLE reservations (
    reservation_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiration_date TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Fulfilled', 'Cancelled', 'Expired')),
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE CASCADE,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE CASCADE
);

-- Таблиця історії змін
CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER NOT NULL,
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);

-- Додавання активного бронювання для тестування
INSERT INTO reservations (book_id, reader_id, expiration_date, status)
VALUES (1, 2, CURRENT_TIMESTAMP + INTERVAL '7 days', 'Active');
```

**Результат виконання:**

![Рівень 2. Крок 1 — Нові таблиці reservations та audit_log](<screenshots/screen (7).png>)

---

#### Крок 2. Складні транзакції

Реалізовано комплексний сценарій повернення книги з одночасним оновленням трьох таблиць: `lendings`, `books` та `reservations`.

```sql
BEGIN;

-- Крок 1: Проставляємо дату повернення книги
UPDATE lendings
SET return_date = CURRENT_DATE
WHERE lending_id = 1 AND return_date IS NULL;

-- Крок 2: Повертаємо примірник у фонд доступних книг
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = (SELECT book_id FROM lendings WHERE lending_id = 1);

-- Крок 3: Переводимо найдавніше активне бронювання в статус Fulfilled
UPDATE reservations
SET status = 'Fulfilled'
WHERE reservation_id = (
    SELECT reservation_id
    FROM reservations
    WHERE book_id = (SELECT book_id FROM lendings WHERE lending_id = 1)
      AND status = 'Active'
    ORDER BY reservation_date
    LIMIT 1
);

COMMIT;
```

**Результат виконання:**

![Рівень 2. Крок 2 — Складна транзакція повернення книги](<screenshots/screen (8).png>)

**Аналіз:** Складна транзакція об'єднала три взаємопов'язані операції модифікації. Завдяки атомарності база даних переходить з одного узгодженого стану в інший без ризику часткового оновлення.

---

#### Крок 3. Використання SAVEPOINT

Продемонстровано частковий відкат операцій всередині транзакції після помилки порушення унікальності `isbn`, при якому додавання автора зберігається.

```sql
DO $$
DECLARE
    v_author_id INTEGER;
BEGIN
    INSERT INTO authors (first_name, last_name, birth_year, country)
    VALUES ('Ольга', 'Кобилянська', 1863, 'Україна')
    RETURNING author_id INTO v_author_id;

    BEGIN
        -- Спроба вставити дублікат ISBN (спричинить помилку 23505)
        INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
        VALUES ('978-966-03-4561-2', 'Земля', v_author_id, 1902, 'Роман', 3, 3);
    EXCEPTION WHEN unique_violation THEN
        -- Еквівалент ROLLBACK TO SAVEPOINT після додавання автора
        RAISE NOTICE 'Дублікат ISBN перехоплено, відкочуємо до точки збереження після автора';
    END;

    -- Додаємо книгу з правильним унікальним ISBN
    INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
    VALUES ('978-966-03-4566-7', 'Земля', v_author_id, 1902, 'Роман', 3, 3);
END $$;

-- Перевірка результату
SELECT author_id, first_name, last_name
FROM authors
WHERE first_name = 'Ольга' AND last_name = 'Кобилянська';

SELECT book_id, isbn, title, author_id, available_copies
FROM books
WHERE isbn = '978-966-03-4566-7';
```

**Результат виконання:**

![Рівень 2. Крок 3 — Використання SAVEPOINT](<screenshots/screen (9).png>)

**Висновок:** Механізм точок збереження (`SAVEPOINT` / вкладений блок перехоплення винятків) дозволяє скасувати лише невдалу вставку книги, не втрачаючи попередньо доданого автора.

---

#### Крок 4. Каскадні операції

Продемонстровано роботу каскадного видалення (`ON DELETE CASCADE`) на зв'язку між `books` та `reservations`.

```sql
-- Створення тестового автора, книги та бронювання
DO $$
DECLARE
    v_author_id INTEGER;
    v_book_id INTEGER;
BEGIN
    INSERT INTO authors (first_name, last_name, birth_year, country)
    VALUES ('Тестовий', 'Автор', 1900, 'Україна')
    RETURNING author_id INTO v_author_id;

    INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
    VALUES ('978-966-00-0000-0', 'Тестова книга', v_author_id, 2000, 'Тест', 1, 0)
    RETURNING book_id INTO v_book_id;

    INSERT INTO reservations (book_id, reader_id, expiration_date)
    VALUES (v_book_id, 1, CURRENT_TIMESTAMP + INTERVAL '7 days');
END $$;

-- Перевірка зв'язку перед видаленням
SELECT b.book_id, b.title, r.reservation_id, r.status
FROM books b
LEFT JOIN reservations r ON b.book_id = r.book_id
WHERE b.isbn = '978-966-00-0000-0';

-- Видалення тестової книги з каскадним видаленням бронювання
DELETE FROM books WHERE isbn = '978-966-00-0000-0';

-- Перевірка, що бронювання видалилося автоматично
SELECT * FROM reservations WHERE book_id NOT IN (SELECT book_id FROM books);

-- Очищення тестового автора
DELETE FROM authors WHERE first_name = 'Тестовий' AND last_name = 'Автор';
```

**Результат виконання:**

![Рівень 2. Крок 4 — Каскадні операції (частина 1)](<screenshots/screen (10).png>)

![Рівень 2. Крок 4 — Каскадні операції (частина 2)](<screenshots/screen (11).png>)

**Аналіз:** Каскадне видалення `ON DELETE CASCADE` автоматично прибирає залежні записи з `reservations` при видаленні книги, підтримуючи цілісність без «осиротілих» рядків.

---

#### Крок 5. Тригери для аудиту

Створено тригерну функцію `log_books_changes()` та тригер `books_audit_trigger` для автоматичного запису операцій `INSERT`, `UPDATE` і `DELETE` у таблицю `audit_log`.

```sql
-- Функція тригера
CREATE OR REPLACE FUNCTION log_books_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data)
        VALUES ('books', 'INSERT', NEW.book_id, to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data)
        VALUES ('books', 'UPDATE', NEW.book_id, to_jsonb(OLD), to_jsonb(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data)
        VALUES ('books', 'DELETE', OLD.book_id, to_jsonb(OLD));
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Створення тригера
CREATE TRIGGER books_audit_trigger
AFTER INSERT OR UPDATE OR DELETE ON books
FOR EACH ROW
EXECUTE FUNCTION log_books_changes();

-- Тестування тригера
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = 1;

-- Перегляд журналу змін
SELECT
    log_id,
    operation,
    record_id,
    old_data->>'available_copies' AS old_copies,
    new_data->>'available_copies' AS new_copies,
    changed_at
FROM audit_log
WHERE table_name = 'books'
ORDER BY log_id DESC;
```

**Результат виконання:**

![Рівень 2. Крок 5 — Тригер аудиту змін](<screenshots/screen (12).png>)

**Висновок:** Тригер автоматично фіксує всі зміни над таблицею `books` у форматі `JSONB` (до і після зміни), забезпечуючи повний аудит без додаткової логіки в прикладних запитах.

---

#### Крок 6. Блокування записів

Продемонстровано використання рядкового блокування `SELECT ... FOR UPDATE` для безпечної роботи при паралельному доступі.

```sql
BEGIN;

-- Блокуємо рядок книги для оновлення до завершення транзакції
SELECT book_id, title, available_copies
FROM books
WHERE book_id = 1
FOR UPDATE;

-- Виконуємо безпечне зменшення кількості примірників
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

COMMIT;
```

**Результат виконання:**

![Рівень 2. Крок 6 — Блокування записів FOR UPDATE](<screenshots/screen (13).png>)

**Аналіз:** Конструкція `FOR UPDATE` накладає ексклюзивне блокування на вибраний рядок до моменту `COMMIT` або `ROLLBACK`. Це змушує паралельні транзакції очікувати завершення поточної та запобігає проблемі втрачених оновлень (lost update).

---

## Контрольні запитання

1. **У чому полягає різниця між операторами `INSERT`, `UPDATE` та `DELETE`? Які обмеження необхідно враховувати при їх використанні?**  
   `INSERT` додає нові рядки в таблицю, `UPDATE` змінює значення існуючих записів, а `DELETE` видаляє рядки. Під час їх виконання СУБД перевіряє обмеження цілісності: `PRIMARY KEY` (унікальність і відсутність `NULL`), `FOREIGN KEY` (посилальна цілісність та правила `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`), `UNIQUE` (відсутність дублікатів), `NOT NULL` (обов'язковість поля) та `CHECK` (логічні умови на значення).

2. **Чому використання умови `WHERE` є критично важливим в операціях `UPDATE` та `DELETE`? Які наслідки можуть бути від її пропуску?**  
   Без умови `WHERE` оператори `UPDATE` та `DELETE` застосовуються до **всіх без винятку рядків** таблиці, що призводить до масового перезапису або повного видалення даних. Перед виконанням модифікації рекомендується виконати `SELECT` з тією самою умовою `WHERE`.

3. **Що таке транзакція та які властивості ACID вона забезпечує? Поясніть кожну властивість на конкретному прикладі.**  
   Транзакція — це неподільна логічна одиниця роботи з базою даних, яка відповідає принципам ACID:
   - **Atomicity (Атомарність):** транзакція виконується повністю або не виконується взагалі (при видачі книги або додається запис у `lendings` і зменшується `available_copies`, або обидві дії скасовуються).
   - **Consistency (Консистентність):** транзакція переводить БД з одного узгодженого стану в інший без порушення обмежень (наприклад, `available_copies` не стане менше `0`).
   - **Isolation (Ізольованість):** паралельні транзакції не впливають на проміжні незафіксовані дані одна одної.
   - **Durability (Довговічність):** після виконання `COMMIT` зміни зберігаються на носії навіть у разі аварійного збою сервера.

4. **Яка різниця між командами `COMMIT` та `ROLLBACK`? У яких ситуаціях використовується кожна з них?**  
   `COMMIT` остаточно фіксує всі зміни, зроблені в межах поточної транзакції, роблячи їх видимими для інших користувачів. `ROLLBACK` повністю скасовує всі незафіксовані зміни транзакції та повертає БД у початковий стан (використовується при виникненні помилок, порушенні бізнес-правил або скасуванні операції).

5. **Що таке точки збереження `SAVEPOINT` і як вони дозволяють керувати транзакціями більш гнучко порівняно з простим `ROLLBACK`?**  
   `SAVEPOINT` створює проміжну контрольну точку всередині транзакції. Якщо після неї виникла локальна помилка, команда `ROLLBACK TO SAVEPOINT` скасовує лише дії після цієї точки, зберігаючи результати попередніх успішних операцій транзакції, тоді як звичайний `ROLLBACK` скасовує всю транзакцію цілком.

6. **Які типи обмежень цілісності ви знаєте? Як кожен з них допомагає підтримувати коректність даних у базі?**  
   - `PRIMARY KEY` — унікально ідентифікує кожен запис і забороняє `NULL`.
   - `FOREIGN KEY` — гарантує, що зовнішній ключ посилається на реально існуючий запис у батьківській таблиці.
   - `UNIQUE` — забороняє дублювання значень у стовпці (наприклад, `isbn`, `email`).
   - `NOT NULL` — гарантує заповнення критично важливих полів.
   - `CHECK` — перевіряє виконання довільної логічної умови (діапазон років, невід'ємна кількість примірників тощо).

7. **Що таке каскадні операції та які варіанти їх поведінки існують при видаленні або оновленні батьківських записів?**  
   Каскадні операції автоматично керують залежними записами в дочірніх таблицях при зміні чи видаленні батьківського запису:
   - `ON DELETE CASCADE` / `ON UPDATE CASCADE` — автоматично видаляє або оновлює залежні рядки;
   - `ON DELETE RESTRICT` (або `NO ACTION`) — забороняє видалення, якщо існують залежні записи;
   - `ON DELETE SET NULL` — встановлює `NULL` у зовнішньому ключі;
   - `ON DELETE SET DEFAULT` — підставляє значення за замовчуванням.

8. **Яку роль відіграють тригери в забезпеченні цілісності даних та автоматизації операцій? Наведіть приклади їх практичного застосування.**  
   Тригери автоматично викликають задану функцію при настанні подій `INSERT`, `UPDATE` або `DELETE` на таблиці. На практиці вони застосовуються для ведення журналу аудиту змін (`audit_log`), перевірки складних правил цілісності, що виходять за межі звичайного `CHECK`, та автоматичного оновлення похідних показників.

9. **Чому необхідно використовувати блокування записів при паралельному доступі? Які проблеми можуть виникнути без них?**  
   Без блокувань одночасна робота кількох сесій над тими самими рядками призводить до втрачених оновлень (lost updates), нечитабельних проміжних станів та гонок станів (наприклад, коли двоє бібліотекарів одночасно видають останній примірник книги, і його залишок стає некоректним).

10. **Як рівні ізоляції транзакцій впливають на можливі аномалії при паралельному виконанні операцій? Який рівень слід обирати для різних сценаріїв?**  
    - `READ UNCOMMITTED` (у PostgreSQL працює як `READ COMMITTED`) — теоретично допускає брудне читання, неповторюване читання та фантоми.
    - `READ COMMITTED` (типовий у PostgreSQL) — захищає від брудного читання, підходить для більшості стандартних CRUD-операцій.
    - `REPEATABLE READ` — гарантує незмінність прочитаних даних у межах транзакції, підходить для формування аналітичних звітів і складних розрахунків.
    - `SERIALIZABLE` — повністю ізолює транзакції, імітуючи їх послідовне виконання; обирається для критичних фінансових або облікових операцій, де неприпустимі жодні аномалії.

---

## Висновки

У результаті виконання лабораторної роботи на 2-му рівні складності здобуто практичні навички безпечної модифікації даних та управління транзакціями в PostgreSQL:

1. Створено реляційну структуру бази даних бібліотеки (`authors`, `books`, `readers`, `lendings`, `reservations`, `audit_log`) із повним набором обмежень цілісності (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`).
2. Відпрацьовано безпечні операції `INSERT`, `UPDATE` та `DELETE` з обов'язковою попередньою перевіркою вибірки через `SELECT` і використанням `WHERE` та `RETURNING`.
3. Реалізовано прості й багатоетапні транзакції (`BEGIN`, `COMMIT`, `ROLLBACK`), продемонстровано захист цілісності при порушенні зовнішніх ключів і частковий відкат через `SAVEPOINT`.
4. Налаштовано каскадне видалення (`ON DELETE CASCADE`) для бронювань, створено тригер автоматичного аудиту змін у таблиці `books` та продемонстровано рядкове блокування `SELECT ... FOR UPDATE` для коректної паралельної роботи.

**Самооцінка:** 4 (добре) — виконано всі вимоги 1-го та 2-го рівнів лабораторної роботи, підтверджено роботу обмежень, транзакцій, тригерів і блокувань.