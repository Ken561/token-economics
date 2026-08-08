# What does not work

Advice that sounds smart, and why I'd push back on it.

## "Tell everyone to write shorter prompts"

The user's message is almost always the smallest item in a request. The system prompt, tool definitions, and injected context dwarf it.

So this makes the tool more annoying to use, generates a compliance conversation nobody enjoys, and saves a rounding error. Worse, it trains people to under-specify, which produces bad output, which produces retries, which costs more than the tokens you saved.

**Instead:** fix the repeated content. It's centrally controlled and nobody has to change their habits.

## "Summarize the conversation history to keep it short"

Intuitive and it can genuinely help on very long sessions. But there's a trap: **summarizing older messages changes the prefix,** which invalidates your cache.

You can end up in a situation where a tool that aggressively trims history is costing more than one that doesn't, because every request is now a cache miss paying the write premium.

**Instead:** if you're going to compact history, do it at deliberate checkpoints and re-establish the cache, rather than continuously rewriting the prefix on every turn.

## "Just use the cheapest model for everything"

Sometimes right. Often not, and the failure mode is invisible on the bill.

A weaker model that needs three attempts to produce something usable can cost more than a stronger model that gets it in one, and it definitely costs more in the human time spent reviewing bad output. That second cost never shows up in the token bill, which is exactly why this advice keeps getting repeated.

**Instead:** route by task. Cheap models for classification, extraction, and formatting. Stronger models where the cost of being wrong is high.

## "Extrapolate the savings across headcount"

This one's a personal bugbear, and it's not specific to tokens.

The math is always: tokens saved per person, times headcount, times working days, producing an enormous quotable number. It assumes the saving is uniform across everyone, and it multiplies any measurement error by the size of the org.

**Instead:** report one workload with a measured before and after. Smaller number, actually defensible.

## "Turn caching on everywhere"

Caching has a write premium. If content genuinely doesn't repeat, you're paying 1.25x for nothing.

The pattern where this bites: someone enables caching globally, but the prompts include a timestamp or a session ID in the cached prefix, so nothing ever hits. Now every request costs 25% more than baseline and the dashboards look fine because nobody's reading cache hit rate.

**Instead:** enable it on genuinely stable prefixes, then verify with the cache metrics the API already returns. The `cache-audit` skill in this repo checks exactly this.

## "Token counts are the metric"

Tokens are an input to cost, not a measure of value. A workflow that uses more tokens and replaces two hours of human work is a better outcome than one that uses fewer and produces something nobody ships.

**Instead:** track cost per completed unit of work, whatever the unit is for you. Cost per resolved ticket, per generated report, per reviewed pull request. That number can go the right direction even when total token spend rises, and it's the one that survives a conversation with finance.
