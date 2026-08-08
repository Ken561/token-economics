---
name: cache-audit
description: Check whether prompts are structured so prompt caching can actually work, and diagnose why cache hit rates are low. Use when asked to audit caching, reduce API costs, investigate why caching is not working, or review prompt structure for cache efficiency.
license: MIT
---

# cache-audit

Most broken caching is a structure problem, not a configuration problem. This checks for the specific things that break it.

## Background you need

Caching is keyed on the exact content leading up to the cache marker. Any change invalidates it, including whitespace. Caching reads the prompt in a fixed order: tools, then system, then messages.

That means the failure mode is subtle: caching is enabled, it looks configured correctly, and it never hits, because something in the prefix changes on every request. The result is worse than no caching, because you pay the write premium every time and never get a read.

Sources for all of this are in `SOURCES.md`.

## What to check

### 1. Anything variable in the cached prefix

The killer. Scan everything before the cache breakpoint for:

| Pattern | Why it breaks caching |
| --- | --- |
| Timestamps, "current date", "today is" | Changes every request, or at least daily |
| User names, session IDs, request IDs | Changes per user or per call |
| Randomly ordered collections | Same content, different order, different tokens |
| Dynamically assembled tool lists | Order or membership shifts between calls |
| Injected "recent activity" or counters | Changes constantly by design |

Flag each with its location and say plainly that it invalidates the cache.

### 2. Ordering

Most stable content should come first, most variable last. Check that:

- Tool definitions come before the system prompt
- Stable system instructions come before any dynamic context
- Conversation history comes after both
- The current user message is last and is not inside the cached block

If variable content sits above stable content, the stable content below it can never be cached, because the prefix ahead of it keeps changing.

### 3. Whether caching is worth it here at all

Caching has a write premium: 1.25x for the 5-minute cache, 2x for the 1-hour. It pays off after roughly one hit for the 5-minute cache, two for the 1-hour.

So ask: does this prefix genuinely get reused within the cache window? For a one-shot workload with no repetition, caching costs more than it saves. Say so if that's the case rather than recommending it reflexively.

### 4. Breakpoint placement

Up to 4 breakpoints per request. Check they're on the largest stable blocks, not scattered on small ones. A breakpoint on a 200-token block is a wasted slot.

### 5. Whether anyone is looking at the metrics

The API returns cache creation and cache read token counts on every call. Ask whether those are being logged and watched.

Creation tokens on every request with almost no read tokens is a definitive diagnosis, not a guess. If nobody's watching that number, the audit's most useful recommendation is usually "start watching that number."

## Output

For each finding: what it is, where it is, why it breaks caching or costs money, and the specific fix.

End with an honest verdict:

- **Caching is working**, with the evidence
- **Caching is enabled but not hitting**, with the specific prefix instability causing it
- **Caching is not worth enabling here**, with the reason

Don't recommend enabling caching without checking whether the workload actually repeats. That recommendation is how people end up paying 25% more for nothing.
