# Done

- [x] Fighters, stats as points, XP and levels
- [x] AP and Ink, and Gunther's abilities
- [x] Enemy attacks and patterns, timed parry and dodge, group attacks and counters
- [x] Combat engine (instant and real time) and turn order
- [x] Weapons, party, enemies and story in XML with schemas
- [x] `GameFlow` with dialogues, battles, rewards, defeat with retry or go back, and the trek logic
- [x] Autosave and load
- [x] JavaFX: title screen and menu, dialogues, battles, victory and defeat screens
- [x] A console front-end for a single battle

# Next

- [ ] **Trek screen, forest background and end screen.** The logic and the story data are done and tested, and the game goes back to the main menu when it gets to the trek.
- [ ] Campfire: spend the level-up points (`spendPoints` is ready) and heal the party
- [ ] Inventory and items
- [ ] Balancing the enemies
- [ ] More than one save slot
- [ ] Music and sound
- [ ] Town, bandit camp and boss fight of the full prologue
- [ ] Tutorial Pop-Up

# Known limits

- The text of the story and the numbers of the enemies are placeholders.
- Gunther's level-up gives points to spend and nothing else. His Ink capacity stays fixed, even if `InkRules` has room for it to grow with the levels.
- The reaction windows are still open to tuning after more playtesting.
- Enemy patterns written in XML can describe a rotation with phases. The other behaviors (weighted, one per enemy) are available in code only.
- There is one save slot, which is the autosave
- The trade-offs in the design are listed at the end of [Design Decisions](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Design-Decisions)