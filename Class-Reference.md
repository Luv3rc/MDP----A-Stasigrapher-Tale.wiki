Every class and interface of the project with its responsibility, grouped by package. For the big picture see [Architecture and Responsibilities](Architecture). All classes are in `it.unicam.cs.mpgc.rpg130268`, and the table headings below give the sub-package.

# `combat`: the rules of a fight

## Fighters and abilities

```mermaid
classDiagram
    Fighter <|-- PartyMember
    Fighter <|-- Enemy
    PartyMember <|-- Gunther
    Ability <|.. AbstractAbility
    AbstractAbility <|-- PartyAbility
    AbstractAbility <|-- EnemyAbility
    PartyAbility <|-- BasicAttack
    PartyAbility <|-- CutsForInk
    PartyAbility <|-- StasigraphicFury
    PartyAbility <|-- ThirstForInk
    EnemyAbility <|-- EnemyAttack
    EnemyAbility <|-- EnemyHeal
    class Fighter
    <<abstract>> Fighter
    class Ability
    <<interface>> Ability
    class AbstractAbility
    <<abstract>> AbstractAbility
    Fighter --> Weapon
    Fighter --> Stats
```

### `combat`

| Class | Responsibility |
|---|---|
| `Ids` | checks that an id is valid (lowercase words joined by `-`), so ids stay safe to use in files and saves |

### `combat.actors`, `.actors.party`, `.actors.enemies`

| Class | Responsibility |
|---|---|
| `Fighter` | anyone who can take part in a combat: name, stats, HP, weapon, and the hooks the engine calls (`onTurnStart`, `onBasicAttackLanded`, `onPerfectParry`, `onBattleStart`). It also exposes the optional extra gauge, the AP gauge and the level that a screen can show |
| `PartyMember` | a member of the party: level, XP, points to spend, the abilities he knows and his AP. He reacts to the hooks to gain AP (turn start, basic attack, perfect parry) and to reset it at the start of a battle |
| `Gunther` | the protagonist: adds the Ink gauge (empty at the start of every battle, +1 on a basic attack) and exposes it as his extra gauge |
| `Enemy` | a fighter outside the party: level, XP reward, weapon and a list of abilities. It has no AP |

### `combat.mechanics`

| Class           | Responsibility                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| `Stats`         | the five stats of a fighter, validated (immutable)                                                             |
| `StatPoints`    | the points a member has put in each stat                                                                       |
| `StatRules`     | how points become stats: base health, HP per point, points per level and the cap                               |
| `LevelRules`    | the maximum level and the XP needed for a level                                                                |
| `Weapon`        | a weapon: id, name, type, base damage and how it scales                                                        |
| `WeaponType` | the kinds of weapon (sword, dagger, catalyst, club, unarmed) |
| `ResourceGauge` | a second bar besides HP and AP (Gunther's Ink, or one for a future member) as a read-only view for the screens |
| `ap.ApPool`     | the AP of a member. It’s the only place that changes it                                                        |
| `ap.ApRules`    | the numbers of AP (maximum, gains)                                                                             |
| `ink.InkPool`   | the Ink of Gunther. It’s the only place that changes it--same as `ApPool`                                      |
| `ink.InkRules`  | the numbers of Ink                                                                                             |

### `combat.skills`

| Class                                                          | Responsibility                                                                                                                                             |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Ability`                                                      | what a fighter can do: id, name, target type, whether it can be performed, and `perform`                                                                   |
| `AbstractAbility<USER>`                                        | template for every ability. `perform` always does the same steps in the same order (check, pay, apply), and a subclass writes only the cost and the effect |
| `CombatContext`                                                | what an ability may ask of the engine (resolve a hit or an attack, heal, set HP, announce). Abilities never calculate, wait or draw                        |
| `TargetType`                                                   | who an ability aims at, relative to its user (self, one or all enemies, one or all allies)                                                                 |
| `enemies.EnemyAbility`                                         | base of what an enemy can do. It is free of cost                                                                                                           |
| `enemies.EnemyAttack`                                          | a sequence of hits aimed at the targets                                                                                                                    |
| `enemies.EnemyHeal`                                            | restores a fraction of the max HP of a target                                                                                                              |
| `party.PartyAbility<USER>`                                     | base of the abilities of the party. They cost AP, and the type parameter fixes the kind of member that can use them                                        |
| `party.BasicAttack`                                            | the free attack                                                                                                                                            |
| `party.PartyAbilityCatalog`                                    | turns an ability id (from `members.xml` or a save) into the ability, made for the member who learns it                                                     |
| `party.gunther.CutsForInk`, `StasigraphicFury`, `ThirstForInk` | Gunther's skills                                                                                                                                           |

### `combat.damage`

| Class | Responsibility |
|---|---|
| `DamageCalculator` | calculates the damage of one strike (power, critical hit, defense). It does not apply it, and its random source is injected |
| `DamageSpec` | describes one strike: the attacker, the target, the weight and the bonus |
| `DamageResult` | what the calculator decided: the amount and whether it was a critical hit |
| `DamageRules` | the numbers of damage (the defense curve and the critical hit chance and cap) |
| `Scaling`, `ScalingGrade`, `ScalingStat` | how a weapon draws power from stats: which stat, and with which grade |
| `StrikeWeight` | how hard one strike of a combo hits (light, normal, heavy, extreme) |

### `combat.reaction`

| Class | Responsibility |
|---|---|
| `Hit` | one strike of an attack: its wind-up time, the reactions it accepts and its weight |
| `ReactionOptions` | which reactions a hit accepts |
| `ReactionType` | what the player did (parry, dodge or nothing) |
| `ReactionInput` | one key of the player with the moment it was pressed |
| `ReactionQuality` | perfect, good or miss |
| `ReactionOutcome` | the result of one reaction |
| `ReactionWindows` | how long the player has to react (parry and dodge) |
| `ReactionResolver` | judges a reaction against the windows. Pure logic, with no clock and no UI |

## The battle

```mermaid
classDiagram
    CombatContext <|.. BattleContext
    BattleContext <|-- LiveBattleContext
    Battle --> LiveBattleContext
    Battle --> TurnManager
    Battle --> EnemyBehavior
    Battle --> BattleRewards
    BattleRewards <|.. XpRewards
    EnemyBehavior <|.. FirstUsableAbility
    EnemyBehavior <|.. RotationBehavior
    EnemyBehavior <|.. WeightedBehavior
    EnemyBehavior <|.. PhasedBehavior
    EnemyBehavior <|.. PerEnemyBehavior
    LiveBattleContext --> BattleClock
    class CombatContext
    <<interface>> CombatContext
    class EnemyBehavior
    <<interface>> EnemyBehavior
    class BattleRewards
    <<interface>> BattleRewards
```

### `combat.battle`

| Class                | Responsibility                                                                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Battle`             | the state machine of a fight, driven by whoever shows it: `start`, `update(deltaMs)`, `perform`, `react`, `drainEvents`. It never waits                  |
| `BattlePhase`        | where the battle is (not started, waiting for the player, playing, over)                                                                                 |
| `BattleOutcome`      | ongoing, victory or defeat                                                                                                                               |
| `BattleEvent`        | what happened, told to the UI as records (turn started, attack started, hit resolved, countered, healed, defeated, announced, battle ended)              |
| `BattleClock`        | the time of the battle, moved forward by the UI. The domain never reads the system time                                                                  |
| `BattleRules`        | the rules of the battle: the weight of a counter, the pause after an action and how long an announcement stays                                           |
| `BattleContext`      | the instant engine. It resolves attacks and applies the damage at once, asking a `ReactionSource` for the reactions. Used by tests and unattended fights |
| `LiveBattleContext`  | the real-time engine: an enemy attack is scheduled on the clock, keys arrive with `react`, each hit is judged when its window closes                     |
| `ReactionSource`     | where the reactions come from (the interface the instant engine uses)                                                                                    |
| `TurnManager`        | rounds and turns: who acts next and when the battle is over                                                                                              |
| `TurnOrder`          | sorts the fighters by agility, then luck                                                                                                                 |
| `EnemyAction`        | what an enemy decided: an ability and its targets                                                                                                        |
| `FirstUsableAbility` | the first ability the enemy can use--this is the simpliest behavior                                                                                      |
| `BattleRewards`      | what is given after a victory. An interface, so the rules can change                                                                                     |
| `XpRewards`          | splits the XP among the party and brings the fallen back with 1 HP                                                                                       |
| `XpRules`            | the XP split (the share of the fallen)                                                                                                                   |

### `combat.battle.behaviors`

| Class              | Responsibility                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------- |
| `EnemyBehavior`    | how an enemy chooses what to do on its turn                                               |
| `EnemyTargeting`   | what every behavior needs once it has chosen an ability (can it be used now, and on whom) |
| `RotationBehavior` | the abilities one after the other, by id, and then again                                  |
| `WeightedBehavior` | a random choice with weights, with an injected random source                              |
| `PhasedBehavior`   | changes behavior when the health goes under a fraction (a boss)                           |
| `PerEnemyBehavior` | gives each enemy of a battle its own behavior                                             |

# `game`: the game around the fights

```mermaid
classDiagram
    GameSession --> GameFlow
    GameSession --> SaveService
    GameSession --> AutoSave
    GameFlow --> Story
    GameFlow --> Party
    GameFlow --> GameSnapshot
    Story --> StoryNode
    StoryNode --> StoryStep
    StoryStep <|.. DialogueStep
    StoryStep <|.. BattleStep
    StoryStep <|.. TrekStep
    StoryStep <|.. EndStep
    StoryStep <|.. RewardStep
    StoryStep <|.. DefeatStep
    GameData --> StoryLoader
    GameData --> MemberCatalog
    GameData --> EncounterCatalog
    GameData --> WeaponCatalog
    class StoryStep
    <<sealed>> StoryStep
```

### `game`

| Class                    | Responsibility                                                                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `GameFlow`               | knows where the player is in the story and what comes next. The UI asks `current()` and reports `complete(outcome)`. It also handles retries, safe points and restoring                                |
| `Story`                  | the steps in order, each one with its id. It must end with an end step                                                                                                                                 |
| `StoryNode`              | a step with its id. The id is what saves remember                                                                                                                                                      |
| `StoryStep`              | what the player is doing now, as a sealed interface with these kinds: `DialogueStep`, `BattleStep`, `TrekStep`, `EndStep`, plus `RewardStep` and `DefeatStep` that the game itself puts after a battle |
| `StepOutcome`            | how a step ended (finished, walked, battle won with its XP, battle lost, retry, go back)                                                                                                               |
| `DialogueLine`           | one line of a dialogue: speaker and text. A line with no speaker is narration                                                                                                                          |
| `Trek`                   | a walk through a place. How far the player is and what happens at each step                                                                                                                            |
| `Encounter`              | a fight waiting to happen. Every `spawn()` makes new enemies at full health                                                                                                                            |
| `EncounterSetup`         | everything the UI needs to build a battle: the enemies, their behavior and the area                                                                                                                    |
| `PendingBattle`          | a battle that has begun and isn't closed yet, with the state of the party from before it                                                                                                               |
| `Reward`, `MemberReward` | what the party got from a battle: XP, level and points per member                                                                                                                                      |
| `Party`                  | the members in order. It lives as long as the game                                                                                                                                                     |
| `MemberState`            | everything that makes a member different from the start: level, XP, HP, points, weapon and abilities. A new game, a retry and a load all rebuild members from it                                       |
| `GameSnapshot`           | the game at a safe point: the step, the progress in a trek and the state of every member                                                                                                               |
| `GameSession`            | the game in progress: new game, load, autosave and what happens when a save or a load fails                                                                                                            |
| `BattleFactory`          | the one place where a battle is put together with the rules of the game                                                                                                                                |

### `game.data`

| Class                                 | Responsibility                                                                          |
| ------------------------------------- | --------------------------------------------------------------------------------------- |
| `GameData`                            | loads all the content files in the order they depend on each other                      |
| `XmlSupport`                          | reads an XML file: validates it against its schema and refuses DOCTYPEs                 |
| `GameDataException`                   | a data file that can't be read, with the file and the line when known                   |
| `WeaponCatalog`, `WeaponReader`       | the weapons by id, and the reading of one `<weapon>` element (shared with the enemies)  |
| `MemberCatalog`, `MemberDefinition`   | the party members. It’s their data from `members.xml` and the code that builds each one |
| `EncounterCatalog`, `EnemyDefinition` | the enemies and the encounters of `enemies.xml`, and what the XML says about one enemy  |
| `StoryLoader`                         | reads `story.xml` into a `Story`                                                        |
| `SaveService`                         | writes and reads the save file (XML), validated by `save.xsd`                           |
| `SaveFiles`                           | where the saves are kept (a folder of the player)                                       |
| `AutoSave`                            | listens to the safe points of `GameFlow` and writes each one                            |

# `ui`: presenters, and the JavaFX screens

The presenters in `ui` and its sub-packages contain the logic of each screen and have no JavaFX.

| Class                                                             | Responsibility                                                                                                           |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `BattlePresenter`                                                 | what a battle screen shows and what the player can do, as a coordinator of the classes below. Implements `BattleChoices` |
| `BattleChoices`                                                   | the small interface for the menus: can the player choose now, which abilities and targets                                |
| `ChoiceMenu`                                                      | the choice of ability and target                                                                                         |
| `ReactionInput`                                                   | the keys during an enemy attack, with the lockout                                                                        |
| `InputLockout`                                                    | the penalty window for pressing keys at random                                                                           |
| `EventTimeline`                                                   | keeps the events the domain stamped in the future and releases each one when its moment comes                            |
| `ReactionCues`, `Cue`                                             | where the reaction windows of the next hit are, for drawing a timing bar                                                 |
| `BattleLog`                                                       | the text of what happened                                                                                                |
| `FighterView`                                                     | one fighter as the screen sees it. Its HP bar follows what has been shown                                                |
| `BattlePresenterFactory`                                          | makes the battle with the rules of the game and the presenter around it                                                  |
| `DemoBattles`                                                     | small fights to try the battle in a window                                                                               |
| `StepHandlers<R>`                                                 | the table that chooses what to do for each kind of story step                                                            |
| `menu.MainMenuPresenter`                                          | the title screen and the menu: new game, load, quit and their confirmations                                              |
| `dialogue.DialoguePresenter`                                      | the progress of a dialogue                                                                                               |
| `reward.RewardPresenter`                                          | what the reward screen shows                                                                                             |
| `defeat.DefeatPresenter`                                          | the defeat question                                                                                                      |
| `question.QuestionPrompt`, `QuestionView`, `Choice`               | a yes/no question and what it shows                                                                                      |
| `console.ConsoleBattle`, `ConsoleBattleLoop`, `ConsoleBattleMain` | a battle played in the console                                                                                           |

### `ui.fx`: JavaFX only

| Class                                                                              | Responsibility                                                                                                                         |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `GameApp`, `BattleApp`                                                             | open the window for the game, or for a single battle                                                                                   |
| `GameShell`                                                                        | what the player does in the window: menu, new game, loading, showing the screen of the current step                                    |
| `StepScreens`                                                                      | which screen goes with each kind of step                                                                                               |
| `StepContext`                                                                      | what the screen of a step can ask of the game around it                                                                                |
| `SceneHost`                                                                        | the window. It shows one `GameScreen` at a time with a fade and keeps a fixed 16:9 canvas scaled to the window                         |
| `GameScreen`                                                                       | a full screen of the game: it draws what its presenter says and tells it what the player does                                          |
| `MainMenuScreen`, `DialogueScreen`, `RewardScreen`, `DefeatScreen`, `BattleScreen` | the screens                                                                                                                            |
| `QuestionPopup`                                                                    | the question box shared by the screens                                                                                                 |
| `BattleLayout`                                                                     | where the parts of the battle screen go                                                                                                |
| `BattleLoop`                                                                       | the frames of a battle: gives the time that passed to the presenter and asks for a draw                                                |
| `BattleKeys`                                                                       | the keyboard of the battle                                                                                                             |
| `BattleMenu`                                                                       | the menu next to Gunther (attack, abilities, items)                                                                                    |
| `TargetSelection`                                                                  | the selection of the target on the battlefield (A and D to move, Enter to confirm)                                                     |
| `BattleAnimator`                                                                   | turns events into what the player sees: cuts, damage numbers, shakes                                                                   |
| `BattleOverlay`                                                                    | the announcement text and the VICTORY / DEFEAT banner                                                                                  |
| `BattleBackground`, `EnemyFormation`, `FighterCard`, `PartyPanel`                  | the background, the formation of enemies, a fighter on the field and the party's HUD                                                   |
| `BattleExit`, `BattleEnding`, `EndOfBattle`, `BattleRetry`                         | how a battle leaves the screen: the exit, what the ending can show, the pause at the end and the retry question of a standalone battle |
| `TimingBar`                                                                        | the bar that shows the timing of the next reaction                                                                                     |
| `SlashEffect`                                                                      | the cut of an attack on the battle clock                                                                                               |
| `MemberRewardPanel`, `GoldFrame`, `RpgButtons`, `GameStyle`                        | the reward panel, the gold frame, the buttons and the look in `battle.css`                                                             |
| `SpriteArt`, `SpriteSheet`, `AnimatedSprite`, `Silhouette`                         | the pictures: where they are looked for, a strip of frames, the animated character, and a placeholder for characters with no art yet   |
# `Main`

`Main` starts `GameApp`, or `BattleApp` if the argument `--battle` is given