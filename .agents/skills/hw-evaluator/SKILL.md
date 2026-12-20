---
name: hw-evaluator
description: >-
  Evaluates a collected student submission strictly against an approved
  review-plan.md and generates structured feedback drafts (Drive comments,
  replies to student comment threads, LMS score 0-100 and summary comment, plus
  private coach notes). Use only after Gate #1 (review plan approved) and
  artifact collection are complete.
---

# hw-evaluator — Оцінювач і генератор чернеток фідбеку

Перевіряє зібрану роботу студента суворо за затвердженим планом перевірки і створює редаговану чернетку для викладача (**Ворота №2**).

## Обов'язкова передумова (Ворота №1)
- Перевірити `courses/<course-slug>/review-plans/<hw-slug>.review-plan.md` (+ `review-plan.override.md`, якщо існує).
- **Якщо `status` ≠ `approved` — негайно зупинитися** й повідомити `hw-orchestrator`, що потрібен `hw-rubric-planner`.

## Алгоритм оцінювання

1. **Прочитати матеріали:**
   - Затверджений план перевірки (і `review-plan.override.md`).
   - `submissions/<student-slug>.md`.
   - За повторної здачі (`resubmission`) — попередню чернетку/опублікований фідбек із `published/` та `history` у `status.json`.
2. **Випадок `blocked_access`:**
   - Якщо у `submissions/<student-slug>.md` зафіксовано закритий доступ чи бите посилання — не виставляти вигаданий бал. Сформувати чернетку зі статусом `blocked_access`:
     - Блок C: запропонувати `lms_reply_homework_as_coach` (ввічливе прохання відкрити доступ із переліком конкретних посилань) — без оцінки.
     - Блок D: вказати причину блокера для викладача.
3. **Повне оцінювання по рубриці (0–100):**
   - Для кожного критерію з плану виставити бал і записати конкретний доказ (цитата, слайд, рядок таблиці, файл, рядок коду).
   - Не штрафувати за те, що не вимагалося в умові чи лекції.
   - Для `resubmission` — явно перевірити, чи усунуті попередні зауваження, і виставити дію **`lms_grade_homework`** для нового **`latest_answer_id`** (додаємо новий коментар викладача з новою оцінкою, **не змінюючи** попередній коментар).
4. **Сформувати `drafts/<student-slug>.md`** за шаблоном `templates/draft-feedback.template.md`:
   - **Блок A (нові коментарі в Google Docs / Slides / Sheets):** точкові зауваження з `file_id`, `textToFind` / `[Аркуш!Комірка]` / `[Слайд N]`.
   - **Блок B (відповіді на коментарі студента):** заповнювати для кожного відкритого коментаря студента з точним `commentId`, конструктивною відповіддю та `resolve: true|false`.
   - **Блок C (загальний результат у Hillel LMS):** бал `0–100`, дія (`lms_grade_homework` із `latest_answer_id` як для `initial`, так і для `resubmission`; `lms_update_homework_grade` — лише за явним запитом викладача відредагувати існуючу оцінку без нової перездачі), структурований коментар українською мовою. Якщо є коментарі/відповіді в Google-документі — обов'язково згадати це у тексті LMS.
   - **Блок D (приватна нотатка для викладача — НЕ публікується):** розбивка балів, спірні моменти, конкретні сигнали ймовірного використання ШІ / копіпасту (лише фактично обґрунтовані).
5. **Оновити `status.json`:**
   - `local_status: "drafted"` (або `"blocked_access"`), `draft_path`, `proposed_score`.
6. **Для пакетної перевірки (≥ 2 студентів):**
   - Згенерувати або оновити `drafts/_batch-summary.md` за шаблоном `templates/batch-review-summary.template.md`.

## Обмеження
- **Суворо read-only** до всіх зовнішніх систем.
- Не публікувати чернетку і не змінювати затверджений план перевірки.
- Заборонено вставляти вміст Блоку D у Блоки A, B або C.
