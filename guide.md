# Using the guide

*Pick one real point of friction, keep only what earns its upkeep, and see what becomes easier next.*

Most messy debugging sessions leave useful scraps behind: a replay script in `/tmp`, a few weird test payloads, a SQL query that finally exposed the broken rows. Some of those scraps belong in the repository. Plenty of them do not, because keeping them working as schemas and libraries move turns into a second job nobody signed up for.

This guide is about making that call and shaping the things you keep so a teammate can actually use them without pinging you on Slack. None of the patterns require a platform team or a quarterly roadmap item. You can try one on a Tuesday afternoon inside the codebase you already have.

## Start with something that already hurt

Pick a real task that recently burned an afternoon. Maybe the last two billing bugs forced someone to rebuild the same broken subscription state by hand. Maybe a 2 a.m. timeout left on-call grepping raw container logs for an hour. Maybe reviewers keep leaving the same comment about billing handlers importing the payment SDK directly. Write down what happened, where the time went, and who got stuck.

Successful work is another starting point. If a migration went smoothly because someone spotted a problem and adjusted the plan, a [successful work investigation](./patterns/successful-work-investigation.md) can reveal what made that possible. You need not wait for an outage to learn how the team operates.

"We need better developer experience" can justify almost anything and proves nothing later. "A new engineer cannot reproduce the duplicate-payment bug without pulling the original author into a call" gives you something concrete to test against.

Before you automate or wrap a recurring chore, check whether you can just eliminate it. If someone runs a repair script every Monday because a webhook handler drops idempotency keys, fix the handler instead of putting a nicer CLI on the repair script.

When the underlying work is staying around, jump straight to the pattern closest to your problem:

- [Reproduce a hard failure](./patterns/persistent-reproducer.md), [instrument a production blind spot](./patterns/incident-to-instrument.md), [build awkward states cheaply](./patterns/scenario-builders.md), [check business guarantees](./patterns/executable-invariants.md), or [compare a replacement against legacy code](./patterns/differential-verification.md).
- [Contain a dependency mess](./patterns/architectural-ratchet.md), [turn a repeated review catch into a check](./patterns/review-comment-to-guardrail.md), [package an investigation so someone else can run it](./patterns/capability-command.md), or [check whether the next person finds the knowledge you kept](./patterns/verified-retrieval.md).
- [Investigate why a difficulty keeps recurring](./patterns/friction-to-hypothesis.md), [test competing designs on real cases](./patterns/competing-prototypes.md), [gather evidence before deleting old code](./patterns/subtraction-investigation.md), or [check whether an earlier tool paid off](./patterns/investment-retrospective.md).
- [Combine existing capabilities for a new task](./patterns/capability-composition.md), [get useful feedback sooner](./patterns/shorten-the-learning-loop.md), or [keep customer situations usable across product and engineering](./patterns/reusable-domain-scenarios.md).

## Use the task already open

The fix passes. The pull request is nearly ready. Your terminal still holds the command that finally made the failure make sense. This is a good moment to decide what deserves to survive the session.

[Every's Compound Engineering guide](https://every.to/guides/compound-engineering) gives that decision a place in its plan, work, review, compound loop. The useful borrowing is the habit: finish a piece of work by improving how the next one starts. Here is a small version to try without adopting a new tool or process:

1. **Recover the context.** Before changing code, find the current rule, a relevant past failure and the checks already available. Could those checks make a simpler design or a useful experiment practical now? State the expected behavior and any question the evidence cannot answer. A plan can fit in the issue; it needs enough detail to expose a wrong assumption.
2. **Make the change and check it.** Keep expected behavior anchored in a reviewed requirement or worked example. For a bug fix, watch the check fail on the broken behavior and pass on the correction. Review changes to the expectation as carefully as changes to the implementation.
3. **Take a compounding pass.** Ask what made this task harder than it needed to be. Repair an existing check, retain a useful input, or put a missing explanation where the next person will look. Keep the smallest thing likely to help again. An ordinary fix may leave nothing extra worth maintaining.
4. **Try the next use.** On the next related task, see whether someone finds and uses what you kept. A teammate or fresh agent session can rehearse this sooner. If you have to paste in the answer, discovery still needs work. [Verified retrieval](./patterns/verified-retrieval.md) shows how to check this without mistaking a convincing explanation for success.

When a plan missed a recurring question, add that question to the relevant planning guidance. If it missed an unusual detail that will never recur, leave the explanation with this change. A long checklist of every surprise you have ever had is a surprisingly good way to hide the next important one.

## Walk one fix through the loop

The [billing lab](./examples/README.md) is a synthetic example you can run from this repository's root. Imagine you have just diagnosed a payment being applied twice. The retained scenario has an unpaid invoice for 2,400 minor units and two deliveries of the same event. Its reviewed expectation is explicit: 2,400 paid, one event applied. The runner does not derive that expectation from the handler.

Run these commands separately:

```sh
python3 examples/billing_lab.py replay --implementation buggy
python3 examples/billing_lab.py replay --implementation fixed
```

The first reports 4,800 paid and two applied events, then deliberately exits 1. The second keeps the same input and expectation, reports 2,400 and one, and exits 0. You now have evidence that this particular check detects the mistake.

For the compounding pass, keep the [scenario](./examples/scenarios/duplicate-payment.json), the command and the explanation of the expectation. In an application repository, put the check in the existing suite and link to it from the handler's documentation. A separate replay framework can wait until something needs it.

Suppose the next change proposes adding another worker. Give a teammate or fresh agent session that task through the repository's normal entry point. Does it discover the replay and its limits before proposing a design? The lab's fixed handler only deduplicates sequential deliveries in memory. A green replay provides no evidence about concurrent workers, crashes or durable transactions. A useful handoff leads the next engineer to name and investigate that gap.

The PR note can stay short: *Kept the duplicate-delivery case and its expectation. Linked it from the handler docs. Revisit when webhook processing gains another worker or persistent storage.* That sample note describes adapting the lab to an application; the lab itself remains a single-process teaching tool.

To follow this same payment into the next change, try [One payment, changing assumptions](./examples/evolving-billing/README.md). It carries the retained case through restarts, interrupted writes and a replacement, then changes the identity rule and checks which earlier capabilities remain useful.

## Give the method to the next investigator

A useful result and a useful way of getting to it are different things. Keep the decision about one export near the export. Keep a method for finding hidden consumers somewhere the next removal investigation can discover it. [Investigation to skill](./patterns/investigation-to-skill.md) explains how to try that method on a different task, including a case where deletion is the wrong answer.

The collection has three small [experimental skills](./skills/README.md), readable by people and compatible agents. Try the [compounding pass](./skills/compounding-pass/SKILL.md) with the diff and review findings from a completed task. It proposes a small investment or no change. Try the [subtraction investigation](./skills/subtraction-investigation/SKILL.md) with one removal candidate, or [technical review](./skills/technical-review/SKILL.md) with a changed example. You can give an agent the file directly; no plugin is required.

If you keep having to interrupt a task, [Earned delegation](./patterns/earned-delegation.md) helps turn those interventions into a better environment. Start with a specific type of work and a narrow permission boundary. If the next attempt needs less coaching while still meeting the same evidence standard, that is useful feedback. A new risk or changed requirement may mean the work needs to come back to its owner.

## Reuse is not compounding

Keeping more scripts and tests does not automatically make a team faster. Look at what later work actually establishes:

| Outcome | What it looks like |
| --- | --- |
| Accumulation | A reproducer is available in the repository; nobody has needed it again yet |
| Recurring return | A replay command that saves an hour whenever a payment bug comes back |
| Complementarity | A scenario builder and an independent invariant check answer more together than either can alone |
| Compounding | A scenario builder written for one incident that later makes invariant tests and a migration comparator cheap to build |
| Failed investment | A helper's setup and upkeep cost more than the benefit observed across its intended uses |
| Negative compounding | Brittle checks delay repairs; engineers bypass them, more faults accumulate, and the next repair becomes harder still |

An expensive tool can be a failed investment without creating a reinforcing cycle. To call it negative compounding, identify how its costs make the next improvement harder. The same discipline applies in the other direction: reuse alone does not establish positive compounding.

Recurring returns are completely fine; plenty of useful tools stop there and still earn their keep. For a compounding claim, ask: **which later capability became cheaper or more effective to build, and what evidence connects that benefit to the earlier investment?**

## Combine patterns when the work calls for it

These are possible routes through a larger change. Start where the evidence is missing, and add the next capability only when the task needs it. [Capability composition](./patterns/capability-composition.md) gives a small exercise: name the work you want to make possible, try a few relevant capabilities together, and identify what still needs building. A capability means someone can reliably do the job under stated conditions; possessing the tools is only part of it.

### Keep the problem open to question

Before improving a recurring process, ask whether its purpose still holds. If every deployment needs a senior engineer's approval, investigate what the approval protects before automating its paperwork. [Challenge the premise](./patterns/friction-to-hypothesis.md#challenge-the-premise) covers how to examine the rule with its owner.

Make room for a different kind of investment too. A small prototype may reveal that the integration you keep repairing could disappear under another design. A recovery rehearsal may preserve understanding that routine automation no longer exercises. Improving today's work, exploring alternatives and preserving the ability to respond are all legitimate uses of engineering effort. Name which one you are trying and judge it accordingly.

### Carry domain knowledge into the next question

Use [reusable domain scenarios](./patterns/reusable-domain-scenarios.md) when product, support and engineering keep reconstructing the same situation. Keep the observed case, the reviewed rule and the unresolved question distinguishable. Feed that case into [scenario builders](./patterns/scenario-builders.md) only after its expectation is understood.

If the next uncertainty concerns customer behavior, return to customers. If it concerns implementation, use a small check. [Shorten the learning loop](./patterns/shorten-the-learning-loop.md) helps choose evidence that can arrive while the decision is still open.

### Make a difficult subsystem replaceable

Capture a repeatable bug as a [persistent reproducer](./patterns/persistent-reproducer.md). When several cases need the same setup, [scenario builders](./patterns/scenario-builders.md) can supply inputs to [executable invariants](./patterns/executable-invariants.md) and later [differential verification](./patterns/differential-verification.md). The same inputs and expected outcomes can then check a replacement. A [subtraction investigation](./patterns/subtraction-investigation.md) checks the remaining obligations before removing the old path.

Stop at the reproducer if there is only one useful case. If old and new implementations agree but the business rule is unsettled, resolve that rule before expanding the comparator.

### Use AI to investigate recurring friction

Suppose review repeatedly stops at the same payment question. Ask an assistant to examine a few relevant changes, preserve links to the passages behind its grouping, and suggest explanations that would lead to different repairs. Include changes where review went smoothly. You might find that the delivery contract is hard to discover, the test setup is expensive, or the business rule remains undecided. [Friction to hypothesis](./patterns/friction-to-hypothesis.md) helps choose a small investigation that can tell those situations apart.

Keep the work inside the current task. A missing route calls for [verified retrieval](./patterns/verified-retrieval.md); a missing replay may justify a [persistent reproducer](./patterns/persistent-reproducer.md). A disputed payment rule needs its owner. Ask AI to help gather evidence, draft a check or find a counterexample, while keeping the expected behavior grounded in the reviewed contract.

The next related change tells you whether the repair helped. Count review, rework, false matches and upkeep as well as preparation time. If this way of investigating becomes a routine, review it with an [investment retrospective](./patterns/investment-retrospective.md#review-the-way-you-look-for-improvements). Stop generating suggestions that nobody can use.

A colleague can rehearse the same case to learn how the system works. Another team can try it when the conditions fit. Neither is a mandatory step, and either may reveal that the proposed repair is unnecessary. The [learning exercise in the evolving lab](./examples/evolving-billing/README.md#try-the-investigation-with-an-ai-assistant) gives you a small case to try; [Compounding learning](https://grove.github.io/engineering-that-compounds/essays/compounding-learning.html) develops the argument behind it.

### Reduce recurring review work

Turn an agreed, detectable correction into a [review comment to guardrail](./patterns/review-comment-to-guardrail.md). If legacy violations prevent adoption, an [architectural ratchet](./patterns/architectural-ratchet.md) can allow cleanup without accepting new violations. A [capability command](./patterns/capability-command.md) is useful when running the check still needs hidden setup.

If the comments look similar but the proposed fixes keep changing, first check whether they share a cause with [friction to hypothesis](./patterns/friction-to-hypothesis.md). Repeated wording is insufficient grounds for a new rule.

Keep the existing test command if it already works. Leave disputed design choices with reviewers; a noisy rule can cost more attention than the original comment. Revisit the combined burden with an [investment retrospective](./patterns/investment-retrospective.md).

### Delegate one kind of task

Use [verified retrieval](./patterns/verified-retrieval.md) when someone repeatedly misses existing guidance. If the difficult part is the method of investigation, [investigation to skill](./patterns/investigation-to-skill.md) can preserve and rehearse that method on another problem. [Earned delegation](./patterns/earned-delegation.md) uses the resulting evidence to revisit the scope of work that can be handed off.

Keep the boundary narrow until unfamiliar tasks meet the same acceptance standard with less total supervision and rework. A missing business decision needs its owner, even when a procedure is easy to find.

### Let a recurring job run on its own

Suppose a service gets several routine dependency updates a week. An engineer can already ask an agent to prepare the lockfile and run the tests. The next experiment is to find out whether someone needs to start each update at all. The following is an adaptation sketch for a team with a dependency updater and CI, not a runnable dependency-management bot.

| Part of the job | What to put in place |
| --- | --- |
| Discover | A scheduled updater checks an explicit list of dependencies; record all eligible versions and missed or failed attempts |
| Prepare | A disposable branch and isolated test environment; restrict changed files, dependency scope and credentials |
| Check | A [capability command](./patterns/capability-command.md) for the normal suite, with [executable invariants](./patterns/executable-invariants.md) for behavior the service relies on |
| Decide | Initially a person reviews every candidate; later a separately enforced policy may accept eligible changes whose exact integrated candidate passes all required checks |
| Follow up | Normal release and recovery procedures, a visible queue of failures and an owner who can suspend the automation |

You can rehearse the verification part with the existing [evolving billing lab](./examples/evolving-billing/README.md). Run these separately from the repository root:

```sh
python3 examples/evolving-billing/replay.py verify --implementation atomic
python3 examples/evolving-billing/replay.py verify --implementation split
```

The first command should exit 0; the second deliberately exits 1 because interrupted writes can leave a recorded event without its payment. A caller can use the status to stop a candidate from proceeding and preserve the diagnostic output for investigation. The lab exercises synthetic storage behavior, not dependency compatibility or production safety. In a real job the independently maintained check must run against the proposed candidate; a green result from an older commit or a check the candidate has weakened is not sufficient.

Try the actual workflow with a narrow allowance and human review. Use [earned delegation](./patterns/earned-delegation.md) to examine interventions before expanding that allowance. If a job keeps stopping because it cannot obtain a useful explanation from a test failure, improve the command's output. If it stops because a dependency changes the meaning of a timestamp, someone needs to settle that meaning. Do not let the job change its own acceptance rules or permissions. Keep the ordinary release safeguards.

Count time spent on discovery, coordination, exceptions, review and recovery, as well as building and maintaining the job. An unattended completion is useful only if the required outcome is actually met. Sample successful runs and compare them with the same work before automation; do not count a missed update as a saving.

The next investment might be a runtime-upgrade rehearsal using the same isolated setup, retained cases and acceptance command. Keep a note of which pieces transfer and which need new work, and revisit the cost with an [investment retrospective](./patterns/investment-retrospective.md). Running the same check every week earns recurring returns; making that new rehearsal cheaper to build is the possible compounding step. The [automation essay](https://grove.github.io/engineering-that-compounds/essays/automating-the-work-of-engineering.html) works through the economics of this example.

## How patterns reinforce and pull against each other

These patterns do not always point in the same direction. Some stack cleanly; others create real tension you have to manage on purpose.

| Pattern pair | How they interact |
| --- | --- |
| [Scenario builders](./patterns/scenario-builders.md) + [Executable invariants](./patterns/executable-invariants.md) | Reinforce each other, with a catch: defaults baked into builders can silently shrink what your invariants actually test |
| [Persistent reproducer](./patterns/persistent-reproducer.md) + [Incident to instrument](./patterns/incident-to-instrument.md) | Complementary sides of failure debugging: replay deterministic bugs locally, instrument emergent production failures |
| [Executable invariants](./patterns/executable-invariants.md) + [Differential verification](./patterns/differential-verification.md) | Invariants stop a migration comparator from blindly treating legacy bugs as expected behavior |
| [Review comment to guardrail](./patterns/review-comment-to-guardrail.md) + [Architectural ratchet](./patterns/architectural-ratchet.md) | Ratchets make strict rules adoptable in messy codebases without blocking releases |
| [Differential verification](./patterns/differential-verification.md) + [Subtraction investigation](./patterns/subtraction-investigation.md) | Proving a replacement covers real cases clears the main blocker to deleting old code |
| [Architectural ratchet](./patterns/architectural-ratchet.md) vs. [Competing prototypes](./patterns/competing-prototypes.md) | Real tension: ratchets lock existing boundaries down, while spikes sometimes need to cross them to test a new shape |
| [Capability command](./patterns/capability-command.md) / [Guardrails](./patterns/review-comment-to-guardrail.md) vs. human understanding | Making checks effortless can hide how the system works unless failure output and walkthroughs keep the mental model visible |
| [Verified retrieval](./patterns/verified-retrieval.md) + [Capability command](./patterns/capability-command.md) | Finding the right check and running it correctly are separate jobs; rehearse both |

## Use the tenfold ambition to choose the next investment

Our distant aim is to become [ten times as effective with AI](https://grove.github.io/engineering-that-compounds/essays/what-would-ten-times-look-like.html), within sustainable working hours and with at least the same standards of care. Use that ambition to question where worthwhile work gets stuck, rather than to set a target for producing more patches.

Bring a recent feature, repair or operational change to a team discussion. Name the result that matters and the part of the value stream responsible for it. Follow the work from need through acceptance, release and follow-up. If AI could prepare its implementation almost immediately, what would still hold it up?

Adapt the [Theory of Constraints' five focusing steps](https://www.goldrattresearchlabs.com/introduction-to-toc/) to that work:

1. **Identify.** Use recent changes, blocked work, queues and conversations to locate what actually limits the desired result. Separate active effort from waiting. An unsettled cancellation rule can hold up a dozen changes; a slow linter might not. Write down why you think this is the constraint, and what would change your mind.
2. **Exploit.** Try a change that needs little or no new machinery. Prepare one reviewed set of questions for the scarce billing expert, fix a needless repair procedure, or get the missing decision before implementation. Do not save time by weakening verification or asking people to work longer hours.
3. **Subordinate.** Align the rest of the work with that decision. Start fewer patches while acceptance is blocked; have available engineers or agents prepare evidence, resolve dependencies or help finish the oldest valuable work. Keep capacity for incidents, learning and uncertain work rather than trying to keep everyone busy.
4. **Elevate.** If the constraint persists, choose a small investment that changes it: a reusable scenario, a clarified ownership boundary, a trained colleague, a narrower interface or a deleted handoff. Name the expected effect, an investment budget, an upkeep cap and a stopping condition. Use the patterns below for this choice, not as a checklist of assets to accumulate.
5. **Repeat.** At the next few comparable changes or a fallback date, check the end-to-end outcome as well as local effort. Did the original obstacle shrink? Did work just wait somewhere else? Has quality or risk changed, and who now carries the upkeep? Keep, shrink or stop the investment, decide how to use any recovered capacity, and identify the next constraint.

Suppose, in a hypothetical team, webhook changes wait for the original author to reconstruct a duplicate delivery. First give that author a clear question and one prepared account. If reconstructing the state still consumes their scarce attention, retain one synthetic event sequence and its reviewed expectation and let another engineer try it. The next attempt might expose a crash between recording the event and applying the payment. The retained case gives that investigation a starting point; it does not answer the new durability question. Test whether preparing that new check is easier and whether it helps finish changes.

For a meaningful investment, leave a short note in the existing issue rather than a separate reporting system:

```text
Desired outcome and scope:
Suspected constraint; evidence and competing explanation:
Smallest attempt; how other work should adapt:
Expected end-to-end effect and quality safeguards:
Budget, upkeep cap, review trigger and stopping condition:
After use: result, costs, new constraint, next allocation:
```

Use an [investment retrospective](./patterns/investment-retrospective.md) to revisit it. The [investment canvas](https://grove.github.io/compounding-engineering/adoption/investment-canvas.html) provides an editable version for a team discussion. Do not require a canvas for every small fix. Constraints can be transient, external or closely coupled; not every recurring irritation is the limit, and not every valuable investment must improve current throughput. Required security, safety and reliability work may protect outcomes instead.

## Choosing between competing investments

Teams rarely run out of ideas for internal tooling; they run out of time. Say you have two days and four real candidates: cleaner billing fixtures, better webhook telemetry, a custom lint rule, or deleting a legacy CSV export.

Begin with the constraint hypothesis, not a weighted scoring spreadsheet. If billing decisions wait for someone to explain a discrepancy, faster linting is unlikely to help finish those changes. If support cannot diagnose failures without a developer, useful telemetry might make more of a difference than faster fixtures. If a risky migration is about to make the old export a liability, evidence for safe deletion might be the best use of the two days.

Ask five questions:

- **What outcome is limited, and how would this change it?** Name the connection to the constraint, a necessary guarantee or a credible upcoming obstacle. A local saving is useful if its capacity can be spent well; do not call it a throughput gain by default.
- **Can we use existing capacity better first?** Try settling the decision, eliminating the chore or redirecting available effort before building a durable tool.
- **What does it unlock?** A comparator you only run for one quarter can beat a daily convenience script if it unblocks a risky replacement. Reusing an existing capability may also make the attempt cheaper.
- **How often will it help, who benefits, and for how long?** Test assumptions about reuse, demand and which team will receive the benefit. A frequently annoying task need not be the constraint.
- **What does it displace and cost to carry?** Count the work deferred, maintenance, extra review and any work shifted elsewhere. Prefer a small reversible attempt when uncertain.

If several candidates help the same constraint, choose the smallest credible experiment. If there is no evidence that any of them helps the chosen outcome, investigate before investing. If an investment addresses an important risk rather than current capacity, say so and use evidence appropriate to that risk. Revisit the choice when the constraint moves.

## Keep the first version small

Solve the case sitting in front of you before generalizing. Keep one incident reproducible before designing an event-replay framework. Add one narrow lint rule before drafting a company policy. Investigate one legacy export before pitching a platform cleanup.

Put a time cap on the first cut (an afternoon for a reproducer, a day or two for a migration comparator) and write down what would make you drop it. Half-built internal tools have a habit of hanging around for years if nobody names a stopping point.

A six-line note in the issue or pull request is enough, and it also makes a half-day investment easy to explain to a manager or product lead when you fold it into feature work:

```text
Problem: Reproducing a failed payment requires the original author's help.
First attempt: Save one synthetic input and a command to replay it.
Unlocks: Any engineer can test webhook changes safely without live staging setup.
Budget: One afternoon for the first version.
Review: After the next payment change.
Stop if: It needs a private production snapshot to stay useful.
```

Scale the budget to the stakes. Some checks take an hour; a cross-service migration takes days.

## Keep evidence independent (especially with AI)

A retained tool only outlives its author if the next person can tell what it actually proves. Put the command, its assumptions, and sample output beside the code, and be plain about what data is synthetic, what the check catches, and what it leaves uncovered.

Watch closely for shared assumptions. An agent can generate an implementation, a matching test suite, fixtures, and a confident explanation from the same mistaken premise. More reviewers agreeing with that premise do not establish it. Keep the problem statement, boundary cases, and expected outcomes anchored outside the code under test. Where a business rule is unsettled, ask its owner; another generated test cannot settle it.

## Check upkeep, and know where this guide stops

A clean first run only tells you an idea worked once. The next two or three real changes tell you whether it was worth keeping.

Watch someone else pick the tool up. Notice where they pause, whether they bypassed it because it did not cover refunds, or whether fixing a fixture took longer than the bug fix itself. The [investment retrospective](./patterns/investment-retrospective.md) gives you a lightweight way to check both individual tools and the combined drag of everything you have accumulated, without pretending rough numbers are hard science. Deleting a tool that stopped earning its keep is a good day's work.

This guide covers code, tests, telemetry, engineering memory and local workflows an engineering team controls directly. Technical tools alone cannot protect time for their upkeep or settle who pays for an improvement that benefits another team. Those questions belong to [Organizations that improve with age](https://grove.github.io/engineering-that-compounds/essays/organizations-that-improve-with-age.html).

## Use the guide alongside other engineering approaches

Start with the problem rather than a methodology or a complete set of patterns. The related projects help locate a problem that calls for a particular intervention.

| If the difficulty concerns | Try an existing pattern | Related perspective |
|---|---|---|
| A resumed task depends on an outdated decision or missing evidence | [Verified retrieval](./patterns/verified-retrieval.md) | [Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) |
| Repeated intervention on an apparently routine change | [Earned delegation](./patterns/earned-delegation.md) | [Designing for delegation](https://grove.github.io/software-that-improves-with-age/essays/designing-for-delegation.html) |
| An alternative design may preserve guarantees at lower cost | [Differential verification](./patterns/differential-verification.md) | [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) |
| Disciplines keep reconstructing the same situation or meaning | [Reusable domain scenarios](./patterns/reusable-domain-scenarios.md) | [Adaptive Value Creation](https://github.com/grove/adaptive-value-creation) |
| Earlier capabilities might support a different worthwhile investigation | [Capability composition](./patterns/capability-composition.md) | [Compounding Engineering](https://grove.github.io/compounding-engineering/) |
| A worker follows a procedure without learning why it works | [Investigation to skill](./patterns/investigation-to-skill.md), with a separate human reasoning exercise | [Software Engineering for the AI Age](https://github.com/grove/software-engineering-for-the-ai-age) |

The patterns are optional local interventions, not the mandatory implementation of any external methodology. If the existing practice already addresses the difficulty, keep it. A transfer rehearsal can expose the next weakness; it does not authorize a new permission or establish a general economic benefit.

## About the sources and examples

The pattern names group established techniques (property testing, Object Mother, differential testing, frozen architecture rules, structured observability, online migrations) and proposed practices such as the retrieval rehearsal. Sources explain the origin of an idea and its limits; a citation does not establish that an investment will pay off in your team.

The billing scenarios and retrospective tables are invented for teaching, not empirical case studies. This collection builds on [Software that improves with age](https://grove.github.io/software-that-improves-with-age/) and [Engineering that compounds](https://grove.github.io/engineering-that-compounds/), though it is meant to stand on its own.

