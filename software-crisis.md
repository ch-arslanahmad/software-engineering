# Software Crisis & Principles

- In early days, there were assembly and machine languages.
- Then came structured language (high level languages) like C and Pascal, here Waterfall method was primarily used.
- After 1980s, came OOP, Java, C++ which brought re-usability and modularity.
## Software Crisis

However in true sense, there was no software engineering for large, complex pieces of software, which was causing:
- growing complexity
- lack of structure
- high cost and frequent failures

The **software crisis** refers to the set of problems and challenges that emerged in the 1960s–1970s when software development started failing to meet growing demands for complexity, reliability, and timely delivery.

It’s not a single event , but a pattern of issues caused by rapid growth in software.

The issues are as follow:
- Requirements complexity
- schedule delays
- cost overruns
- quality issues
- technological challenges
- management problems
- maintenance issues.

The solutions were introduced after the software crisis (1960s-1980s), which resulted in:
- Structured Programming
- SE Principles
- Agile & Iterative Development
### Airbus 2006 Disaster
 The Airbus issue of 2006 highlighted a problem many companies can have with software:
 - what happens when one program doesn't talk to another.
- Different factories used different versions of **CATIA** (design software).

Aircraft wiring is extremely precise. 
- Wiring designs didn’t match physically
- Poor Integration between the systems caused massive delays and billions in cost.

 In this case, the problem was caused by two halves of the same program, the **CATIA** software that is used to design and assembly of one of the world's largest aircraft, the Airbus A380 were poorly integrated, causing years of delays (fixing this) while costing billions of euros.
 
**Learning:** ensure consistency and integration on critical software.
### IBM OS/360 (1960s)

First large-scale OS project by IBM
- first OS to support multiple hardware configurations
- had 1000+ devs
- Complexity was underestimated which caused delays & budget overruns. It is because software engineering practices were not developed at the time.

**Learning:** Planning, modular design, **SDLC** is needed for big complex projects.
### Ariane 5 Rocket (1996)

Rocket exploded 40 seconds after launch.
- Software reused Ariane 4 and there was a data conversion error (overflow).
- An exception was not handled, which caused system crash.

**Learning:** Test in real-work conditions, handle edge cases and never blindly reuse code.
## Key Software Engineering Principles

1. **Decision Latency Principle**, decisions should be made quickly.
2. **Emotional Maturity Principle**, team must behave professionally under pressure, i.e., accept mistakes, handling criticism.
3. **Communication Principle**, clear & consistent communication, i.e., requirements are clear, tasks, and updates are shared properly
4. **User Involvement Principle**, Users are actively involved during development, i.e., regular feedback and testing from real users.

