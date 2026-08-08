# Sources

Every factual claim in this repo, traced. Checked August 2026.

If you find something in the docs that isn't on this list, that's a bug, open an issue.

## Prompt caching

| Claim | Source |
| --- | --- |
| Cache reads cost 0.1x the base input price | [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) |
| 5-minute cache writes cost 1.25x base input | Same |
| 1-hour cache writes cost 2x base input | Same |
| Caching references the entire prompt in order: tools, then system, then messages, up to and including the block marked with `cache_control` | Same |
| Up to 4 explicit cache breakpoints per request | Same |
| Cache multipliers stack with the Batch API discount | Same |
| Prompt caching is supported on all active Claude models | Same |
| A 1-hour cache option exists at additional cost for content accessed less frequently | Same |
| The cache is keyed on the exact token sequence up to the breakpoint, so any change to that prefix invalidates it | [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), corroborated by multiple practitioner writeups |
| Automatic caching is supported on Anthropic, Google Vertex AI, Azure, and Amazon Bedrock | [OpenRouter prompt caching guide](https://openrouter.ai/docs/guides/best-practices/prompt-caching) |

**On the break-even math:** a 5-minute cache write costs 1.25x and reads cost 0.1x, so it pays for itself after roughly one hit. A 1-hour write costs 2x, so it takes about two hits. That arithmetic follows directly from the published multipliers, it isn't a separate claim.

## Context precision, AST and LST

| Claim | Source |
| --- | --- |
| Tree-sitter parses source into a syntax tree and supports 100+ languages | [code-splitter](https://github.com/wangxj03/code-splitter), [supermemoryai/code-chunk](https://github.com/supermemoryai/code-chunk) |
| Fixed-width splitting frequently breaks functions mid-body, separating a signature from its implementation | [MatClaw paper, arXiv 2604.02688](https://arxiv.org/pdf/2604.02688) |
| Structure-aware boundaries matter more than chunk size | Same |
| Fixed-width chunking at 400 tokens produced 96.0% accuracy, 3.4 average steps, 12,269 average input tokens on a pymatgen code-question benchmark | Same |
| cAST is an AST-based chunking method with context expansion | [cAST paper, arXiv 2506.15655](https://arxiv.org/html/2506.15655v1) |
| An AST represents what the program means; tree-sitter produces a concrete tree preserving every token and boundary | [Semantic Code Indexing with AST and Tree-sitter](https://medium.com/@email2dineshkuppan/semantic-code-indexing-with-ast-and-tree-sitter-for-ai-agents-part-1-of-3-eb5237ba687a) |
| LST stands for Lossless Semantic Tree and is OpenRewrite's model, not a general industry standard | [OpenRewrite LST docs](https://docs.openrewrite.org/concepts-and-explanations/lossless-semantic-trees) |
| An LST is type-attributed and format-preserving, keeping comments and whitespace an AST discards | Same |
| An LST knows a field's type even when the type is defined in another file or project | Same |
| Moderne claims the LST gives AI models deeper context than plain text or a traditional AST | [Moderne LST platform page](https://www.moderne.ai/platform/lst) |

## AWS Bedrock cost tracking

| Claim | Source |
| --- | --- |
| Application inference profiles let you attach cost allocation tags to track Bedrock costs by application, team, or workload | [AWS Bedrock docs, application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html) |
| Cost allocation tags on inference profiles were announced November 1, 2024 | [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-bedrock-cost-allocation-tags-inference-profiles) |
| You use the profile ARN in place of the model ID in your API calls | [AWS docs](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html) |
| Tags can take up to 24 hours to appear in Cost Explorer and CUR after activation | Same |
| Cost allocation tags are not retroactive, only costs after activation are tagged | Same |
| The finest grain available is per usage type per day, they do not produce per-request cost | Same |
| Each profile is tied to a specific model, so you need a separate profile per model, team, and tag combination | Same |
| Bedrock publishes invocation count, latency, input and output token counts, and error rates to CloudWatch | [AWS re:Post](https://repost.aws/questions/QUkEUim7AWQLa3U-TtnEGxOw/observing-bedrock-model-performance-and-cost) |
| Model invocation logging can be sent to CloudWatch Logs and S3 for per-request detail | [AWS Bedrock inference profiles docs](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) |
| On-demand models cannot be tagged directly, the application inference profile is the workaround | [AWS re:Post article on tracking Bedrock usage by user](https://repost.aws/articles/ARoDnASCxDQyGFfaagReMZNw/how-to-track-and-limit-amazon-bedrock-usage-by-user) |

## What is not sourced here

The CSV context index in `skills/context-cache` is my own approach, not a published technique. It's a straightforward application of the caching principle, keep a stable, small, reusable artifact instead of regenerating a large one, but I'm not citing a paper for it because there isn't one. It's labeled as mine in the skill itself.

The same goes for the specific rubrics in `cache-audit` and `context-diet`. The underlying facts they check against are sourced above. The way I've packaged those checks is mine.
