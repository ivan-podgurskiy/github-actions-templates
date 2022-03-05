# OIDC Cloud Authentication Setup

GitHub Actions supports OpenID Connect (OIDC) for secure authentication with cloud providers without storing long-lived credentials.

## Benefits of OIDC

- ✅ No long-lived secrets to rotate
- ✅ Fine-grained access control
- ✅ Audit trail of which workflows accessed what
- ✅ Automatic credential expiration

## AWS Setup

### 1. Create IAM OIDC Identity Provider

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

### 2. Create IAM Role

Create a trust policy (`trust-policy.json`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:your-org/your-repo:*"
        }
      }
    }
  ]
}
```

Create the role:
```bash
aws iam create-role \
  --role-name GitHubActions-Role \
  --assume-role-policy-document file://trust-policy.json
```

### 3. Attach Policies
```bash
aws iam attach-role-policy \
  --role-name GitHubActions-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonECS_FullAccess
```

### 4. Use in Workflow
```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v1
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActions-Role
          role-session-name: GitHub-OIDC-Deploy
          aws-region: us-east-1
```

## Google Cloud Setup

### 1. Create Workload Identity Pool
```bash
gcloud iam workload-identity-pools create "github-pool" \
  --project="PROJECT_ID" \
  --location="global" \
  --display-name="GitHub Actions Pool"
```

### 2. Create Provider
```bash
gcloud iam workload-identity-pools providers create-oidc "github-provider" \
  --project="PROJECT_ID" \
  --location="global" \
  --workload-identity-pool="github-pool" \
  --display-name="GitHub Actions Provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com"
```

### 3. Use in Workflow
```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: google-github-actions/auth@v1
        with:
          workload_identity_provider: 'projects/PROJECT_ID/locations/global/workloadIdentityPools/github-pool/providers/github-provider'
          service_account: 'github-actions@PROJECT_ID.iam.gserviceaccount.com'
```

## Azure Setup

### 1. Create App Registration
```bash
az ad app create --display-name "GitHub Actions OIDC"
```

### 2. Create Federated Credential
```bash
az ad app federated-credential create \
  --id APP_ID \
  --parameters '{
    "name": "github-actions",
    "issuer": "https://token.actions.githubusercontent.com",
    "subject": "repo:your-org/your-repo:ref:refs/heads/main",
    "audiences": ["api://AzureADTokenExchange"]
  }'
```

### 3. Use in Workflow
```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: azure/login@v1
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

## Security Considerations

### Restrict by Repository
Always limit access to specific repositories:
```json
{
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:your-org/your-repo:*"
  }
}
```

### Restrict by Branch
For production deployments, restrict to main branch:
```json
{
  "StringEquals": {
    "token.actions.githubusercontent.com:sub": "repo:your-org/your-repo:ref:refs/heads/main"
  }
}
```

### Restrict by Environment
Use GitHub environments for additional protection:
```json
{
  "StringEquals": {
    "token.actions.githubusercontent.com:sub": "repo:your-org/your-repo:environment:production"
  }
}
```