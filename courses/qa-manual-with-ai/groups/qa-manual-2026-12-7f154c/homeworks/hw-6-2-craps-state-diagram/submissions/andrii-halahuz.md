---
course_slug: "qa-manual-with-ai"
group_slug: "qa-manual-2026-12-7f154c"
homework_slug: "hw-6-2-craps-state-diagram"
student_name: "Андрій Галагуз"
student_id: "6b0421d916f3911d3dc9f288"
result_id: "6b30dcb8cbfe1521e0281332"
latest_answer_id: "6b30dcb7cbfe1521e0281321"
latest_assessment_id: null
submission_type: initial
submitted_at: "2026-12-27T09:39:03.992Z"
access_status: ok
---

# Здача студента: Андрій Галагуз — ДЗ 6.2 «Гра в кості Крепс»

## Відповідь у Hillel LMS
- Прикріплений файл LMS: `DZ_6.2_Halahuz_Andrii.drawio` (`mongo_id: 6b30dcabaf6bd024996d1c9e`, `file_id: 1371409`, `27360` Б).
- У `latest_answer_text` — inline base64-прев'ю mxfile (очищено); повний XML завантажено через `lms_download_file`.

## Вміст файлу `DZ_6.2_Halahuz_Andrii.drawio` (Сторінка 1: «Страница-1»)
- **Усього вершин:** `35` (`14` еліпсів-вузлів + `21` floating `text;`-блок).
- **Еліпси (14):**
  1. `Пустые Р1 и Р2 Start - не активна` (`-1`)
  2. `Введение Р1 и Р2` (`-2`)
  3. `game round at the beginning` (`-12`)
  4. `Проверка и вычисление` (`-18`) — проміжний обчислювальний вузол першого кидка
  5. `Round win` (`-15`)
  6. `Round lose` (`-16`)
  7. `point Round` (`-17`)
  8. `Проверка и вычисление` (`-38`) — проміжний обчислювальний вузол point-раунду
  9. `win point round` (`-35`)
  10. `lose in point round` (`-36`)
  11. `Проверка условий победы` (`-27`)
  12. `Congratulations Player "name" won the game` (`-30`)
  13. `game round after roll` (`-52`)
  14. `экран reset the game` (`-62`)
- **Ребра (`21` шт.):** усі мають порожній вбудований `label=""` — підписи винесені окремими floating `text;`-блоками поруч зі стрілками:
  - `Введение`: `Введение a-z, 2-20 символов`, `Отдельная проверка на валидные значения` (самопетля `-10`), `клик Start`.
  - Перший кидок (`-18`): `клик Roll`, `7 или 11` → `Round win`, `2, 8 или 12` → `Round lose`, `3,4,5,6,9,10` → `point Round` (узгоджене розбиття без конфлікту `12`).
  - `Round win` → `+1 балл` → `Проверка условий победы` → `10 point` → `Congratulations...` → `клик Start new game` → `Пустые Р1 и Р2 Start - не активна`.
  - `Проверка условий победы` → `меньше 10 point смена хода` → `game round after roll`.
  - `Round lose` → `смена хода` → `game round after roll`.
  - `point Round` → `клик Roll` → `-38`:
    - `3,4,5,6,9,10` → `win point round` *(помилка: має бути саме зафіксований `point`, а не будь-яке з 6 чисел)* → `+1 балл` → `Проверка условий победы`.
    - `2, 8 или 12` → `UNBOUND` (візуально повернення до `point Round` — неповна умова, пропущено `11` і числа з `3,4,5,6,9,10` крім `point`).
    - `7` → `lose in point round` → `смена хода` → `UNBOUND` (візуально до `game round after roll`).
  - `game round after roll` → `клик Roll` → `-18` (перший кидок); → `клик End game` → `экран reset the game` → `нажать Х` → `game round after roll` *(немає переходу `Yes, reset the game`!)*.
- **Неприв'язані кінці стрілок (3):**
  - `GoXAk6Gj7zWTuyuTblKC-25`: `src=None` (`(390,320)` під `game round at the beginning`) → `-18`.
  - `GoXAk6Gj7zWTuyuTblKC-43`: `-38` → `tgt=None` (`(740,540)` край `point Round`).
  - `GoXAk6Gj7zWTuyuTblKC-58`: `-36` → `tgt=None` (`(500,960)` край `game round after roll`).
- **Відсутній маркер початкового стану (`●`).**

## Існуючі коментарі студента
Немає.

---

## Повторна здача (`resubmission`, `2026-12-28T11:31:53.215Z`)

- **`previous_answer_id`:** `6b30dcb7cbfe1521e0281321` *(оцінка `76/100`, запис `6b30f073c1e197242ea6cc3d`)*
- **`latest_answer_id`:** `6b3248a9ce3df9e6030e4bed`
- **Текст у LMS:** `Надсилаю ДЗ з урахуванням отриманих зауважень`
- **Новий файл:** `ДЗ_ 6.2_ выправлення.drawio` (`mongo_id: 6b3248859035f6e5fdf1a829`, `file_id: 1371663`, `28327` Б)
- **Статус доступу:** `ok` *(розібрано XML: `36` вершин, `22` ребра)*

### Зміни порівняно з v1
- У `point Round` виправлено умову перемоги (`= Point`) та умову продовження (`любое не равно 7 и не равно point`).
- Додано гілку підтвердження `клик yes, reset the game` (`ylG0ebo7TUmCAc_Hqgqk-1`, але `tgt=None`).
- Залишкові технічні проблеми: усі 22 ребра мають `lbl=''` (floating-текст), 4 `UNBOUND`-ребра (`-25`, `-43`, `-58`, `ylG0ebo7TUmCAc_Hqgqk-1`), немає маркера `●`, збереглися проміжні еліпси `Проверка и вычисление` / `Проверка условий победы`, `End game` лише з `game round after roll`.
