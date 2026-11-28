# The Software Factory

*Product vision — draft 0.1 · November 2026*

---

## 1. Thesis

Software should be produced by a **defined production system** — not by prompting a craftsman, and not by assembling a pile of tools. We are building the factory: a repeatable process that takes an idea, *even one expressed as a vague conversation*, and turns it into production-quality software through the coordinated work of AI workers and human engineers.

The claim is not that AI agents are better programmers than people. It is that **production is a systems-design problem**, and the industry is solving it tool by tool. Individual AI engineers are commoditizing fast. What cannot be bought off the shelf is the factory itself: defined inputs and outputs, explicit roles, a production process, rules, and quality standards — designed together, as one system.

The factory is the product. Once it is defined, the agent runtime, the UI, the git platform, and the surrounding automation become implementation details — swappable, replaceable, and honestly uninteresting.

---

## 2. Why now

**Agents commoditized; the moat moved.** By late 2026, every serious agent product — Devin, Factory's droids, Codex, Claude Code, Copilot coding agents, Cursor's cloud agents — ships the same table stakes: isolated environments per task, async delegation from Slack or Jira, parallel workers, git-native PR output, self-verification loops. Google is retiring Jules entirely. The runtime layer is a commodity arms race with vendor churn; nobody owns it for long.

**The bottleneck moved too.** The scarce resource in software production is no longer generation — it is **verification capacity**. Every serious 2026 analysis converges on this: a factory whose generation throughput exceeds its verification bandwidth produces plausible-looking garbage with green tests. The interesting products are being built around acceptance, not output.

**The term is up for grabs.** "Software factory" is being revived right now — Warp launched ["Factories"](https://www.warp.dev/factories) in August 2026 as "the next generation of CI/CD," and Addy Osmani's ["Software Factories, Light and Dark"](https://addyosmani.com/blog/software-factories/) frames a reference implementation around GitHub issues as a work queue. But each of these is a *layer*, not a system. Nobody is defining the whole factory. That definition is the product we are building, and the window for it is now.

**The idea has heritage.** The term is old: Japan industrialized it first — Hitachi opened the first true software factory in 1969, and Toshiba's Fuchu Works famously roughly doubled its productivity between 1976 and 1985 through *process definition, reuse, and integrated tooling*, not cleverer programmers (Cusumano, *Japan's Software Factories*, 1991). The DoD's STARS program pursued the same idea: reusable processes plus tooling. What those efforts lacked was a workforce that could actually execute the process autonomously. That workforce exists now.

---

## 3. The factory model

A factory is defined by six things. These six definitions — not any tool — are the product.

### 3.1 Inputs

The factory accepts three classes of work, all first-class:

1. **Human intent**, including a vague conversation. The intake process exists precisely to turn fuzzy intent into a charter. Requiring a clean ticket up front would disqualify most of the value.
2. **Structured requests** — issues with acceptance criteria, feature briefs, tech-debt lists. Issues are work orders.
3. **External events** — alerts, schedules, upstream signals. Work is *triggered*, not only prompted. A factory that only runs when someone types a prompt is a workshop, not a factory.

### 3.2 Outputs

The output is **production-quality software plus evidence it works**: merged, tested changes with their proof-of-work artifacts — test results, logs, traces, decision records — attached. Evidence is not a nice-to-have; it is half the product. A change without evidence has not been produced.

### 3.3 Roles

| Role | Who | Owns |
| --- | --- | --- |
| **Engineers** | Humans | Design, charters, verification gates, merge authority |
| **Foremen** | Orchestrator agents | Sequencing work orders, spawning workers, checking results, escalating |
| **Workers** | Autonomous agents | Executing one work order in one isolated environment |

The engineer role deserves emphasis because it is where the factory metaphor is usually abused. Humans do not disappear in this factory — their judgment *relocates*. They own what gets built and whether it ships; agents own how the assembly gets done. One 2026 finding makes this non-negotiable: the majority of silent agent failures — the ones where tests stayed green — were caught by *humans reading the actual output*, not by automated checks. A factory that designs humans out of the verification loop ships fluent nonsense with confidence.

### 3.4 Processes

The production loop:

```
 intent ──▶ charter ──▶ plan ──▶ work orders ──▶ execution ──▶ verification ──▶ human gate ──▶ merge
   ▲        (human)    (work      (dependent     (agents,        (machine       (engineer)      │
   │                     order)     units)        parallel)       gates)                        │
   └────────────────────────────── learning loop ─────────────────────────────────────────────┘
```

Two properties of this loop are the actual insight, and both come from a simple observation: **agents should exchange structured deliverables, not chat messages** — naive agent-to-agent dialogue is a telephone game where errors compound at every hop.

- **The plan is the contract.** The specification becomes the binding interface between planning and implementation. Workers receive work orders derived from it; the machine gates check work *against it*; the human gate reviews it. Plans are lifecycle-scoped: they are contracts while work is open, and they are graduated, absorbed into tests, or deleted when work ships — a permanent static spec is contradictory history waiting to mislead the next agent.
- **Changes are diffs, not rewrites.** Brownfield work enters as delta specs — what is added, modified, removed — so concurrent agent changes compose and humans review deltas, not whole documents.

### 3.5 Rules & quality standards

The rules are the part of a factory people underestimate, and the part that makes it a factory instead of a pile of tools:

1. **Verifiable, or it isn't a contract.** Acceptance criteria on a work order must be machine-checkable (executable tests, formal criteria). Where verification is impossible — exploratory work, novel UX — the work is routed to a human by design, not wished through.
2. **Autonomy is earned per workflow, not granted per agent.** A worker's authority to act without a human gate is a function of the blast radius of the specific capability it invokes — read-only introspection, routine merge, production deploy — each with its own tier.
3. **Same gates for everyone.** Agent-produced code passes through the identical verification gates as human contributions. No side doors for the machines, no exceptions for the authors.
4. **Throughput is bounded by verification.** The factory is sized so that generation never outruns its acceptance infrastructure. Scaling output without scaling verification is the failure mode of every factory metaphor.
5. **The factory measures itself.** Delivery metrics (lead time, change-failure rate, throughput) are tracked with provenance — human work and agent work separable — so the factory can tell whether it is actually improving or just busier.

---

## 4. The components

Four components serve the model above. Each is real engineering; none is the product.

### 4.1 The Plan artifact — *the work order and the contract*

Structured, versioned, git-tracked, machine-readable, human-reviewable. Workers consume it; gates check against it; policy attaches to it (which gates apply, what risk tier, who must approve). It is the interface between planning and implementation — the single object every other component reads or writes.

### 4.2 The runtime — *the factory floor*

Isolated environments for every task; concurrent execution; async by default (an engineer never sits and waits); persistent worker state across long-running tasks; full observability of terminal, browser, file, and test activity. Our runtime is Hermes. Most of what a runtime must do is becoming table stakes, which is precisely why the factory's *requirements* on it — durability, checkpoints, observability — are defined here and not delegated to a vendor's roadmap.

### 4.3 Platform capabilities — *the machines*

A worker never improvises infrastructure. Instead of an agent figuring out how to deploy a service, it requests an approved, schema-typed deployment capability from the platform. This is the quiet superpower of the model: it *shrinks the decision space* of every agent in the factory, which is the only reliable way to make autonomous work consistent. Autonomy tiers bind to capabilities, so the platform — not the prompt — is where safety lives.

### 4.4 Event triggers — *the scheduling system*

Issues, alerts, schedules, mentions, webhooks: production is triggered by external events, with preflight filters, spend caps, and rate limits as standard fittings. This is what makes the factory run continuously instead of existing only when someone types a prompt.

---

## 5. What this factory is *not*

Expect the objection, so state it up front. "Factory" carries forty years of Taylorist baggage, and one well-known failure: Microsoft's 2004 "Software Factories," rejected by developers as assembly-line thinking. Both failures share a mistake — they tried to industrialize **design**.

This factory does not. Agents do the assembly; humans do the design. The factory industrializes the *pipeline around design* — intake, contracts, execution, verification, delivery — where work is repeatable and verifiable, and leaves the parts that aren't to the people. When variation shows up, it is routed out of the production loop, not treated as a defect in it.

---

## 6. How we win

- **Whole-system definition.** Warp sells a CI/CD layer; agent vendors sell a runtime; reference implementations sell a template. The defensible artifact is the complete factory definition — the six-part model — with components that can be swapped out without changing the system.
- **Verification-first architecture.** Because every component is designed against the constraint that throughput is bounded by verification bandwidth, the factory scales output *safely* — which is the property buyers will eventually realize they needed.
- **Vendor-proof by construction.** Models churn, runtimes get retired, platforms get acquired. The factory definition persists; the components are replaceable. Being pinned to any single vendor is a design bug, not an option.
- **Heritage, not hype.** This is the third era of a fifty-year-old idea — Japan's factories, STARS, now agents — and the first era with a workforce that can execute the process. That is a serious lineage to build on.

---

## 7. What we are *not* building

- **Foundation models.** We are model-agnostic; the factory outlives every model it runs.
- **A new IDE.** Engineers already have their environment; the factory meets them where work is triggered.
- **A general agent platform for others.** This is a production system for *our* software, not a marketplace.
- **Human replacement.** The factory is designed so that removing the human gates is not merely unsafe but *structurally impossible* — verification bandwidth includes them.

---

## References

- Landscape: [Cursor Cloud Agents](https://cursor.com/docs/cloud-agent) · [Kiro Workflows](https://kiro.dev/blog/introducing-workflows/) · [Jules retirement](https://jules.google/docs/changelog/) · [agent sandbox market analysis](https://bex.co/blog/2026/09/19/e2b-modal-daytona-sandbox-market-isolation-bar) · [agent reliability study](https://arxiv.org/abs/2609.05510) · [METR time horizons](https://metr.org)
- Specs & multi-agent orgs: [GitHub Spec Kit](https://github.com/github/spec-kit) · [Amazon Kiro specs](https://kiro.dev/docs/specs/) · [OpenSpec](https://openspec.dev) · [MetaGPT](https://arxiv.org/abs/2307.07924) · [Anthropic multi-agent research](https://www.anthropic.com/research/multi-agent-research-system) · [Fowler on spec-driven development](https://martinfowler.com/articles/2025-spec-driven-development.html) · [spec rot](https://nbarwicki.com) · [comprehension debt](https://addyosmani.com)
- Factory framing: [Warp Factories](https://www.warp.dev/factories) · [TechCrunch on Warp](https://techcrunch.com/2026/08/18/warps-new-system-is-an-out-of-the-box-software-factory-for-ai-development/) · [Osmani, Software Factories](https://addyosmani.com/blog/software-factories/) · [the factory-metaphor critique](https://robwest.info)
- Platform & events: [Datadog on agent-platform contracts](https://www.datadoghq.com) · [Platform Engineering 2.0](https://platformengineering.org) · [Devin Automations](https://docs.devin.ai) · [GitHub coding agents changelog](https://github.blog/changelog/)

*Internal research: `docs/research/Initial-Research.png` — the five approaches (autonomous engineer, multi-agent organization, spec-driven development, platform engineering, workflow automation) and their mapping onto the components above.*
