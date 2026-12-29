---
title: "Human-Centered Software Factory: An Architecture Concept"
author: Artur Löwen
date: 2026-12-29
license: CC BY 4.0
---

# Human-Centered Software Factory: An Architecture Concept

*Artur Löwen · Version 1.1 · 2026-12-29 · Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

## Summary

Coding agents can produce software faster than a team can understand it. This paper describes a factory designed to prevent that: people lead the design, agents build and check, and the team can still explain its system and judge changes to it.

- [The system model](#the-system-model) records intent, behavior and decisions as small statements, each with its origin and status.
- People design in [connected views](#connected-views) of this model, in [short rounds](#the-design-loop) from coarse to fine.
- [Work items](#work-items) give agents a clarified task with a defined context, and they outlive the agent session.
- [Tests and code](#build-and-check) come from different agents, and every change is compared with the model.
- [Limits](#enforced-limits) are enforced by the environment, not by instructions to the agent.

This is a concept. Some parts exist in an earlier or unfinished form, but there is no complete factory and there are no measurements. The [last section](#limits-and-tests) says what is unresolved, how the concept could be proven wrong, and where a team can start.

## Scope and maturity

The article [Humans Design, Agents Build](article.md) argues that coding agents produce software faster than teams can understand it, and that design should become the main human work. It names four principles, but it does not say what a system built on them would look like. This paper does.

It is written for engineers, tech leads and CTOs who already use coding agents. You can read it without the article, though the reasons behind the concept are explained there.

The paper describes the building blocks of such a factory and how they work together: a model of the system, the views people design in, the units of work agents receive, the checks that compare code with the model, and the limits agents work within. File formats, schemas and the specific metrics a factory uses to measure itself are out of scope.

This is a concept. I have not built a factory that works this way from end to end, and I have no measurements that show it would.

Some building blocks exist in an earlier or unfinished form. The concept grew out of Structured Cell Development (SCD), my own spec-anchored method, in which the specification is maintained along with the code. SCD rests on the premise that decomposition matters twice: for the architecture, and so that a task fits into the context of an agent. It already divides work into tickets with dependencies, gives each ticket a defined context, and can start agents for tickets that are ready. In the project where I use it, findings are triaged before they become tickets, and a small tool shows what is in progress and what comes next. The drift described in the article happened in that project, so these parts alone do not prevent it. The section on the system model describes what went wrong. I am currently building a prototype of another part. It runs agent sessions in a sandbox, lets them request additional access, and hands the state of the work over to a new session. The system model, the connected views and the continuous comparison of model and code do not exist yet as described here.

Some parts rest on established practice, such as writing tests before the code or running untrusted processes in a sandbox. Others are open bets, above all that a model can stay in step with the code at a reasonable cost.

Several building blocks have close relatives: architecture decision records, requirements traceability, and architecture conformance checking. What I add is the combination: one model that people design in, agents receive their work from, and checks compare the code with.

The last section lists what is unresolved and how the concept could be proven wrong.

## Architecture at a glance

At the center is a model of the system being built. It records what the system is for, how it should behave, how it is divided into parts, and which decisions led there. People and agents both work from this model, but in different ways.

![People design in views of a shared system model. Work items are cut from the model and given to agents, who write code inside an enforced environment. Checks compare code and tests with the model and report findings to people.](images/architecture-overview.svg)

The upper row is where people work. They see the model through connected views, design in those views, and make decisions there. What they change is a change to the model itself, so there is no separate drawing that someone has to keep up to date.

The lower row is where agents do most of the work. A work item takes the part of the model that a change touches and turns it into a task. Agents write code and tests for it in an environment that restricts what they can read, change and send. Checks then compare the result with the model. They run outside the environment of the agent that wrote the code, so that it cannot loosen the check it is measured by. A check done by an agent runs under enforced limits of its own.

The way back from the checks matters most. They report their findings to the factory, where people can see them. A finding can mean that the code is wrong. It can also mean that the model is out of date, or that it never covered the case. If the intent is clear and the consequences are small, an agent can correct the code. Otherwise a person decides. Either way, most differences should become visible when they arise, instead of in a comparison months later.

Each building block serves one or more of the four principles in the article. Other designs could serve them too.

| Principle | What it requires | Building blocks |
|---|---|---|
| Design goes from coarse to fine | Seeing the whole and working on one detail at a time | System model, connected views, design loop |
| Decisions are part of the model | Reasons and dependencies recorded next to what they explain | System model, design loop |
| Agents build and check, people decide | Clear tasks, a rule for when to ask, limits that hold without trust | Work items, checks, enforced limits |
| Understanding is built along the way | People who work through the design, and a way back in after a break | Connected views, design loop, work items |

### A running example

One small example runs through the rest of this paper: a web application for booking meeting rooms. Employees look for a free room, book it for a time slot, and can cancel the booking. Two statements about it will come up again:

- **A rule:** a room can never be booked twice for the same time.
- **An early decision:** a booking is confirmed immediately, without approval, because most meetings are arranged at short notice.

Later, the company wants its large conference rooms to require approval. That sounds like one more field in a form. But it overturns an early decision, and other parts of the system rely on it. A request that is still waiting for approval may or may not block the room. The calendar has to show a state that did not exist before. Someone has to be told when a request is rejected.

An agent asked to "add approval for large rooms" can produce a working version of this quickly, and will have to settle each of these points on the way. The question for the architecture is whether the team finds out which points were settled, and how.

## The system model

In the project that led to this concept, which I developed with agents, each specification was at first small enough for the context of an agent. I underestimated what many rounds of changes would do to it. My first version of SCD did not distinguish between current state, planned changes and history. Amendments therefore stood next to the text they changed, and the documents grew much longer than I had expected. The agents were told to read the specification, but they often read long files only in parts, so they missed some of the content. As far as I can tell, this is how they lost track. The model described here is meant to avoid that. It consists of small statements that are connected to each other, and each one says where it comes from and whether it applies.

### Statements instead of documents

A statement says one thing about the system, small enough to be checked, questioned or replaced on its own. Better-structured documents could also separate current from planned. I chose small statements because a tool can assemble them into the context for one task, a test can refer to exactly one claim, and a change can be traced to what relies on it.

Different kinds of statements answer different questions:

| Kind | Question it answers | In the room booking example |
|---|---|---|
| Intent | What is this for? | Employees get a room without having to ask anyone. |
| Behavior | What can be observed from outside? | A booking is confirmed immediately. |
| Constraint | What must always hold? | A room is never booked twice for the same time. |
| Interface | What can other parts rely on? | Booking reports every confirmed or cancelled booking. |
| Quality | How well must it work? | A search for free rooms answers within one second. |
| Assumption | What do we take for granted? | Every employee has an account in the company directory. |
| Open question | What is not settled yet? | Does a pending request block the room? |

Decisions belong to the statements they settle. "A booking is confirmed immediately" carries its reason, that most meetings are arranged at short notice, and the alternative that was rejected, approval by the office team. Whoever wants to change the statement later finds the reason in the same place.

The kinds also tell agents and tools how to treat a statement. Behavior and constraints can be tested. A quality can be measured. An intent usually cannot be tested, but it helps to judge whether a solution makes sense. An open question must not be answered silently.

### A hierarchy for orientation, relations for consequences

The statements are arranged along the structure of the system. At the top is the system as a whole, below it are its functional areas, and further down the technical components. Each statement sits at the level where it applies. A rule for the whole system is recorded once at the top and holds for everything below it.

A hierarchy gives people a place to look, but it does not show what depends on what. That is the job of relations between statements, across the hierarchy: one statement relies on another, a test verifies a statement, a component implements it.

![The room booking system is divided into calendar, booking and notifications. A statement in the calendar and one in notifications both rely on the booking statement that a booking is confirmed immediately.](images/model-example.svg)

In the example, two statements in other areas rely on immediate confirmation. The calendar knows only free and booked slots, and the organizer is told about the booking right away. Neither statement mentions approval, so searching for that word would not find them. The relations lead to both.

Relations are only useful if they are correct. Where they can be derived from code, such as calls between components, a tool should derive them. Where they need interpretation, an agent can propose them and a person can confirm the ones that matter. Some will still be missing, and the model cannot promise that an analysis of consequences is complete.

### Where a statement comes from, and whether it applies

Two properties of a statement are easily confused. Its origin says who or what produced it: a person, an agent, or an observation in the code. Its status says whether it applies. Both are recorded separately. When a person confirms an agent's proposal, the status changes, but the origin does not.

While the change to the large conference rooms is being designed, the model might contain these statements:

| Statement | Origin | Status |
|---|---|---|
| A room is never booked twice for the same time. | Person | Current |
| A booking is confirmed immediately. | Person | Current |
| A booking for a large conference room needs approval. | Person | Planned |
| A pending request blocks the room. | Agent | Proposed |
| A booking can be cancelled after the meeting has started. | Observed in the code | Unconfirmed |

The last line shows why this matters. An agent has found that the code allows late cancellation. That is a fact about the code, but nobody has said that it is wanted. If it entered the model as an ordinary statement, an accident of the implementation would turn into a requirement.

A proposed statement suggests something new, an unconfirmed one describes what the code already does. Neither is binding yet. Confirming means that a person accepts a statement as binding. People can confirm a statement as they write it, or leave it as a proposal to discuss with the team or an agent first. A confirmed proposal for a change becomes planned, a confirmed observation becomes current. Planned and current statements are therefore both confirmed. They differ in whether the change has been built and checked.

### Current, planned and past

The current state consists of the statements that apply now. Behavior that was only observed in the code is not part of it until someone confirms it. A planned change is kept next to it and describes only the difference. In the example, immediate confirmation remains current until approval has been built and checked. Then the planned statement becomes current, and immediate confirmation is narrowed to all other rooms. Its old wording moves to the history together with the reason for the change. While a change is only partly built, checks report differences explained by its planned statements as expected. The statements become current when the last work item is finished.

An agent that fixes a bug in the meantime works against the current state and can see that a change is coming. It does not have to work out from a long document which paragraph still counts. The history stays available for anyone who asks why, but it is not part of the normal working context.

### What the model is not

**It is not the only source of truth.** The model is the source of intent, but the code contains behavior that nobody wrote down. Where the two contradict each other, neither wins automatically. The contradiction is a finding that has to be resolved.

**It is not complete.** Modelling every detail would repeat the maintenance problem of earlier model-driven approaches. There, as I see it, people had to keep model and code aligned by hand, and under pressure the code won. Here, agents and tools do most of the comparing, and the model stays light. A statement is worth recording if someone would otherwise have to guess: the intent, the rules, the boundaries between parts, and decisions that are expensive to reverse. What anyone can read from the code can stay there.

**It is not an agent's memory.** People and agents refer to the same statements. An agent can propose new ones, but cannot make them binding unnoticed.

## Connected views

A model made of hundreds of small statements can be searched and checked, but nobody can take it in by reading it from top to bottom. It would be a wall of text, only cut into smaller pieces. People need views: selected parts of the model, shown in a form that suits the question at hand.

The article describes understanding as three abilities: having an overview, placing a detail, and judging a change. Only the overview has to be in people's heads. The views support all three. They show the whole, they show each detail in its place, and they show what depends on it. They are meant to remove the effort of searching and assembling, but not the effort of thinking a design through.

### One model, several views

| Question | Suitable view |
|---|---|
| What are the parts, and how do they connect? | Structure diagram at several levels, for example following the [C4 model](https://c4model.com/) |
| What happens when someone uses the system? | The path of a request, highlighted in the structure diagram, or a sequence diagram where order matters |
| Which states can something be in? | State diagram |
| Which rules apply? | Table or text |
| What does it look like to the user? | The running system, or a prototype as long as there is none |

Not everything belongs in a picture. Exact conditions and edge cases are often clearer in a table.

Diagrams and tables are generated from the same model, so they describe the same system. Only the layout is stored separately, so that a diagram does not rearrange itself. People remember where things are: in a small [study by Czerwinski and colleagues](https://www.microsoft.com/en-us/research/wp-content/uploads/1999/01/interact99.pdf), participants found web pages in a layout they had arranged themselves about as quickly after several months as before. I assume that the same holds for diagrams, at least if people can arrange them themselves. The notation stays simple enough that anyone on the team can sketch it on a whiteboard.

The figure shows the planned approval for large rooms in two views. The structure view shows a new part, approval, that booking depends on; the arrows show which component calls which. The state view shows what the structure view cannot: a booking can now be requested or rejected.

![Two views of the same planned change. The structure view adds an approval component next to booking, calendar and notifications. The state view adds the states requested and rejected to the existing states confirmed and cancelled.](images/connected-views.svg)

### Designing in the views

People change the model where they look at it. Someone who draws the new state "Requested" starts a new statement. The drawing alone does not say when the state applies or why it is needed, so an agent suggests the wording and asks for the reason. Once the person confirms both, the statement is planned. Its origin is the person who drew it. Every other view that covers the statement then shows it too. Someone who moves a responsibility from one component to another expresses an intention, and an agent works out what follows from it and proposes the remaining changes. The proposal appears in the same views, marked as a proposal.

The conversation with an agent also starts there. A question or proposal is attached to the statement it concerns and opens in the view that shows it. Nobody has to search for the right passage first.

Each view leaves out what does not matter at its level. While the main parts are being decided, the wording of a rejection message is noise. It can be noted as an open point and stays visible as such, but it does not demand attention until its turn comes.

Agents are useful partners here. They can sketch alternatives, look for gaps, or argue against a design. For decisions with far-reaching consequences, people should first write down or sketch their own idea and only then look at the agent's. Otherwise it is easy to adopt the first plausible proposal without having thought the problem through. If the thesis of the article is right, that thinking is what builds understanding.

### Showing the system as it is

A view that shows only the design becomes fiction as soon as the code deviates from it. The views therefore also have to show the state of the code. Tools can derive much of the structure from it: which components exist, and which of them call each other. If booking sends its own emails instead of using notifications, that connection appears in the structure view as a deviation from the model.

Other things cannot be derived so directly, for example that several modules together form one functional area. An agent can suggest such a grouping, but it is an interpretation. It is marked as one and linked to the places in the code that support it. Once a person has confirmed it, a tool can check from then on that the code respects the boundary.

### Coming back after a break

Most people do not work on one system without interruption. I worked on mine in fragmented time, and I could no longer place the details as they piled up. With agents, the system can also keep changing while people are away. A person who returns needs an answer to three questions, and the model contains the material for all of them:

| Question | Example after two weeks away |
|---|---|
| What has changed? | A new state, "Requested", and a new component, approval, are planned. |
| Why? | Large conference rooms were often booked and then left empty, so the office team is to approve them. |
| What is waiting for me? | An agent asks whether a pending request should block the room. Work on the approval is paused until someone decides. |

The answers appear in the views the person already knows, with the changes highlighted, starting at the level of the whole system. From there they can follow a change down to the statement, its reason and the code.

A summary alone does not rebuild understanding. It is like reading a mathematics textbook: you can follow every step and still be unable to solve a problem on your own. Whoever wants to be sure can predict how the system behaves before looking: what happens if two people book the same room at the same moment? Where a test or the running system can answer, it does. Otherwise an agent points to the statements and the code that bear on the question, and the person judges. This is an offer for people who want to refresh their knowledge, not a test they have to pass.

## The design loop

Design is not finished before building starts. People find out what they want by seeing what they asked for, so the work runs in rounds:

1. **Design** in a suitable view, at the level of detail the current question needs.
2. **Record** what was decided, and why, as statements in the model.
3. **Build** a version. Agents do this within the constraints that already apply.
4. **Look at the result itself**, the running system or a prototype. A description of it is no substitute.
5. **Correct or refine**, and start the next round.

The first round should cover the whole system in rough form. For the room booking, that is one room, one user and one booking that goes all the way from the form to the calendar. Details follow one at a time.

Not every part deserves the same attention. Login, storage and email can use existing solutions with little design work. The booking rules are what this product is about, and that is where the rounds are worth their time. The exception is anything that is hard to change later, such as the data model. It needs careful design even if it looks like routine.

The loop only works if a round is short. If days pass between a decision and a result someone can look at, people start to decide several things at once, and it becomes hard to tell which decision caused which effect.

### Exploring with throwaway code

Sometimes an open question cannot be settled by thinking about it. Then an agent can build a quick version without the usual checks, only to find something out.

Take the open question from the example: does a pending request block the room? A prototype can try both answers. If requests do not block, two teams can plan their meeting around the same room, and one of them is turned down days later. If they do block, a forgotten request keeps the room empty. Both problems can be foreseen. How much they matter is harder to foresee: filled with realistic bookings, the prototype might show most large rooms as taken, although few of the requests are ever approved. That suggests an answer that was not in the original question: a pending request blocks the room, but it expires after one working day. The state view gains another planned state, "Expired".

That sentence is the result of the exploration. The code is not. It was built without checks and contains choices nobody looked at, so it stays separate from the product and is discarded. Someone goes through what was learned and decides which findings become statements in the model. Whatever else the prototype happened to do has no standing. Only then is the real version built.

### When an early decision changes

The approval for large rooms overturns the decision that every booking is confirmed immediately. The article compares this way of working with parametric CAD, where an engineer can change an early step and the system recalculates the later ones. In software, this takes several steps, and some of them need a person.

**First, the consequences become visible.** Starting from the changed decision, the relations lead to statements in other parts. The hierarchy leads to the other rules of the same part and up to the intent of the whole system:

| Affected | Consequence | Who acts |
|---|---|---|
| Intent: employees get a room without having to ask anyone | No longer holds for large rooms | Person decides whether the exception is worth it |
| Calendar: a slot is either free or booked | A third state is needed | Agent proposes, person confirms |
| Notifications: the organizer is told right after booking | Request, approval, rejection and expiry need different messages | Agent proposes, person confirms |
| Constraint: a room is never booked twice | Stays, and now also covers pending requests, since these block the room | Already decided by a person after the exploration above |
| Code and tests of the three components | Have to be adapted | Agent, after the decisions above |

**Then people decide.** The first line of the table is the most important one: the change contradicts what the system was built for. That may be justified, but someone should decide it knowingly. Agents can adapt code, but they do not rewrite the reasons behind other decisions. If a later decision loses its basis, it is presented to a person with a proposal.

**Then agents rebuild in steps, each limited to one component.** Existing code is changed instead of being thrown away, because it contains behavior that the model does not describe. If an interface between components changes, the old and the new form exist side by side until every component has moved to the new one.

The size of the consequences is itself useful information. If a small change to the design would touch half of the system, someone should look at it before any code is written. The division into parts may be wrong. A large rebuild also has a price that does not show up in agent costs: people lose part of the understanding they had of the old version.

### Constraints keep the rest stable

A CAD system arrives at the same result every time. An agent does not. If it adapts a component twice, it may produce two different solutions, and both may differ from the old code in places nobody asked about.

This is why constraints matter. They state what has to survive a change: rules such as "never booked twice", agreed interfaces, acceptance criteria, and decisions that have been confirmed. Constraints in this wider sense are all current statements that the change does not itself revise. Everything inside a component that cannot be observed from outside and is not covered by a constraint is free to change. Properties that are hard to observe, such as how secrets are stored or what happens under concurrent access, therefore have to be recorded, or they are not protected.

Between the two lies a gap: behavior that users can observe but nobody has recorded. The late cancellation from the earlier example is such a case. If a change touches it, it must not simply disappear, and it must not silently become a requirement. It is either recorded first or put before a person: was this intended, or did it just happen to work that way?

An agent will not notice every such case. The more a component has grown without recorded intent, the smaller the steps in which it should be changed.

## Work items

A planned change becomes one or more work items. A work item is the unit in which agents receive work, and it has exactly one person who is responsible for it. This is about accountability and does not limit who takes part. Others can discuss the work with that person, make suggestions or contribute knowledge they lack. But it is always clear who gives the agents an answer and who accepts the result.

Responsibility for one item does not mean that only one person can understand it. The whole team works with the same views and statements, and working on them is meant to build understanding. Not everyone needs the same depth in the whole system at all times, but everyone must be able to reach it: from the overview down to the statement, its reason and the code. A team that wants more can have a second person work through far-reaching changes, or rotate the responsibility for components.

The approval for large rooms could be split into four: extend the states of a booking, add the approval component, adapt the calendar, and adapt the notifications. The split follows the parts in the model, so that each item can be built and checked on its own.

Several changes can be planned at the same time. Because each one names the statements it relies on and the statements it changes, a tool can show where they meet. If they touch different statements and different components, they can usually run in parallel. The tool sees only what has been recorded, so the checks run again when the changes are brought together. If one builds on the other, it waits, or the interface between them is agreed first so that both can start. If two changes want opposite things from the same statement, no order helps. They are merged into one work item, and a person settles the contradiction.

### Clarify first, then let it run

Agents can work for hours without supervision, but not if they stop every ten minutes with a question. Many questions can be found before the work begins:

1. An agent reads the affected part of the model and the code, drafts a plan, and looks for the points where it would get stuck or have to guess.
2. It presents its questions together, each with the options, their consequences and a proposal.
3. The responsible person answers them, and says for concrete cases what should happen. What should the calendar show for a pending request? What happens if the approver is on vacation?
4. The answers go into the model. The cases become acceptance criteria.

If the responsible person considers a question far-reaching, they state an expectation before seeing the agent's proposal, as described for design decisions above. For such questions, the proposal stays hidden until then.

This phase does more than prepare the agent. The person works through the change in detail, at the moment when it can still be shaped at little cost. If the questions are only waved through, the work item may still succeed, but one of the main opportunities to build understanding is gone.

### The context an agent receives

An agent that searches for its own context may miss something important, or read an outdated paragraph and take it as valid. I saw signs of both in my own project. Here, the context is put together by a tool from the model: the statements the change touches, those that apply from the levels above, the interfaces to neighboring parts, the relevant decisions with their reasons, and the acceptance criteria. Which statements a change touches is proposed by an agent during clarification, by following the relations, and confirmed by the responsible person. The agent also gets the code of the components it changes.

For the work item on notifications, this includes the states of a booking and the interface through which booking reports changes. It does not include the rules for searching rooms. If the agent finds that something is missing, it can request further statements. Each request is recorded, because it shows that the selection was incomplete.

The context is a working copy of a part of the model. If it turns out to be wrong, the correction goes into the model, so that the next agent benefits from it too.

### Ask, or assume and record

Some questions only appear during the work. Whether an agent may answer them itself depends on two things: whether the intent is clear, and how far the consequences reach.

| Question during the work | What the agent does |
|---|---|
| What should the new internal class be called? | Decides. The choice is local and easy to reverse. |
| How long should the list of rooms be cached? | Decides, and records the assumption where the responsible person will see it. |
| Should the organizer be able to edit a pending request? | Stops this part and asks. The answer changes what users can do. |
| The interface to the calendar has no field for the new state. | Stops this part and asks. Other components rely on the interface. |

Stopping one part does not have to stop everything. The agent continues with work that does not depend on the answer, and the open questions are collected. After a night of unattended work, the responsible person finds one list of decisions instead of a series of interruptions.

The dangerous case is the question that is not asked. An agent may fill a gap without noticing that there was one. The rule above cannot prevent that, which is one reason why the result is checked independently of the agent that built it.

### The work item outlives the session

An agent session ends at some point: the context is full, the process crashes, or another model is better suited for the next step. The state of the work must therefore not live in the conversation. It belongs to the work item: the answers and decisions, the recorded assumptions, the open questions, the state of the code and the results of the checks.

The state is saved during the work, so that a crash loses little. A session that ends normally adds a handover: what was done, what is open, what comes next. The next session starts from there instead of the old conversation. It can be run by an agent from a different vendor, or it can be supervised by a different person if the responsibility has changed hands. The transcript is kept so that people can trace what happened, but nobody should have to read it to continue.

### Learning from interruptions

Each question that comes up during the work raises another one: could it have been asked before? If the same kind of question appears repeatedly, something is missing in the clarification or in the model. The number of interruptions alone says little, because it also drops when agents guess more often.

This is an instance of Goodhart's law, best known in Marilyn Strathern's wording: "When a measure becomes a target, it ceases to be a good measure." A factory has to measure itself in order to improve, but people and agents can both improve a number without improving what it stands for. No metric should therefore stand alone. Each one needs a counter-metric that gets worse when the first is improved at the expense of the actual goal. Which metrics are suitable is beyond the scope of this paper.

## Build and check

The article begins with specification and code that had drifted apart in every component, although every change had gone through the specification first. Nothing had compared the two explicitly. This section describes how that comparison becomes part of every change.

### The implementer does not write its own tests

An agent that writes both the code and the tests can misunderstand a requirement and then confirm its own misunderstanding. The tests pass, and the error is well hidden. The work is therefore divided:

1. The solution is outlined first: which components change, and what their interfaces look like.
2. One agent derives tests from the statements and acceptance criteria in the model. It does not see the new implementation, because that does not exist yet.
3. The tests are run before anything is built. Tests for new behavior have to fail, otherwise they prove nothing about the change. Tests for behavior that should stay the same have to pass, now and afterwards.
4. Another agent writes the code until the tests pass. It cannot change them. If it considers a test wrong, it says so, and the question is settled outside its session.
5. The code is cleaned up, with the tests still in place.

![Tests and code are both derived from the system model, but by different agents. Checks compare the code with the tests and with the model. A finding that holds means that the code is wrong, that the model is outdated, or that a case is missing.](images/build-and-check.svg)

Each test refers to the statement it verifies. For the constraint "a room is never booked twice", there is a test in which two people book the same room at the same moment, and as part of the approval work, one in which a request meets an existing booking. In the other direction, the model shows which statements have no test at all.

Whether the tests are any good can be checked as well. A tool introduces small errors into the finished code, for example by leaving out the check for pending requests. If no test fails, the tests have a gap. This is known as mutation testing.

### Comparing model and code

Passing tests show that the code does what the tests expect. They do not show that model and code still match. That takes several kinds of checks, and the more reliable ones come first:

| What is compared | How | Example of a finding |
|---|---|---|
| Structure | A tool derives components and calls from the code | Booking sends emails directly, although the model assigns this to notifications |
| Behavior | Tests linked to statements | An expired request still blocks the room |
| Links | A tool looks for statements that changed while their tests or code did not | The expiry was changed from one day to two, but the test still expects one |
| Meaning | An agent that did not write the code compares it with the statements | The code allows a booking to be cancelled after the meeting has started, and no confirmed statement covers that |

The first three are repeatable, provided the tests themselves are stable. The last one is not: an agent can overlook a deviation or report one that does not exist. Its findings are pointers for someone to follow up and no proof. But it is the only one of the four that looks for behavior nobody has written down. The structure check can only reveal connections that nobody recorded.

The checks run with every change, before it becomes part of the product. A deviation is easiest to resolve when it has just appeared, because the change that caused it is known and the reasons are still fresh. A periodic comparison of the whole system is still useful, since small deviations can escape the check of a single change.

A component can match the model and still become harder to read and change with every round. Tools should therefore also track complexity and duplication over time, and check coding guidelines where they can. A rising trend does not contradict the model, so it is handled separately: an agent proposes a cleanup. If the cleanup would change the structure, a person decides.

### What happens with a finding

First, the finding itself has to hold: the test may be wrong or outdated, or the checking agent may be mistaken. If it holds, there are three main explanations:

- **The code is wrong.** The statement is confirmed and the code does not follow it. An agent corrects the code.
- **The model is outdated.** The code does what is wanted today, and nobody updated the statement. An agent proposes the update, and a person confirms it.
- **A case is missing.** No confirmed statement covers it. Late cancellation is such a case. Someone has to decide whether that is wanted, and the answer becomes a statement.

The first two look the same to a check: a statement and code that contradict each other. An agent may resolve the contradiction itself only if the statement is confirmed and is either current or part of the change being built, the consequences are small, and the agent can show evidence for its reading. Consequences count as small if the correction stays inside one component, is easy to undo, and touches no interface, stored data or permissions. The agent then corrects the code and reports what it did. In all other cases a person decides, and a confirmed statement is never changed without one.

If a deviation cannot be resolved right away, it can be accepted for a time. It is then recorded together with a reason and the person who accepted it. A known deviation is much less harmful than one that nobody has noticed.

### What people check

People do not read every line, but they should not simply look at green check marks either. The responsible person receives a short report: which statements were changed, which evidence exists for each, which assumptions the agent made, and what could not be verified. The idea of handing the reviewer claims with their evidence comes from a [video on reviewing AI code](https://www.youtube.com/watch?v=ntSINXXJgN4) by Herbert Degano. What could not be verified is the most important item, and an agent asked for a summary may leave it out. As far as possible, a tool therefore assembles the report from the results of the checks.

How closely someone looks depends on how far a mistake would reach and how hard it would be to undo. A new text in a message can go through with passing checks. A change to the data model or to who is allowed to approve bookings deserves a person's full attention, and that includes the code where necessary.

### What this does not solve

If a statement in the model is wrong, tests and code will faithfully implement the wrong thing. Separate agents help against careless mistakes, but agents based on the same language model may share the same misunderstanding. And a system that already exists starts with code, not with a model. Its first comparison will produce many findings at once, and working through them takes people's time.

Checks can show where model and code differ. Whether the model says what people want is something only people can judge.

## Enforced limits

Agents that work unattended need freedom to act. They can only have it if a mistake cannot do much damage. An instruction such as "never touch the production database" is not enough for that, because an agent can misread it, forget it, or be talked out of it by text it finds in a file. Whatever must not happen has to be prevented by the environment the agent runs in, whether the agent cooperates or not.

### Two layers with different purposes

| Layer | Purpose | Example |
|---|---|---|
| Environment, enforced by the operating system or a virtual machine | Prevents damage | The agent can write only to its own working copy and reach only listed network addresses |
| Permission settings of the agent tool | Keep the work flowing | Running tests needs no confirmation, installing a new package does |

The second layer is useful, but it is not a security boundary. If it fails, the first one has to hold.

### What the environment controls

- **Files:** An agent writes only in the working copy of its work item. Tests are read-only for the agent that implements. The rules and checks it is subject to are out of its reach.
- **Network:** Connections are blocked unless they are on a list, such as the package source and the model provider.
- **Credentials:** Apart from the login of the agent tool itself, secrets are not visible to the agent. Actions that need them, such as pushing code, are carried out by a separate component after the checks have passed.
- **Production:** Agents that build have no access to production systems or real user data.

What an agent may do follows from the work item. The one that adapts the notifications needs neither write access to the approval component nor a connection to a real mail server.

Texts from outside deserve special care. An issue, a log file or a web page can contain instructions meant for the agent. Simon Willison calls the combination of access to private data, exposure to untrusted content and the ability to communicate externally the [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): with all three, an attacker can get an agent to hand over private data. No agent should therefore have all three at once. One that reads issues from strangers, for instance, does not also get access to secrets and an open network connection. The agent that writes code cannot fully meet this rule: it sees private code, the packages it installs are untrusted content, and it needs a connection to at least the model provider. Its risk is reduced, not removed. For this agent the short list of network addresses matters most, and every address on it that accepts uploads weakens the protection.

One credential is hard to keep out: the login of the agent tool itself. The tool needs it to reach the model provider, and commands that the agent runs in the same environment could read it. With an API key, a proxy outside the environment can add the credential. With a subscription login, the terms of the provider may rule that out. The login then stays inside, and the list of network addresses has to limit where it could be sent.

The provider also receives the code the agent works on, and whether that is acceptable has to be decided when the provider is chosen.

Actions that cannot be undone, such as publishing something or deleting data, are only proposed by agents. A person approves them. Such approvals have to stay rare, because people who confirm something every few minutes stop reading. Anthropic calls this [approval fatigue](https://www.anthropic.com/engineering/claude-code-auto-mode) and reports that users of its coding agent accept 93 percent of permission prompts. The number alone does not prove that nobody reads them, since most prompts are probably harmless.

### Independent of the vendor

Limits, work items and the model belong to the factory, independent of any agent tool. The rules are written down once and translated for each tool. This makes it possible to use different models for different tasks, for example one for implementing and another for comparing code with the model, and to replace a tool without losing the state of the work.

These limits contain damage. They do not make the result correct, and no isolation is perfect. How strict they have to be depends on what is at stake: an internal booking tool needs less than a system that handles payments.

## Limits and tests

### What is unresolved

Several points in this paper are assumptions that only use can confirm:

- **The effort for the model.** Statements, relations and decisions have to be maintained. Agents can do much of that work, but people have to confirm what matters. Whether this takes less time than it saves is open.
- **The cost of the factory itself.** Most of the tools described here would have to be built and maintained. Clarification, separate agents and checks cost tokens and time, which works against short rounds. The person responsible for a work item can become the bottleneck.
- **The right amount of detail.** The paper says that a statement is worth recording if someone would otherwise have to guess. In practice, two people will draw that line in different places.
- **Missing relations.** An analysis of consequences is only as good as the relations it follows. How many are missing usually becomes clear only when something breaks.
- **Comparing the meaning.** Tools can compare structure more reliably, as far as it can be derived from the code. Whether code does what a sentence says is judged by an agent, and how often it is wrong has to be measured for each project.
- **The number of confirmations.** The paper asks people to confirm statements, relations, updates and exceptions. Each one makes sense on its own, but together they can become the flood of approvals that nobody reads any more.
- **Approval instead of design.** The concept fails if agents produce the model and people only approve it, even if they read every proposal. Many steps in this paper have that form. Because the model keeps the origin of each statement, a team can at least see how much of its design began as an agent's proposal.
- **The level of understanding.** The concept assumes that knowing intent and structure is enough, and that people go deeper when they need to. In my project, I had neither the views nor the time for that. The views are meant to make going deeper cheap enough to happen even under time pressure. Whether they do is open.
- **Existing systems.** In the running example, the model has existed from the beginning. For most systems there is none. It is unclear how much of an existing system has to be modelled before the model becomes useful.
- **Discipline under pressure.** When a deadline is close, questions get waved through and predictions skipped. The factory can make this visible, but it cannot prevent it.

### How to test the concept

The article names three results that would count against the concept. With the building blocks described here, each of them can be examined. For the third, this paper compares parts of one system, which is more practical than comparing whole teams:

| Result that would count against it | How to test it |
|---|---|
| The model drifts unnoticed | At regular intervals, someone who did not work on the changes compares a random sample of statements with the running system. Deviations that the checks had not reported count against the concept. Deliberately planted deviations show how many the checks catch. |
| Designing does not build understanding | Three groups place given details and predict the effect of the same change before it is built: people who designed a part in the views, people who designed a comparable part without them, in a chat and in text, and people who only reviewed the first part. All may use the model, but the second group sees it only as text. Accuracy and time are recorded, soon after the design and again after several months. If the first group is no better than the reviewers, designing gave no advantage. If it is no better than the second group, the views added nothing. If its advantage is gone after some months, the views have not kept the understanding alive. |
| Understanding makes no difference | Over a longer period, changes to parts that someone can explain are compared with changes to parts that nobody can. If both cause equally many failures and equal rework, the effort was wasted. |

Before a test starts, the team writes down which result would count as a failure. The effort for the model is recorded and compared with the rework it prevents. The second group in the second test matches my own experience: I discussed every change in a chat and still could no longer place the details. The test should also include people who only confirmed an agent's proposals.

None of these tests is a clean experiment. In a small team the numbers are low, and several groups make them lower still. The people know each other, two parts are never fully comparable, and whoever designs a part may have known more about it from the start. Parts that nobody can explain are often the more complicated ones and would fail more often anyway. The third test also takes years. The results would be indications, and they should be published even if they are unfavorable.

### Where to start

Nobody needs the whole factory to try the idea. A team can begin with one component that changes often:

1. Write down its intent, its rules and its most important decisions as single statements, and mark what is current and what is planned.
2. Link the existing tests to these statements, and see which statements have none.
3. Compare the statements with the code before every change is accepted.
4. After a few weeks, ask two people to predict what a planned change will affect, and compare their answers with what happened.

If the comparison finds nothing and the predictions are right, the component probably does not have the problem this paper is about, or the checks are too weak to show it. If the comparison does find something, the team has learned about its system what passing tests did not show. And if keeping the statements up to date costs more than the findings are worth, that counts against the concept.

The purpose of all these building blocks is that the people responsible for a system can still explain it after agents have built it, and can decide with good reason how it should change.

## References

- Anthropic (2026). [How we built Claude Code auto mode: a safer way to skip permissions](https://www.anthropic.com/engineering/claude-code-auto-mode).
- Löwen, A. (2026). [Humans Design, Agents Build: The Case for a Human-Centered Software Factory](https://github.com/arturloewen/human-centered-software-factory/blob/main/article.md).
- Brown, S. [The C4 model for visualising software architecture](https://c4model.com/).
- Czerwinski, M., van Dantzich, M., Robertson, G., & Hoffman, H. (1999). [The Contribution of Thumbnail Image, Mouse-over Text and Spatial Location Memory to Web Page Retrieval in 3D](https://www.microsoft.com/en-us/research/wp-content/uploads/1999/01/interact99.pdf). INTERACT '99.
- Degano, H. [How I Review AI Code (From an Amazon Senior Engineer)](https://www.youtube.com/watch?v=ntSINXXJgN4). Video.
- Strathern, M. (1997). 'Improving ratings': audit in the British University system. *European Review*, 5(3), 305–321.
- Willison, S. (2025). [The lethal trifecta for AI agents: private data, untrusted content, and external communication](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).

---

*Written with the help of an AI agent. The ideas, the experience and the responsibility are mine.*
