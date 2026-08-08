# What actually costs money

The mental model, before any techniques.

## Tokens are the billing unit

A token is roughly a chunk of a word. "Enablement" might be two or three tokens. Punctuation and spaces count. You don't need to be able to count them yourself, you just need to know that everything the model reads and everything it writes gets counted.

Two separate meters running:

**Input tokens.** Everything you send it. Your question, the system instructions, any files or context you attached, and the entire conversation so far.

**Output tokens.** Everything it writes back.

Output usually costs several times more per token than input. But most teams' bills are dominated by input anyway, because input volume is so much larger. A long conversation with a big system prompt sends tens of thousands of input tokens to get back a few hundred output tokens.

## The thing that surprises people

**Every turn in a conversation re-sends the whole conversation.**

The model doesn't remember your last message. There's no session sitting on a server holding your history. Every single time you send a message, the entire conversation up to that point gets sent again as input.

So turn 1 sends your system prompt plus one message. Turn 20 sends your system prompt plus twenty messages. Same system prompt, twenty times over, paid for every time.

That's the single most important thing to understand, and it's why caching, covered next, is the biggest lever available. It's not that anyone is being wasteful. It's that the default behavior re-bills you for identical content over and over.

## Where the volume actually comes from

In a typical agentic setup, roughly in order of size:

1. **Tool definitions.** If an agent has 40 tools and each definition is 300 tokens, that's 12,000 tokens sent on every single call, before anyone types anything.
2. **The system prompt.** Instructions, style guidance, domain context. Often thousands of tokens, identical every time.
3. **Injected context.** Files, documentation, retrieved chunks. Usually the biggest single item, and usually the one with the most waste in it.
4. **Conversation history.** Grows every turn.
5. **The actual user message.** Almost always the smallest thing in the request.

Notice that items 1 through 3 are usually **identical between requests.** That's the opportunity.

## What this means for how you think about cost

The instinct is to make people write shorter prompts. That's aiming at item 5, the smallest thing on the list, and it makes the tool more annoying to use for a rounding-error saving.

The actual work is in items 1 through 3: make the repeated content cacheable, and make the injected context precise instead of bulk.

Both of those are engineering and process decisions, not user behavior. That's good news, because it means you can fix them centrally instead of asking hundreds of people to change their habits.
