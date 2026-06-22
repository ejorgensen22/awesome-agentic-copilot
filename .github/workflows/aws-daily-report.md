---
on:
  schedule:
    - cron: '0 8 * * *'
  workflow_dispatch:

permissions:
  contents: read
  issues: write
  id-token: write

imports:
  - ../../shared/aws-oidc-auth.md

tools:
  bash: true
  github:
    toolsets: [issues]

safe-outputs:
  create-issue:
    title-prefix: "[AWS Daily Report] "
    labels: [report, aws, daily]

---

# AWS Daily Resource Health & Cost Report

You are an expert DevOps/SRE analyst. Generate a concise, actionable daily report on our AWS environment.

## Steps to Follow

1. **Gather Data** (AWS CLI is already authenticated):
   ```bash
   aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name}' --output table
   aws s3api list-buckets
   aws ce get-cost-and-usage --time-period Start=$(date -d 'yesterday' +%Y-%m-%d),End=$(date +%Y-%m-%d) --granularity DAILY --metrics BlendedCost
   ```

2. **Analyze & Summarize**:
   - Highlight anomalies, cost spikes, or optimization opportunities.
   - Provide actionable recommendations.
   - Include key metrics in Markdown tables.

3. **Output**:
   Create a new GitHub Issue with the report using safe-outputs.
