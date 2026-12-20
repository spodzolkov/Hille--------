---
name: hw-dashboard
description: >-
  Builds and refreshes the cross-group instructor DASHBOARD.md, per-group
  dashboard.md files, and standalone interactive HTML dashboard artifact from
  synced Hillel LMS data and local homework status.json files. Use whenever
  the user wants an overview of groups, unchecked homeworks queue, or progress
  analytics.
---

# hw-dashboard — Дашборд по групах і черга неперевірених ДЗ

Агрегує дані з усіх `courses/*/groups/*` та `review-plans/` і будує **комбінований дашборд**: Markdown-файли у воркспейсі + інтерактивний standalone HTML-артефакт (за запитом або під час повного оновлення).

## Вхідні джерела (лише локальні файли)
- `courses/*/course.json`
- `courses/*/review-plans/*.review-plan.md` (поле `status` у frontmatter)
- `courses/*/groups/*/group.json`
- `courses/*/groups/*/students.json`
- `courses/*/groups/*/homeworks/*/status.json`
- `courses/*/groups/*/homeworks/*/drafts/*.md` (для підрахунку чернеток і блокерів)
- `courses/*/groups/*/homeworks/*/published/*.json` (для типових помилок після перевірки)

## Вихідні артефакти

### 1. Кореневий `DASHBOARD.md`
Обов'язкові секції:
- **Дата/час останньої синхронізації** та короткі KPI: активні групи, всього студентів, **всього неперевірених ДЗ**, здач у чернетках (`drafted`), заблоковано доступом (`blocked_access`), планів перевірки `approved` / `draft` / `missing`.
- **Зведена таблиця активних груп:** Курс | Група | Студентів | Відвідуваність | Сер. бал | Неперевірених ДЗ | Готових чернеток | Найстаріша здача | Посилання на `dashboard.md`.
- **Пріоритетна черга неперевірених ДЗ** (сортування: найстаріша здача зверху або найбільша кількість pending): Група | ДЗ | Неперевірено | У чернетках | Найстаріша здача | Статус плану (`✅ approved` / `📝 draft` / `❌ missing`) | Наступна дія.
- **Плани перевірки ДЗ:** Курс | ДЗ | Статус (`✅ approved` / `📝 draft` / `❌ missing`) | Канал (`delivery_mode`) | Дата затвердження | Посилання на `.review-plan.md` (та пов'язані файли на кшталт `defect-map.md`), включно з актуальними ДЗ активних груп без плану (`missing`).
- **Компактна секція архівних/завершених груп** (якщо є).

### 2. Груповий `courses/<course-slug>/groups/<group-slug>/dashboard.md`
Обов'язкові секції:
- KPI групи (студентів, відвідуваність, середній бал ДЗ, неперевірених здач, посилання назад на `../../../DASHBOARD.md`).
- **Матриця ДЗ групи:** Назва ДЗ | Урок | Дедлайн | Pending | Drafted | Blocked | Published | Статус плану | Посилання на `task.md` та `status.json`.
- **Детальна черга неперевірених здач по студентах:** ДЗ | Студент | Тип (`initial`/`resubmission`) | Дата здачі | Статус | Чернетка.
- **Зона ризику (студенти, які потребують уваги):** низька відвідуваність або велика кількість незданих ДЗ.
- **Типові помилки групи** (агрегується з `drafts/` та `published/`, якщо вже є перевірки).

### 3. Інтерактивний HTML-дашборд (standalone artifact)
- Створюється у директорії артефактів (`<artifact_dir>/hillel-hw-dashboard.html`) через `write_file` з `ArtifactMetadata: { UserFacing: true, RequestFeedback: false, Summary: "..." }`.
- **Не вбудовувати** через `<agent-embed>` (це багатотабовий дашборд, тому він подається як standalone-артефакт за правилами `generative_ui`).
- Обов'язково дотримуватися правил теми:
  - Підключити `<script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>`.
  - Використовувати семантичні змінні (`bg-[var(--background)]`, `bg-[var(--card)]`, `border-[var(--border)]`, `text-[var(--foreground)]`, `text-[var(--muted-foreground)]`, `--primary`, `--success`, `--warning`, `--error`).
  - Не оголошувати власні фолбеки на `:root`, не хардкодити `bg-slate-900` / `text-white`, зробити адаптивну верстку для вузьких екранів.
- Вкладки:
  1. **Огляд груп** — KPI-картки + таблиця груп із пошуком та фільтром за курсом.
  2. **Черга неперевірених ДЗ** — фільтри (курс, група, статус плану), пошук, сортування (терміновість / к-сть).
  3. **Деталі групи** — вибір групи, таблиця студентів, матриця ДЗ та неперевірені здачі.

## Обмеження
- Суворо read-only щодо зовнішніх API (якщо потрібні свіжі дані з LMS, спочатку делегувати `hw-lms-sync`).
- Не включати email, телефони або токени у жоден дашборд.
