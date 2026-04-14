# SDLC Models

SDLC Models are structured way to create & build software.

It includes,
- Planning (Requirements & Analysis)
- Design
- Implementation (Development)
- Testing
- Deployment
- Maintenance

These are not strictly followed, but they are the general steps that are followed in software development.

## Fundamental Principles

- Use managed & understood development process.
- All systems need reliability and speed.
- Understanding software specifications & requirements
- Reuse modules software that has already been implemented, instead of developing new ones.

### Benefits of SDLC

```Benjamin Franklin
If you plan to fail, you are planning to fail to fail
```
The benefits are as follows:
- clear goals and responsibilities
- Increased deployment speed.
- Common vocabulary for each step
- Decrease project risk
- Project tracking and visibility.
- Decrease project management overhead.
- Improved product quality.
- Reduce unnecessary cost.

## Categories of Models

- **Plan Driven**, everything is planned from start to finish 
- **Iterative**, software is built in cycles (iterations),
    - first build functional basic version
    - improving it over time,
    - building the same system over and over again, each time improving it, and adding new features.
- **Incremental**, software is built in small increments, each increment adding new features.
    - you build a functional part of a system
    - then you build another functional part of the system, and so on, until the whole system is built,
    - new increments are integrated with the previous ones, and the system is tested after each increment.
- **Agile**, this is a combination of iterative & incremental models
    -  software is built in small increments
    - each increment is built in an iterative way (build, test, improve), and the whole process is flexible and adaptable to change.


## Plan-driven vs Agile

|Plan-Driven|Agile|
|-------------|-------|
|all of the processes, activities are planned in advance and progress is measured against this plan.|planning is incremental, implementation is iterative and it is easier to change the process to reflect changing customer requirements.|

In practice, most practical softwares include

- elements of both plan-driven and agile approaches.
- There are no right or wrong software processes.

## Big Bang model

Big Bang Theory explains the origin and evolution of the cosmos through a rapid and accident expansion event.

The big bang model in software developments follows the same principle.

People, money, and resources are combined and effort is used, and as a result, there could be a great or terrible software or nothing at all.

Because, it's a jumbled mess of a plan, like the origin & evolution of cosmos, As,
- little to no planning
- little to no formal testing.

Only one SDLC models are discussed, there are many other popular models left to be discussed.

> [!note]
> Learn about modularity & software reuse in [[oop-principles.md]] here.

## Fix & Build model

In this model, you create then fix and then build, and then fix and then build, and so on, already explained.

## Waterfall model

The most basic model, plan-driven, follows a linear flow.

- Requirements
- Design
- Implementation
- Testing
- Deployment
- Maintenance

- Its simple, easy to understand, and easy to manage.
- Has clear & extensive documentation.

However,
- not flexible, and not suitable for complex projects.
- Not suitable for projects with changing requirements & with high risk.

## V-Model

Its basically an extension of the waterfall model where each phase has a corresponding testing phase.

![alt text](https://teachingagile.com/blog/english/v-model.png)

- It emphasizes the importance of testing and validation.
- It is suitable for projects with well-defined requirements and low risk.

However, it is still not flexible.


## Programming (SE) Approaches

Each model has its own programming approach, for example,
- Waterfall model follows a sequential programming approach, where each phase is completed before the next phase begins.

However there are some approaches not tied to a specific model, for example,

### Reuse-oriented software engineering

- The system is assembled from existing components. May
be plan-driven or agile.

In practice, most large systems are developed using a process that incorporates elements from all of models & different software engineering, programming approaches.

