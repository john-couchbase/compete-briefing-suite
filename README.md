# Compete briefing suite

**Understand the plan, explore the architecture, and ask Claude questions about any part of it.**

Compete is a proposed internal workspace where people can **ask technical questions from evidence, run a test when evidence is missing, and share reviewed results**. This suite explains the business case, the design, where Couchbase AIDP fits, costs, limitations and the decisions still needed.

You do not need to be a developer or install anything to read it.

## Start here

| What you want to do | Open this |
|---|---|
| **See the website and its screens** | [Compete demo](https://couchbase-compete-demo.vercel.app/) — simulation, not proof of live integrations |
| **Understand the plan in five minutes** | [Plan, current status and four stages](references/01-plan-and-status.md) |
| **See the proposed architecture diagram** | [Architecture and hosting](references/03-architecture.md#recommended-pilot-shape) |
| **Ask Claude about the whole plan** | [Complete briefing in one Markdown file](COMPETE-BRIEFING.md) |
| **Review the detailed planning document** | [Tabbed Google Doc](https://docs.google.com/document/d/1PdsWIrWC54qdRD2NFFxgot52bjnQ1YJTWOC83SMzdfw/edit) — access may be required |

**Suggested first visit:** look at the demo, read the plan, then give Claude the complete briefing and ask about whatever needs explaining.

## Use this with Claude

1. Open [**COMPETE-BRIEFING.md**](COMPETE-BRIEFING.md).
2. Use GitHub's **Download raw file** button to save it. If you prefer, open [the raw text](https://raw.githubusercontent.com/john-couchbase/compete-briefing-suite/main/COMPETE-BRIEFING.md) and save or copy it.
3. Attach the file to a Claude conversation. If you use a Claude project with file support, you can add it there for later conversations.
4. Paste the message below, then ask your questions.

> Use the attached Compete briefing as the source for this conversation. Help me understand the plan, architecture, costs and how Couchbase AIDP fits. Start with a short answer, then explain more when I ask. Tell me what is proposed, what has actually been tested, and what still needs a decision. Point me to the relevant section. If the briefing does not answer something, say so rather than guessing.

**Try asking:**

- “Explain Compete to me in two minutes. What problem does it solve?”
- “Walk me through what happens when three people use it at once.”
- “Show me where the website ends and Couchbase begins.”
- “Which AIDP services do we need first, and which can wait?”
- “Break down the monthly cost. What could make it more expensive?”
- “What happens if a benchmark takes an hour or someone closes their laptop?”
- “What do we need from IT before this can use internal documents?”
- “What is proven, what is only a demo, and what remains untested?”
- “Challenge the plan. What would you change and why?”
- “Give me a short summary I can send to the team.”

A GitHub link alone does not guarantee Claude can read every file. **Attaching the complete briefing is the simplest reliable handoff.** It contains the same ten reference layers listed below. It supplies context; it does not connect Claude to cloud accounts or grant permission to spend.

## The layout: Ask, Run and Share

```mermaid
flowchart LR
    A["Ask a technical question"] --> B["Find permitted evidence"]
    B --> C["Answer with sources and limits"]
    B --> D["Evidence missing"]
    D --> E["Request a priced, bounded test"]
    E --> F["Save results and failures"]
    F --> C
    C --> G["Review a specific version"]
    G --> H["Share an approved result"]
```

This is the **proposed user flow**. Review the [screen-by-screen explanation](references/02-user-journeys.md#what-the-screens-should-communicate) for Overview, Ask, Run, Results, Knowledge, Review and Admin.

## The architecture: where everything goes

```mermaid
flowchart TD
    U["Three named internal users"] --> W["Website on Vercel"]
    W --> API["Private backend: identity, permissions and budgets"]
    API --> CB["Couchbase: evidence, job state and results"]
    API --> AI["AIDP: retrieval, models and traces"]
    API --> Q["Durable queue and checkpointed runner"]
    Q --> T["Isolated temporary benchmark environment"]
    T --> CB
    CB --> R["Technical review and sanitization"]
    R --> P["Approved external report"]
```

This is a **logical proposal**, not a diagram of a verified live deployment. The [detailed architecture](references/03-architecture.md) explains shared data, concurrency, resumable jobs, hosting limits and network access. The [AIDP map](references/04-aidp-map.md) separates managed services from controls we must build in the application.

## Browse every layer

| Layer | What it explains | Questions it helps answer |
|---|---|---|
| **1. [Plan and status](references/01-plan-and-status.md)** | Purpose, current snapshot, scope and four stages | Why build this? What exists today? |
| **2. [User journeys and screens](references/02-user-journeys.md)** | Ask, Run, Share, screen responsibilities and waiting states | What does someone actually click and see? |
| **3. [Architecture and concurrency](references/03-architecture.md)** | Hosting diagram, data records, queues, checkpoints, shared data and isolation | Can three people use it? Where do long tests run? |
| **4. [Where AIDP fits](references/04-aidp-map.md)** | Search, Model Service, Tracer, Workflows, AI Functions, MCP, Memory and Catalog | Which layer does what? What can we leave out? |
| **5. [Costs and savings](references/05-costs.md)** | Monthly cost categories, formulas, examples, budgets and reuse | Why about $300? What is excluded? What might save money? |
| **6. [Security and governance](references/06-security-and-governance.md)** | Roles, source access, private backend, public reports and retention | Who can see or change what? How do we share safely? |
| **7. [Delivery and acceptance](references/07-delivery-and-acceptance.md)** | Pilot sequence, test matrix, IT decisions and engineering handoff | What happens next? How do we know it works? |
| **8. [Evidence and sources](references/08-evidence-and-sources.md)** | Dated findings, supporting links, unfinished tests and safe claims | What is proven? Where can I check the evidence? |
| **9. [Operations and failure handling](references/09-operations.md)** | Job states, retries, recovery, cleanup and cost control | What happens when something fails or stalls? |
| **10. [FAQ and glossary](references/10-faq.md)** | Common management questions and plain-language definitions | What does that term mean? Why this approach? |

## Follow the rollout, one stage at a time

| Stage | What changes | Read next |
|---|---|---|
| **Pilot** | Three named people, sample data, sourced answers and one bounded test flow | [Pilot sequence](references/07-delivery-and-acceptance.md#pilot-sequence), [acceptance matrix](references/07-delivery-and-acceptance.md#acceptance-matrix), [cost assumptions](references/05-costs.md) |
| **Team** | Approved internal documents, company hosting/sign-in, roles and ongoing operations | [IT decision register](references/07-delivery-and-acceptance.md#it-decision-register), [access controls](references/06-security-and-governance.md), [operations](references/09-operations.md) |
| **Field** | Approved, dated answers that can be shared externally | [Share journey](references/02-user-journeys.md#share-from-internal-result-to-external-evidence), [publication lifecycle](references/06-security-and-governance.md#publication-lifecycle) |
| **Scale** | Isolated large benchmarks, repeatable evidence and separately priced runs | [Scaling the architecture](references/03-architecture.md#scaling-beyond-the-pilot), [run evidence](references/09-operations.md#minimum-evidence-per-run), [cost controls](references/05-costs.md#per-job-and-monthly-caps) |

These are proposed capability stages. The four-week pilot sequence is an outline, not a committed delivery date.

## What your boss should know up front

- **The interface is a simulation.** A complete live Compete backend is not established by this briefing.
- **About $300/month is a planning target.** It needs a complete configuration quote, including hosting, database, enabled services, model usage and job dispatch.
- **Three concurrent users is a target to test.** It does not mean three clusters or three simultaneous large benchmarks.
- **Valid reuse avoids a new run.** Hosting, storage and reads still cost money.
- **AIDP provides capabilities; the app still owns controls.** Identity, permissions, job scheduling, budgets and review must be implemented.
- **This is a dated snapshot: December 11, 2026.** Current availability, prices and benchmark completion need current verification.

See [evidence and limitations](references/08-evidence-and-sources.md) for the fuller breakdown. The briefing is an independently maintained project guide, not an official Couchbase product commitment.

## Use it as a skill in Codex or another assistant

The [SKILL.md entrypoint](SKILL.md) routes questions to the relevant reference layers. The single-file attachment above is easiest for a nontechnical reader; the folder form is useful for assistants that support installed skills.

1. Download this repository using **Code → Download ZIP**.
2. Extract it. The downloaded folder will normally be named `compete-briefing-suite-main`; rename the folder to `compete-briefing`.
3. Keep `SKILL.md` and the complete `references/` directory together.
4. For Codex, place that folder at `~/.codex/skills/compete-briefing/`, preserving any existing version first. Start a new session and ask it to use `$compete-briefing`.
5. For other assistants, use their supported skill import mechanism, or simply attach [COMPETE-BRIEFING.md](COMPETE-BRIEFING.md).

No Couchbase credentials or cloud provisioning are required to read the suite. Your assistant's normal subscription or usage charges are separate.

## Package and review notes

- [Skill router](SKILL.md): tells the assistant which reference layer to read.
- [Complete briefing](COMPETE-BRIEFING.md): portable copy of the router and all ten layers.
- [Validation](VALIDATION.md): what was checked and what was not.
- [Planning Google Doc](https://docs.google.com/document/d/1PdsWIrWC54qdRD2NFFxgot52bjnQ1YJTWOC83SMzdfw/edit): the fuller presentation, including diagrams and screenshots; permission may be required.
- [Compete demo](https://couchbase-compete-demo.vercel.app/): the interface example; simulation data and screens.

The repository is public. Credentials, private host addresses, account identifiers and internal operational files are excluded. Some linked evidence may require permission, but the public briefing can be read and used on its own.
