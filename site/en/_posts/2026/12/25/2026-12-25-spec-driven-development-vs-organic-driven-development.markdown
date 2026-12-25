---
layout: post
title: "Spec Driven Development (SDD) and Organic Driven Development (ODD): Two Ways to Move Forward"
date: 2026-12-25 12:00:00 +0100
categories: software-development methodology
lang: en
translation_key: spec-driven-vs-organic-driven-development
translated_url: /es/software-development/methodology/2026/12/25/desarrollo-guiado-por-especificaciones-y-organico.html
permalink: /software-development/methodology/2026/12/25/spec-driven-development-vs-organic-driven-development.html
published: false
---

![Illustration comparing SDD and ODD: a technical blueprint gives way to organic branches, with the words “SDD vs ODD”.]({{ '/assets/images/posts/sdd-vs-odd-banner.png' | relative_url }})

When starting a software project, how much should be decided before writing code? If the problem is clear, the team can agree on requirements and acceptance criteria. If questions remain, there should be room to try ideas and learn.

**Spec Driven Development** and **Organic Driven Development** put the emphasis at different points. SDD defines what will be built before implementation; ODD lets the design and requirements change as each iteration brings new information. The two are often combined: clear agreements are set early, while the rest is discovered as work progresses.

## What is Spec Driven Development?

Practices based on specifications predate AI. NASA workflows in the 1960s already defined what software should do and how to verify it.[1] Today, SDD is also used with AI agents: the specification guides planning, task breakdown, implementation, and validation.[2] The level of formality varies. Some practices use formal, machine-readable specifications; others rely on simpler documents.

In **Spec Driven Development (SDD)**, the team writes a specification before implementation. It describes the problem, expected outcomes, and constraints. It can also spell out how to tell when the work is done.

There is no need to detail every technical decision. It is worth making the agreements clear where questions could come up: what the feature must do, what constraints it has to respect, and how its goal will be checked.

This approach helps when multiple teams need to coordinate, mistakes are costly, or people will need to revisit decisions later. Agreeing on expectations before coding can also prevent late rework.

## What is Organic Driven Development?

**Organic Driven Development (ODD)** describes an iterative approach, not a universal standard. It starts with a need or a hypothesis and lets the solution evolve through use. The team builds small increments, observes what works, and changes course when data or feedback calls for it.

The idea shares some principles with agile development: accepting changing requirements and letting designs and architectures emerge from the team's work.[3] The comparison focuses on two ways of working, not on two formally defined standards.

Tests, reviews, and documentation still matter; they change along with the product. The full scope does not need to be settled before the first increment.

ODD can help when the problem is still unclear, reliable requirements are hard to get, or a prototype can answer questions that planning cannot.

## Practical differences

| Aspect | Spec Driven Development | Organic Driven Development |
| --- | --- | --- |
| Starting point | Agreed requirements and outcomes | An initial need and a hypothesis |
| When decisions are made | Many key decisions are made explicit before implementation | Decisions are refined as new information comes in |
| How progress is validated | The result is checked against defined criteria | Each increment is assessed through testing and feedback |
| Typical strength | Alignment, traceability, and predictability | Adaptation, discovery, and short learning cycles |
| Typical risk | Over-specifying or treating the document as immutable | Losing coherence or accumulating implicit decisions |

The table describes tendencies, not rules. An SDD team can update its specification as it learns; an ODD team can document important decisions. The difference is what guides the next step: an agreement made upfront, or what the last increment has revealed.

## Benefits and costs of each approach

A focused specification aligns the team and records why certain decisions were made. Writing and maintaining it takes time. Mistaking detail for certainty can mean spending that time describing a product the team does not yet understand.

Organic development can shorten the time between an idea and learning from a test. It also makes it easier to change course when users or data challenge initial assumptions. In return, the team has to look after architecture, tests, and communication. If every change only addresses the immediate need, the product can lose coherence and the reasons behind decisions can get forgotten.

Neither approach removes uncertainty. SDD tries to resolve some of it before building; ODD works with it during development.

## When to choose each approach

The quadrant helps frame the discussion, but it does not provide an automatic answer. The horizontal axis represents uncertainty about requirements; the vertical axis shows the cost of being wrong or changing course late.

The quadrant brings these factors together:

![Decision matrix for SDD and ODD based on requirements uncertainty and the cost of mistakes or late changes; includes hybrid and lightweight-iteration options.]({{ '/assets/images/posts/sdd-vs-odd-plot.png' | relative_url }})

## Frameworks for both approaches

Two of the most widely used frameworks for putting these approaches into practice are:

- **Spec Kit** is an open-source toolkit for applying SDD with coding agents. Its workflow defines what to build and why, prepares a technical plan, breaks the work into tasks, and guides implementation and validation. Teams can adapt it to their needs.[4]

- **Gentle-AI** configures coding agents and includes an Organic Driven Development workflow. Small, well-understood tasks can be handled without a planning document. For larger tasks, the workflow saves the specification and progress in a document the team can return to later. It first explores the code and understands the request, then applies checks suited to the change.[5]

Both projects organize work with agents, but they prioritize different things: Spec Kit puts the specification at the center; Gentle-AI adjusts the process to the size and risk of the task, and how easy it is to pick up again.

## Greenfield and brownfield: context matters

Projects are often described as greenfield or brownfield depending on how much existing software they have to work with:

- On a **greenfield** project[7], which starts from scratch, there are no inherited decisions to work around, though the problem and its users may still be unclear. When the goals are clear, SDD helps establish boundaries and success criteria. For remaining uncertainties, ODD makes it possible to test ideas on a small scale and revise the specification as new information comes in.

- On a **brownfield** project[8], existing behavior, dependencies, and conventions shape what can be changed. Before proposing a solution, it is worth examining the code, tests, and documentation. SDD can describe a contained improvement and its compatibility requirements; there is no need to write a specification after the fact for the whole application.[6] ODD can work here too: small, reversible changes can move forward in short iterations. For larger efforts, documenting decisions and progress makes it easier to pick things up again.[5]

In both cases, the choice depends on what is known and how costly a mistake would be. A new project may need experimentation; an existing one may call for careful planning to change a critical part.

## Conclusion

SDD helps put clear requirements and decisions in writing; ODD helps uncover what remains unclear. There is no need to choose one approach for the entire project: decisions that would be expensive to change can be specified, while uncertain parts can be tested on a small scale. The balance depends on the risk and how quickly feedback is available.

## References

1. [Desarrollo dirigido por especificaciones](https://es.wikipedia.org/wiki/Desarrollo_dirigido_por_especificaciones). Wikipedia. Definition and formal scope of SDD.
2. Den Delimarsky, [Spec-driven development with AI: Get started with a new open source toolkit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/). GitHub Blog, September 2, 2025. Spec Kit's workflow and specifications as living artifacts.
3. [Principios del Manifiesto Ágil](https://agilemanifesto.org/iso/es/principles.html). In particular, the principles on welcoming changing requirements and allowing designs and architectures to emerge from the team.
4. [GitHub Spec Kit](https://github.com/github/spec-kit). An open toolkit with an SDD workflow that teams can adapt.
5. [Gentle-AI](https://github.com/Gentleman-Programming/gentle-ai). README and [ODD workflow guide](https://github.com/Gentleman-Programming/gentle-ai/blob/main/docs/usage.md#organic-driven-development-odd).
6. [How to adopt Spec Kit in an existing project](https://github.github.io/spec-kit/how-to/existing-projects.html). A guide to getting started with focused changes in an existing codebase.
7. [Greenfield project: software development](https://en.wikipedia.org/wiki/Greenfield_project#Software_development). A definition of development from scratch, without legacy integrations constraining the design.
8. [Brownfield (software development)](https://en.wikipedia.org/wiki/Brownfield_(software_development)). A definition of development in the presence of systems the new work must coexist with.
