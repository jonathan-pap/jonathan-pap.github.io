# Folders as agent architecture: trying Jake Van Clief's ICM on Gold Layer

One of the test agents retyped a Microsoft Learn page by hand instead of downloading it. Then it ran our quote checker, which compared every quote against that page, and the check passed. It was checking the agent's quotes against the agent's own typing.

That was the most useful thing to go wrong in a day spent rebuilding the Gold Layer workspace around one idea: Jake Van Clief's Interpretable Context Methodology, or ICM. This is a Lab entry, so it's a log of what I tried and what happened, not a how-to.

## The idea

ICM's README puts it in one line: *"ICM replaces framework-level orchestration with filesystem structure."* ([ICM on GitHub](https://github.com/RinDig/Interpretable-Context-Methodology))

Instead of a multi-agent framework passing context around in code, the work lives in numbered folders. Each folder is a stage, with one markdown file that says what the stage reads, what it does and what it writes. The README calls the starting point *"an observation that is almost too simple to write down"*, and the conclusion is short: *"You need one agent that reads the right files at the right moment."*

Three of its principles stood out for the way Gold Layer is made:

- *"Every output is an edit surface."* Each stage writes a plain file a person can open and change before the next stage runs.
- *"Configure the factory, not the product."* Rules, voice and brand are set up once and reused on every run.
- Small context. The README says *"The total context delivered at any given stage typically ranges from 2,000 to 8,000 tokens"*, against one big prompt that *"can easily reach 30,000 to 50,000 tokens, pushing into the range where models start losing track of what matters."*

Van Clief wrote it up with David McDermott in a paper, [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021) (arXiv, March 2026). Its abstract argues that agent frameworks suit complex, concurrent systems, *"But for sequential workflows where a human reviews output at each step, they introduce engineering overhead that the problem does not require."* That describes Gold Layer exactly: every article, short and post stops for my OK before it goes anywhere. The abstract uses another name for the method, Model Workspace Protocol (MWP), which the repo's conventions file and licence also use.

There is also a ready-made skill, [icm-architect](https://github.com/RinDig/icm-architect), that applies the method to a new or existing folder. It adds a fourth part to every stage, how it's checked: *"Every step ends at a check (a person, a script, or a small model) so a wrong turn is caught before the next step amplifies it."*

## What I tried

I asked Claude to restructure the Gold Layer workspace with the icm-architect skill, check each step, and then test the result with example runs. What it built:

- **A map at the top.** One small file that says what each folder holds and where to go for each kind of task. Every new session reads it first.
- **The factory.** Nine rule files: brand, publishing, content accuracy, social posts, hashtags, video, music, Power BI examples and, added later, the list of sites we accept as fact-check sources. Until now most of these rules lived only in Claude's memory on my PC, where no other agent could read them.
- **Three pipelines.** Articles (research, draft, fact-check, preview, publish, LinkedIn post), shorts (seven stages around our shorts workshop) and anime (five stages around the character kit). Every stage has its contract and exactly one check, and every run writes a small `check.md` whose first line is `pass` or `fail`.
- **A few scripts.** One shows where every run stands, one checks every quote against the saved source page, and one fails any source that isn't on our list of allowed sites.

The skill's restructure steps say to inventory first and to find everything that points at a folder before moving it: *"Apparent disuse is not proof."* So we moved almost nothing. Our four git repos got no new contract file, because anything inside them gets committed or published (the site's publish script reads every markdown file in the drafts folder), and moving our tooling folder would have meant fixing 38 references. Only the old clean-up folder was renamed.

## What happened

The skill has its own test for a finished workspace, the walk test: *"an agent with no memory must orient, act, and report status from the files alone."* So that's what we did.

**First, the rules.** A separate agent compared the rule files with the notes they were distilled from. It found 3 wrong numbers, 2 rules that contradicted each other, an exception that had been dropped, and about 30 rules that had no home yet. All fixed before anything else ran.

**Then three example runs.** Three fresh agents, each knowing nothing about our conversation, ran one pipeline from the files alone: an article on Power BI Desktop for Apps, a visual-rule short, and a brief for an anime short. They needed 4 to 8 files to find their way, all three got through their first stages, and between them they reported about 40 places where the files were unclear. A few that mattered:

- **The retyped page.** The Learn tool returns text to the agent, not a file, so the agent typed the page out itself. Now every source must be saved by a download script, and a check fails any source that wasn't. Run afterwards, the same check also flagged a hand-saved page in the shorts example.
- **"pass - simulated".** Two agents put a note after `pass` on the first line of `check.md`, and our status script, which only accepts `pass` on its own, showed the stage as open. The contracts now say: first line exactly `pass` or `fail:`, everything else below.
- **Two rules that disagreed.** One rule file said shorts run 21-25 seconds, the shorts workshop said 30-40. Nobody noticed until an agent had to follow both.

**And this article went through it too.** The research stage saved five pages and checked 17 quotes against them. Then the source check stopped the run, because the paper lives on arXiv, which wasn't on our list of allowed sites. I added it as an "expert" source, meaning the paper counts as its authors' claims rather than as settled fact, and the run went on.

The stage contracts, with the rule files they load, came out at roughly 1,500 to 7,500 tokens each: under the skill's ceiling of about 8,000, and mostly inside the README's typical 2,000 to 8,000.

## Where it doesn't fit

The skill is honest about its limits: real-time multi-agent collaboration, many users at once and automated branching in the middle of a pipeline *"genuinely need framework code"*. Its summary: *"ICM is for sequential, checked, repeatable work: most knowledge work, but not all of it."*

It also warns against building too early: *"A workspace for a thing done twice is scaffolding, not architecture."* Articles, shorts and anime pieces each repeat every week, so they qualified. The Fabric app playground has its own session and repo, so it got a line in the map and nothing more.

## What's next

The first real run is this article. Next comes the fact-check stage, then a preview for me to read, and nothing is published without my go. The shorts and anime pipelines get their first real runs with the next pieces.

## What it taught us about AI

The model didn't change; what it reads did. Each step gets only the context it needs, so the output is only as good as the structure we build, and the checks are what show where that structure is wrong. ICM's README makes the same bet: *"Less irrelevant context means better model performance."* We didn't measure that ourselves; what we saw is that our structure had about 40 unclear spots on the first try, and every one of them was found by a check.

## Who sells what

The icm-architect README links a community, Clief Notes. Both repos are MIT licensed. Nobody paid for or asked for this entry.

## Sources

| Source | Who | Read |
|---|---|---|
| [Interpretable-Context-Methodology (README)](https://github.com/RinDig/Interpretable-Context-Methodology) | Jake Van Clief | 22 Dec 2026 |
| [MWP Conventions](https://github.com/RinDig/Interpretable-Context-Methodology/blob/main/_core/CONVENTIONS.md) | same repo | 22 Dec 2026 |
| [icm-architect (README)](https://github.com/RinDig/icm-architect) and [SKILL.md](https://github.com/RinDig/icm-architect/blob/main/SKILL.md) | Jake Van Clief (per its licence) | 22 Dec 2026 |
| [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021) | Jake Van Clief, David McDermott (preprint, v2, 18 Mar 2026) | 22 Dec 2026 |

How Gold Layer is made with AI more generally: [How Gold Layer is made: one AI in charge, a free one on my PC](./post.html?slug=how-gold-layer-is-made-with-ai).

## Change log

- 22 December 2026: first version. Same day: the lesson reworded (the model didn't change, the context it reads did, and the structure decides how good that context is) and the README's line on irrelevant context added.
