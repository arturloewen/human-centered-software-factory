---
title: "Humans Design, Agents Build: The Case for a Human-Centered Software Factory"
author: Artur Löwen
date: 2026-12-23
license: CC BY 4.0
---

# Humans Design, Agents Build: The Case for a Human-Centered Software Factory

*Artur Löwen · Version 1.0 · 2026-12-23 · Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

## Spec first, every time. Spec and code drifted anyway.

In my own agentic development, I found that specification and code had drifted apart in every component, even though every change had gone through the specification first. This is one project, and the drift only came to light in a later comparison done by agents, so take it as a single observation.

The process seemed sound. I clarified each change in dialogue with an agent, the agent updated the specification, and agents developed the code from it. But nothing compared the two explicitly.

I have worked this way for about a year, without reading most of the code. At first, I kept checking samples, which looked fine. That is no surprise while a specification is being implemented for the first time. The problem grew afterwards, with every change to the specifications and the code. The agents began to lose track themselves. As far as I can tell, there were several reasons: they did not always read files completely, the documents were too long, and the specification did not clearly separate outdated history, current state and planned changes.

It was hard work for me too. Intent, acceptance criteria, interfaces and technical decisions were written down, but only as a wall of text. Tests and code came on top, in the same form. I had wanted to check all tests against the acceptance criteria. I did not manage even that.

I had assumed that working spec-first would keep the two together. But an updated specification only says what is intended. It does not tell you whether the code follows it, or whether its older parts still hold.

Better checks can find such drift. But they do not solve the deeper problem: I was responsible for this system, and I did not notice that my picture of it was no longer accurate.

I had clarified every change myself, but that was not enough. I worked alone and in fragmented time, and talking a change through does not mean that you keep every specification and detail in your head. I had a view of the whole only during the initial design phase. After that, more and more details smothered it.

This article is about how a team can keep understanding a system that it no longer writes by hand.

## Cognitive debt and intent debt

Margaret-Anne Storey, professor of computer science at the University of Victoria, has given this problem a useful vocabulary. In [From Technical Debt to Cognitive and Intent Debt](https://arxiv.org/abs/2603.22106) (2026), she observes that AI systems "can generate code faster than developers can read or understand it", and she separates three kinds of debt. Technical debt lives in the code. Cognitive debt lives in people: it is the erosion of shared understanding across a team over time. Intent debt lives in artifacts: goals, constraints and rationale that were never written down, or are no longer true.

Coding agents can push these debts in different directions. They can refactor code and write tests, which helps with technical debt. Meanwhile the team may understand less and less of what it owns. The tests pass, the code may even be well structured, and nobody can say what a change will break.

The drift I found is closest to intent debt, because the written record was no longer reliable. That it went unnoticed points to cognitive debt. Storey connects the two: when that record is "absent, incomplete, or out of date, cognitive debt cannot be repaired".

The idea underneath is older than coding agents. In 1985, Peter Naur, who later won the Turing Award, described programming as building a theory of the system, held by the people who work on it. He thought it impossible to re-establish that theory from documentation alone. So written records help, but they are not enough. Writing code by hand was slow, but it forced at least part of that theory into someone's head. When agents write the code, that side effect largely disappears.

Storey's conclusion is to treat understanding as a "first-class deliverable" instead of hoping it appears along the way. Her argument is conceptual, without empirical proof, and I share it. Her suggestions range from walkthroughs and retrospectives to capturing intent early. I put the emphasis on the activity itself: design becomes the main human work, and understanding grows while the system takes shape.

## The bottleneck moves to design

When implementation was expensive, it hid a lot of design work. Developers found the gaps in a requirement while they were coding, and made many small decisions on the way.

My thesis is that agents move the bottleneck. If implementation becomes cheap, the harder questions are what should be built, how it should be divided into parts, and which decisions will be costly to reverse. I cannot prove this with numbers of my own, but a wrong design gets built just as quickly as a good one.

An agent also does not wait until a design is complete. Where the description has a gap, it will often fill it with something plausible and carry on. The result runs, but it contains a decision that nobody on the team made.

Writing a longer specification up front does not solve this on its own. First designs are rarely right, because people learn what they want by seeing what they asked for. A design process therefore has to be a loop: sketch, look at the consequences, correct, and add detail where it matters.

Cheap implementation makes that loop affordable. A team can try a design, see it running, and change its mind while changing is still easy. But this only helps if people spend the time they gain on design instead of on producing more code.

## Design like CAD, build with agents

In a parametric CAD system, mechanical engineers start with a rough shape, add detail step by step, and see the model change as they work. The system keeps the design steps in order, so an engineer can go back to an early decision, change it, and have the later steps recalculated. Manufacturing comes afterwards. People now also use language models to [create 3D models from a description](https://github.com/ahujasid/blender-mcp). Even then, the result is a model they can look at, turn around and change.

A human-centered software factory applies this division of labor to software. People lead the design, and agents build. Agents can help with the design, as long as people hold it as a mental model of their own. I would build it on four principles.

**Design goes from coarse to fine.** People start with the purpose of the system and its main parts, then the flows between them, and then the details that matter. Instead of a wall of text, they work on a visual model with several connected views, such as a component view and a flow view of the same system. They focus on one detail at a time without losing sight of the whole.

**Decisions are part of the model.** A decision is recorded with its reason and with what depends on it. When an early decision changes, agents work out what follows from it and propose the updates. Constraints state what must stay the same. Production code is not thrown away and regenerated, because it contains behavior that no model fully describes.

**Agents build and check, people decide.** Agents write the code and the tests, and they compare the result with the model. If they meet a gap that affects the intent or the structure, they ask. If a choice is local and easy to reverse, they make it and record the assumption.

**Understanding is built along the way.** Someone who has divided a system into parts, weighed the alternatives and corrected the first attempt knows why it looks the way it does. Reviewing finished output is more like reading a mathematics textbook. You can follow every step and still be unable to solve a problem on your own. If reading were enough, universities would not need exercise classes. In software, design is the exercise. Naur made a similar point: new programmers learn a system by doing the relevant work under guidance, not by reading its documentation alone. Understanding also fades, as mine did when the details took over. The model therefore has to keep the whole visible after the first design phase. It also helps people who return after a break: it can show them what has changed, why, and what is waiting for them.

Not everyone has to know every line. People should own the intent and the structure of the system: what it is for, what its parts are, why they are separated, and how the main flows run. They can look into the implementation whenever they need to, but they do not have to carry it in their heads.

The concept fails if agents produce the model and people only approve it. Then the team gets diagrams instead of understanding. Storey warns against exactly this substitution. Agents may design alongside people, but people have to work through the design until they can explain it and judge changes.

## Four camps, four roles for the human

Others are working on the same shift. I see four camps. They overlap, and my examples are only a small sample. What separates them for me is the work they leave to people.

**Autonomy-first factories** remove people from the implementation loop. StrongDM's CTO, Justin McCarthy, states the rules openly: "Code must not be written by humans" and "Code must not be reviewed by humans" ([StrongDM](https://factory.strongdm.ai/)). Specifications and test scenarios drive the agents. I share part of this view, because reading every line does not scale. But when the scenarios pass, you know that the system behaves as tested. You do not yet know whether anyone understands it.

**Governance factories** keep experienced engineers in charge. At the consultancy itestra, people lead planning and architecture, and senior engineers "review outputs at structured checkpoints rather than line by line" ([itestra](https://itestra.com/en/insights/agentic-ai-software-factory)). This is close to my position on responsibility. A checkpoint protects the quality of the result. I would add the team's understanding as an explicit goal.

**Spec-driven development** puts a written specification before the code. In tools such as Kiro and Tessl, agents draft much of that text themselves ([InfoWorld](https://infoworld.com/article/4171332/four-cutting-edge-tools-for-spec-driven-development.html)). Writing down intent is necessary, and my own work started here. But a specification that an agent wrote and a person skimmed is again a textbook without exercises.

**Visual canvases** put people next to the agents, on a shared surface where they can step in while the work takes shape. GitHub describes its canvases as a place where "developers and agents can collaborate in real time" ([GitHub](https://github.blog/ai-and-ml/github-copilot/how-to-build-interactive-experiences-with-canvases/)), and Figma presents FigJam as a whiteboard for coding agents ([Figma](https://www.figma.com/blog/figjam-your-coding-agents-whiteboard/)). This is the form of work I have in mind. For me, its value depends on whether the drawing remains a sketch or becomes a model that the code is checked against.

Each camp has a piece I would keep: speed, responsibility, written intent and a shared view. A human-centered software factory tries to combine them so that the team still understands what it is responsible for.

## Three objections

**"This is UML and model-driven development again."** The idea is related, and the objection is fair. As I see it, the weak point was maintenance: people had to keep models and code aligned by hand, and under pressure the code won. Agents change who does that work. They can compare the model with the code after every change and propose corrections. This has to happen from the start. In the project I described at the beginning, checks came only later, as a mitigation. The model can also stay light, because not everything needs to be modelled.

This is also where the CAD comparison reaches its limit. A CAD system recalculates later steps by fixed rules. An agent does not. It may give a different answer the next time, and it may be wrong. What it derives therefore has to be checked, with deterministic tools wherever possible. I use the comparison for the way people work. It says nothing about how reliable agents are.

**"This will slow us down."** Not while you are still exploring. In that phase you want speed. Let an agent build a rough version without the usual process, try it, and learn what you actually want. That code is meant to be thrown away. What you keep is the insight, and it becomes the specification for the real system.

Building the real system will probably be slower at the start, because thinking a design through takes time that accepting the first result does not. My bet is that the time comes back later, when the system has to be changed by people who still know why it is built as it is.

**"Nobody needs to understand the code any more."** This is the strongest objection, and some practitioners already work this way. In a [2026 study of people who build software engineering agents](https://arxiv.org/abs/2607.10856) by Yunbo Lyu (Singapore Management University) and colleagues, some developers handed diagnosis and repair back to the agent and relied on regression tests. In the survey, 53.9 percent rated returning maintenance to AI as "Very Effective" or "Essential". The authors nevertheless conclude that this "bypassed rather than repaid" the debt, while increasing dependence on AI.

I agree with half of the objection. I do not read most of the code either, but it is written so that I can understand it when I take the time. That does not happen by itself. Architecture, the way the system is divided into parts, and coding guidelines keep the code manageable. This has always mattered for people. In my experience it matters even more for agents. Still, readable code did not prevent the drift.

And someone still has to be able to say what the system should do, judge whether a change is acceptable, and answer for the result. That requires an understanding of intent and structure, even if an agent writes and repairs every line.

## What this is, and what would prove it wrong

This is a concept, not a product. It grew out of my work with Structured Cell Development (SCD), a spec-driven method for building software with agents, and out of working papers on keeping specification and code consistent, begun in September 2026. It also draws on more than 500 transcripts, mostly of talks about software development with and without agents. I read at least a summary of each. I discussed the ideas with colleagues and peers, especially in the AI developer group of the digitalHUB Aachen and in the Agent Builders Club Aachen, and developed them further in many dialogues with AI. None of this proves the concept, and I have no measurements that show it works.

After what I saw, I expect drift. The concept therefore has to include measures against it and check whether they work. Only use will show whether that is enough.

Three results would count against the concept:

- **The model drifts unnoticed.** If model and code move apart and the checks do not catch it, this approach repeats the problem it set out to solve.
- **Designing does not build understanding.** If people who designed a system can explain it, or predict the effect of a change, no better than people who only reviewed the result, the central claim is wrong.
- **Understanding makes no difference.** If teams that do not understand their systems can change them just as safely, year after year, then the effort is wasted.

You can check your own team without any of this. Ask three people to sketch the architecture of your system independently, and compare the sketches. Where they disagree, your shared understanding has a gap.

Agents can build and help with the design, but people must hold the design in their heads. The white paper [Human-Centered Software Factory: An Architecture Concept](whitepaper.md) describes the architecture.

## References

- Naur, P. (1985). Programming as Theory Building. *Microprocessing and Microprogramming*, 15(5), 253–261.
- Storey, M.-A. (2026). From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI. [arXiv:2603.22106](https://arxiv.org/abs/2603.22106).
- Lyu, Y., et al. (2026). How Do Practitioners Build SE Agents? Insights from a Mixed-Methods Study. [arXiv:2607.10856](https://arxiv.org/abs/2607.10856).

---

*Written with the help of an AI agent. The ideas, the experience and the responsibility are mine.*
