# Еталонна матриця трасування ДЗ 8.1: «Helps for kittens» (`22 × 31`)

- **Курс:** QA Manual with AI (`qa-manual-with-ai`)
- **ДЗ:** 8.1 «Написання тест кейсів до додатку “Helps for kittens”» (`6b094cf93468125613096415`)
- **Нормалізовані вимоги (Google Doc):** [REQ-01..REQ-22](https://docs.google.com/document/d/15qgds91Key_UueiaGhADW9gSBIZOTW8FPnpP5jGHmfw/edit)
- **Шаблон Google Sheets (оновлений):** [8.1 Traceability Matrix Template](https://docs.google.com/spreadsheets/d/1l6HPhdVT45Yh2LhVHaOGzJitc-cB56b-gxThgs0KzQA/edit?gid=1414225498#gid=1414225498)
- **Еталонний набір тест-кейсів:** [hw-8-1-helps-for-kittens-test-cases.reference-tests.md](./hw-8-1-helps-for-kittens-test-cases.reference-tests.md)
- **CSV-версія (для імпорту в Google Sheets / Excel):** [hw-8-1-helps-for-kittens-test-cases.reference-matrix.csv](./hw-8-1-helps-for-kittens-test-cases.reference-matrix.csv)

> **Підсумок покриття:** **`22 / 22` вимог (`100%`)**, **`31` еталонний тест-кейс (`TC-01..TC-31`)**, **`59` зв'язків (`x`)**, **`0` непокритих вимог**, **`0` кейсів без вимоги**.

---

## 1. Компактна таблиця покриття (`REQ-01..REQ-22` → `TC`)

| REQ ID | Слайд | Критичність | Короткий опис вимоги | К-сть TC | Тест-кейси |
|---|---|---|---|---:|---|
| `REQ-01` | [Сл. 2](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1a2d4a83533_0_1070#slide=id.g1a2d4a83533_0_1070) | `Critical` | Заголовок і вкладки Account / Donate | **1** | TC-01 |
| `REQ-02` | [Сл. 3](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_1#slide=id.g1c66a1e44f5_0_1) | `Critical` | Pop-up Generating a new card, disabled за замовч., X | **4** | TC-02, TC-03, TC-04, TC-09 |
| `REQ-03` | [Сл. 3](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_1#slide=id.g1c66a1e44f5_0_1) | `Critical` | First name: англ. літери, 2–20 символів | **7** | TC-04, TC-05, TC-06, TC-07, TC-08, TC-09, TC-10 |
| `REQ-04` | [Сл. 3](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_1#slide=id.g1c66a1e44f5_0_1) | `Critical` | Last name: англ. літери, 2–20 символів | **7** | TC-04, TC-05, TC-06, TC-07, TC-08, TC-09, TC-10 |
| `REQ-05` | [Сл. 3](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_1#slide=id.g1c66a1e44f5_0_1) | `Critical` | Елементи створеної віртуальної картки | **1** | TC-04 |
| `REQ-06` | [Сл. 3](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_1#slide=id.g1c66a1e44f5_0_1) | `Critical` | Ліміт максимум 5 карток | **1** | TC-11 |
| `REQ-07` | [Сл. 4](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_18#slide=id.g1c66a1e44f5_1_18) | `Critical` | Помилки валідації First/Last name | **4** | TC-07, TC-08, TC-09, TC-10 |
| `REQ-08` | [Сл. 5](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_13#slide=id.g1c66a1e44f5_0_13) | `Critical` | Поповнення картки, максимум 100000 | **3** | TC-12, TC-13, TC-14 |
| `REQ-09` | [Сл. 5](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_13#slide=id.g1c66a1e44f5_0_13) | `Critical` | Видалення картки (Deleting a card, Yes / X) | **2** | TC-18, TC-19 |
| `REQ-10` | [Сл. 5](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_0_13#slide=id.g1c66a1e44f5_0_13) | `Important` | Копіювання номера картки кліком | **1** | TC-17 |
| `REQ-11` | [Сл. 6](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_25#slide=id.g1c66a1e44f5_1_25) | `Critical` | Replenishment amount (лише числа), Add moneys disabled | **5** | TC-12, TC-13, TC-14, TC-15, TC-16 |
| `REQ-12` | [Сл. 6](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_25#slide=id.g1c66a1e44f5_1_25) | `Critical` | Помилки Replenishment amount (required, >0, max 100000) | **3** | TC-14, TC-15, TC-16 |
| `REQ-13` | [Сл. 7](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_3#slide=id.g1c66a1e44f5_1_3) | `Critical` | Форма Donate, поля, чекбокс, Confirm payment disabled | **4** | TC-20, TC-21, TC-23, TC-29 |
| `REQ-14` | [Сл. 7](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_3#slide=id.g1c66a1e44f5_1_3) | `Critical` | Обов'язковість, збіг даних картки, max донат 50000 | **5** | TC-21, TC-22, TC-28, TC-29, TC-30 |
| `REQ-15` | [Сл. 8](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_32#slide=id.g1c66a1e44f5_1_32) | `Critical` | Помилки обов'язкових полів Donate | **1** | TC-23 |
| `REQ-16` | [Сл. 8](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_32#slide=id.g1c66a1e44f5_1_32) | `Critical` | Card number: 16 цифр + помилка | **1** | TC-24 |
| `REQ-17` | [Сл. 8](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_32#slide=id.g1c66a1e44f5_1_32) | `Critical` | Date of expiry: MM/YY + помилка | **1** | TC-25 |
| `REQ-18` | [Сл. 8](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_32#slide=id.g1c66a1e44f5_1_32) | `Critical` | CVV: 3 цифри + помилка | **1** | TC-26 |
| `REQ-19` | [Сл. 8](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_32#slide=id.g1c66a1e44f5_1_32) | `Critical` | Amount Donate: >0 і <=50000 + помилки | **3** | TC-22, TC-27, TC-28 |
| `REQ-20` | [Сл. 9](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_38#slide=id.g1c66a1e44f5_1_38) | `Critical` | Успішна оплата: Thank you | **2** | TC-21, TC-22 |
| `REQ-21` | [Сл. 9](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1c66a1e44f5_1_38#slide=id.g1c66a1e44f5_1_38) | `Critical` | Невдала оплата: Transaction failed, try again | **1** | TC-30 |
| `REQ-22` | [Сл. 10](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1cd318be414_0_3#slide=id.g1cd318be414_0_3), [Сл. 11](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.g1cd318be414_0_102#slide=id.g1cd318be414_0_102) | `Important` | Мобільна верстка без відмінностей від веб | **1** | TC-31 |

---

## 2. Повна матриця трасування (`REQ-01..REQ-22` × `TC-01..TC-31`)

| Req ID | К-сть TC | TC-01 | TC-02 | TC-03 | TC-04 | TC-05 | TC-06 | TC-07 | TC-08 | TC-09 | TC-10 | TC-11 | TC-12 | TC-13 | TC-14 | TC-15 | TC-16 | TC-17 | TC-18 | TC-19 | TC-20 | TC-21 | TC-22 | TC-23 | TC-24 | TC-25 | TC-26 | TC-27 | TC-28 | TC-29 | TC-30 | TC-31 |
|---|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **TOTAL** | **59** | 1 | 1 | 1 | 4 | 2 | 2 | 3 | 3 | 4 | 3 | 1 | 2 | 2 | 3 | 2 | 2 | 1 | 1 | 1 | 1 | 3 | 3 | 2 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 1 |
| `REQ-01` | **1** | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-02` | **4** |  | x | x | x |  |  |  |  | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-03` | **7** |  |  |  | x | x | x | x | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-04` | **7** |  |  |  | x | x | x | x | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-05` | **1** |  |  |  | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-06` | **1** |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-07` | **4** |  |  |  |  |  |  | x | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-08` | **3** |  |  |  |  |  |  |  |  |  |  |  | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-09` | **2** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x | x |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-10` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-11` | **5** |  |  |  |  |  |  |  |  |  |  |  | x | x | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-12` | **3** |  |  |  |  |  |  |  |  |  |  |  |  |  | x | x | x |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `REQ-13` | **4** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x | x |  | x |  |  |  |  |  | x |  |  |
| `REQ-14` | **5** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x | x |  |  |  |  |  | x | x | x |  |
| `REQ-15` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |  |  |  |
| `REQ-16` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |  |  |
| `REQ-17` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |  |
| `REQ-18` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  |  |
| `REQ-19` | **3** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |  |  |  | x | x |  |  |  |
| `REQ-20` | **2** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x | x |  |  |  |  |  |  |  |  |  |
| `REQ-21` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |  |
| `REQ-22` | **1** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | x |

---

## 3. Короткий протокол аудиту для `hw-evaluator` (Блок D — НЕ публікується)

- Зіставити кожен `TC ID` у матриці студента з реальними кейсами у підсьюті TestCaseLab (`project_id: 13974`).
- Перевірити, чи всі `22` вимоги (`REQ-01..REQ-22`) покриті щонайменше одним релевантним кейсом (відмітити пропущені).
- Перевірити відсутність фіктивних `x`, битих формул (`#REF!`, `#ERROR!`) та залишків старих `Page 2..Page 11`.
