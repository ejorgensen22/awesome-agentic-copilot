---
on:
  schedule:
    - cron: '0 8 * * *'
  workflow_dispatch:

permissions:
  contents: read
  issues: write
  id-token: write

env:
  AWS_REGION: us-east-1

tools:
  bash: true
  github:
    toolsets: [issues]

safe-outputs:
  create-issue:
    title-prefix: "[AWS Daily Report] "
    labels: [report, aws, daily]

pre-agent-steps:
  - name: Configure AWS Credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/GitHubAgenticRole
      aws-region: ${{ env.AWS_REGION }}
      role-session-name: github-agentic-${{ github.run_id }}

  - name: Verify AWS Access
    run: |
      aws sts get-caller-identity
      echo "✅ AWS credentials configured successfully"

network:
  allowed:
    - defaults
    - github
    - amazonaws.com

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
   - Include key metrics and trends.

3. **Output**:
   - Create a new GitHub Issue with the report using Markdown tables and clear formatting.
