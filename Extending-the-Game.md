Each recipe here covers one way to add something new to the game, and says which files you need to change. If something can only be done in code and not through the XML, the recipe says so.

| I want to add...                                                        | Touch                                                            |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [a weapon](#a-new-weapon)                                               | `weapons.xml`                                                    |
| [an enemy, an attack or an encounter](#a-new-enemy-attack-or-encounter) | `enemies.xml`                                                    |
| [a skill for the party](#a-new-skill-for-a-party-member)                | one class, `PartyAbilityCatalog`, `members.xml`                  |
| [a party member](#a-new-party-member)                                   | one class, `MemberCatalog`, `members.xml`                        |
| [an enemy behavior](#a-new-enemy-behavior)                              | one class (and `EnemyDefinition` to use it from XML)             |
| [a kind of story step](#a-new-kind-of-story-step)                       | the model, `StoryLoader`, `story.xsd`, `GameFlow`, `StepScreens` |
| [another reward rule](#another-reward-rule)                             | one class, `BattleFactory`                                       |
| [other numbers of the game](#changing-the-numbers)                      | the `Rules` records                                              |
| [a new front-end](#a-new-front-end)                                     | the drawing and the input                                        |
| [pictures](#pictures-for-a-character-or-an-area)                        | `src/main/resources/sprites`                                     |

# A new weapon

1. Add a `<weapon>` element to `weapons.xml` with a new id, a name, a type, the base damage and its scaling.
2. A member can use it if his weapon types allow its `type`. A new *type* of weapon needs a value in the `WeaponType` enum and in the enumeration of `weapons.xsd`.
3. To give it to a member at the start, write its id in the `<weapon ref>` of the member in `members.xml`. A save keeps the weapon by id.

# A new enemy, attack or encounter

Everything is in `enemies.xml`:

1. Add an `<enemy>` with id, name, level, XP, stats, a weapon and its abilities. An attack is a list of `<hit>` elements: how long each takes to land, the reactions it accepts and its weight.
2. For a pattern, add a `<pattern>` with a `<rotation>` of `<use ability="...">` (ids of its abilities) and, for a boss, `<below hp="0.4">` phases.
3. Add an `<encounter>` that lists the enemies and an `area`.
4. Use the encounter in `story.xml`, in a `<battle encounter="...">` or in the list of a `<trek>`.

The loaders will check the references when the game starts

# A new skill for a party member

1. Write a class that extends `PartyAbility<USER>`, where `USER` is the kind of member who can use it. It gives its AP cost and writes the effect. For example `CutsForInk` looks like this:

   ```java
   public class CutsForInk extends PartyAbility<Gunther>
   {
       public static final String ID = "cuts-for-ink";
       // ...
       public CutsForInk(Gunther user) { super(user, ID, NAME, DESCRIPTION, TARGET_TYPE); }

       @Override
       public int getApCost() { return AP_COST; }

       @Override
       protected void applyEffect(List<Fighter> targets, CombatContext context)
       {
           // for each Hit: context.resolveHit(user, target, hit) ...
       }
   }
   ```

   `AbstractAbility.perform` already checks that it can be performed, pays the cost and then calls `applyEffect`, so the skill can't forget to pay. A requirement besides AP (like the Ink of *Stasigraphic Fury*) goes in `meetsRequirements()`.
2. Register it in `PartyAbilityCatalog.standard()` with its id, the class of member it is for and a constructor: `.register(MySkill.ID, Gunther.class, MySkill::new)`.
3. Add `<learn ref="my-skill"/>` to the member in `members.xml`.
4. If you want to test it, add a test next to the others in `combat/skills`. `FakeCombatContext` lets you run an ability on its own.

Because `PartyAbility<USER>` is bound to its user, giving an Ink skill to a member without Ink doesn't compile, and giving it through the XML is refused when the catalog loads

## A new party member

1. Write a class that extends `PartyMember` (look at `Gunther`). If he has a second resource, he gives it as `getExtraGauge()` and the party screens will show it without changes.
2. Add a builder for his id in `MemberCatalog.standardBuilders`.
3. Add a `<member>` to `members.xml` with his rules, starting points, AP, weapon and abilities, and add his id to `startingParty` if he starts with the party.
4. Register his abilities in `PartyAbilityCatalog` (step 2 of the skill recipe).
5. His pictures go in `sprites/characters` (see below).

## A new enemy behavior

1. Implement `EnemyBehavior`: `choose(self, allies, foes)` returns an `EnemyAction` (an ability and its targets). `EnemyTargeting` helps with "can it be used now, and on whom".
2. To use it in a battle built in code, give it to the `Battle` constructor.
3. XML can only describe a rotation and its phases for now. To write a new behavior in `enemies.xml`, add the element to `enemies.xsd` and teach `EnemyDefinition` to build it.

## A new kind of story step

This is the recipe with the most files, because a step touches the model, the XML, the flow and the screen:

1. Add a record to `StoryStep` and override the methods that describe it (`isSafePoint`, `startingBattle`, ...). Because `StoryStep` is sealed, the compiler points at the exhaustive `switch` that must handle it (the one in `GameFlow`).
2. In `StoryLoader`, add a `case` for its XML element, and add the element to `story.xsd`.
3. In `GameFlow.complete`, add the `case` that says what each outcome does for this step. If it ends in a way the other steps don't (a new outcome), add a record to `StepOutcome`.
4. Write the screen and its presenter (see `DialogueScreen` and `DialoguePresenter`), and register it with **one line** in `StepScreens.screens()`:

   ```java
   .on(CampfireStep.class, step -> campfire(step, context))
   ```

   The shell, the session and the other screens do not change.
5. If the step is a safe point, saves work with no changes: they store its id.

`StepHandlers.requireAll()` runs when the program starts, so a step with no screen stops the game right there with a message that lists the missing kinds, and a test checks how many kinds of step the model has.

## Another reward rule

`Battle` asks a `BattleRewards` for what to give after a victory. Write a class that implements it, and pass it to the `Battle` constructor from `BattleFactory.create`. `XpRewards` is the example.

## Changing the numbers

The numbers of the game are in small immutable records, with `defaults()` as the standard values:

| Record | What it holds |
|---|---|
| `ReactionWindows` | the parry and dodge windows |
| `BattleRules` | the weight of a counter, the pause between actions, how long an announcement stays |
| `ApRules`, `InkRules` | the AP and Ink numbers |
| `DamageRules` | the defense curve and the critical hit chance |
| `XpRules` | the share of the fallen |
| `StatRules`, `LevelRules` | how points become stats, and the XP of a level |

`BattleFactory` holds the ones of a battle, so the difficulty is changed there. An easier game would be a different `ReactionWindows` given to the engine.

## A new front-end

1. Load the content with `GameData.bundled()` and create a `GameSession` (new game or load). Its `GameFlow` gives the current step with `current()` and takes the result with `complete(outcome)`.
2. For each kind of step, show something and report how it ended. The presenters (`DialoguePresenter`, `MainMenuPresenter`, `RewardPresenter`, `DefeatPresenter`, `QuestionPrompt`) hold the logic of those screens.
3. For a battle, make a presenter with `BattlePresenterFactory`. Each frame the front-end calls `advance(deltaMs)` and draws what comes out, and it forwards the player's keys with `chooseAbility`, `chooseTarget`, `cancel` and `press`.
4. Draw. Everything the screen needs to show (HP bars, AP, Ink, the log, the timing cue) is a getter of the presenter.

`ui.console` is a second front-end that already does this for a single fight, and `ui.fx` is the JavaFX one. A mobile or web front-end would replace `ui.fx` and keep everything else. The place of the save file comes from `SaveFiles`, and `GameSession` takes the path, so a platform can choose another folder.

## Pictures for a character or an area

Pictures are looked up in `src/main/resources/sprites/`: one folder per character in `sprites/characters` (`idle.png`, `attack.png`, `hit.png`, ...) and one image per area in `sprites/backgrounds`. A picture that doesn't exist is not an error. The game shows a plain silhouette or no background, so art can be added one picture at a time. The `art` attribute of an enemy picks the folder when it differs from the name shown