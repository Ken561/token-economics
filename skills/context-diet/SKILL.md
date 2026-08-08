---
name: context-diet
description: Trim a piece of context before it gets sent to a model, and report what was cut and why. Use when asked to reduce context size, trim a prompt, cut token usage on a specific input, or prepare a large document for injection.
license: MIT
---

# context-diet

Cut context down before sending it, and say what was cut. The second half matters as much as the first.

## The principle

The goal is not smaller context. The goal is context where everything present is doing work. Those are different targets, and optimizing for the first one produces worse output.

So this skill trims, and then reports what it removed, so a person can catch it if something load-bearing went missing.

## What to cut, in order of safety

**Safe, cut without asking:**

- Trailing and duplicated whitespace
- Commented-out code blocks
- License headers repeated across many files
- Generated boilerplate, lock files, minified assets
- Content duplicated verbatim elsewhere in the same context

**Usually safe, cut and report:**

- Test fixtures, unless the task is about tests
- Long example data, keep two or three rows instead of two hundred
- Verbose logging output, keep the errors and a sample of the rest
- Import blocks in files where only one function is relevant

**Ask first:**

- Comments and docstrings, they're often the highest-value tokens in a file
- Error handling branches, easy to assume they're noise, they frequently are the thing being asked about
- Type definitions
- Anything the user explicitly attached, they attached it on purpose

**Never cut:**

- Anything the user wrote directly in their request
- Content they specifically pointed at
- The function or section actually being asked about

## Prefer structure over truncation

If the content is code, do not cut by character count. Cut by structure: keep whole functions, keep the enclosing class name and the imports that function needs, drop unrelated functions entirely.

Chopping mid-function is the specific failure that makes cheap chunking worse than useless, the model gets a signature with no body or a body with no context. See `concepts/03-context-precision.md`.

The same applies to prose: cut whole sections, not whole paragraphs mid-thought.

## Always report

Output the trimmed context, then a summary:

```
Before:  ~X tokens (estimated)
After:   ~Y tokens (estimated)
Cut:     Z%

Removed:
- [category]: what and roughly how much
- [category]: what and roughly how much

Kept deliberately:
- [thing]: why, when it might have looked cuttable
```

The "kept deliberately" section is the one that builds trust in the skill. Saying why you *didn't* cut something shows the trimming was a judgment rather than a blind pass.

## The check before you finish

Would someone answering the original question from only the trimmed context be missing anything they need?

If yes, put it back. A cheaper request that produces an answer requiring a follow-up round trip has cost more, not less.
