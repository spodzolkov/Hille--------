# Еталонний набір тест-кейсів ДЗ 8.1: «Helps for kittens» (`TC-01..TC-31`)

- **Курс:** QA Manual with AI (`qa-manual-with-ai`)
- **ДЗ:** 8.1 «Написання тест кейсів до додатку “Helps for kittens”» (`6b094cf93468125613096415`)
- **Нормалізовані вимоги:** [Google Doc (`REQ-01..REQ-22`)](https://docs.google.com/document/d/15qgds91Key_UueiaGhADW9gSBIZOTW8FPnpP5jGHmfw/edit)
- **Оригінал специфікації:** [`Допомога котикам v1.pptx`](https://docs.google.com/presentation/d/1go-S9jbRP-GsaImf9WOW9YhKDBcCd9Ct/edit?slide=id.p1#slide=id.p1)
- **Еталонна матриця трасування:** [hw-8-1-helps-for-kittens-test-cases.reference-matrix.md](./hw-8-1-helps-for-kittens-test-cases.reference-matrix.md) · [CSV](./hw-8-1-helps-for-kittens-test-cases.reference-matrix.csv)

> Усі 31 тест-кейси строго заземлені в `Допомога котикам v1.pptx` (жодних вигаданих вимог чи текстів помилок).

---

## Підсьют 1: Navigation (`TC-01`)

### TC-01: Відображення заголовка та перемикання між вкладками Account і Donate
- **Priority:** High
- **Type:** Functional / UI
- **Mapped REQs:** REQ-01
- **Preconditions:** Додаток «Help for kittens» відкрито в браузері.
- **Steps:**
  1. Перевірити заголовок додатку та наявність вкладок «Account» і «Donate».
  2. Перейти на вкладку «Account» та перевірити її призначення (зона додавання карток).
  3. Перейти на вкладку «Donate» та перевірити відображення форми донату.
- **Expected Result:** Відображається заголовок «Help for kittens» і дві вкладки: «Account» (додавання/керування картками) та «Donate» (форма оплати донату).

---

## Підсьют 2: Account — Card Creation (`TC-02..TC-11`)

### TC-02: Відкриття pop-up «Generating a new card» та початковий стан елементів
- **Priority:** High
- **Type:** Functional / UI
- **Mapped REQs:** REQ-02
- **Preconditions:** Користувач на вкладці «Account».
- **Steps:**
  1. Натиснути на плитку додавання картки «+».
  2. Перевірити елементи відкритого pop-up «Generating a new card».
- **Expected Result:** Відкрито pop-up «Generating a new card» із кнопкою закриття «X», обов'язковими полями «First name», «Last name» та кнопкою «Create a virtual card» у стані disabled.

### TC-03: Закриття pop-up «Generating a new card» кнопкою «X» без створення картки
- **Priority:** Medium
- **Type:** Functional / Negative
- **Mapped REQs:** REQ-02
- **Preconditions:** Відкрито pop-up «Generating a new card».
- **Steps:**
  1. Ввести валідні дані в поля «First name» (наприклад, `Mark`) і «Last name» (наприклад, `Zuckerberg`).
  2. Натиснути червону кнопку закриття «X».
- **Expected Result:** Pop-up закривається; нова картка на вкладці «Account» не створюється.

### TC-04: Успішне створення віртуальної картки та відображення її реквізитів
- **Priority:** Critical
- **Type:** Positive
- **Mapped REQs:** REQ-02, REQ-03, REQ-04, REQ-05
- **Preconditions:** Користувач на вкладці «Account»; кількість карток менше 5.
- **Steps:**
  1. Відкрити pop-up «Generating a new card».
  2. Ввести `Mark` у «First name» та `Zuckerberg` у «Last name».
  3. Натиснути «Create a virtual card».
- **Expected Result:** Створено віртуальну картку; на ній відображаються баланс `0₴`, кнопка поповнення «+», іконка видалення (кошик), 16-значний номер картки, термін дії `VALID THROUGH MM/YY`, код `CVV/CVC` із 3 цифр та ім'я і прізвище власника (`Mark Zuckerberg`, на макеті — у верхньому регістрі).

### TC-05: Створення картки з мінімальною валідною довжиною імен (2 символи)
- **Priority:** High
- **Type:** BVA / Positive
- **Mapped REQs:** REQ-03, REQ-04
- **Preconditions:** Відкрито pop-up «Generating a new card»; кількість карток менше 5.
- **Steps:**
  1. Ввести `Ab` у «First name» та `Cd` у «Last name».
  2. Перевірити стан кнопки «Create a virtual card» і натиснути її.
- **Expected Result:** Помилки відсутні, кнопка «Create a virtual card» активна; картка створюється (примітка: за суперечністю Слайду 3 `2 - 20 chars` vs Слайду 4 `more than 2 symbols` фіксується поведінка фактичної реалізації).

### TC-06: Створення картки з максимальною валідною довжиною імен (20 символів)
- **Priority:** High
- **Type:** BVA / Positive
- **Mapped REQs:** REQ-03, REQ-04
- **Preconditions:** Відкрито pop-up «Generating a new card»; кількість карток менше 5.
- **Steps:**
  1. Ввести 20 англійських літер (`Abcdefghijklmnopqrst`) у «First name» та «Last name».
  2. Перевірити стан кнопки «Create a virtual card» і натиснути її.
- **Expected Result:** Помилки відсутні, кнопка «Create a virtual card» активна; картка створюється (примітка: за суперечністю Слайду 3 `2 - 20 chars` vs Слайду 4 `less than 20 symbols` фіксується поведінка фактичної реалізації).

### TC-07: Негативна перевірка довжини імен — 1 символ (нижче мінімуму)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-03, REQ-04, REQ-07
- **Preconditions:** Відкрито pop-up «Generating a new card».
- **Steps:**
  1. Ввести `d` у поле «First name».
  2. Ввести `d` у поле «Last name».
  3. Перевірити тексти помилок під полями та стан кнопки «Create a virtual card».
- **Expected Result:** Під полями відображаються помилки `First name should be more than 2 symbols` та `Last name should be more than 2 symbols` (на макеті Слайду 4 під First name описка — показано текст Last name); кнопка «Create a virtual card» залишається disabled.

### TC-08: Негативна перевірка довжини імен — 21 символ (вище максимуму)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-03, REQ-04, REQ-07
- **Preconditions:** Відкрито pop-up «Generating a new card».
- **Steps:**
  1. Ввести 21 англійську літеру (`Abcdefghijklmnopqrstu`) у «First name» та «Last name».
  2. Перевірити повідомлення про помилки та стан кнопки «Create a virtual card».
- **Expected Result:** Відображається помилка `First/Last name should be less than 20 symbols`; кнопка «Create a virtual card» залишається disabled.

### TC-09: Валідація порожніх обов'язкових полів «First name» та «Last name»
- **Priority:** High
- **Type:** Negative
- **Mapped REQs:** REQ-02, REQ-03, REQ-04, REQ-07
- **Preconditions:** Відкрито pop-up «Generating a new card».
- **Steps:**
  1. Залишити поля «First name» та «Last name» порожніми (або ввести значення і очистити поля).
  2. Перевірити тексти помилок і стан кнопки «Create a virtual card».
- **Expected Result:** Відображається помилка `First/Last name required`; кнопка «Create a virtual card» залишається disabled.

### TC-10: Валідація заборонених символів у «First name» та «Last name» (кирилиця, цифри, спецсимволи)
- **Priority:** High
- **Type:** EP / Negative
- **Mapped REQs:** REQ-03, REQ-04, REQ-07
- **Preconditions:** Відкрито pop-up «Generating a new card».
- **Steps:**
  1. Ввести кирилицю (наприклад, `Анна`) у «First name» та перевірити реакцію.
  2. Замінити на цифри (наприклад, `1234`) та перевірити реакцію.
  3. Замінити на спецсимволи (наприклад, `@#$%`) та повторити для поля «Last name».
- **Expected Result:** У кожному випадку відображається помилка `Only a-z symbols`; кнопка «Create a virtual card» залишається disabled.

### TC-11: Обмеження максимальної кількості віртуальних карток (ліміт 5 карток)
- **Priority:** High
- **Type:** BVA / Functional
- **Mapped REQs:** REQ-06
- **Preconditions:** Користувач на вкладці «Account»; карток ще немає.
- **Steps:**
  1. Послідовно створити 5 віртуальних карток із валідними іменами.
  2. Спробувати додати 6-ту картку.
- **Expected Result:** Усі 5 карток успішно створено; додати 6-ту картку неможливо (дотримується обмеження «User can add only 5 cards»).

---

## Підсьют 3: Account — Card Manipulation (`TC-12..TC-19`)

### TC-12: Успішне поповнення картки на валідну суму в межах 1..100000
- **Priority:** Critical
- **Type:** Positive
- **Mapped REQs:** REQ-08, REQ-11
- **Preconditions:** На вкладці «Account» є картка з балансом `0₴`.
- **Steps:**
  1. Натиснути кнопку «+» на картці, щоб відкрити pop-up «Card replenishment».
  2. Ввести `500` у поле «Replenishment amount».
  3. Натиснути кнопку «Add moneys».
- **Expected Result:** Кнопка «Add moneys» стає активною після введення валідної суми; баланс картки оновлюється до `500₴`.

### TC-13: Граничне поповнення картки до максимального балансу (100000)
- **Priority:** High
- **Type:** BVA / Positive
- **Mapped REQs:** REQ-08, REQ-11
- **Preconditions:** На вкладці «Account» є картка з балансом `0₴`.
- **Steps:**
  1. Відкрити pop-up «Card replenishment».
  2. Ввести `100000` у поле «Replenishment amount».
  3. Натиснути «Add moneys».
- **Expected Result:** Поповнення на `100000` приймається без помилок; баланс картки становить `100000₴`.

### TC-14: Перевищення максимального балансу картки (100001)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-08, REQ-11, REQ-12
- **Preconditions:** На вкладці «Account» є картка з балансом `0₴` (або `50000₴` при спробі додати `50001`).
- **Steps:**
  1. Відкрити pop-up «Card replenishment».
  2. Ввести суму, яка перевищує ліміт `100000` (наприклад, `100001`).
  3. Перевірити повідомлення про помилку та стан кнопки «Add moneys».
- **Expected Result:** Відображається помилка `Maximum card balance is 100000`; кнопка «Add moneys» залишається disabled, баланс не змінюється.

### TC-15: Валідація «Replenishment amount» — значення 0 та від'ємне (-1)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-11, REQ-12
- **Preconditions:** Відкрито pop-up «Card replenishment».
- **Steps:**
  1. Перевірити початковий стан кнопки «Add moneys» при значенні `0`.
  2. Ввести `-1` у поле «Replenishment amount».
  3. Перевірити текст помилки та стан кнопки «Add moneys».
- **Expected Result:** За замовчуванням кнопка «Add moneys» disabled; при `0` або `-1` відображається помилка `Amount must be more than 0`, кнопка залишається disabled.

### TC-16: Валідація «Replenishment amount» — порожнє поле та нечислові символи
- **Priority:** High
- **Type:** Negative / EP
- **Mapped REQs:** REQ-11, REQ-12
- **Preconditions:** Відкрито pop-up «Card replenishment».
- **Steps:**
  1. Очистити поле «Replenishment amount» і перевірити повідомлення про помилку.
  2. Спробувати ввести літери або спецсимволи (наприклад, `abc`, `@#$`).
- **Expected Result:** Для порожнього поля відображається помилка `Amount required`; нечислові символи не приймаються полем, кнопка «Add moneys» залишається disabled.

### TC-17: Копіювання номера картки одним кліком по ньому
- **Priority:** Medium
- **Type:** Positive
- **Mapped REQs:** REQ-10
- **Preconditions:** На вкладці «Account» є створена віртуальна картка.
- **Steps:**
  1. Натиснути лівою кнопкою миші на 16-значний номер картки.
  2. Вставити вміст буфера обміну в текстове поле (наприклад, `Card number` на вкладці «Donate»).
- **Expected Result:** У буфер обміну скопійовано точний 16-значний номер обраної картки.

### TC-18: Підтверджене видалення віртуальної картки
- **Priority:** High
- **Type:** Positive
- **Mapped REQs:** REQ-09
- **Preconditions:** На вкладці «Account» є створена віртуальна картка.
- **Steps:**
  1. Натиснути червону іконку кошика на картці.
  2. Перевірити текст pop-up «Deleting a card» («Are you sure you want to delete this card?»).
  3. Натиснути кнопку «Yes, delete card».
- **Expected Result:** Pop-up закривається; обрана картка видаляється зі вкладки «Account».

### TC-19: Скасування видалення віртуальної картки через кнопку «X»
- **Priority:** Medium
- **Type:** Negative / Functional
- **Mapped REQs:** REQ-09
- **Preconditions:** Відкрито pop-up «Deleting a card».
- **Steps:**
  1. Натиснути червону кнопку закриття «X».
- **Expected Result:** Pop-up закривається; картка залишається на вкладці «Account» без змін.

---

## Підсьют 4: Donate — Form & Transactions (`TC-20..TC-30`)

### TC-20: Початковий стан форми «Donate» та відображення всіх обов'язкових полів
- **Priority:** High
- **Type:** UI / Functional
- **Mapped REQs:** REQ-13
- **Preconditions:** Користувач відкрив вкладку «Donate».
- **Steps:**
  1. Перевірити наявність усіх полів форми, чекбоксу та кнопки оплати.
  2. Перевірити стан кнопки «Confirm payment» за замовчуванням (за порожньої форми).
- **Expected Result:** Присутні поля «Cardholder’s name», «Card number», «Date of expiry», «CVV», «Amount», невідмічений чекбокс «Agree with term of service» (на макеті — «terms of service») та кнопка «Confirm payment» у стані disabled (згідно з текстовою вимогою; на макеті Слайду 7 кнопка зображена зеленою).

### TC-21: Успішний донат із валідними даними існуючої картки (сума в межах 1..50000)
- **Priority:** Critical
- **Type:** Positive
- **Mapped REQs:** REQ-13, REQ-14, REQ-20
- **Preconditions:** У «Account» створена й поповнена картка з відомими реквізитами (баланс достатній, наприклад `1000₴`).
- **Steps:**
  1. Перейти на вкладку «Donate».
  2. Ввести точні `Cardholder’s name`, `Card number`, `Date of expiry`, `CVV` цієї картки та `Amount` = `100`.
  3. Відмітити чекбокс «Agree with term of service».
  4. Натиснути «Confirm payment».
- **Expected Result:** Оплата проходить успішно; відображається екран/повідомлення `Thank you`.

### TC-22: Граничний донат на максимальну дозволену суму (50000)
- **Priority:** High
- **Type:** BVA / Positive
- **Mapped REQs:** REQ-14, REQ-19, REQ-20
- **Preconditions:** У «Account» є картка з балансом не менше `50000₴`.
- **Steps:**
  1. На вкладці «Donate» заповнити всі поля валідними даними картки та ввести `Amount` = `50000`.
  2. Відмітити чекбокс «Agree with term of service».
  3. Натиснути «Confirm payment».
- **Expected Result:** Транзакція на `50000` дозволяється та завершується повідомленням `Thank you`.

### TC-23: Валідація обов'язкових полів форми «Donate» при незаповненому вводі
- **Priority:** High
- **Type:** Negative
- **Mapped REQs:** REQ-13, REQ-15
- **Preconditions:** Користувач на вкладці «Donate», усі поля порожні.
- **Steps:**
  1. Перевірити повідомлення про обов'язковість для кожного з 5 полів: «Cardholder’s name», «Card number», «Date of expiry», «CVV», «Amount».
- **Expected Result:** Для кожного порожнього поля відображається помилка формату `“Field name” is required` (на макеті Слайду 8: `First and last name are required`, `Card number is required`, `Date of expire is required` [описка в макеті], `CVV is required`, `Amount required`).

### TC-24: Валідація поля «Card number» (менше 16 цифр / більше 16 цифр)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-16
- **Preconditions:** Користувач на вкладці «Donate».
- **Steps:**
  1. Ввести 15 цифр у поле «Card number» та перевірити помилку.
  2. Ввести 17 цифр (або нецифрові символи) та перевірити помилку.
- **Expected Result:** Відображається помилка `Should be 16 digits length`; оплату неможливо підтвердити.

### TC-25: Валідація поля «Date of expiry» (невалідний формат замість MM/YY)
- **Priority:** High
- **Type:** Negative / EP
- **Mapped REQs:** REQ-17
- **Preconditions:** Користувач на вкладці «Donate».
- **Steps:**
  1. Ввести значення у неправильному форматі (наприклад, `052025`, `2025/05`, `5/5`, `ab/cd`).
  2. Перевірити повідомлення про помилку під полем «Date of expiry».
- **Expected Result:** Відображається помилка `Date should be in format MM/YY`.

### TC-26: Валідація поля «CVV» (менше 3 цифр / більше 3 цифр)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-18
- **Preconditions:** Користувач на вкладці «Donate».
- **Steps:**
  1. Ввести 2 цифри (наприклад, `12`) у поле «CVV» та перевірити помилку.
  2. Ввести 4 цифри (наприклад, `1234`) або літери та перевірити помилку.
- **Expected Result:** Відображається помилка `CVV should contain three digits`.

### TC-27: Валідація поля «Amount» на вкладці «Donate» (0 та від'ємна сума)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-19
- **Preconditions:** Користувач на вкладці «Donate».
- **Steps:**
  1. Ввести `0` у поле «Amount» та перевірити помилку.
  2. Ввести `-10` у поле «Amount» та перевірити помилку.
- **Expected Result:** Відображається помилка `Amount must be more than 0`; транзакція не виконується.

### TC-28: Перевищення максимальної суми одного донату (50001)
- **Priority:** High
- **Type:** BVA / Negative
- **Mapped REQs:** REQ-14, REQ-19
- **Preconditions:** Користувач на вкладці «Donate»; є картка з балансом `100000₴`.
- **Steps:**
  1. Ввести валідні дані картки та `Amount` = `50001`.
  2. Відмітити чекбокс «Agree with term of service».
  3. Перевірити повідомлення про помилку під полем «Amount».
- **Expected Result:** Відображається помилка `Transactions more than 50000 are not allowed`; оплата не виконується.

### TC-29: Спроба оплати без погодження з «Agree with term of service»
- **Priority:** High
- **Type:** Negative
- **Mapped REQs:** REQ-13, REQ-14
- **Preconditions:** На вкладці «Donate» всі 5 полів заповнено валідними даними існуючої картки.
- **Steps:**
  1. Залишити чекбокс «Agree with term of service» невідміченим.
  2. Перевірити стан кнопки «Confirm payment» і спробувати виконати оплату.
- **Expected Result:** Оплата не виконується (кнопка «Confirm payment» залишається disabled / транзакція не проходить).

### TC-30: Невдала оплата при введенні реквізитів, що не збігаються з наявною карткою
- **Priority:** Critical
- **Type:** Negative
- **Mapped REQs:** REQ-14, REQ-21
- **Preconditions:** У «Account» створена картка; користувач на вкладці «Donate».
- **Steps:**
  1. Ввести коректні за форматом дані, де хоча б один реквізит (наприклад, `CVV` або `Card number`) не збігається з наявною карткою, і `Amount` = `100`.
  2. Відмітити чекбокс «Agree with term of service».
  3. Натиснути «Confirm payment».
- **Expected Result:** Транзакція не проходить; відображається повідомлення `Transaction failed, try again`.

---

## Підсьют 5: Mobile Layout (`TC-31`)

### TC-31: Перевірка мобільної верстки та відповідності функціоналу веб-версії
- **Priority:** Medium
- **Type:** UI / Functional
- **Mapped REQs:** REQ-22
- **Preconditions:** Додаток «Help for kittens» відкрито у мобільному viewport / на мобільному пристрої.
- **Steps:**
  1. Перевірити відображення вкладок «Account» і «Donate» та списку створених карток (з балансом, `+`, кошиком, номером, `VALID THROUGH`, `CVV/CVC`, ім'ям).
  2. Відкрити pop-up «Generating a new card» і перевірити доступність полів і кнопки «Create a virtual card» (та видимість блоку `Card restrictions` на фоні).
  3. Перейти на вкладку «Donate» та перевірити відображення всіх 5 полів, чекбоксу та кнопки «Confirm payment».
- **Expected Result:** Усі екрани та pop-up'и відображаються у мобільному форматі без відмінностей від веб-версії щодо стилю та функціоналу.
