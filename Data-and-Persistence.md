This page explains how the data of the game is organised and how persistence is guaranteed. All the code for it is in `game.data`, plus `GameSession`, `GameSnapshot` and `MemberState` in `game`.
# Three kinds of data

| Kind                                                              | Where it lives                                                   | Who reads or writes it                   |
| ----------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------- |
| **Content** (weapons, party members, enemies, the story)          | XML files in `src/main/resources/game/`, each with an XSD schema | read once at start-up by `GameData`      |
| **Progress** (where the player is, how the party is)              | one XML file, the autosave, in a folder of the player            | `SaveService`, `AutoSave`, `GameSession` |
| **State of the moment** (a battle in progress, the party objects) | memory only                                                      | `Battle`, `Party`, `GameFlow`            |

Content and progress never mix, so a save only holds ids and numbers, and the content files say what those ids mean

# Content in XML
Weapons, members, enemies and the story are content, and I wanted to change them without touching Java.

| File | Schema | What it describes |
|---|---|---|
| `weapons.xml` | `weapons.xsd` | the weapons |
| `members.xml` | `members.xsd` | the party members and who starts in the party |
| `enemies.xml` | `enemies.xsd` | the enemies, their attacks and patterns, and the encounters |
| `story.xml` | `story.xsd` | the sequence of story steps |
## How a file is read
`XmlSupport` validates the document against its schema first and refuses any DOCTYPE, so a file can't pull in external entities. A problem found by the schema is reported with the file and the line (`story.xml, line 12: ...`). The loaders then check what a schema can't say (like references to ids that must exist and combinations the game refuses). Everything ends in a `GameDataException`

`GameData.bundled()` reads the files in the order they depend on each other: weapons, then members (which need the weapons and the abilities of the code), then enemies and encounters, then the story (which needs the encounters). If one file is wrong the game stops at start-up with a message that says which, and never in the middle of a fight.
## Ids and names
Every ability, weapon, member, enemy, encounter and story step has an **id** (lowercase words joined by `-`, checked by `Ids`) and, where it makes sense, a **name** that the player reads. Saves, XML files and attack patterns only use ids, so a name can change or be translated without breaking anything.
## Weapons

```xml
<weapon id="thesmosia" name="Thesmosia" type="SWORD" damage="32"
        strengthGrade="NONE" extraStat="AGILITY" extraGrade="D"/>
```

`type` is one of SWORD, DAGGER, CATALYST, CLUB, UNARMED. `damage` is the base damage. `strengthGrade` says how much the weapon scales with strength, and `extraStat` with `extraGrade` add one more stat (they go together). An unknown weapon id is an error. The weapons of the enemies are written inside each enemy and read by the same `WeaponReader`.
## Party members
A member is made of two things. His numbers and starting equipment are data in `members.xml`: the rules for his stats, his starting level and points, his AP, his weapon and the abilities he learns (by id). Who he is, with his Ink (Gunther) and the way his abilities work, is code, picked by his id from the builders in `MemberCatalog.standardBuilders`.

`MemberCatalog` checks everything when it loads. A member without code, an unknown weapon or ability, a weapon he can't wield, an ability he learns twice, starting points over the cap, or a starting party with an unknown or repeated member all stop the game right there.

A `PartyMember` can't be told "you are level 3 now". Everything that makes him different from the start is a `MemberState` (level, XP, HP, points, unspent points, weapon id and ability ids), and he is rebuilt from it. A new game, a retry and a load all go through that same step.
## Enemies and encounters
`enemies.xml` has two lists: the **enemies** (what one kind of enemy is) and the **encounters** (which enemies fight together and where).

An enemy has an id, a name, a level, the XP it gives, absolute stats, a weapon and abilities. An `<attack>` is a list of `<hit>` elements with an optional announcement text, and a `<heal>` restores a fraction of max HP. An optional `art` name tells which pictures to use when they differ from the shown name (the tutorial assassin is shown as "???" and uses the pictures of `sariel`). An optional `<pattern>` has a `<rotation>` of abilities and `<below hp="...">` phases for when the health goes under that fraction. Without a pattern, an enemy uses the first ability it can.

```xml
<attack id="double-slash" name="Double Slash" target="ONE_ENEMY">
  <hit windUpMs="900" reaction="PARRY_OR_DODGE" weight="NORMAL"/>
  <hit windUpMs="600" reaction="PARRY_OR_DODGE" weight="LIGHT"/>
</attack>
```

An **encounter** is a recipe. `encounter.spawn()` makes new enemies at full health with the pattern that drives them, because a pattern remembers its turn and can't be shared between two fights. The same encounter can therefore be retried, or met twice in a trek. Each encounter has an `area` (`forest`, `arena`) that only decides the background.
## The story
`story.xml` is a list of steps with ids that never change: `<dialogue>`, `<battle>`, `<trek>` and `<end>`. The loader checks that ids are unique, that every encounter exists, that a trek that can meet something has encounters and a chance between 0 and 1, and that the story finishes with the end. See [Features](Features) for what each step does for the player.
# Progress: saves
## What a save contains
A save is a `GameSnapshot` written as XML: where the player is in the story and how every member of the party is.

```xml
<save version="2">
  <position step="forest" trekProgress="2"/>
  <party>
    <member id="gunther" level="2" xp="30" hp="150" unspentPoints="3" weapon="thesmosia">
      <points health="0" strength="2" defense="0" agility="1" luck="0"/>
      <abilities><learn ref="basic-attack"/><learn ref="cuts-for-ink"/></abilities>
    </member>
  </party>
</save>
```

The step, the weapon and the abilities are saved by id, so renaming a text or adding content doesn't break an old save. The format is described by `save.xsd`
## Safe points
`GameFlow` marks a moment as a **safe point** every time the player starts a dialogue or a step of a trek, and remembers it as a snapshot. A battle, a reward or a defeat is not a safe point, so a save never holds the middle of a fight. Anyone interested registers with `addSafePointListener`, and the autosave is one of them. *Go back* after a defeat restores the last safe point too.
## When it is saved and where
`GameSession` attaches an `AutoSave` to the game, and `AutoSave` writes the file every time a safe point is reached. There is one slot, `autosave.xml`, in a folder named `.stasigrapher` inside the user's home (`SaveFiles`), so it stays there if the game is moved or updated. `GameSession` receives the path as a parameter.

If the file can't be written the game doesn't stop, because losing a fight to a full disk would be unfair. The problem goes to a function that the session receives, and the window shows it as a short message at the bottom.
## Writing safely
`SaveService.write` writes the new save to a temporary file in the same folder and then moves it over the real one in a single step (an atomic move when the file system allows it). If the program stops in the middle, the old save is still there, and a failed write deletes the temporary file.
## Format version
The `version` attribute is the version of the format, currently **2**. A file with another version is refused with a message that says which format it has and which one the game reads.
## Loading
`GameSession.load()` builds a fresh `GameFlow`, asks `SaveService.load` to put the game where the file says and only then attaches the autosave. `GameFlow.restore` checks everything first (the step exists, the trek isn't already over, every member, weapon and ability exists) and only then changes the game. There are two ways it can go wrong, and the player sees the same kind of message for both: the game stays as it was and the file is not touched.

- The file itself is wrong: damaged, edited by hand, another version, refused by the schema, or a value that makes no sense
- The file is fine but doesn't fit this game: for example it names a step, weapon or ability that doesn't exist

The main menu enables *Load* only if the autosave exists, and *New game* asks for confirmation before overwriting it.
## Retry
A retry doesn't read a file. `PendingBattle` keeps the state of the party from before the battle in memory, and the party is rebuilt from it