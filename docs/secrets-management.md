# Secrets Management in GitHub Actions

This guide covers best practices for managing secrets and sensitive data in GitHub Actions workflows.

## Types of Secrets

### Repository Secrets
- Stored at the repository level
- Available to all workflows in the repository
- Access: Settings → Secrets and variables → Actions

### Environment Secrets
- Scoped to specific environments (production, staging, etc.)
- Requires environment protection rules
- More secure for deployment workflows

### Organization Secrets
- Available across multiple repositories in an organization
- Useful for shared credentials like Docker registry tokens

## Best Practices

### 1. Use Environment Secrets for Deployments
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # This triggers environment protection
    steps:
      - name: Deploy
        run: echo "Deploying with ${{ secrets.DEPLOY_TOKEN }}"
```

### 2. Prefer OIDC Over Long-lived Tokens
Instead of storing AWS access keys:
```yaml
# ❌ Don't do this
- uses: aws-actions/configure-aws-credentials@v1
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

# ✅ Use OIDC instead
- uses: aws-actions/configure-aws-credentials@v1
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
    role-session-name: GitHub-OIDC-Deploy
```

### 3. Minimal Permissions
Always use the least privilege principle:
```yaml
permissions:
  contents: read
  id-token: write  # Only for OIDC
```

### 4. Never Log Secrets
```yaml
# ❌ Don't do this
- name: Debug
  run: echo "Token is ${{ secrets.API_TOKEN }}"

# ✅ Use masked variables instead
- name: Debug
  run: echo "Token is set"
  if: env.API_TOKEN != ''
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
```

## Common Secret Names

| Secret Name | Purpose | Example |
|-------------|---------|---------|
| `GITHUB_TOKEN` | Built-in token for GitHub API | Always available |
| `DOCKERHUB_USERNAME` | Docker Hub registry | `myuser` |
| `DOCKERHUB_TOKEN` | Docker Hub registry | Personal access token |
| `AWS_ROLE_TO_ASSUME` | OIDC role ARN | `arn:aws:iam::123456789:role/GitHubActions` |
| `SLACK_WEBHOOK_URL` | Slack notifications | `https://hooks.slack.com/...` |

## OIDC Setup Examples

See [oidc-cloud-auth.md](./oidc-cloud-auth.md) for detailed setup instructions.