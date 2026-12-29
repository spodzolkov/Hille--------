---
course_slug: "qa-manual-with-ai"
group_slug: "qa-manual-2026-12-7f154c"
homework_slug: "hw-6-2-craps-state-diagram"
student_name: "Наталія Верченко"
student_id: "5b9de898de1038dbaafc5c1d"
result_id: "6b2c71f50c99bd748b4b05fa"
latest_answer_id: "6b2c71f50c99bd748b4b05e9"
latest_assessment_id: null
submission_type: initial
submitted_at: "2026-12-24T01:14:29.749Z"
access_status: ok
---

# Здача студента: Наталія Верченко — ДЗ 6.2 «Гра в кості Крепс»

- **Студент:** Наталія Верченко (`5b9de898de1038dbaafc5c1d`)
- **`result_id`:** `6b2c71f50c99bd748b4b05fa`
- **`latest_answer_id`:** `6b2c71f50c99bd748b4b05e9`
- **Тип здачі:** `initial` (`answers_count: 1`, `unread: true`)
- **Дата здачі:** `2026-12-24T01:14:29.749Z` (`2026-12-24 03:14 EET`)
- **Статус доступу:** `ok` *(зображення `2153×1892` переглянуто через Playwright; посилання `DZ_6_2_NataliiaVerchenko.drawio` відкрите, але токен `gdrive` MCP `main2` прострочений)*
- **Артефакти:**
  - PNG у LMS: `https://lms.ithillel.ua/uploads/images/f7f49c51d4386d107d15cd86632b2111.png`
  - Google Drive: `https://drive.google.com/file/d/1evvgdQGr1eXW2U7UJnklxYvafulWgk7v/view?usp=sharing`

---

## Візуальний аналіз діаграми (PNG `2153×1892`)

### Ліва нотатка (псевдокод + 2 запитання студентки)
- Умова: `7 or 11` → win (`scoreP(n) +1`), `2, 8, or 12` → lost, `3,4,5,6,9,10` → `"his point"`.
- Запитання 1: `If it is a 7 comes out - this means a loss (Does he paass roll dices to oposit? )`
- Запитання 2: `else if (3, 4, 5, 6, 9, 10) - he won (does he return to the simple round and roll dices again?)`
- Описано `else (2, 8, 12) - continues "his point"` (пропущено `11`).
- Під текстовим блоком залишилися випадкові обірвані стрілки.

### Структура схеми (переважно стиль блок-схеми / flowchart)
- `App is opened and participants pop up opened` → `User enter Name & LastName. Button "Start game" disabled` *(неточність: у вимогах `Player 1`/`Player 2`, не `Name`/`LastName`)*
- Ромб рішення: `if English chars and (min 2, max 20)`:
  - `Invalid` → `Show ERROR Button "Start game" disabled` → цикл назад
  - `Valid` → `Button "Start game" active` → `Start game! scoreP1 = 0, scoreP2 = 0, maxWin = 10`
- Гілка `End game` → `Show pop up Reset game` *(накладання тексту; немає гілки закриття `X` — одразу повернення у `Start game!`)*
- `Roll dices` → 3 кольорові гілки:
  - Жовта: `if 7 or 11 Won!` → `set scoreP(n) +1` → зелена стрілка (підпис-заглушка `Text`) → ромб `calculates the sum and if scoreP1 = maxWin || scoreP2 = maxWin`:
    - `YES` → `Show Win pop up!` → `Button "Start new game"` → `Start game!`
    - `NO` → `Roll dices` *(пропущено передачу ходу іншому гравцю)*
  - Червона: `if 2, 8 or 12 Lost!` → `pass to another` → `Roll dices`
  - Помаранчева: `if 3,4,5,6,9,10 Start His point` → `Roll dices`:
    - `if 7 Lost!` → `pass to another`
    - `if 3,4,5,6,9,10 Won!` → `set scoreP(n) +1` *(має бути `== point`)*
    - `if 2,8,12 Continues "His point"` → цикл назад *(пропущено `11`)*

---

## Існуючі коментарі студента
*(немає — питання розміщено в тексті на зображенні, відповіді включено у Блок C LMS)*

---

## Повторна здача (`resubmission`, `2026-12-29T03:42:55.312Z`)

- **`previous_answer_id`:** `6b2c71f50c99bd748b4b05e9` *(проміжна оцінка `69/100`, запис `6b2eca7e1e577524226daa0d`)*
- **`latest_answer_id`:** `6b332c3f665822e3b3fc046e`
- **Текст у LMS:** `Дякую за поради що до зони покращення https://drive.google.com/file/d/1evvgdQGr1eXW2U7UJnklxYvafulWgk7v/view?usp=sharing`
- **Оновлений файл Drive:** `DZ_6_2_NataliiaVerchenko.drawio` (`1evvgdQGr1eXW2U7UJnklxYvafulWgk7v`, `44012` Б)
- **Статус доступу:** `ok` *(завантажено через `gdrive:downloadFile`, розібрано XML: `19` вершин, `32` ребра)*

### Зміни та залишкові зауваження
- Покращено: прибрано ромби блок-схеми, додано маркер `●` (`h52YPeW3FLrRWaiHJRvr-24`), підписи перенесено на стрілки (`edgeLabel`), додано 2 виходи з `Reset pop up`, враховано `11` у циклі `His point`, уточнено `Player 1` / `Player 2`.
- Залишились: у `His point` виграш досі `sum in 3,4,5,6,9,10` (замість `== point`), спільний `Checking score`, відсутня вхідна стрілка `End game` у `Reset pop up`, кілька `UNBOUND`-ребер, 6 порожніх стрілок без підписів, стара текстова нотатка зліва з обірваними лініями та описки `scorP2`, `verifiy`.
