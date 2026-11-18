This page describes what the game does, from the point of view of the player. The code behind each feature is in [Architecture and Responsabilities](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Architecture) and [Class Reference](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Class-Reference).

# Story
Gunther is one of the last Thesmosians able to wield Stasigraphy. He is on the run from the Elemental Church--Ruler of the World--and takes mercenary jobs to make ends meet.
>_Note: this is a spin-off of Requiem of a Savior, my book_

The full prologue is planned as a tutorial battle against a mysterious woman, a town a town where Gunther accepts the job and spends the upfront payment, and the forest with the bandit camp, ending with a boss fight. **The playable demo covers the first part only** (see below)

> The story, the enemies and their numbers are placeholders that live in XML files

# What can be played now

## Title screen and menu

"Press any button" opens the menu with *New game*, *Load* and *Quit*. *Load* is greyed out when there is no save. *New game* asks for confirmation if a save exists, because the autosave would be overwritten, and *Quit* asks for confirmation too

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/7bf835e1-92ac-469c-8c37-66698c3225d6" />

*The main menu with its three options.*

## Intro dialogue
Gunther is exhausted on the road, notices he is being followed, and a hooded figure with two daggers jumps out. Dialogues show the lines in a framed box with the name of the speaker. A line with no speaker is narration, and in some dialogues a second character stands in front of Gunther

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/aed2e087-b224-4277-9951-c5ec6f30e9ca" />

*A dialogue. (the sprites are placeholders, since I'm not skilled enough to do them by myself)*

## Tutorial battle
The first fight is against the assassin, who is shown as "???". It teaches the combat described in the next section.

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/cdcf9270-11c3-47b4-b9cd-6361f22b3959" />

## Victory screen
When the party wins, the screen shows VICTORY and a panel for each member: his level, the XP bar with the XP of the battle, a "Level Up!" if the level went up, his stats as bars and the points he has to spend.

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/2043665a-b56a-4308-944e-d7c9738e17cb" />

## Second dialogue
The assassin falls to her knees, threatens Gunther and runs off toward the woods

## Defeat screen
If the party loses, the screen fades to black and asks if you want to retry the battle. *Yes* repeats the same fight with the party as it was before it. *No* goes back to the last safe point, which for the tutorial is the start of the game.

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/266bdd4a-4ce1-4b90-912f-8087efe41fbc" />

## Autosave and load
The game saves by itself at every safe point (see [Data and Persistence](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Data-and-Persistence)), and *Load* in the menu continues from the last one.

## What comes after
After the second dialogue the story has a trek through the forest and an end step. Their logic and data are written and tested, but they have no screen yet, so the game goes back to the main menu at that point (see **ROADMAP PAGE**)

# How combat plays
Combat is turn-based. In every round each living fighter acts once, the fastest first (agility, then luck; on a full tie the party goes before the enemies).

So, on a party member's turn the player chooses *Attack* or a skill and then a target. On an enemy's turn the enemy attacks with a sequence of hits and the player reacts to each one

## Action points (AP)
Party members' skills cost **AP**.

- AP is gained **at the start of their turn**, **on every basic attack** and **on every perfect parry** (+1 each by default)
- A basic attack is free
- AP is reset at the start of every battle (Party members starts each battle with 3 of a maximum of 9)

## Ink
Ink is a second gauge that only Gunther has. Each hit give +1 Ink, except for abilities that drain the gauge. It starts at 0 in every battle and its capacity is 8. Max Ink increases by 2 every 10 levels (Max Level: 60). Ink is the fuel of his strongest attack.

## Gunther Skills
| Skill | Cost | What it does |
|---|---|---|
| Basic attack | free | one normal hit with the weapon; gives AP (and Ink) |
| **Cuts for Ink** | 3 AP | three hits (light, light, normal) on one enemy; +1 Ink per hit |
| **Stasigraphic Fury** | 4 AP, at least 4 Ink | four hits (3 light + 1 normal); damage bonus `1 + ink/10`; drains the Ink |
| **Thirst for Ink** | 1 AP | sets Gunther's HP to 1 and refills AP and Ink |

## Reacting to attacks
When an enemy attacks, each hit has a wind-up. The player presses 'E' to **parry** or 'Q' to **dodge** in the right moment:
- A **parry (E)** only works in a tight window. It avoids the hit and gives AP for each hit parried. If *every* hit of an attack is parried, the defender performs a **counter**, which is a HEAVY hit on the enemy that gives +1 AP (and +1 INK to Gunther)
- A **dodge (Q)** has a more generous window. It avoids the hit but does not give the counter
- Some hits accept only a parry

Pressing keys at random is punished; a key that counted for nothing locks the keys for a short penalty window

**T** shows or hides a timing bar and **L** shows or hides the battle log. How the timing is judged is explained in **DESIGN DEC PAGE**.

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/2110dc95-041c-406e-a1c1-f43d889875d8" />

## Damage
`Power = weapon base damage × (1 + strength/10 + weapon scaling) × strike weight × dynamic bonus`, then critical hits (luck) and the defense of the target reduce or raise it.

* *Weapon scaling* is the sum of the stats the weapon scales with, each one multiplied by its grade (S 1.75, A 1.2, B 1.0, C 0.75, D 0.5). Gunther's sword Thesmosia has 32 damage and scales with agility at grade D, for example
* *Strike weight* is light 0.75, normal 1, heavy 1.5 or extreme 2
* *Bonus* is 1 unless the skill says otherwise (the Ink bonus of Stasigraphic Fury)
* Every strike rolls its own **critical hit**. The chance is 0.5/60 per point of luck, up to 50%, and a crit doubles the power
* The defense of the target lets through `30 / (30 + defense)` of the damage, rounded down, with a minimum of 1.

# Stats, levels and XP

A party member has five stats: health, strength, defense, agility and luck. I store the **points** put in each one, and a `StatRules` record turns the points into the stats used in battle.

- Strength, defense, agility and luck are simply their points.
- Max HP is `base health + health per point × health points`.
- Each level gives **3 points** to spend, and the player decides where they go. Spending them will be done at the campfire, which is not built yet
- To go from level `L` to `L + 1` you need `(L + 1) × 100` XP. The XP left over is kept, of course
- Spending points in health raises the current HP by the same amount as the max. It doesn't heal

Enemies don't use points, and their stats are absolute numbers in `enemies.xml`

## Sharing the XP of a battle

The party receives exactly the XP the enemies give. Everybody gets the same part, the fallen included, but a fallen member gets 20% less, and what they lose plus the remainder of the division goes to the standing members, one point at a time. After a victory the fallen come back with 1 HP.

| Party | XP of the battle | Result |
|---|---|---|
| two members, both standing | 100 | 50 and 50 |
| two members, one fallen | 100 | 60 (standing) and 40 (fallen) |
| three members, one fallen | 100 | 37, 37 and 26 (fallen) |

# Enemies

Enemies attack with sequences of hits, each with its own wind-up and the reactions it accepts, and can heal their allies. Each one follows a pattern: the first ability it can use, a rotation of abilities, or a rotation that changes when its health goes under some fraction (a boss with phases). Patterns and attacks are written in `enemies.xml`

# Inspirations
Combat and menus are openly--and very, very obviously--inspired by *Clair Obscur: Expedition 33* (timed parries and dodges, the reward screen, group parrying, AP, the main menu). The story is original

<img width="1920" alt="immagine" src="https://github.com/user-attachments/assets/ab84e4a0-f4e2-4330-b178-c3af10c3fe33" />

*Screenshot of Clair Obscur: Expedition 33 (Sandfall Interactive)*
