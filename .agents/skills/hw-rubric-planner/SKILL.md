---
name: hw-rubric-planner
description: >-
  Drafts and negotiates standardized homework review plans (review-plan.md) at
  the course level (with optional per-group overrides) before any student
  submission is evaluated. Use whenever a homework lacks an approved review
  plan or the instructor asks to create, revise, or approve grading criteria.
---

# hw-rubric-planner — Планувальник критеріїв і плану перевірки ДЗ

Готує структурований **План перевірки ДЗ** на рівні курсу (`courses/<course-slug>/review-plans/<hw-slug>.review-plan.md`) і узгоджує його з викладачем (**Ворота №1**).

## Вхідні дані
- `courses/<course-slug>/groups/<group-slug>/homeworks/<hw-slug>/task.md` (умова ДЗ + `extracted_urls`).
- Саммарі відповідного уроку (`lms_get_lesson_summary`) і за потреби теорія курсу (`lms_get_group_theory`) через `hw-lms-sync` (read-only).
- Шаблон: `templates/review-plan.template.md`.
- За бажанням викладача — еталонні матеріали або попередні вимоги.

## Алгоритм

1. **Перевірити, чи план уже існує на рівні курсу:**
   - Якщо існує `courses/<course-slug>/review-plans/<hw-slug>.review-plan.md` зі статусом `approved`, запропонувати використати його або створити групове перевизначення `homeworks/<hw-slug>/review-plan.override.md` (якщо акценти цієї групи відрізнялися).
2. **Згенерувати проєкт плану (`status: draft`):**
   - Описати мету ДЗ, що саме розглядалося на уроці і що **не** слід вимагати понад програму.
   - Вказати очікувані артефакти (LMS, вкладені файли, Google Docs/Sheets/Slides, GitHub, Jira, Trello, Figma, Miro, Notion).
   - Скласти таблицю рубрики оцінювання (**сума макс. балів = 100**).
   - Описати критичні помилки, правила доопрацювання (за замовчуванням: `provisional_grade_and_new_assessment` — проміжний бал 0–100, а після повторної здачі додається новий коментар викладача з новою оцінкою через `lms_grade_homework` без зміни попереднього коментаря) та дії при блокерах доступу (`blocked_access`).
   - Задати `delivery_mode`:
     - `lms_only` — лише бал і коментар у Hillel LMS.
     - `gdrive_comments_plus_lms` — точкові коментарі в Google Doc/Slides/Sheets + підсумок у LMS.
     - `gdrive_replies_plus_lms` — відповіді на коментарі студента (`resolve: true|false`) + підсумок у LMS.
     - `hybrid` — комбінація нових коментарів, відповідей у треди студента та підсумку в LMS.
3. **Представити план викладачу (Ворота №1) і запитати підтвердження:**
   - Ваги критеріїв (чи сума = 100 і чи правильні пріоритети).
   - Канал доставки фідбеку (`delivery_mode`) і правила `resolve` для відповідей на коментарі.
   - Політика доопрацювання (чи залишати дефолтний проміжний бал 0–100 + новий коментар із новою оцінкою після перездачі).
   - Особливі вимоги/поблажки для цієї групи.
4. **Зафіксувати затвердження:**
   - Лише після **явного підтвердження викладача** змінити `status: draft` → `status: approved`, заповнити `approved_by` та `approved_at` (ISO-8601), оновити `review_plan_status: "approved"` у відповідних `status.json`.

## Обмеження
- Не перевіряти здачі студентів у межах цього скіла.
- Не ставити `status: approved` самостійно без підтвердження викладача.
