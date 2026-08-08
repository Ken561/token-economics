# Context precision, or AST and LST explained properly

The second biggest lever. Caching makes repeated content cheap. This makes sure you weren't sending the wrong content in the first place.

## The problem

When an AI tool needs to answer a question about your codebase, something has to decide which parts of the code to show it. The naive approach is to grab whole files, or to chop files into fixed-size chunks and grab whichever chunks look relevant.

Both waste a lot of tokens, and, worse, both frequently send content that's actively unhelpful.

Here's the failure that makes it concrete: **fixed-size chunking regularly cuts a function in half.** You end up sending the top of a function without its body, or a body with no signature and no idea what class it belongs to. That's tokens spent on something the model can't fully use.

## What an AST is, without the jargon

**AST stands for Abstract Syntax Tree.** It's what you get when you parse code by its actual grammar instead of treating it as a wall of text.

The analogy I use: imagine the difference between a book as a stream of characters, versus a book with a table of contents, chapters, sections, and paragraphs marked. Same content. But with the structure marked, you can pull out exactly Chapter 4, Section 2, cleanly, instead of grabbing characters 40,000 through 45,000 and hoping.

An AST does that for code. A function is a node. A class is a node. An import is a node. Once you have that structure, you can pull out one complete function, with the class it belongs to and the imports it needs, and skip everything else.

The word "abstract" means it drops things that don't affect meaning, like comments and exactly how the whitespace was laid out.

## What tree-sitter is

Tree-sitter is the parser most tools actually use for this. It supports 100+ languages and preserves every token and boundary, so you can map any node back to its exact location in the original file.

The distinction worth knowing: an AST captures **what the program means**, while tree-sitter's tree captures **what the code looks like**, keeping the details an AST would discard.

## What an LST is, and the honest caveat

**LST stands for Lossless Semantic Tree.** Important thing to know: this is [OpenRewrite's specific term](https://docs.openrewrite.org/concepts-and-explanations/lossless-semantic-trees), not a general industry standard the way AST is. If you say "AST" in a room of engineers, everyone knows what you mean. If you say "LST," expect a follow-up question.

What makes it different from a plain AST, per OpenRewrite's own docs:

**Type-attributed.** If your code refers to `myField`, an AST just records the name. An LST also knows what type `myField` is, even if that type is defined in a completely different file or project.

**Format-preserving.** It keeps comments and formatting that an AST throws away, so code can be transformed and written back out without wrecking the original layout.

It was built for large-scale automated refactoring, not primarily for saving tokens. Moderne, the company behind it, does claim it gives AI models richer context than plain text or a traditional AST, which is plausible, but note that's a vendor claim about their own product, not an independent finding.

**My honest read:** for token savings specifically, AST-based chunking via tree-sitter is the mainstream, well-evidenced technique. LST is a heavier piece of technology aimed at a different primary problem. Worth knowing the term, especially since it comes up in enterprise Java modernization contexts, but I wouldn't lead with it.

## Does it actually help, evidentially

There's real research here rather than just vendor claims.

The [cAST paper](https://arxiv.org/html/2506.15655v1) presents AST-based chunking with context expansion as a retrieval strategy and reports gains from maintaining syntactic integrity during chunking.

A separate [2026 benchmark](https://arxiv.org/pdf/2604.02688) compared fixed-width chunking against two structure-aware methods on code questions. The finding I'd highlight, because it's the practical one: **structure-aware boundaries mattered more than chunk size.** Making chunks smaller didn't help much. Making them respect function boundaries did.

The mechanism for why is simple: structure-aware chunking preserves the enclosing class name, the imports, and neighboring definitions alongside the code itself, so the model gets what it needs to actually use the function rather than a fragment.

## The practical version for a non-engineer

You don't need to build any of this yourself. What you need to be able to ask is:

> "When our AI tool pulls code context, is it chunking by character count or by code structure?"

If the answer is character count, there's a real, well-evidenced improvement available, and it's an engineering change, not a user-behavior change.
