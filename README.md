# token-economics

How to spend less on AI tokens without making the output worse, explained so you can actually repeat the explanation to someone else.

## Why I built this

Most advice on cutting AI costs is either too vague to act on ("be concise!") or too technical to evaluate if you aren't an engineer. I sit in the middle of that gap for a living, I run AI enablement programs, so I'm the person who has to explain to a finance partner why the bill looks the way it does, and explain to an engineer why the finance partner is asking.

So this repo is the version I wish existed. Every number in it traces to a primary source, listed in [SOURCES.md](SOURCES.md). Every technique is something you could explain in a meeting without having to say "trust me, it's technical."

The uncomfortable finding when I actually looked into it: the biggest lever isn't clever prompt writing. It's caching, and most teams either haven't turned it on or have accidentally broken it.

## Start here

| Doc | What it covers |
| --- | --- |
| [concepts/01-what-actually-costs-money.md](concepts/01-what-actually-costs-money.md) | The mental model. Input, output, and why the same conversation costs more the longer it runs |
| [concepts/02-prompt-caching.md](concepts/02-prompt-caching.md) | The biggest single lever, with the real ratios |
| [concepts/03-context-precision.md](concepts/03-context-precision.md) | AST and LST, explained without needing a CS degree |
| [concepts/04-what-does-not-work.md](concepts/04-what-does-not-work.md) | Advice that sounds smart and isn't |

## The skills

Three skills, each doing one thing. Install them the same way as any SKILL.md skill, copy the folder into `.claude/skills/`, `~/.claude/skills/`, `.github/skills/` for Copilot, or `.cursor/skills/`.

| Skill | What it does |
| --- | --- |
| [skills/context-cache](skills/context-cache/SKILL.md) | Builds and maintains a CSV index of your project's context so an agent reads a small index instead of re-reading whole files every session |
| [skills/cache-audit](skills/cache-audit/SKILL.md) | Checks whether your prompts are structured so caching can actually work, most broken caching is a structure problem |
| [skills/context-diet](skills/context-diet/SKILL.md) | Trims a piece of context before it gets sent, and tells you what it cut and why |

## The dashboard

| File | What it is |
| --- | --- |
| [dashboards/cost-model.html](dashboards/cost-model.html) | An interactive calculator. Put in your own numbers, see what caching actually saves you. Open it in a browser, no install |
| [dashboards/bedrock-cost-tracking.md](dashboards/bedrock-cost-tracking.md) | How to actually get per-team cost visibility out of AWS Bedrock, including the limitations most write-ups skip |

## One principle worth stating up front

**Ratios are durable. Absolute prices are not.**

Per-model prices change, sometimes several times a year. The pricing *structure*, cache reads at a fraction of base input, batch at a discount, output costing more than input, has been stable much longer.

So this repo works in ratios wherever it can, and tells you to check the live pricing page for the actual dollar figures. Anything that quotes you a specific price per million tokens and doesn't say when it was checked is a doc that will quietly go wrong.

## What I'm not claiming

I'm not an ML engineer. What I am is the person who has to make this legible to a room that includes both engineers and people who sign off on the bill, and that's the gap this fills.

Everything here is either published vendor documentation or a peer-reviewed paper, both cited. Where I'm inferring rather than citing, I say so in the text.

## License

MIT for code, CC BY-SA 4.0 for documentation.
