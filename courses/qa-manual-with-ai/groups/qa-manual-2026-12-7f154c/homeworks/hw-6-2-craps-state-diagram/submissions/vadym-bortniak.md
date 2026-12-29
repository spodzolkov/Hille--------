---
course_slug: "qa-manual-with-ai"
group_slug: "qa-manual-2026-12-7f154c"
homework_slug: "hw-6-2-craps-state-diagram"
student_name: "Вадим Бортняк"
student_id: "6b0303f1d892981d31adb5db"
result_id: "6b318151ef6fda248dfd25fe"
latest_answer_id: "6b318151ef6fda248dfd25ed"
latest_assessment_id: null
submission_type: initial
submitted_at: "2026-12-27T21:21:21.125Z"
access_status: ok
---

# Здача студента: Вадим Бортняк — ДЗ 6.2 «Гра в кості Крепс»

## Відповідь у Hillel LMS
- URL: `https://docs.google.com/document/d/1-ehZaSPgwb6wzL67ooPN3D8Q0ZnTwPaexSY9DIy74TU/edit?hl=uk&tab=t.0`
- Текст: `Добрий вечір, Станіслав!`

## Зовнішній артефакт (Google Docs із вбудованим зображенням)
- **File ID:** `1-ehZaSPgwb6wzL67ooPN3D8Q0ZnTwPaexSY9DIy74TU`
- **Inline Image ID:** `kix.o5gpr4bmvykb` (`506×388 pt`, переглянуто через `gdrive:getGoogleDocImage`)
- **Статус доступу:** `ok` (0 коментарів у Google Doc)

## Візуальний аналіз діаграми (State Transition Diagram)
- **Вузли (6 + початкове коло):**
  1. `Craps game` (світле коло замість зафарбованого `●`)
  2. `Participants pop up`
  3. `Error`
  4. `Roll`
  5. `Point/Roll`
  6. `Reset game POP UP`
  7. `Win pop up`
- **Переходи:**
  - `Craps game → Participants pop up` *(без підпису)*
  - `Participants pop up → Error` (`Invalid input`) → `Participants pop up` *(без підпису)*
  - `Participants pop up → Roll` (`Valid input/Start enabled`)
  - `Roll → Roll` (`2,8,12 - lose, turn change`)
  - `Roll → Roll` (`7,11 - win, +1, turn change if wins less than 10 wins`) — повтор слова `wins`
  - `Roll → Win pop up` (`wins = 10` — без згадки `7, 11`)
  - `Roll → Point/Roll` (`3,4,5,6,9,10`)
  - `Point/Roll → Point/Roll` (`Not 7, not Point`)
  - `Point/Roll → Roll` (`7 - lose, turn change`)
  - `Point/Roll → Roll` (`Point - win, +1, if wins less than 10 - turn change`)
  - `Point/Roll → Win pop up` (`Point, win +1, wins = 10`)
  - `Roll → Reset game POP UP` (`End game`) · `Point/Roll → Reset game POP UP` (`End game`)
  - `Reset game POP UP → Participants pop up` (`Yes`)
  - `Reset game POP UP → Roll` (`No/X`) · `Reset game POP UP → Point/Roll` (`No/X`)
  - `Win pop up → Participants pop up` (`Start new game`)

## Існуючі коментарі студента
Немає (`No comments found in this document.`).
