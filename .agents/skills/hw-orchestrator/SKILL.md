---
name: hw-orchestrator
description: >-
  Orchestrates the Hillel LMS homework review workflow across Course, Group,
  and Homework scopes. Use whenever the instructor asks to check pending
  homeworks, refresh dashboards, sync a group or course, plan a rubric, review
  submissions (single or batch), or publish approved feedback.
---

# hw-orchestrator — Головний оркестратор флоу перевірки ДЗ

Єдина точка входу для викладача. Керує послідовністю викликів 6 спеціалізованих агентів, контролює **Ворота №1** та **Ворота №2**, але **сам не виконує записів у зовнішні API**.

## Маршрутизація запитів викладача

| Намір викладача | Послідовність скілів |
|---|---|
| «Покажи дашборд / які ДЗ не перевірені?» | `hw-lms-sync` (queue + active groups) → `hw-dashboard` (MD + HTML за потреби) |
| «Синхронізуй групу / курс» | `hw-lms-sync` (deep sync групи) → `hw-dashboard` |
| «Створи / узгодь план перевірки для ДЗ X» | `hw-lms-sync` (переконатися, що є `task.md` + урок/теорія) → `hw-rubric-planner` → **Ворота №1** |
| «Перевір ДЗ X (одного студента або чергу)» | Перевірка плану (`status: approved`) → якщо немає, спочатку `hw-rubric-planner` → `hw-artifact-collector` → `hw-evaluator` → **Ворота №2** |
| «Опублікуй чернетки / зміни бал і опублікуй» | `hw-publisher` (показує прев'ю → після явного апруву публікує Drive → LMS) → `hw-dashboard` |
| «Відкрий інтерактивний HTML-дашборд» | `hw-dashboard` (standalone HTML artifact) |

## Обов'язкові перевірки перед переходом етапів

1. **Перевірка контексту:** завжди визначайте `course_slug`, `group_slug` і `homework_slug`. Якщо назва неоднозначна — уточніть у викладача.
2. **Ворота №1 (перед перевіркою):** прочитайте `courses/<course-slug>/review-plans/<hw-slug>.review-plan.md` (і за наявності `review-plan.override.md`). Якщо файлу немає або `status` не дорівнює `approved` — **зупиніться** і переведіть роботу на `hw-rubric-planner`.
3. **Ізоляція контексту для пакетної перевірки:** якщо у черзі **понад 3 здачі**, запускайте `invoke_subagent` (або `run_workflow`) ізольовано на кожного студента (етапи `hw-artifact-collector` → `hw-evaluator`), передаючи точний шлях до `review-plan.md`, `submission` metadata та шлях збереження `drafts/<student-slug>.md`. Це запобігає перевантаженню контексту великими документами та репозиторіями.
4. **Ворота №2 (перед публікацією):** передайте керування `hw-publisher` і переконайтеся, що викладач явно підтвердив точні бали, цільові файли/коментарі й тексти.
5. **Оновлення дашборда:** після завершення синхронізації, пакетної перевірки або публікації завжди оновлюйте `status.json`, груповий `dashboard.md` і кореневий `DASHBOARD.md`.

## Обмеження
- Не викликайте жодні зовнішні write-інструменти (`lms_grade_homework`, `lms_update_homework_grade`, `lms_reply_homework_as_coach`, `addComment`, `replyToComment` тощо) напряму — тільки через `hw-publisher` після апруву.
- Не змінюйте `review-plan.md` зі статусом `approved` без нового підтвердження викладача.
