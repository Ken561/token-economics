# Getting real cost visibility out of AWS Bedrock

How to actually see what each team is spending, including the limitations most write-ups skip past.

Everything factual here is cited in `SOURCES.md`.

## The problem

Standard AWS billing shows Bedrock costs aggregated by model and region. That tells you "we spent this much on this model," which is useless for the question you actually have, which is "which team, and on what."

And there's a specific catch: **on-demand Bedrock models cannot be tagged directly.** So the normal AWS cost-allocation approach doesn't apply.

## The solution AWS built for this

**Application inference profiles.** Announced November 1, 2024.

An application inference profile is a thin wrapper around a model that you *can* attach cost allocation tags to. You create the profile, tag it, and then use the profile's ARN in place of the model ID in your API calls. The tags then ride along on the billing record for every request.

The change on your side is genuinely small:

```python
import boto3
client = boto3.client("bedrock-runtime")

response = client.converse(
    modelId="arn:aws:bedrock:us-east-1:123456789012:inference-profile/my-team-profile",
    messages=[{"role": "user", "content": [{"text": "Hello"}]}]
)
```

That's it. Same call, ARN instead of a model ID.

## Setting it up

1. **Create a profile per team, workload, or tenant**, pointing at the model they use. Attach cost allocation tags at creation.
2. **Activate the tag** in Billing and Cost Management, under Cost Allocation Tags. This is easy to miss and nothing works without it. Note it has to be done at the payer account level.
3. **Wait.** Tags can take up to 24 hours to appear in Cost Explorer and CUR.
4. **Swap the model ID for the profile ARN** in your application code.
5. **Enable model invocation logging** to CloudWatch Logs or S3 if you want per-request detail, see the limitation below on why you'll probably want this.

## The limitations, stated plainly

These are the things I'd want to know before promising a dashboard to anyone.

**Not retroactive.** Only costs incurred after tag activation get tagged. You cannot back-fill last quarter.

**Finest grain is per usage type per day.** Application inference profiles deliver aggregated dollars to Cost Explorer and CUR. **They do not produce per-request cost.** If you need per-request attribution, you need model invocation logging and you'll be joining that data to pricing yourself.

**Profile sprawl is real.** Each profile is tied to one specific model. So you need a separate profile for every combination of model, team, and tag set. Add a new model version, you need new profiles. This grows faster than people expect and it's an operational cost worth planning for.

**Tag activation is a separate step at the payer account level.** If you're not the payer account admin, this needs someone else, and it's the most common reason a setup silently produces no data.

## The other half: CloudWatch

Cost Explorer gives you dollars. CloudWatch gives you the operational picture.

Bedrock publishes to CloudWatch automatically:

- Invocation count
- Invocation latency
- Input and output token counts
- Error rates

You can dashboard these by model ID and by application inference profile, and set alarms on thresholds.

**A specific gotcha** worth knowing, reported by practitioners on AWS re:Post: when querying invocation logs for token counts, the fields are nested. You need `input.inputTokenCount` and `output.outputTokenCount`, not `inputTokenCount` and `outputTokenCount`. Query the flat names and you get nothing back, with no error explaining why.

## What a working setup gives you

| Question | Where the answer comes from |
| --- | --- |
| What did each team spend this month | Cost Explorer, filtered by profile tag |
| Line-item breakdown for chargeback | Cost and Usage Report, classic or CUR 2.0 |
| Are we trending toward a budget breach | AWS Budgets with SNS alerting |
| Did something spike unexpectedly | Cost Anomaly Detection |
| How many calls, how slow, how many errors | CloudWatch metrics |
| Per-request token detail | Model invocation logs in CloudWatch Logs or S3 |

## Honest scoping advice

Don't build the full setup speculatively. Start with profiles and tags for the two or three workloads where somebody has actually asked "what is this costing us." That answers the real question in days.

Add CloudWatch dashboards when you need the operational view, and per-request logging only when aggregate daily numbers genuinely aren't enough. Most of the time they are, and per-request logging has its own storage cost that people forget to account for.
