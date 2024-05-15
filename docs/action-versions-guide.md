# Action Versions Management Guide

This guide covers best practices for managing GitHub Actions versions in your workflows to balance security, stability, and access to latest features.

## Version Pinning Strategies

### 1. Major Version Pinning (Recommended for most cases)
```yaml
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
```

**Pros:**
- Automatic security updates and bug fixes
- New features within the major version
- Maintained by action authors

**Cons:**
- Potential for breaking changes (rare but possible)
- Less predictable builds

**Best for:** Most production workflows where you want security updates

### 2. Exact Version Pinning (Maximum Security)
```yaml
- uses: actions/checkout@v4.1.7
- uses: actions/setup-node@v4.0.3
```

**Pros:**
- Completely predictable builds
- Maximum security control
- No surprise changes

**Cons:**
- Manual maintenance required
- Miss security patches
- Miss bug fixes

**Best for:** High-security environments, compliance requirements

### 3. SHA Pinning (Highest Security)
```yaml
- uses: actions/checkout@692973e3d937129bcbf40652eb9f2f61becf3332 # v4.1.7
- uses: actions/setup-node@1e60f620b9541d16bece96c5465dc8ee9832be0b # v4.0.3
```

**Pros:**
- Immutable references
- Cannot be changed after commit
- Compliance with security frameworks

**Cons:**
- Hardest to maintain
- Requires security monitoring
- Poor readability

**Best for:** Enterprise environments, security-critical applications

## Action Categories and Recommendations

### Core GitHub Actions (actions/*)
```yaml
# Always use latest major version - these are well maintained
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
- uses: actions/cache@v4
- uses: actions/upload-artifact@v4
- uses: actions/download-artifact@v4
```

### Third-party Marketplace Actions
```yaml
# Use exact versions for better stability
- uses: docker/build-push-action@v5.1.0
- uses: aws-actions/configure-aws-credentials@v4.0.1
- uses: azure/login@v2.1.1
```

### Community Actions
```yaml
# Pin to exact versions or SHAs
- uses: dorny/paths-filter@v2.11.1
- uses: mikepenz/release-changelog-builder-action@v4.1.0
```

## Automated Version Management

### 1. Dependabot for Actions
Create `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    commit-message:
      prefix: "chore(deps):"
      include: "scope"
    reviewers:
      - "security-team"
    assignees:
      - "devops-team"
```

### 2. Renovation Bot Configuration
```json
{
  "github-actions": {
    "enabled": true,
    "pinDigests": false,
    "commitMessagePrefix": "chore(deps): "
  }
}
```

## Security Scanning

### 1. Action Security Scanner
```yaml
name: Scan Actions

on:
  push:
    paths: ['.github/workflows/**']

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Scan for vulnerable actions
      uses: securecodewarrior/github-action-add-sarif@v1
      with:
        sarif-file: action-security-scan.sarif
```

### 2. Manual Security Review Process

1. **Weekly Review**: Check for action updates and security advisories
2. **Pull Request Reviews**: Always review action version changes
3. **Security Monitoring**: Subscribe to GitHub Security Advisories
4. **Testing**: Test action updates in non-production environments first

## Version Update Workflow

### Step 1: Create Test Environment
```yaml
name: Test Action Updates

on:
  pull_request:
    paths: ['.github/workflows/**']

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    # Test workflows with updated actions
    - name: Run test suite
      run: npm test
```

### Step 2: Gradual Rollout
1. Update in development branch
2. Test in staging environment
3. Monitor for issues
4. Deploy to production

### Step 3: Monitor and Rollback
```yaml
- name: Monitor deployment
  if: always()
  run: |
    # Add monitoring checks here
    if [ "${{ job.status }}" = "failure" ]; then
      echo "Action update failed, consider rollback"
    fi
```

## Common Version Management Mistakes

### ❌ Don't Do This
```yaml
# Using @main or @master (unstable)
- uses: actions/checkout@main

# Mixing version strategies inconsistently
- uses: actions/checkout@v4
- uses: actions/setup-node@v4.0.2
- uses: some-action@main

# Ignoring security updates for months
- uses: actions/checkout@v2  # Outdated major version
```

### ✅ Do This Instead
```yaml
# Consistent major version pinning
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
- uses: actions/cache@v4

# Or consistent exact version pinning
- uses: actions/checkout@v4.1.7
- uses: actions/setup-node@v4.0.3
- uses: actions/cache@v4.0.2
```

## Emergency Response Plan

### Security Vulnerability Discovered

1. **Immediate Action**: Update to patched version
2. **Assessment**: Review all workflows using affected action
3. **Update**: Create emergency PR with fixes
4. **Verification**: Test critical workflows
5. **Communication**: Notify team of changes

### Action Breaking Changes

1. **Rollback**: Revert to previous known-good version
2. **Analysis**: Understand what changed
3. **Adaptation**: Update workflow code as needed
4. **Testing**: Verify fixes work as expected
5. **Deployment**: Gradual rollout of fixed version

## Monitoring and Maintenance

### Weekly Tasks
- [ ] Review Dependabot PRs for action updates
- [ ] Check for security advisories
- [ ] Monitor workflow success rates

### Monthly Tasks
- [ ] Audit all action versions across workflows
- [ ] Review and update pinning strategy if needed
- [ ] Check for deprecated actions

### Quarterly Tasks
- [ ] Major version updates planning
- [ ] Security posture review
- [ ] Documentation updates

## Tools and Resources

### Helpful Tools
- **Dependabot**: Automated dependency updates
- **GitHub Security Advisories**: Security notifications
- **Action Version Scanner**: Custom tools for auditing

### References
- [GitHub Actions Security Hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [Pinning Actions to SHAs](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#using-third-party-actions)
- [Marketplace Action Guidelines](https://docs.github.com/en/actions/creating-actions/about-custom-actions)