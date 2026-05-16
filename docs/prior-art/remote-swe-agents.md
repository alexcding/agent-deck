# aws-samples/remote-swe-agents

**One-liner:** AWS-CDK-deployed cloud SWE agents triggered from GitHub Actions / Slack / web UI. One EC2 instance per session, Bedrock LLM, DynamoDB state.

- **Source:** <https://github.com/aws-samples/remote-swe-agents>
- **License:** MIT-0
- **Maturity:** 237★. Production-ready as a sample deployment.
- **Cost:** ~$115/month for 100 sessions, Bedrock-dominated.

## What it offers

- GitHub Action: trigger on issue comment, assignment, or PR review.
- Provisions a t3.large EC2 + EBS per session for isolation.
- Lambda + API Gateway + AppSync Events for orchestration.
- DynamoDB for history/state.
- Bedrock (Claude Sonnet 3.7, Opus 4.5 support).
- Web UI, Slack Bolt app, REST API.
- MCP server support.

## Pros (for our project)

- **Reference for a *cloud* deployment of our pipeline** if we ever go that way.
- **Demonstrates the Action-triggered model** end-to-end, with real PRs as evidence.
- **MIT-0** is the most permissive license possible.
- **AWS-Bedrock + Anthropic auth** pattern is reusable for orgs already on AWS.
- **Cost-per-session is transparent** ($1.15 / session). Useful baseline.

## Cons (for our project)

- **Cloud-only and AWS-only.** No Mac local story.
- **CDK deployment is heavy.** "10 min" is the optimistic README time.
- **Single-tenant by design.** Per-user deployment.
- **IAM token surface is wide.** Production use needs careful review.
- **Bedrock-only LLM** (with Anthropic ramp). No native Claude API path that I see.

## Verdict

**Reference / alternative deployment model.** Don't use for v1. When we get to "ship this for a team that already lives in AWS" — this is the deployment-pattern reference.

## What to steal

- **GitHub Action trigger entry point.** Whether we deploy to AWS or not, "Action fires the harness" is a clean integration mode for teams that don't want a long-running daemon on a Mac.
- **DynamoDB-shaped state schema.** Worth reading to compare to our file-based state dir.
- **Per-session VM isolation cost model.** $1.15/session is a useful number for back-of-envelope.
