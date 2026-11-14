# Story
Gunther is one of the last Thesmosians able to wield Stasigraphy. He is on the run from the Elemental Church--Ruler of the World--and takes mercenary jobs to make ends meet.
>_Note: this is a spin-off of Requiem of a Savior, my book_

The full prologue is planned as a tutorial battle against a mysterious woman, a town (accept the job, spend the upfront payment) and the forest with the bandit camp and a boss. **The playable demo covers the first part only** (see below)

# The demo
**What you can play today:**
1. **Main menu**: title screen, then *New game* / *Load* / *Quit*
2. **Intro dialogue** with Gunther on the road; a hooded assassin attacks
3. **Tutorial battle** against the assassin
4. **Reward screen**: VICTORY, XP gained, level and stat bars for the party
5. **Dialogue**: the assassin is brought to her knees and flees

**Intended, but not in the game yet:**
6. **Trek through the forest**: a walk of several steps with random ambushes (ethermanthic beasts, bandits). The logic and the story data are written and tested, but there is no screen or forest background yet, so the game goes back to the main menu at this point
7. **Arrival at the city gates**: an end screen telling the player the demo is complete. This is not built yet either

If the party loses a battle, the game asks whether to **retry** it (same fight, party as it was before) or go back to the **last safe point**

> The story, the enemies and their numbers are placeholders that live in XML files, not in code (see **FUTURE LINK TO THE XML THING**).

# How combat plays
Combat is turn-based. In every round each living fighter acts once, the fastest first (agility, then luck; on a full tie the party goes before the enemies).

## Action points (AP)
Gunther's skills cost **AP**.

- AP is gained **at the start of his turn**, **on every basic attack** and **on every perfect parry** (+1 each by default)
- A basic attack is free
- AP is reset at the start of every battle (Gunther starts each battle with 3 of a maximum of 9)

## Ink
Ink is a second gauge that only Gunther has. Each hit give +1 Ink, except for abilities that drain the gauge. It starts at 0 in every battle and its capacity is 8. Max Ink increases by 2 every 10 levels (Max Level: 60). Ink is the fuel of his strongest attack.

| Skill | Cost | What it does |
|---|---|---|
| Basic attack | free | one normal hit with the weapon; gives AP (and Ink) |
| **Cuts for Ink** | 3 AP | three hits (light, light, normal) on one enemy; +1 Ink per hit |
| **Stasigraphic Fury** | 4 AP, at least 4 Ink | four hits (3 light + 1 normal); damage bonus `1 + ink/10`; drains the Ink |
| **Thirst for Ink** | 1 AP | sets Gunther's HP to 1 and refills AP and Ink |

## Reacting to attacks
When an enemy attacks, each hit has a wind-up. The player presses 'E' to **parry** or 'Q' to **dodge** in the right moment (see **WHAT I WILL DO FOR THE REACTION AND STUFF**):
- A **parry (E)** only works in a tight window. It avoids the hit and gives AP for each hit parried. If *every* hit of an attack is parried, the defender performs a **counter**, which is a free HEAVY hit on the enemy that gives +1 AP (and +1 INK to Gunther)
- A **dodge (Q)** has a more generous window. It avoids the hit but does not give the counter
- Some hits accept only a parry

Pressing keys at random is punished: a key that counted for nothing locks the keys for a short penalty window

## Damage in short
`Power = weapon base damage × (1 + strength/10 + weapon scaling) × strike weight × dynamic bonus`, then critical hits (luck) and the defense of the target reduce or raise it.

* *Weapon scaling* is the sum of the stats the weapon scales with, each one multiplied by its grade (S 1.75, A 1.2, B 1.0, C 0.75, D 0.5). Gunther's sword Thesmosia has 32 damage and scales with agility at grade D, for example
* *Strike weight* is light 0.75, normal 1, heavy 1.5 or extreme 2
* *Bonus* is 1 unless the skill says otherwise (the Ink bonus of Stasigraphic Fury)
* Every strike rolls its own **critical hit**. The chance is 0.5/60 per point of luck, up to 50%, and a crit doubles the power
* The defense of the target lets through `30 / (30 + defense)` of the damage, rounded down, with a minimum of 1.

See **WHAT WILL BE WRITTEN FOR ALL THE COMBAT**

## Winning and losing
- **Victory**: the XP of all enemies is shared among the party (see **STATSTATSTAT**)
- **Defeat**: no XP; the player chooses retry or going back

# Inspirations
Combat and menus are openly--and very, very obviously--inspired (stolen) by *Clair Obscur: Expedition 33* (timed parries and dodges, the reward screen, group parrying, AP). The story is original, thought
