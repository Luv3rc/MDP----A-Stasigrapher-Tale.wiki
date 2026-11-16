This page explains how the code is organised and which responsibilities I identified. The next page, [Class Reference](Class-Reference), lists every class.
# Three layers

```mermaid
flowchart LR
    UI["ui<br/>presenters and JavaFX screens"] --> GAME["game<br/>story, flow, party, saves, XML"]
    GAME --> COMBAT["combat<br/>fighters, skills, damage, reactions, battle"]
    UI --> COMBAT
```

| Package | Responsibility | Knows |
|---|---|---|
| `combat` | the rules of a fight: fighters, stats, skills, damage, reactions, turns, enemy decisions, rewards | nothing outside itself |
| `game` | the game around the fights: the story, where the player is, the party, rewards, content files and saves | `combat` |
| `ui` | what the player sees and does: presenters with the logic of each screen, and JavaFX screens | `game` and `combat` |

Two rules hold in the whole code base:
1. Dependencies go one way only. No class in `combat` imports `game` or `ui`, and no class in `game` imports `ui`.
2. JavaFX appears only in `ui.fx` and in `Main`, which launches it. Every screen has a presenter in plain Java that holds its logic
# Responsibilities I identified

| Responsibility | Where it lives |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Keep the numbers of a fighter (HP, stats, level, weapon) and its resources (AP, Ink) | `Fighter`, `PartyMember`, `Gunther`, `Enemy`, `Stats`, `StatPoints`, `StatRules`, `ApPool`, `InkPool` |
| Describe what a skill does and what it costs | the `Ability` classes |
| Decide **how** an action happens: damage, reactions, counters, timing | `BattleContext`, `LiveBattleContext`, `DamageCalculator`, `ReactionResolver` |
| Run the flow of a fight: whose turn it is, when it ends | `Battle`, `TurnManager`, `TurnOrder` |
| Choose what an enemy does | the `EnemyBehavior` classes |
| Give out the rewards of a victory | `BattleRewards`, `XpRewards`, `XpRules` |
| Describe the story | `Story`, `StoryStep`, `Trek` |
| Know where the player is and what comes next | `GameFlow` |
| Keep the party as the game goes on | `Party`, `MemberState` |
| Read the content files | `GameData`, the catalogs, `StoryLoader`, `XmlSupport` |
| Save and load the progress | `GameSnapshot`, `SaveService`, `AutoSave`, `SaveFiles`, `GameSession` |
| Put a battle together with the rules of the game | `BattleFactory` |
| Hold the logic of each screen | the presenters in `ui` |
| Draw and read the keyboard | the classes in `ui.fx` |
# One idea behind the combat code
An ability only says **what** happens ("three hits, light, light, normal, one Ink per hit"). It never calculates damage, waits, prints or draws.
The engine decides **how**. It calculates the damage, asks for the player's reaction, applies the result and reports what happened as **events**. Because of this the same abilities run in the tests, in the console and in the JavaFX window

Time is the same kind of idea. The domain never reads the system clock. A `BattleClock` is moved forward by whoever shows the battle, once per frame, so the tests control time exactly.
# A walkthrough: one round of a battle

```mermaid
sequenceDiagram
    participant S as BattleScreen
    participant P as BattlePresenter
    participant B as Battle
    participant A as Ability
    participant E as LiveBattleContext
    participant C as DamageCalculator

    Note over S,E: The player's turn
    S->>P: chooseAbility, chooseTarget
    P->>B: perform(ability, targets)
    B->>A: perform(targets, context)
    A->>E: resolveHit(...)
    E->>C: calculate(...)
    E-->>B: events, stamped in the future

    Note over S,E: Every frame
    S->>P: advance(deltaMs)
    P->>B: update(deltaMs)
    P->>B: drainEvents()
    P-->>S: the events that became visible

    Note over S,E: The enemy's turn
    B->>B: the behavior chooses an action
    B->>A: perform(targets, context)
    A->>E: resolveAttack(...), scheduled on the clock
    S->>P: press(PARRY)
    P->>B: react(PARRY)
    B->>E: react(PARRY), stamped with the clock
    E-->>B: HitResolved and Countered events
```

In words:
1. The screen only talks to the presenter. When the player picks a skill and a target, `Battle.perform` runs the ability, which asks the engine to resolve the hits
2. For the player's own strikes nobody reacts, so the engine resolves them at once and stamps each event with a moment in the future (a three-hit combo lands at three different times). The presenter keeps those events in an `EventTimeline` and releases each one when its moment arrives, so the screen can animate them
3. On an enemy's turn, `Battle.update` asks the enemy's `EnemyBehavior` what to do and performs the ability. The engine only *schedules* the attack. The keys of the player reach `LiveBattleContext.react` with the time of the clock, and each hit is judged when its reaction window closes.
4. Everything the screen shows comes from events and from the presenter's state. The screen doesn’t read the HP of the model directly; the `FighterView` bars follow what has been shown

# How the application is assembled
`Main` starts `GameApp`, or `BattleApp` when the argument `--battle` is given (a single fight, used to try the combat)

| Class | Job | JavaFX |
|---|---|---|
| `GameApp` | opens the window and hands it to the shell | yes |
| `GameShell` | what the player does in the window: the menu, a new game, loading, showing the screen of the current step | yes |
| `StepScreens` | which screen shows each kind of story step | yes |
| `StepContext` | what the screen of a step can ask of the game: the flow, how its step ended, where the last battle was | yes |
| `GameSession` | the game in progress: new game, load, autosave and what happens when a load or a save fails | no |
| `StepHandlers` | the table that chooses what to do for each kind of step | no |

So, `GameSession` and `StepHandlers` have no JavaFX. The way a screen is added for a new kind of step is in [Extending the Game](Extending-the-Game)
# Other devices

The game logic doesn't know it is running on JavaFX, so it can move to another front-end (a console, a web page, a phone) without being rewritten.
## What stays the same?
All of `combat` and `game`, plus the presenters in `ui` (`BattlePresenter`, `DialoguePresenter`, `MainMenuPresenter`, `RewardPresenter`, `DefeatPresenter` and `QuestionPrompt`). None of them has any JavaFX or drawing code. They keep track of what should be on screen and leave the drawing to someone else
## What a new front-end writes?
Only the drawing and the input, the way `ui.fx` does it. In a battle that means:
- calling `presenter.advance(deltaMs)` on every frame to move the clock
- forwarding the player's actions with `press`, `chooseAbility` and `chooseTarget`
- drawing whatever the presenter says

The menu and the target selection only need the small `BattleChoices` interface, so a new front-end can start from that.
## Saves
The game only talks to the `SaveStore` interface, and `SaveService` (XML files) is the default one. `SaveFiles` picks the folder and `GameSession` gets the file path as a parameter. Another platform can change the folder, or replace the whole store with something else, like memory or browser storage
## Already tried
`ConsoleBattle` and `ConsoleBattleLoop` in `ui.console` play a full fight in the terminal with the same engine, using a thread that reads the keyboard. No game code had to change for it (even tho’ changing the reaction windows might be necessary, since it’s harder to do QTE in a console)

The steps to add a front-end are in [Extending the Game](Extending-the-Game#a-new-front-end)