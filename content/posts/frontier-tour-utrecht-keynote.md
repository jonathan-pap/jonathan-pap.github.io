# Microsoft's Frontier Tour in Utrecht: what the keynote means for Power BI developers

Microsoft's Frontier Tour stopped in Utrecht on 10 December. The main keynote, by Kyle Daigle (COO of GitHub), was about "frontier transformation". Most of it was aimed at business leaders. One line in it matters a lot for anyone who builds semantic models:

> AI is only as smart as what it knows about your business.

In Microsoft's plan, a big part of "what it knows" is your Power BI model. Below are the takeaways, checked against Microsoft's own pages, with what's generally available (GA) and what's still in preview.

## The pitch in one picture

The keynote built everything on three ideas, and gave each one a product:

| Idea | What they mean | The product |
|---|---|---|
| **Ambition** | People decide what to build; AI speeds it up | **Copilot** |
| **Intelligence** | Your company's own context: data, documents, decisions, and why they were made | **Microsoft IQ** |
| **Trust** | Seeing what every agent does, what it can reach, and whether it delivers | **Agent 365** |

The point repeated most: as AI gets more capable, the people part grows rather than shrinks. "Your intelligence should accrue to you", not feed someone else's model.

## Takeaway 1: your semantic model becomes the AI's vocabulary

Microsoft IQ is a stack of four context sources: **Work IQ** (how people work: mail, meetings, files), **Fabric IQ** (business data), **Foundry IQ** (knowledge bases from contracts, manuals and policies) and **Web IQ** (news and guidance from the web), plus more than 350 connectors.

The Fabric IQ part is the one to watch. On stage it was described as using "the KPIs you already have defined in Power BI", plus an ontology: a map of how the pieces of your business fit together. Microsoft Learn shows what that means in practice. You can **generate an ontology from a Power BI semantic model**:

- tables become entity types (Customer, Product, Store)
- columns become properties
- relationships become relationship types
- **DAX measures become metrics**

The metrics point back to the measures in your model; they aren't copies. The DAX stays in the semantic model, and changes made in the ontology don't touch it. You need Read and Build permission on the model. The ontology is in **preview**.

What that means for us: the names, descriptions and measures you put in a model are now read by agents, not only by report users. A measure called `Measure 3` or a missing relationship was a small annoyance in a report. It's a wrong answer from an agent. Model hygiene just got a second audience.

## Takeaway 2: "describe a dashboard" is now a Copilot mode

The new Copilot has three modes, announced in September and shown again here:

- **Home**: chat and Cowork in one place, from a quick question to handing off a whole task
- **Code**: describe an app, tracker, dashboard or workflow in plain language, and Copilot builds it. It can run in your tenant on Copilot Managed Runtime (preview)
- **Autopilot**: an agent that keeps working on a job, even while you sleep, and keeps you in control

Since Ignite (17 November 2026), Home is generally available, Code is in Microsoft's Frontier program with general availability announced for the coming weeks, and Autopilot is rolling out to Frontier customers. "You don't need to be a developer to get started" was the message for Code.

For Power BI teams this is the same question Fabric apps raise: when anyone can generate a dashboard, who checks the numbers? The tool builds it; someone still owns it. The semantic model underneath is what keeps a generated dashboard and your reports telling the same story.

## Takeaway 3: test every new model with your own evals

One of the most practical lines of the day: new models drop several times a week, so run each one across your evals. Does it do a better job, or does it just use more tokens? You decide which model does which job, and you can mix them.

For a BI team, "your evals" can be simple: a list of questions with known answers from your model ("revenue for Computers in 2025", "top 5 stores last quarter") that you ask every new setup, and compare with what a DAX query returns. If the answers drift, you know before your users do.

## Takeaway 4: trust is a product now

Agent 365 is Microsoft's "control plane" for agents: see every agent, what it's doing, what it can reach and what value it brings. It has been **GA since May 2026**. Below it, Microsoft Foundry gives developers tracing and monitoring for agents, including ones built elsewhere (its fleet monitoring pages are in preview). For security, the keynote named Microsoft Defender and Microsoft Perception, the security agent product launched at Ignite.

The keynote's framing was a good one: you let a repair person into your house because you trust them to do the job well and stay within clear limits. Agents need the same, and that means being able to see what they do.

## What I'd do this month

1. **Pick one model and read it like an agent would.** Clear table and column names, a description on every measure, no orphan tables. That pays off in Copilot today and in Fabric IQ later.
2. **Try generating an ontology from it** in a test workspace, and see which measures arrive as metrics and what's missing.
3. **Write ten test questions with known answers.** Keep them next to the model; re-run them when anything changes.

## Sources

- [Introducing the new Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/) (Microsoft, November 2026)
- [What is Fabric IQ?](https://learn.microsoft.com/fabric/iq/overview) and [Generate an ontology from a semantic model](https://learn.microsoft.com/fabric/iq/ontology/how-to-generate-from-semantic-models) (Microsoft Learn)
- [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/) (Microsoft, September 2026) and [Copilot at Microsoft Ignite](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/) (November 2026)
- [Microsoft Agent 365 now generally available](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/) (Microsoft, May 2026)
- [Manage agents in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/control-plane/how-to-manage-agents) (Microsoft Learn)
- [Security for the agentic era, powered by Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/) (Microsoft, November 2026)
- Quotes are from the keynote as captured by speech-to-text, Utrecht, 10 December 2026
