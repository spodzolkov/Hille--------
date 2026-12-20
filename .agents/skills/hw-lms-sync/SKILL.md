---
name: hw-lms-sync
description: >-
  Strictly read-only synchronization agent for Hillel LMS using the hillel-lms
  MCP plugin. Use when discovering coach groups, pulling the unchecked homework
  queue, syncing course/group metadata, student rosters, syllabi, homework task
  descriptions, lesson summaries, and pending submissions into local workspace folders.
---

# hw-lms-sync — Синхронізація Hillel LMS (read-only)

Збирає актуальний стан курсів, груп, студентів, домашніх завдань і черги неперевірених робіт із Hillel LMS та зберігає чисті локальні знімки у `courses/<course-slug>/groups/<group-slug>/`.

## Інструменти (лише read-only, завжди `compact: true`, `include_base64: false`)
- `lms_list_groups(role: "coach")`
- `lms_get_coach_homework_queue(assess: false, include_base64: false, limit: 200, skip: 0)` (при отриманні рівно 200 записів — продовжити пагінацію через `skip`)
- `lms_get_group_overview(group_id)`
- `lms_get_group_students(group_id)`
- `lms_get_group_syllabus(group_id)`
- `lms_list_homeworks(group_id)`
- `lms_get_homework(homework_id, compact: true, include_base64: false, include_results: false)`
- `lms_get_lesson_summary(lesson_id)`
- `lms_get_group_theory(workbook_id, group_id, include_base64: false)` (за потреби для `hw-rubric-planner`)
- `lms_get_homework_submissions(homework_id, status: "pending", include_base64: false, limit: 100)`

## Алгоритм синхронізації

1. **Отримати групи та чергу неперевірених ДЗ:**
   - Викликати `lms_list_groups(role: "coach")`.
   - Викликати `lms_get_coach_homework_queue(assess: false, include_base64: false, limit: 200)`.
   - За потреби перевірити помилки авторизації через `lms_check_auth` (якщо `401` — повідомити викладача і зупинитися).
2. **Визначити групи для глибокої синхронізації:**
   - Усі активні (незавершені) групи + будь-які групи, що мають >= 1 неперевірене ДЗ у черзі.
   - Завершені/архівні групи з 0 неперевірених ДЗ записувати компактно лише в метадані/таблицю архіву дашборда.
3. **Нормалізація шляхів (Windows-safe slugs):**
   - Lowercase, пробіли → `-`, замінити/видалити `: / \ * ? " < > |`, прибрати крапки та пробіли наприкінці.
   - Для курсів і груп бажано додавати короткий стабільний суфікс або ID, щоб уникнути колізій (напр. `group-name-<last6id>`).
4. **Зберегти структуру:**
   - `courses/<course-slug>/course.json` — назва курсу, ID, перелік пов'язаних груп, стандартна шкала (`0-100`).
   - `courses/<course-slug>/review-plans/` — папка для планів перевірки курсу.
   - `courses/<course-slug>/groups/<group-slug>/group.json` — `group_id`, назва, курс, дати, статус, метрики (`student_count`, `avg_attendance`, `avg_hw_score`, `pending_count`, `last_synced_at`).
   - `courses/<course-slug>/groups/<group-slug>/students.json` — лише безпечні поля (`id`, `name`, `attendance`, `score`, `hw_done`, `hw_total` — **жодних email/телефонів/cookies**).
   - `courses/<course-slug>/groups/<group-slug>/syllabus.md` — модулі й уроки з `lesson_id`.
   - Для кожного ДЗ із неперевіреними здачами (або найсвіжіших ДЗ активної групи):
     - `homeworks/<hw-slug>/task.md` — опис завдання, дедлайни, `extracted_urls`, саммарі уроку (якщо є `lesson_id`).
     - `homeworks/<hw-slug>/status.json` — **мержити**, не перезаписувати існуючі локальні статуси (`drafted`, `approved`, `published`, `blocked_access`), `draft_path`, `published_at`, `history`!
     - Підтягнути статус відповідного `review-plan.md` (`missing` | `draft` | `approved`).

## Обмеження
- **Суворо read-only** щодо Hillel LMS.
- Ніколи не зберігати `.env`, cookies, паролі чи контактні дані студентів.
- Не завантажувати inline base64-зображення (`include_base64: false`).
