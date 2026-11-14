# Three layers, one direction
```mermaid
flowchart LR
    UI["ui<br/>presenters + JavaFX (ui.fx)"] --> GAME["game<br/>story, flow, saves, XML"]
    GAME --> COMBAT["combat<br/>actors, skills, damage, reactions, battle"]
    UI --> COMBAT
```

| Package | What it holds | Knows about |
|---|---|---|
| `combat` | Fighters, stats, abilities, damage, reactions, turns, the battle itself | nothing else |
| `game` | The story, `GameFlow`, the party, rewards, saves, the XML loaders | `combat` |
| `ui` | Presenters and `StepHandlers` and, in `ui.fx`, the JavaFX application and screens | `game`, `combat` |

Two rules hold in the whole code base:
1. **`combat` never imports `game` or `ui`**, and `game` never imports `ui`
2. **JavaFX appears only in `ui.fx`.** Every screen has a *presenter* without JavaFX that holds its logic

# `combat` in detail
| Sub-package | Contents |
|---|---|
| `actors` | `Fighter`, `Enemy`, `PartyMember`, `Gunther` |
| `mechanics` | `Stats`, `StatPoints`, `StatRules`, `LevelRules`, `Weapon`, AP (`ApPool`, `ApRules`) and Ink (`InkPool`, `InkRules`) |
| `damage` | `DamageCalculator`, `DamageRules`, `DamageSpec`, `Scaling`, `ScalingGrade`, `StrikeWeight` |
| `reaction` | `Hit`, `ReactionWindows`, `ReactionResolver`, `ReactionOptions`, `ReactionOutcome` |
| `skills` | `Ability`, `AbstractAbility`, `CombatContext`; `skills.party` (Gunther's skills, `PartyAbilityCatalog`); `skills.enemies` (`EnemyAttack`, `EnemyHeal`) |
| `battle` | `Battle`, `BattleContext`, `LiveBattleContext`, `BattleClock`, `TurnManager`, `TurnOrder`, `XpRules`, events, and `behaviors` (enemy patterns) |

# `game` in detail
| Part | Contents |
|---|---|
| Story | `Story`, `StoryStep` (dialogue, battle, trek, end, plus reward and defeat), `Trek`, `Encounter` |
| Flow | `GameFlow`, `StepOutcome`, `PendingBattle`, `Reward`, `MemberReward` |
| Session | `GameSession`: the game in progress (new game, load, autosave) |
| Party | `Party`, `MemberState`, `GameSnapshot` |
| `game.data` | XML loaders and catalogs (`GameData`, `WeaponCatalog`, `MemberCatalog`, `EncounterCatalog`, `StoryLoader`, `XmlSupport`), saves (`SaveService`, `AutoSave`, `SaveFiles`) |

Game content lives in `src/main/resources/game/` as XML (see **XML WIKI I HAVE TO DO!!**).

# The application in `ui.fx`
The application is split so that each job has its own class (see **UI WIKI--**):

| Class | Job | JavaFX |
|---|---|---|
| `GameApp` | opens the window and hands it to the shell | yes |
| `GameShell` | what the player does in the window: menu, new game, loading, showing the screen of the current step | yes |
| `StepScreens` | which screen shows each kind of step | yes |
| `StepContext` | what the screen of a step can ask of the game | yes |
| `GameSession` (in `game`) | the game in progress: new game, load, autosave | **no** |
| `StepHandlers` (in `ui`) | what to do for each kind of step | **no** |

# Entry points
`Main` starts `GameApp` (so the whole game). With `--battle` it starts `BattleApp`, a single battle used for demos and for trying balance changes. There is also a console version of the battle (`ui.console`) that was used to test the engine before any window existed, but it's pretty useless now
