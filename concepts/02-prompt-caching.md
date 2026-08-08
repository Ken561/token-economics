# Prompt caching

The biggest single lever. If you only do one thing, do this one.

## The idea in one paragraph

You mark part of your prompt as cacheable. The first time it's processed, you pay a small premium. Every subsequent request that starts with that exact same content reads it from cache instead of reprocessing it, at a fraction of the price.

## The actual ratios

These are the durable numbers. Per-model dollar prices change, these multipliers have been stable.

| What | Cost relative to normal input |
| --- | --- |
| Cache read (a hit) | **0.1x**, so a 90% discount |
| Cache write, 5-minute duration | 1.25x |
| Cache write, 1-hour duration | 2x |

Source: [Anthropic's prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).

## When it pays for itself

Straightforward arithmetic from those multipliers:

**5-minute cache.** You pay 1.25x once, then 0.1x on every hit. You're ahead after roughly one hit.

**1-hour cache.** You pay 2x once, then 0.1x. You're ahead after roughly two hits.

The practical read: if the same content gets reused even twice, caching wins. In an agentic workload where a system prompt and tool definitions are identical across hundreds of calls, it isn't close.

## The rule that breaks it

**The cache is keyed on the exact content leading up to your cache marker. Any change invalidates it. Including whitespace.**

This is where most broken caching comes from, and it's almost never obvious. A system prompt that injects the current timestamp, or the user's name, or a randomly ordered list, changes on every request. So the prefix never matches, so nothing ever hits cache, and you pay the 1.25x write premium every single time.

That's worse than not caching at all. You've added 25% to your input cost and gotten nothing back.

The `cache-audit` skill in this repo exists specifically to catch that.

## How to structure a prompt so caching works

Caching references the prompt in a fixed order: **tools, then system, then messages.** Everything up to and including your marked block gets cached.

So the ordering principle is: **most stable content first, most variable content last.**

```
Tool definitions        stable, rarely change          <- cache here
System prompt           stable                          <- and here
Injected context        stable within a session         <- and here
Conversation history    grows, but old turns are stable <- maybe here
Current user message    different every time            <- never cacheable
```

You get up to 4 cache breakpoints per request. Reserve them for the largest stable blocks.

## What to check before you assume it's working

The API returns cache metrics on every call, cache creation tokens and cache read tokens. If you're seeing creation tokens on every request and read tokens almost never, your prefix isn't stable and something upstream is changing it.

That metric is the whole diagnosis. You don't need to guess.

## Where else this applies

Automatic caching is supported on Anthropic directly, plus Google Vertex AI, Azure, and Amazon Bedrock. The mechanics differ slightly by provider, but the principle, stable prefix, marked breakpoint, cheap reads, is the same.

Cache multipliers also stack with the Batch API discount, so asynchronous batch work with cached prefixes compounds both savings.
