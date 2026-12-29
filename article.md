---
title: "Humans Design, Agents Build: The Case for a Human-Centered Software Factory"
author: Artur Löwen
date: 2026-12-29
license: CC BY 4.0
---

# Humans Design, Agents Build: The Case for a Human-Centered Software Factory

*Artur Löwen · Version 1.1 · 2026-12-29 · Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

## Spec first, every time. Spec and code drifted anyway.

In my own agentic development, I found that specification and code had drifted apart in every component, even though every change had gone through the specification first. This is one project, and the drift only came to light in a later comparison done by agents, so take it as a single observation.

The process seemed sound. I clarified each change in dialogue with an agent, the agent updated the specification, and agents developed the code from it. But nothing compared the two explicitly.

I have worked this way for about a year, without reading most of the code. At first, I kept checking samples, which looked fine. That is no surprise while a specification is being implemented for the first time. The problem grew afterwards, with every change to the specifications and the code. The agents began to lose track themselves. As far as I can tell, there were several reasons: they did not always read files completely, the documents were too long, and the specification did not clearly separate outdated history, current state and planned changes.

It was hard work for me too. Intent, acceptance criteria, interfaces and technical decisions were written down, but only as a wall of text. Tests and code came on top, in the same form. I had wanted to check all tests against the acceptance criteria. I did not manage even that.

I had assumed that working spec-first would keep the two together. But an updated specification only says what is intended. It does not tell you whether the code follows it, or whether its older parts still hold.

Better checks can find such drift. But they do not solve the deeper problem: I was responsible for this system, and I did not notice that my picture of its details was no longer accurate.

I had clarified every change myself, but that was not enough. The discussions took place in a chat, not on the specification or on a view of it. I worked alone, in fragmented time and under time pressure, and finding the right document and the right passage for every change was too much for me. Talking a change through does not mean that you keep every specification and detail in your head.

I never lost the overview at the highest level. What I lost was the ability to place the details. In the design phase there were few of them. Later they multiplied quickly, and because agents wrote them down, I had little friction with them. The faster details grow and the less you work with them, the harder it is to see where they belong, to notice which ones matter, and to remember them.

This article is about how a team can keep understanding a system that it no longer writes by hand.

## What understanding means here

Understanding a system does not mean knowing every detail by heart. Nobody can do that, and nobody should have to. I mean three abilities:

- **Overview:** being able to say what the system is for, what its main parts are, and how the main flows run.
- **Placing a detail:** seeing which part and level it belongs to, what depends on it, and whether it matters for the question at hand.
- **Judging a change:** explaining why something is the way it is, and predicting what a change will affect.

The overview should be in people's heads. For the other two, they can use a model of the system, provided the model is clear: every detail has its place, and it is visible whether it applies and why it is there.

## Cognitive debt and intent debt

Margaret-Anne Storey, professor of computer science at the University of Victoria, has given this problem a useful vocabulary. In [From Technical Debt to Cognitive and Intent Debt](https://arxiv.org/abs/2603.22106) (2026), she observes that AI systems "can generate code faster than developers can read or understand it", and she separates three kinds of debt. Technical debt lives in the code. Cognitive debt lives in people: it is the erosion of shared understanding across a team over time. Intent debt lives in artifacts: goals, constraints and rationale that were never written down, or are no longer true.

Storey describes how AI can push these debts in different directions. It can refactor code and write tests, which helps with technical debt. Meanwhile the team may understand less and less of what it owns. The code may work and even be well structured, and still nobody can say what a change will break.

The drift I found is closest to intent debt, because the written record was no longer reliable. That it went unnoticed points to cognitive debt. Storey uses that term for teams, and I worked alone. But if one person can lose track like this, I expect it to be even harder for a team that has to keep a shared picture. She also connects the two debts: when the written record is "absent, incomplete, or out of date, cognitive debt cannot be repaired".

The idea underneath is older than coding agents. In 1985, Peter Naur, who later won the Turing Award, described programming as building a theory of the system, held by the people who work on it. Whoever has this theory can explain the program, justify its parts and respond sensibly when it has to change, which is close to the abilities described above. He thought it impossible to re-establish that theory from documentation alone. So written records help, but they are not enough. Writing code by hand was slow, but, as Storey notes, the effort left developers with at least a partial mental model. When agents write the code, that side effect largely disappears.

Storey's conclusion is to treat understanding as a "first-class deliverable" instead of hoping it appears along the way. Her argument is conceptual, without empirical proof, and I share it. Her suggestions range from walkthroughs and retrospectives to capturing intent early. I put the emphasis on the activity itself: design becomes the main human work, done in views that keep the whole visible, and understanding grows while the system takes shape.

## The bottleneck moves to design

When implementation was expensive, it hid a lot of design work. Developers found the gaps in a requirement while they were coding, and made many small decisions on the way.

My thesis is that agents move the bottleneck. If implementation becomes cheap, the harder questions are what should be built, how it should be divided into parts, and which decisions will be costly to reverse. I cannot prove this with numbers of my own, but a wrong design gets built just as quickly as a good one.

An agent also does not wait until a design is complete. As Storey also observes, AI accepts underspecified prompts and fills the gaps with results that look plausible. The software runs, but it contains a decision that nobody on the team made.

Writing a longer specification up front does not solve this on its own. First designs are rarely right, because people learn what they want by seeing what they asked for. A design process therefore has to be a loop: sketch, look at the consequences, correct, and add detail where it matters.

Cheap implementation makes that loop affordable. A team can try a design, see it running, and change its mind while changing is still easy. But this only helps if people spend the time they gain on design instead of on producing more code.

## Design like CAD, build with agents

In a parametric CAD system, mechanical engineers start with a rough shape, add detail step by step, and see the model change as they work. The system keeps the design steps in order, so an engineer can go back to an early decision, change it, and have the later steps recalculated. Manufacturing comes afterwards.

A human-centered software factory applies this division of labor to software. People lead the design, and agents build. Agents can help with the design, as long as people can explain the result and judge its changes. I would build it on four principles. The figure gives an overview; the white paper explains the parts.

![People design in views of a shared system model. Work items are cut from the model and given to agents, who write code inside an enforced environment. Checks compare code and tests with the model and report findings to people.](images/architecture-overview.svg)

**Design goes from coarse to fine.** People start with the purpose of the system and its main parts, then the flows between them, and then the details that matter. Instead of a wall of text, they work on a visual model with several connected views, such as a structure view and a flow view of the same system. They focus on one detail at a time without losing sight of the whole. The form of presentation matters here. Someone who reads a wall of text, in which high-level and low-level details are mixed, first has to find the relevant passages and assemble a picture from them. A good diagram shows directly what the parts are and how they connect. Engineers and architects have drawn plans for a long time, and [Larkin and Simon](https://doi.org/10.1111/j.1551-6708.1987.tb00863.x) described one reason in 1987: a diagram organizes information by location, so that what belongs together can often be found in one place.

The views should remove the effort of searching and assembling. That leaves time and attention for the effort that builds understanding: weighing alternatives, judging consequences and deciding. I expect this to help, but I have not measured it.

**Decisions are part of the model.** A decision is recorded with its reason and with what depends on it. When an early decision changes, agents work out what follows from it and propose the updates. Constraints state what must stay the same. Production code is not thrown away and regenerated, because it contains behavior that no model fully describes.

**Agents build and check, people decide.** Agents write the code and the tests, and they compare the result with the model. If they meet a gap that affects the intent or the structure, they ask. If a choice is local and easy to reverse, they make it and record the assumption. An agent may also fill a gap without noticing it. That is one reason why the result is checked independently.

**Understanding is built along the way.** Someone who has divided a system into parts, weighed the alternatives and corrected the first attempt knows why it looks the way it does. Reviewing finished output is more like reading a mathematics textbook. You can follow every step and still be unable to solve a problem on your own. That is why mathematics is taught with exercises. My assumption is that in software, design can be that exercise. Naur made a similar point: new programmers learn a system by doing the relevant work under guidance, not by reading its documentation alone.

Designing once is not enough, though, and neither is discussing one change after another in a chat. I did both. I kept the overview, but I could no longer place the details. The model therefore has to give each detail its place, so that people do not have to sort them on their own. It also has to keep the whole visible after the first design phase, and it has to be the place where changes are discussed. It helps people who return after a break, too: it can show them what has changed, why, and what is waiting for them.

Not everyone has to know every line. People should own the intent and the structure of the system: what it is for, what its parts are, why they are separated, and how the main flows run. They can look into the implementation whenever they need to, but they do not have to carry it in their heads. Nor does everyone on the team need the same depth in every part at all times. What matters is that anyone can get there when they need to. That this is enough is an assumption.

The concept fails if agents produce the model and people only approve it. Then the team gets diagrams instead of understanding. Storey warns against exactly this substitution. Agents may design alongside people, but people have to work through the design until they can explain it and judge changes. For decisions with far-reaching consequences, they should therefore sketch their own idea before they look at the agent's.

## Four camps, four roles for the human

Others are working on the same shift. I see four camps. They overlap, and my examples are only a small sample. What separates them for me is the work they leave to people.

**Autonomy-first factories** remove people from the implementation loop. StrongDM's CTO, Justin McCarthy, states the rules openly: "Code must not be written by humans" and "Code must not be reviewed by humans" ([StrongDM](https://factory.strongdm.ai/)). Specifications and test scenarios drive the agents. I share part of this view, because reading every line does not scale. But when the scenarios pass, you know that the system behaves as tested. You do not yet know whether anyone understands it.

**Governance factories** keep experienced engineers in charge. At the consultancy itestra, people lead planning and architecture, and senior engineers "review outputs at structured checkpoints rather than line by line" ([itestra](https://itestra.com/en/insights/agentic-ai-software-factory)). This is close to my position on responsibility. A checkpoint protects the quality of the result. I would add the team's understanding as an explicit goal.

**Spec-driven development** puts a written specification before the code. In tools such as Kiro and Tessl, agents draft much of that text themselves ([InfoWorld](https://infoworld.com/article/4171332/four-cutting-edge-tools-for-spec-driven-development.html)). Writing down intent is necessary, and my own work started here. But a specification that an agent wrote and a person skimmed is again a textbook without exercises.

**Visual canvases** put people next to the agents, on a shared surface where they can step in while the work takes shape. GitHub describes its canvases as a place where "developers and agents can collaborate in real time" ([GitHub](https://github.blog/ai-and-ml/github-copilot/how-to-build-interactive-experiences-with-canvases/)), and Figma presents FigJam as a whiteboard for coding agents ([Figma](https://www.figma.com/blog/figjam-your-coding-agents-whiteboard/)). This is the form of work I have in mind. For me, its value depends on whether the drawing remains a sketch or becomes a model that the code is checked against.

Each camp has a piece I would keep: speed, responsibility, written intent and a shared view. A human-centered software factory tries to combine them so that the team still understands what it is responsible for. Established practices such as pair programming and code review also spread understanding. I see them as a complement and focus here on design.

## Three objections

**"This is UML and model-driven development again."** The idea is related, and the objection is fair. As I see it, one major weak point was maintenance: people had to keep models and code aligned by hand, and under pressure the code won. Agents change who does that work. They can compare the model with the code after every change and propose corrections. This has to happen from the start. In the project I described at the beginning, checks came only later, as a mitigation. The agents lost track there too, but they were working with long documents and without an explicit comparison. The model can also stay light, because not everything needs to be modelled. The price is that checks against the model can miss drift in the parts it leaves out.

This is also where the CAD comparison reaches its limit. A CAD system recalculates later steps by fixed rules. An agent does not. It may give a different answer the next time, and it may be wrong. What it derives therefore has to be checked, with deterministic tools wherever possible. I use the comparison for the way people work. It says nothing about how reliable agents are.

**"This will slow us down."** Not while you are still exploring. In that phase you want speed. Let an agent build a rough version without the usual process, try it, and learn what you actually want. That code is meant to be thrown away. What you keep is the insight, and it goes into the model of the real system.

Building the real system will probably be slower at the start, because thinking a design through takes time that accepting the first result does not. Clarification and checks also cost time and tokens. My bet is that the time comes back later, when the system has to be changed by people who still know why it is built as it is.

**"Nobody needs to understand the code any more."** This is the strongest objection, and some practitioners already work this way. In a [2026 study of people who build software engineering agents](https://arxiv.org/abs/2607.10856) by Yunbo Lyu (Singapore Management University) and colleagues, some developers handed diagnosis and repair back to the agent and relied on regression tests. In the survey, which had 80 valid responses, 53.9 percent rated returning maintenance to AI as "Very Effective" or "Essential". The authors nevertheless conclude that this "bypassed rather than repaid" what they call comprehension debt, a close relative of cognitive debt, while increasing dependence on AI.

I agree with half of the objection. I do not read most of the code either, but it is written so that I can understand it when I take the time. Architecture and coding guidelines make that possible, and in my experience agents benefit from them even more than people do.

And someone still has to be able to say what the system should do, judge whether a change is acceptable, and answer for the result. That requires an understanding of intent and structure, even if an agent writes and repairs every line. Without knowing the structure, nobody can make informed decisions about how the system should change. I expect uninformed decisions to add up quickly to what developers call a big ball of mud: a system in which everything depends on everything else. Changes then take longer, for people and for agents, and more of them break something.

I would not rely on agents to keep the structure clean on their own. In my experience they are good at tactical work, but they need close guidance in strategic work, and architecture is strategic work. A [2026 benchmark](https://arxiv.org/abs/2603.24755) by Gabriel Orlanski (University of Wisconsin-Madison) and colleagues points in the same direction. Agents extended their own code over several steps, and in 77 percent of the runs a growing share of the complexity sat in highly complex functions. The same happened in 53 percent of the human-maintained repositories, but more slowly. Prompts that asked for better quality improved the starting point and did not slow the decline. The benchmark measures functions and not architecture as a whole, so I read it as an indication.

Whether good code and clear rules help agents is less clear than my experience suggests. In one study, AI models refactored code that had been rated with a code quality metric. Five mid-sized models [broke well-rated code less often than poorly rated code](https://arxiv.org/abs/2601.02200). For Claude Sonnet 4.5 and Claude Code, the difference was not significant. Another study found that agents follow the instructions in context files such as AGENTS.md well, but that these files [do not generally raise the success rate](https://arxiv.org/abs/2602.11988). Neither study looks at architecture. My conclusion is that readable code and clear rules can help, but they do not remove the weaknesses of agents, which still hallucinate, follow instructions incompletely and act on unfounded guesses. In my project, they did not prevent the drift.

Could an agent not simply explain the structure when it is needed? For a single question, yes. But each explanation costs tokens and leaves nothing behind that the team could correct or build on. Without suitable tools, it also tends to be another wall of text. Working through it takes time and concentration, and on the human side these are the expensive resources. You also have to know enough about the system to notice which question to ask.

## What this is, and what would prove it wrong

This is a concept, not a product. It grew out of my work with Structured Cell Development (SCD), my own spec-anchored method for building software with agents, in which the specification is maintained along with the code, and out of working papers on keeping specification and code consistent, begun in September 2026. It also draws on many talks about software development with and without agents, most of which I know from transcripts or summaries. I discussed the ideas with colleagues and peers, especially in the AI developer group of the digitalHUB Aachen and in the Agent Builders Club Aachen, and developed them further in many dialogues with AI. None of this proves the concept, and I have no measurements that show it works.

After what I saw, I expect drift. The concept therefore has to include measures against it and check whether they work. Only use will show whether that is enough.

Three results would count against the concept:

- **The model drifts unnoticed.** If model and code move apart and the checks do not catch it, this approach repeats the problem it set out to solve.
- **Designing does not build understanding.** If people who design in the views cannot place a detail or predict the effect of a change better than people who only reviewed the result, even with the model at hand and months later, the central claim is wrong.
- **Understanding makes no difference.** If teams that do not understand their systems can change them just as safely over a longer period, then the effort is wasted.

The white paper describes how each of these could be tested, and where such tests fall short.

You can check your own team without any of this. Ask three people to sketch the architecture of your system independently, and compare the sketches. Where they disagree, your shared understanding has a gap. Then compare them with the code. Three people can agree on a picture that is out of date.

Agents can build and help with the design, but people must be able to explain it and judge its changes. The white paper [Human-Centered Software Factory: An Architecture Concept](whitepaper.md) describes the architecture.

## References

- Naur, P. (1985). Programming as Theory Building. *Microprocessing and Microprogramming*, 15(5), 253–261.
- Storey, M.-A. (2026). From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI. [arXiv:2603.22106](https://arxiv.org/abs/2603.22106).
- Lyu, Y., et al. (2026). How Do Practitioners Build SE Agents? Insights from a Mixed-Methods Study. [arXiv:2607.10856](https://arxiv.org/abs/2607.10856).
- Larkin, J. H., & Simon, H. A. (1987). Why a Diagram is (Sometimes) Worth Ten Thousand Words. *Cognitive Science*, 11(1), 65–100. [doi:10.1111/j.1551-6708.1987.tb00863.x](https://doi.org/10.1111/j.1551-6708.1987.tb00863.x).
- Borg, M., Hagatulah, N., Tornhill, A., & Söderberg, E. (2026). Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics. [arXiv:2601.02200](https://arxiv.org/abs/2601.02200).
- Gloaguen, T., et al. (2026). Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? [arXiv:2602.11988](https://arxiv.org/abs/2602.11988).
- Orlanski, G., et al. (2026). SlopCodeBench: Benchmarking How Coding Agents Degrade Over Long-Horizon Iterative Tasks. [arXiv:2603.24755](https://arxiv.org/abs/2603.24755).

---

*Written with the help of an AI agent. The ideas, the experience and the responsibility are mine.*
