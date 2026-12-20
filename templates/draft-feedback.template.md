---
course_slug: "<course-slug>"
group_slug: "<group-slug>"
homework_slug: "<hw-slug>"
student_name: "<Ім'я Прізвище>"
student_id: "<lms-student-id>"
lms_homework_id: "<lms-homework-id>"
latest_answer_id: "<lms-latest-answer-id>"
latest_assessment_id: null # заповнюється лише для історії або явного редагування існуючої оцінки
submission_type: initial # initial | resubmission
status: drafted # drafted | approved | published | blocked_access
proposed_score: 0
previous_score: null
delivery_mode: lms_only # lms_only | gdrive_comments_plus_lms | gdrive_replies_plus_lms | hybrid
target_gdrive_files: []
  # - file_id: "<google-file-id>"
  #   type: doc # doc | sheet | slides
  #   url: "https://..."
drafted_at: "<ISO-8601>"
---

# Чернетка перевірки: <Ім'я Прізвище> — <Назва ДЗ>

- **Курс / Група:** `<course-slug>` / `<group-slug>`
- **Тип здачі:** `initial` / `resubmission` (попередній бал: `<null або число>`)
- **Запропонований бал:** **`<score>` / 100**
- **Канали публікації:** `<delivery_mode>`

---

## Блок A — Нові коментарі в Google Doc / Slides / Sheets
> Використовується `gdrive: addComment`. Для Sheets/Slides обов'язковий префікс `[Аркуш!Комірка]` або `[Слайд N]`.

| # | file_id | Тип | `textToFind` / Орієнтир | Текст коментаря |
|---|---|---|---|---|
| 1 | — | — | — | *(немає нових коментарів)* |

---

## Блок B — Відповіді на коментарі студента
> Використовується `gdrive: replyToComment`. Публікується нативно у треді коментаря студента.

| # | file_id | `commentId` | Коментар / питання студента | Текст відповіді викладача | `resolve` |
|---|---|---|---|---|---|
| 1 | — | — | — | *(немає відповідей на коментарі)* | `false` |

---

## Блок C — Загальний результат у Hillel LMS
- **Інструмент:** `lms_grade_homework` *(для першої здачі та для повторної здачі — завжди додаємо новий коментар із новою оцінкою без зміни попереднього; `lms_reply_homework_as_coach` — для блокера доступу чи явного виключення; `lms_update_homework_grade` — лише за явним запитом викладача відредагувати існуючу оцінку без нової перездачі)*
- **ID:** `assessment_id: <latest_answer_id>` / `homework_id: <lms_homework_id>`
- **Бал:** `<proposed_score>` *(не зазначати для `lms_reply_homework_as_coach`)*
- **Точний текст коментаря для LMS:**

```text
<Вітання та фінальний конструктивний фідбек українською мовою>
```

---

## Блок D — Приватна нотатка для викладача (НЕ публікується)

### Розбивка балів за рубрикою
| Критерій | Макс. | Бал | Обґрунтування |
|---|---|---|---|
| ... | ... | ... | ... |
| **Разом** | **100** | **`<score>`** | |

### Ризики / питання / сигнали для викладача
- **Ймовірні ознаки ШІ / копіпасту:** не виявлено / `<конкретні сигнали>`
- **Технічні блокери / спірні моменти:** немає / `<опис>`
- **Контекст попередньої перевірки (для повторних здач):** `<що виправлено, що лишилося>`
