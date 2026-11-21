This page is the declaration of the AI tools I used in this project, what I used them for and what I did myself.
 
# Tools
 
- **Claude** (Anthropic)
- **Gemini** (Google)
- **Github Copilot**
# In short
 
The idea of the game, the story, the mechanics and most of the code are my own work. The backend (`combat` and `game`) is the part I wrote and designed myself, and I used AI there as someone to discuss with and to review my code. JavaFX was new to me, so there the AI gave me more help, and I tell below where.
 
# Where I used AI, area by area
 
| Area                                                                          | What the AI did                                                                                                                                                 | What I did                                                                                                            |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| The idea, the story, the mechanics (AP, Ink, Gunther's skills, the reactions) | nothing, used just to discuss and for the tests                                                                                                                 | Basically everything. I used Copilot to fasten up the writing of obvious methods (getters are an example)             |
| Architecture and division into classes                                        | I discussed my ideas with Claude, who asked questions and proposed alternatives. The *template method* of the abilities was suggested by Claude                 | I chose which alternatives to keep and wrote the code                                                                 |
| Review of the backend                                                         | Claude reviewed my classes and found bugs: the validation of the XP, an integer division in the Ink bonus, and the order of the AP check                        | I understood each case and fixed                                                                                      |
| `TurnManager`                                                                 | Gemini helped me refactor it with a `Deque` and bounded wildcards (`? extends Fighter`)                                                                         | I decided what the class had to do and checked the result against the tests                                           |
| `CombatContext` and attacks on a group                                        | Gemini helped with simultaneous attacks on a group, the fix of a time-paradox bug and group parrying                                                            | the rules of the reactions and the counter are my design                                                              |
| JavaFX (the screens, animations, input)                                       | the area that was new to me. The AI explained how JavaFX works (the scene, the frame loop, CSS) and gave me a hand with the code                                | I read, adapted and played with what I received until I understood it. I ultimately used as little AI as possible     |
| Review against SOLID                                                          | Claude read the code and listed the violations (big UI classes, type checks, rewards inside `Battle`, step logic in `GameFlow`) and suggested how to solve them | I made the changes. It was very useful to have a way to review your whole code fast to spot the most obvious blunders |
| This wiki                                                                     | Claude suggested the various pages and what they should talk about, this after a discussion with me                                                             | I wrote them                                                                                                          |

# What I did not use AI for
 
I did not use it to decide what to build, to write the story and dialogues, or to choose the design. All that is considered “creative” is mine. Every decision between alternatives is mine.
 
# How I checked what it gave me
 
An AI can be wrong, and it sounds sure when it is. For this reason I check what the tools suggest in three ways: I read it until I understand it, adapting what it wrote; I run the tests (see [Testing](https://github.com/Luv3rc/MDP----A-Stasigrapher-Tale/wiki/Testing), they were review by me before using them to make sure they actually tested everything well); and for the screens I play the game
 
# AI in Studying
 
I found it very useful to **understand** things: explaining a concept in different ways, showing the same problem with two designs, reviewing code, and helping me start in a technology that is new. A question like "why is this a bad dependency?" taught me a lot. I think that it enhance and elevate studying to a whole other level.
 
Thought, I don't think it should replace the work of a person. If a tool writes what I should have understood, I learn nothing and I can't defend my project. The rule I used is that I only keep code or text that I can explain, and that the decisions are mine. The AI helps me think and work faster, and a person still has to design, check and take responsibility for the result