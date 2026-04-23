# Лабораторна робота: Нормалізація даних та аналіз захворюваності в MySQL

**Дисципліна:** Бази даних  
**Схема:** `pandemic`  
**Таблиця-джерело:** `infectious_cases`

---

## Завдання 1 — Завантаження даних

Створення схеми та вибір її як схеми за замовчуванням:

```sql
CREATE SCHEMA pandemic;
USE pandemic;
```

Дані імпортовано з файлу `infectious_cases.csv` за допомогою Import Wizard у MySQL Workbench.

Перевірка кількості імпортованих записів:

```sql
SELECT COUNT(*) FROM infectious_cases;
```

**Результат:**

![COUNT результат](img1.png)

Імпортовано **7271 запис**.

---

## Завдання 2 — Нормалізація до 3НФ

Атрибути `Entity` та `Code` постійно повторюються — винесено в окрему таблицю `entities`. Таблиця `infectious_cases_normalized` містить числові дані з зовнішнім ключем `entity_id`.

### Структура таблиць

- **entities** — `id` (PK), `Entity`, `Code`
- **infectious_cases_normalized** — `id` (PK), `entity_id` (FK → entities.id), `Year`, та всі числові атрибути

### SQL-запити

```sql
DROP TABLE IF EXISTS entities;
DROP TABLE IF EXISTS infectious_cases_normalized;

CREATE TABLE entities AS
SELECT DISTINCT Entity, Code FROM infectious_cases;

ALTER TABLE entities ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST;

CREATE TABLE infectious_cases_normalized AS
SELECT 
    e.id AS entity_id,
    ic.Year,
    ic.Number_yaws,
    ic.polio_cases,
    ic.cases_guinea_worm,
    ic.Number_rabies,
    ic.Number_malaria,
    ic.Number_hiv,
    ic.Number_tuberculosis,
    ic.Number_smallpox,
    ic.Number_cholera_cases
FROM infectious_cases ic
JOIN entities e ON ic.Entity = e.Entity AND ic.Code = e.Code;

ALTER TABLE infectious_cases_normalized ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST;
```

Перевірка кількості записів після нормалізації:

```sql
SELECT COUNT(*) FROM infectious_cases_normalized;
```

**Результат:**

![COUNT нормалізованої таблиці](img2.png)

Кількість записів збігається з оригінальною таблицею — **7271**.

---

## Завдання 3 — Аналіз даних по Number_rabies

Для кожної унікальної комбінації `Entity` та `Code` розраховано середнє, мінімальне, максимальне значення та суму для атрибута `Number_rabies`. Порожні значення відфільтровано. Результат відсортовано за середнім значенням у порядку спадання, виведено 10 рядків.

```sql
SELECT 
    e.Entity,
    e.Code,
    AVG(CAST(ic.Number_rabies AS FLOAT)) AS avg_rabies,
    MIN(CAST(ic.Number_rabies AS FLOAT)) AS min_rabies,
    MAX(CAST(ic.Number_rabies AS FLOAT)) AS max_rabies,
    SUM(CAST(ic.Number_rabies AS FLOAT)) AS sum_rabies
FROM infectious_cases_normalized ic
JOIN entities e ON ic.entity_id = e.id
WHERE ic.Number_rabies != ''
GROUP BY e.id, e.Entity, e.Code
ORDER BY avg_rabies DESC
LIMIT 10;
```

**Результат:**

![Аналіз Number_rabies](img3.png)

---

## Завдання 4 — Колонка різниці в роках

Для колонки `Year` побудовано три нові атрибути за допомогою вбудованих SQL-функцій:
- `year_start_date` — дата першого січня відповідного року (`MAKEDATE`)
- `today` — поточна дата (`CURDATE`)
- `year_diff` — різниця в роках між поточною датою та датою першого січня (`TIMESTAMPDIFF`)

> **Примітка:** аліас `current_date` викликав синтаксичну помилку, оскільки це зарезервоване слово в MySQL — використано `today`.

```sql
SELECT
    entity_id,
    Year,
    MAKEDATE(Year, 1) AS year_start_date,
    CURDATE() AS today,
    TIMESTAMPDIFF(YEAR, MAKEDATE(Year, 1), CURDATE()) AS year_diff
FROM infectious_cases_normalized
LIMIT 10;
```

**Результат:**

![Різниця в роках](img4.png)

---

## Завдання 5 — Власні функції

### Функція 1 — Різниця в роках

Функція приймає рік як `INT`, будує дату першого січня і повертає різницю в роках між нею та поточною датою.

```sql
DROP FUNCTION IF EXISTS year_diff_from_year;

CREATE FUNCTION year_diff_from_year(yr INT)
RETURNS INT
DETERMINISTIC
RETURN TIMESTAMPDIFF(YEAR, MAKEDATE(yr, 1), CURDATE());

-- Застосування:
SELECT entity_id, Year, year_diff_from_year(Year) AS year_diff
FROM infectious_cases_normalized
LIMIT 10;
```

**Результат:**

![Функція 1 — різниця в роках](img5.png)

---

### Функція 2 — Кількість захворювань за період

Функція приймає кількість захворювань на рік та довільний дільник і повертає середню кількість за відповідний період (12 — місяць, 4 — квартал, 2 — півріччя).

```sql
DROP FUNCTION IF EXISTS cases_per_period;

CREATE FUNCTION cases_per_period(yearly_cases FLOAT, divisor FLOAT)
RETURNS FLOAT
DETERMINISTIC
RETURN yearly_cases / divisor;

-- Застосування (divisor=12 для місяця):
SELECT entity_id, Year, Number_rabies,
    cases_per_period(CAST(Number_rabies AS FLOAT), 12) AS cases_per_month
FROM infectious_cases_normalized
WHERE Number_rabies != ''
LIMIT 10;
```

**Результат:**

![Функція 2 — кількість захворювань за період](img6.png)

---

## Висновок

У ході виконання лабораторної роботи було імпортовано датасет захворюваності (7271 запис) у схему `pandemic` та виконано нормалізацію таблиці `infectious_cases` до третьої нормальної форми шляхом винесення атрибутів `Entity` та `Code` в окрему таблицю `entities`. Для нормалізованих даних написано аналітичний запит з агрегатними функціями по `Number_rabies`, побудовано колонку різниці в роках за допомогою вбудованих функцій `MAKEDATE`, `CURDATE` та `TIMESTAMPDIFF`, а також реалізовано дві власні функції: для розрахунку різниці в роках та для обчислення середньої кількості захворювань за довільний часовий період.
