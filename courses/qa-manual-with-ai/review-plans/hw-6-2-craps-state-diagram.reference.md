---
course_slug: "qa-manual-with-ai"
homework_slug: "hw-6-2-craps-state-diagram"
review_plan_path: "courses/qa-manual-with-ai/review-plans/hw-6-2-craps-state-diagram.review-plan.md"
status: approved
approved_by: "Станіслав Подзолков"
approved_at: "2026-12-20T21:20:00+02:00"
language: uk
---

# Еталонні зразки: ДЗ 6.2 «Гра в кості Крепс» (State Transition Diagram)

> **Статус:** `✅ approved` — узгоджено викладачем (**Ворота №1 пройдено**, `2026-12-20 21:20`).
> **Головне правило оцінювання:** **будь-який із трьох варіантів нижче зараховується як вірний на `100/100`.**

## 1. Обов'язкове ядро (спільне для всіх 3 варіантів) та необов'язкові розширення

| Категорія | Елементи | Правило для `hw-evaluator` |
|---|---|---|
| **Обов'язкове ядро (`100/100`)** | `Participants` → `Main Game` → `Point Round` (самопетля + вихід `== point` / `== 7`) → умова перемоги в матчі (`score == 10`) → `Win pop-up` → `Start new game` (повернення на початок / у гру); зміна ходу між 2 гравцями; узгоджене розбиття сум `2..12` | Відсутність або помилка у ядрі — знижує бал за рубрикою (`25 / 35 / 25 / 15`) |
| **Розширення Варіантів 2–3 (необов'язкові)** | Валідація імен у `Participants` (`a-z`, `2..20`, `Start disabled`), `Reset a game? pop-up` (`Yes` / `X`), окремий стан `Turn Result pop-up`, окремі вузли `Player 1` / `Player 2` | **Бали за їх відсутність НЕ знімаються.** Якщо студент їх додав — перевірити відсутність глухих кутів і суперечностей (напр., `X` повертає в гру, `Yes` скидає) |
| **Конфлікт суми `12`** | UI-панель (Сл. 3, 6, 7): `7, 11` win / `2, 8, 12` lose · Класичний Craps: `7, 11` win / `2, 3, 12` lose · Слайд 2 з явною приміткою про конфлікт на `12` | Будь-який внутрішньо узгоджений варіант без перетинів/прогалин = **100%**. Нижче на прикладах використано UI-панель (`7, 11` / `2, 8, 12`) |

---

## 2. Варіант 1 — Компактний (4 стани, базова ігрова механіка)

```mermaid
stateDiagram-v2
    [*] --> Participants : Відкриття додатку

    Participants --> MainGame : Start [валідні P1, P2] / score = 0:0

    MainGame --> MainGame : Roll [сума ∈ {7,11} і score+1 < 10] / +1, зміна ходу
    MainGame --> MainGame : Roll [сума ∈ {2,8,12}] / поразка, зміна ходу
    MainGame --> PointRound : Roll [сума ∈ {3,4,5,6,9,10}] / зафіксувати point
    MainGame --> WinPopup : Roll [сума ∈ {7,11} і score+1 == 10] / +1

    PointRound --> PointRound : Roll [сума != point і != 7] / повторний кидок
    PointRound --> MainGame : Roll [сума == 7] / поразка, зміна ходу
    PointRound --> MainGame : Roll [сума == point і score+1 < 10] / +1, зміна ходу
    PointRound --> WinPopup : Roll [сума == point і score+1 == 10] / +1

    WinPopup --> Participants : Click "Start new game" / скинути гру
```

---

## 3. Варіант 2 — Збалансований (6 ключових станів, повне покриття Сл. 1–10)

```mermaid
stateDiagram-v2
    [*] --> ParticipantsPopup : Відкриття додатку / Start disabled

    ParticipantsPopup --> ParticipantsPopup : Ввід імен [не a-z або len < 2 або > 20] / "Only a-z symbols", Start disabled
    ParticipantsPopup --> MainGame : Click Start [обидва імена a-z, 2..20] / score = 0:0, хід P1

    MainGame --> TurnResult : Click Roll [сума ∈ {7,11}] / +1, "won the round"
    MainGame --> TurnResult : Click Roll [сума ∈ {2,8,12}] / "lose the round"
    MainGame --> PointRound : Click Roll [сума ∈ {3,4,5,6,9,10}] / set point, "rolled point"

    PointRound --> PointRound : Click Roll [сума != point і != 7] / продовжити point
    PointRound --> TurnResult : Click Roll [сума == point] / +1, "win in point round"
    PointRound --> TurnResult : Click Roll [сума == 7] / "lose the round"

    TurnResult --> MainGame : [score < 10] / оновити таблицю, зміна ходу
    TurnResult --> WinPopup : [score == 10] / показати переможця

    MainGame --> ResetGamePopup : Click "End game"
    PointRound --> ResetGamePopup : Click "End game"
    ResetGamePopup --> ParticipantsPopup : Click "Yes, reset the game" / скинути рахунок і раунди
    ResetGamePopup --> MainGame : Click "X" [прийшли з MainGame] / без змін
    ResetGamePopup --> PointRound : Click "X" [прийшли з PointRound] / без змін

    WinPopup --> ParticipantsPopup : Click "Start new game" / скинути гру
```

---

## 4. Варіант 3 — Деталізований UI / QA-рівень (складений стан `ActiveGame`)

```mermaid
stateDiagram-v2
    [*] --> ParticipantsEmpty : Відкриття додатку / Start disabled

    ParticipantsEmpty --> ParticipantsInvalid : Ввід [не a-z або <2 / >20] / "Only a-z symbols", Start disabled
    ParticipantsEmpty --> ParticipantsValid : Ввід обох імен [a-z, 2..20] / Start enabled
    ParticipantsInvalid --> ParticipantsInvalid : Ввід [все ще невалідно] / показати помилку
    ParticipantsInvalid --> ParticipantsValid : Виправлення обох імен [a-z, 2..20] / прибрати помилку, Start enabled
    ParticipantsValid --> ParticipantsInvalid : Зміна на невалідне значення / Start disabled
    ParticipantsValid --> ActiveGame : Click "Start" / score = 0:0

    state ActiveGame {
        [*] --> P1_ComeOut
        P1_ComeOut --> P1_Point : Roll [point] / set point
        P1_Point --> P1_Point : Roll [!= point і != 7]
        P1_ComeOut --> P2_ComeOut : Roll [7,11 і P1<9] / P1+1, банер
        P1_ComeOut --> P2_ComeOut : Roll [2,8,12] / lose, банер
        P1_Point --> P2_ComeOut : Roll [== point і P1<9] / P1+1, банер
        P1_Point --> P2_ComeOut : Roll [== 7] / lose, банер

        P2_ComeOut --> P2_Point : Roll [point] / set point
        P2_Point --> P2_Point : Roll [!= point і != 7]
        P2_ComeOut --> P1_ComeOut : Roll [7,11 і P2<9] / P2+1, банер
        P2_ComeOut --> P1_ComeOut : Roll [2,8,12] / lose, банер
        P2_Point --> P1_ComeOut : Roll [== point і P2<9] / P2+1, банер
        P2_Point --> P1_ComeOut : Roll [== 7] / lose, банер
    }

    ActiveGame --> WinPopup : Roll [виграш раунду і score == 10] / +1, "Congratulations"
    ActiveGame --> ResetGamePopup : Click "End game"
    ResetGamePopup --> ParticipantsEmpty : Click "Yes, reset the game" / скинути все
    ResetGamePopup --> ActiveGame : Click "X" / повернутись у попередній стан (History)
    WinPopup --> ParticipantsEmpty : Click "Start new game" / скинути гру
```
