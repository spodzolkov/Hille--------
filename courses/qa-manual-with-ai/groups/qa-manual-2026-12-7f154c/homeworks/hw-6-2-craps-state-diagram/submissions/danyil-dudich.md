---
course_slug: "qa-manual-with-ai"
group_slug: "qa-manual-2026-12-7f154c"
homework_slug: "hw-6-2-craps-state-diagram"
student_name: "Даниїл Дудіч"
student_id: "6b084c888c5918567384f207"
result_id: "6b3017a1cbfe1521e0263833"
latest_answer_id: "6b3017a1cbfe1521e0263822"
latest_assessment_id: null
submission_type: initial
submitted_at: "2026-12-26T19:38:09.822Z"
access_status: ok
---

# Здача студента: Даниїл Дудіч — ДЗ 6.2 «Гра в кості Крепс»

## Відповідь у Hillel LMS
- URL: `https://app.diagrams.net/#G1e4dl2AJU-V0G9bVjVk1tDsMYQSmk7LXg#%7B%22pageId%22%3A%22ePaw0arZdy-DNHczFxhd%22%7D`
- Прикріплені файли LMS: немає.

## Зовнішній артефакт (Google Drive `.drawio`)
- **File ID:** `1e4dl2AJU-V0G9bVjVk1tDsMYQSmk7LXg`
- **Назва файлу:** `Диаграмма Дудич Д.А Д/З 6.2 ` (`application/vnd.jgraph.mxfile`, `16348` Б)
- **Доступ:** `ok` (завантажено через `gdrive:downloadFile`, акаунт `main2`, розібрано XML).

### Сторінка 1: «Хід гри» (`9` вузлів, `13` ребер)
- **Вузли:**
  - `title` (`text;`): `Крепс · Діаграма переходів станів`
  - `setup` (`rounded=1`): `Введення учасників | Два імені, 2–20 англійських літер | Start game вимкнено до валідного вводу`
  - `ready` (`rounded=1`): `Очікування першого кидка | Показати поточного гравця`
  - `choice` (**`rhombus`**): `Сума | двох кісток`
  - `win` (`rounded=1`): `Перемога в раунді | Показати результат`
  - `point` (`rounded=1`): `Point | Зберегти суму S | Очікувати наступного кидка`
  - `lose` (`rounded=1`): `Поразка в раунді | Показати результат`
  - `update` (`rounded=1`): `Оновлення результатів | Запис у таблиці, підрахунок перемог`
  - `winner` (`rounded=1`): `Переможець гри | Вікно Congratulations`
- **Ребра:**
  - `e2`: `setup --> ready` | `'Start game · обидва імені валідні'`
  - `e3`: `ready --> choice` | `'Roll'`
  - `e4`: `choice --> win` | `'7 або 11'`
  - `e5`: `choice --> lose` | `'2, 8 або 12'`
  - `e6`: `choice --> point` | `'3, 4, 5, 6, 9, 10'`
  - `e7`: `point --> win` | `'Roll: сума = S'`
  - `e8`: `point --> lose` | `'Roll: сума = 7'`
  - `e9`: `point --> point` | `'Roll: інша сума'`
  - `e10`: `win --> UNBOUND` (`targetPoint=(565,760)`, край `update`) | `label=''`
  - `e11`: `lose --> update` | `label=''`
  - `e12`: `update --> winner` | `'Хтось має 10 перемог'`
  - `e13`: `update --> ready` | `'Менше 10 перемог · наступний хід'`
  - `e14`: `UNBOUND --> UNBOUND` (`sourcePoint=(565,878.5)`, `targetPoint=(130,140)`) | `'Start new game'`

### Сторінка 2: «Керування грою» (`6` вузлів, `4` ребра)
- **Вузли:**
  - `active`: `Активна гра | Очікування кидка або Point`
  - `confirm`: `Підтвердження скидання | Reset game? Are you sure?`
  - `end`: `Гра завершена` *(глухий кут)*
  - `setup`: `Початок гри | Введення учасників`
  - `note`: `Скасування скидання та точний стан після End game у вимогах не описані. Повернення до активної гри після скасування є припущенням.`
- **Ребра:**
  - `r1`: `active --> confirm` | `'Reset game'`
  - `r2`: `confirm --> active` | `'Скасувати (припущення)'`
  - `r3`: `active --> end` | `'End game'`
  - `r4`: `confirm --> setup` | `'Yes, reset the game'`

## Існуючі коментарі студента
Немає (є QA-примітка `note` на сторінці 2).
