---
# Shared AWS OIDC Auth Component
# Import this in other workflows

env:
  AWS_REGION: us-east-1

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

**AWS Access Note**: Credentials are pre-configured via OIDC. Use AWS CLI or SDKs freely in bash tools.