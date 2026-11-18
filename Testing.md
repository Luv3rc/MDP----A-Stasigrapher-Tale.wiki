The project uses JUnit 5 and has more than 700 tests. This is where I leaned on AI the most, because writing that many by hand isn’t realistic. It helped me generate tests for all kinds of cases, but it didn’t write the game code or tell me where the bugs were. I read every test it gave me to understand what it was checking and how. The test folders mirror the packages of the code, and `./gradlew test` runs all of them (`./gradlew build` runs them too)

# How the tests are possible

The domain has no clock, no randomness and no window of its own, so the tests control everything:

- **Time** is a `BattleClock` that the test moves by hand.
- **Random numbers** are injected, so critical hits, weighted behaviors and ambushes are deterministic.
- **`FakeCombatContext`** applies damage at once and never crits, so an ability is tested alone.
- **`TestCombat` and `TestMembers`** build fighters and members for the tests.

# What is tested

| Area | Tests |
|---|---|
| Fighters, stats, levels, AP and Ink | `FighterTest`, `PartyMemberTest`, `GuntherTest`, `PartyMemberStatPointsTest`, `StatPointsTest`, `StatRulesTest`, `ApPoolTest`, `InkPoolTest`, `WeaponTest` |
| Abilities | `AbilityTest`, `AbilityIdsTest`, `GuntherAbilitiesTest`, `EnemyAbilitiesTest`, `PartyAbilityCatalogTest` |
| Damage | `DamageCalculatorTest`, `DamageRulesTest`, `DamageSpecTest`, `ScalingTest` and others |
| Reactions | `ReactionResolverTest`, `ReactionWindowsTest`, `HitTest`, `ReactionOutcomeTest`, `ReactionOptionsTest` |
| The battle | `BattleTest`, `BattleContextTest`, `LiveBattleContextTest`, `TurnManagerTest`, `TurnOrderTest`, `BattleClockTest`, `XpRewardsTest`, `XpRulesTest` |
| Enemy behaviors | `RotationBehaviorTest`, `WeightedBehaviorTest`, `PhasedBehaviorTest`, `PerEnemyBehaviorTest`, `BattlePatternsTest`, `FirstUsableAbilityTest` |
| The story and the flow | `GameFlowTest`, `GameFlowPartyTest`, `StoryTest`, `StoryStepTest`, `TrekTest`, `RewardTest`, `PartyTest`, `MemberStateTest`, `GameSnapshotTest` |
| Content files | `WeaponCatalogTest`, `MemberCatalogTest`, `EncounterCatalogTest`, `StoryLoaderTest`, tested with valid and with broken XML |
| The whole story | `GameDataTest` plays the story from the start to the end with no ambushes, with an ambush at every step and with real random numbers, and checks that every encounter of the story exists |
| Saves | `SaveServiceTest`, `SaveFilesTest`, `AutoSaveTest` (including writes that fail), `GameSessionTest` |
| Screen logic | `BattlePresenterTest`, `BattleLogTest`, `ReactionCuesTest`, `BattlePresenterFactoryTest`, `DemoBattlesTest`, `MainMenuPresenterTest`, `DialoguePresenterTest`, `RewardPresenterTest`, `DefeatPresenterTest`, `QuestionPromptTest`, `QuestionViewTest` |
| Registry of screens | `StepHandlersTest`: each kind of step gets its handler, a missing or repeated handler is an error, `requireAll()` names the missing kinds, and the number of kinds of step is the expected one |
| The factory | `BattleFactoryTest` |

# What is not tested automatically

The JavaFX classes in `ui.fx` have no automated tests. They hold no game logic, and I checked them by playing. This is the reason their logic lives in the presenters.

# Where the game numbers are fixed

`ReactionWindowsTest` is the test that knows the real values of the reaction windows. The other tests create their own windows, so tuning the game doesn't break them