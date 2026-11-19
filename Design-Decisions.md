# Abilities say what, the engine decides how

**Problem.** Skills are many and they change a lot during balancing, and each one has to pay its cost, check its requirements and hit things. If every skill did that by itself, one forgotten step would be a bug.

**Solution.**
- `AbstractAbility.perform` is a *template method*: it always checks that the ability can be performed, validates the targets, pays and then calls `applyEffect`. A subclass writes only its cost and its effect, so no skill can forget to pay or pay in the wrong order. An ability that is refused costs nothing.
- An ability never calculates damage or waits. It asks a `CombatContext` ("resolve this hit"). The engine decides the rest.
- `PartyAbility<USER>` is generic on the kind of member who can use it, so giving Gunther's Ink skills to a member without Ink doesn't compile.
- The engine reaches fighters through *hooks* on `Fighter` (`onTurnStart`, `onBasicAttackLanded`, `onPerfectParry`, `onBattleStart`). The engine calls them on everyone, and only the classes that care override them (`PartyMember` for AP, `Gunther` for Ink).
- Enemy attacks are data, not classes: a "Double stab" and a boss's "Attack of the Ages" are two `EnemyAttack` objects built from XML

# Time and randomness

**Problem.** A game with reactions in real time needs a clock, and it needs random numbers for crits and enemy choices. If the rules read the system time or roll the dice themselves, a battle can't be repeated or predicted.

**Solution.**
* The domain never reads the system time. A `BattleClock` is moved by whoever shows the battle, once per frame, so a battle plays out the same at any frame rate.
* Random sources are injected (`DamageCalculator`, `WeightedBehavior`, treks), so critical hits, enemy choices and ambushes come from a generator that someone passes in.
* There are two engines with the same interface. `BattleContext` asks a `ReactionSource` and answers at once, for fights with no one watching. `LiveBattleContext` schedules attacks on the clock and receives the keys while time passes. Abilities don't know which one they run on.

# Reaction timing

**Problem.** Parrying has to feel fair and learnable, while the engine stays independent of any screen.

**Solution.**
- An attack is a list of `Hit` records with a wind-up, the reactions it accepts and a weight.
- The reaction windows are **global**, in one `ReactionWindows` record, and not written in each hit. The player learns one rhythm that works against every enemy, the enemy data only says how long each hit takes, there is one place to tune after playtesting, and an easier mode is a different record given to the engine.
- A window is asymmetric: most of it is *before* the impact and a small part *after*, so the player is rewarded for reacting early and forgiven for being a bit late.
- A parry is perfect or a miss. A dodge has a bigger window and can be good or perfect, but only a perfect parry gives AP and can lead to a counter. The counter happens only if every hit of the attack was parried, so dodging breaks the chain, and the player chooses between the safe and the risky option.
- A hit that doesn't accept the key you pressed is a miss even with perfect timing. This is what makes parry-only hits real parry checks.
- `ReactionResolver` is pure logic with the windows injected. The engine never measures time itself: the UI reports each key with the clock, and a hit is judged when its window closes.
- Keys that count for nothing during an enemy attack lock the keyboard for a short moment (`InputLockout`), so mashing doesn't work.
- **Group attacks.** An attack on several targets is one attack with the hits as the outer loop and the targets inside. All the targets receive each hit at the same moment and a single reaction counts for everyone. This avoids time paradoxes, for example a dead attacker still hitting.
- **Resolve now, replay later.** For the player's own strikes nobody reacts, so the engine resolves them at once and stamps the events in the future. The UI replays them on the clock. This keeps the domain simple and deterministic, with no threads.

# The battle as a state machine that the UI drives

**Problem.** The battle has to work with any front-end and never block.

**Solution.** `Battle` is a state machine with phases (not started, waiting for the player, playing, over). The UI calls `start()`, `update(deltaMs)`, `perform(...)` and `react(...)` and reads what happened as a queue of `BattleEvent` records. `Battle` never waits or sleeps and doesn't know who is looking. This is an observer-like arrangement: the domain reports, the UI reacts, and the domain knows nobody.

# Enemy behavior

**Problem.** What an enemy *can* do and what it *chooses* to do are different things, and bosses change as they get hurt.

**Solution.** `EnemyBehavior` is a *strategy*: `choose(self, allies, foes)` returns an action. There are a few small implementations (first usable ability, rotation, weighted random, phased by health, one per enemy) that can be combined. The abilities belong to the enemy, the pattern belongs to the encounter. A pattern refers to abilities by id.

# Content in XML, ids and names

**Problem.** Weapons, enemies, members and the story change often, and they are content, not logic.

**Solution.**
- Everything is in XML files with an XSD each. `XmlSupport` validates first, and the loaders check references. A mistake stops the game at start-up with a message that says where, and never in the middle of a fight.
- Every ability, weapon, member, enemy, encounter and story step has an **id** that never changes and, where it makes sense, a **name** for the player. Saves, files and patterns only use ids, so text can change or be translated freely.
- An **encounter is a recipe** (`spawn()` makes new enemies with a fresh pattern), so retries and random ambushes always get new enemies.
- A **member is data plus code**: numbers and starting equipment in `members.xml`, who he is (his class, his Ink, his abilities) in code picked by id. The catalog builds every member once when it loads, so a missing class or an ability he can't use is found immediately.
- The catalogs (`WeaponCatalog`, `MemberCatalog`, `EncounterCatalog`, `PartyAbilityCatalog`) all do the same job: they turn an id from a file or a save into an object and fail loudly on an unknown id.

# Stats as points

A member keeps the **points** he put in each stat, and a `StatRules` record turns them into the stats the battle uses. A level gives points and the player decides where they go. Stats stay simple (`strength` is its points), the rules are data per member, and a save only needs to store the points.

# Story flow and saves

**Problem.** The story has to move on, handle defeats and be saved without the screens knowing how.

**Solution.**
- `GameFlow` knows where the player is and nothing about windows. The UI does two things: `current()` and `complete(outcome)`. An outcome that doesn't fit the current step is refused and nothing changes.
- `StoryStep` and `StepOutcome` are *sealed* interfaces implemented by records, so the compiler knows every kind. `GameFlow.complete` has an exhaustive `switch` on the step.
- The reward and the defeat are real steps created by `GameFlow`, so the UI shows their own screens and there is no hidden logic inside the battle screen.
- **Safe points and snapshots.** Dialogues and the steps of a trek are safe points. `GameFlow` remembers them as a `GameSnapshot`, and the autosave is a listener. `MemberState` holds everything that makes a member different from the start, so a new game, a retry and a load do the same thing: rebuild from a state (similar to the memento pattern).
- **Loading** checks everything first and changes the game only at the end, so a wrong save never leaves the game half loaded.
- **Saving** writes to a temporary file and moves it over the real one, so a crash never destroys the previous save. The file has a version, and one with another version is refused with a clear message. A failing autosave doesn't stop the game.

# Rewards behind an interface

`Battle` doesn't split XP by itself. It asks a `BattleRewards`, and `XpRewards` is the implementation the game uses. Changing how rewards work means a new class given to the `Battle`, with no change to the battle.

# The user interface

**Problem.** Screen logic is hard to test if it lives inside JavaFX classes, and a window that does everything is hard to change.

**Solution.**
- Every screen has a **presenter** in plain Java that holds its logic. The JavaFX class draws what the presenter says and tells it what the player does.
- `BattlePresenter` is a coordinator. The menu choice (`ChoiceMenu`), the keys and lockout (`ReactionInput`), the events in the future (`EventTimeline`), the text (`BattleLog`), the timing cue (`ReactionCues`) and what the screen shows of a fighter (`FighterView`) are separate classes. `BattleScreen` is built in the same way from `BattleLayout`, `BattleLoop`, `BattleKeys`, `BattleMenu`, `BattleAnimator` and others.
- The window is split by job: `GameApp` opens it, `GameShell` handles what the player does, `GameSession` holds the game in progress, `StepScreens` says which screen goes with each step and `StepContext` is the small interface that screens use to talk to the game.
- **Registry instead of a `switch`.** Choosing the screen of each step is a table (`StepHandlers`) filled with one line per step in `StepScreens`. A new kind of step is a new screen and one line, and nothing else in the UI changes. A table can't be checked by the compiler, so three other checks cover a step with no screen: `StepHandlers.requireAll()` runs when the program starts and lists the missing kinds, a test counts the kinds of step in the model, and `GameFlow` has its own exhaustive `switch`

# Patterns at a glance

| Pattern | Where |
|---|---|
| Template method | `AbstractAbility.perform` |
| Hooks | `Fighter` and its subclasses |
| Strategy | `EnemyBehavior`, `ReactionSource`, `BattleRewards` |
| State machine | `Battle` and its phases |
| Observer-like events | the `BattleEvent` queue, the safe point listeners (`AutoSave`) |
| Factory / recipe | `Encounter.spawn()`, `BattleFactory`, `BattlePresenterFactory` |
| Catalog (lookup by id) | the four catalogs |
| Registry | `StepHandlers`, `PartyAbilityCatalog`, the member builders |
| Immutable value objects | records with validation (`Hit`, `ReactionWindows`, `StatPoints`, `XpRules`...) |
| Memento-like state | `MemberState`, `GameSnapshot` |
| Sealed types and pattern matching | `StoryStep`, `StepOutcome`, `BattleEvent` |
| Dependency injection by constructor | random sources, rules records, the clock, the save path |
| Presenter | every `*Presenter` in `ui` |

# SOLID

- **Single responsibility.** `ApPool` and `InkPool` are the only classes that change AP and Ink. `DamageCalculator` calculates and the engine applies. `Battle` runs the turns and `BattleRewards` gives the rewards. `BattlePresenter`, `BattleScreen` and the application are split by job as described above.
- **Open/closed.** Adding a skill, an enemy, a weapon, a behavior, a reward rule or a kind of step is adding a class, a line in a registry or an XML element. The recipes are in [Extending the Game](Extending-the-Game).
- **Liskov substitution.** Any `Fighter` can take part in a `Battle`, and any `CombatContext` (instant, live or the fake of the tests) can be given to an ability. A fighter without a second gauge answers "none" and the screens handle it.
- **Interface segregation.** The interfaces are small and made for one use: `GameScreen`, `BattleChoices`, `ReactionSource`, `BattleExit`, `StepContext`, `BattleRewards`.
- **Dependency inversion.** The domain depends on abstractions it defines itself (`ReactionSource`, `EnemyBehavior`, `BattleRewards`, `CombatContext`) and never on the UI. Dependencies go `ui → game → combat`. The screens of the steps depend on `StepContext`, not on the shell that implements it.

# Trade-offs I accepted

- **`Fighter` exposes the AP gauge, the extra gauge and the level**, with empty or default answers for fighters that don't have them. It lets the UI show any fighter without checking its class, and the base class knows a little about what its subclasses have.
- **`CombatContext` is one interface for every ability.** Each ability uses only a few of its methods
- **`StoryStep` has several default methods** (`isSafePoint`, `startingBattle`, ...) and each one matters for one or two kinds of step. They keep `GameFlow` free of type checks.
- **`SaveService` is static** and handles both writing and reading of the XML plus the replacement of the file. It is small, so I left it as it is
- **`BattleFactory` holds the rules in constants.** The rules are in one place but are not configurable while the game runs.
- **`GameFlow.complete` has a `switch` over the kinds of step.** A new kind needs a `case` there. I kept it because the compiler checks it