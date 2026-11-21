# A Stasigrapher Tale

Welcome to the documentation of **A Stasigrapher Tale**, a story-driven JRPG with real-time reactions in its turn-based combat. It is the project for the *Metodologie di Programmazione* course (A.Y. 2025/26, University of Camerino).

- **Student:** Matteo Vercelli, matricola 130268
- **Package:** `it.unicam.cs.mpgc.rpg130268`
- **Language and tools:** Java 25, JavaFX 25, Gradle, JUnit 5

## What is this about
You play **Gunther**, one of the last Thesmosians able to wield *Stasigraphy*. Combat is turn-based, but the player also **reacts in real time** when enemies attack: a well-timed *parry* or *dodge* avoids the damage. The mechanics also include **AP** (spent on skills, earned by basic attacks and perfect parries) and **Ink** (a gauge Gunther fills by fighting and spends on his strongest skill)

## Where to start reading

| If you want to know... | Read |
|---|---|
| What the game is and what  you can play | [Features](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Features) |
| how the code is organised and who is responsible for what       | [Architecture and Responsibilities](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Architecture)    |
| what a class or an interface is for                             | [Class Reference](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Class-Reference)                   |
| how the data is organised and how saving works                  | [Data and Persistence](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Data-and-Persistence)         |
| how to add a skill, an enemy, a story step or another front-end | [Extending the Game](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Extending-the-Game)             |
| why the code is designed this way (patterns, SOLID)             | [Design Decisions](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Design-Decisions)                 |
| how it is tested                                                | [Testing](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Testing)                                   |
| which AI tools I used and for what | [Use of AI Tools](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Use-of-AI-Tools) |
| what is missing and what comes next | [Roadmap and Known Limits](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Roadmap-and-Known-Limits) |

## Run it
Requirements: **Java 25**. Gradle is downloaded by the wrapper.
```
./gradlew run
```