# Migrating from Actions v3 to v4

This guide covers the breaking changes and migration steps for updating your workflows from GitHub Actions v3 to v4.

## Breaking Changes Overview

### Actions v4 Changes
- **Artifact v4**: New backend with improved performance and reliability
- **Upload/Download**: Breaking changes in artifact handling
- **Node.js 20**: All actions now run on Node.js 20 by default
- **Cache improvements**: Better cache hit rates and compression

## Migration Checklist

### 1. Update Action Versions

Replace all v3 actions with v4 equivalents:

```yaml
# Before (v3)
- uses: actions/checkout@v3
- uses: actions/setup-node@v3
- uses: actions/cache@v3
- uses: actions/upload-artifact@v3
- uses: actions/download-artifact@v3

# After (v4)
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
- uses: actions/cache@v4
- uses: actions/upload-artifact@v4
- uses: actions/download-artifact@v4
```

### 2. Artifact v4 Breaking Changes

#### Upload Artifact Changes

```yaml
# v3 - Multiple files/paths
- uses: actions/upload-artifact@v3
  with:
    name: my-artifact
    path: |
      dist/
      docs/
      *.log

# v4 - Single artifact per action call
- uses: actions/upload-artifact@v4
  with:
    name: dist-files
    path: dist/

- uses: actions/upload-artifact@v4
  with:
    name: docs-files
    path: docs/

- uses: actions/upload-artifact@v4
  with:
    name: log-files
    path: "*.log"
```

#### Download Artifact Changes

```yaml
# v3 - Download all artifacts
- uses: actions/download-artifact@v3

# v4 - Must specify artifact name or use pattern
- uses: actions/download-artifact@v4
  with:
    pattern: "*-files"
    merge-multiple: true
```

#### Artifact Naming

v4 enforces stricter naming rules:
```yaml
# ❌ Invalid names in v4
name: "my artifact with spaces"
name: "my-artifact@version"
name: ""

# ✅ Valid names in v4
name: "my-artifact"
name: "build-output-v1"
name: "test-results"
```

### 3. Setup Node.js Changes

```yaml
# v3 - Manual cache setup
- uses: actions/setup-node@v3
  with:
    node-version: '18'
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}

# v4 - Built-in cache support
- uses: actions/setup-node@v4
  with:
    node-version: '18'
    cache: 'npm'
```

### 4. Cache v4 Improvements

The cache action itself doesn't have breaking changes, but v4 includes:
- Better compression algorithms
- Improved cache key matching
- More efficient storage usage

No code changes needed, but you may see improved performance.

### 5. Checkout v4 Features

```yaml
# New sparse-checkout support
- uses: actions/checkout@v4
  with:
    sparse-checkout: |
      src/
      docs/
      *.md
    sparse-checkout-cone-mode: false

# Improved Git LFS support
- uses: actions/checkout@v4
  with:
    lfs: true
```

## Common Migration Issues

### 1. Artifact Download Failures

**Issue**: `Error: Unable to find any artifacts for the associated workflow`

**Solution**: Update download-artifact to specify names:
```yaml
# Add explicit artifact names
- uses: actions/download-artifact@v4
  with:
    name: specific-artifact-name
```

### 2. Node.js Version Warnings

**Issue**: `Node.js 16 actions are deprecated`

**Solution**: All v4 actions use Node.js 20 automatically. Update action versions:
```yaml
- uses: actions/setup-node@v4  # Uses Node.js 20 internally
```

### 3. Cache Key Changes

**Issue**: Cache misses after migration

**Solution**: Cache keys may change due to internal improvements. This is expected and will rebuild over time.

## Testing Your Migration

1. **Branch Testing**: Test migrations in a feature branch first
2. **Artifact Verification**: Ensure all artifacts are uploaded/downloaded correctly
3. **Cache Performance**: Monitor cache hit rates after migration
4. **Workflow Duration**: Check if v4 improves overall workflow performance

## Automated Migration Script

```bash
#!/bin/bash
# migrate-to-v4.sh - Automatically update action versions

find . -name "*.yml" -o -name "*.yaml" | xargs sed -i '' \
  -e 's/actions\/checkout@v3/actions\/checkout@v4/g' \
  -e 's/actions\/setup-node@v3/actions\/setup-node@v4/g' \
  -e 's/actions\/cache@v3/actions\/cache@v4/g' \
  -e 's/actions\/upload-artifact@v3/actions\/upload-artifact@v4/g' \
  -e 's/actions\/download-artifact@v3/actions\/download-artifact@v4/g'

echo "✅ Migration complete! Review changes before committing."
```

## Benefits of v4

- **Performance**: Faster artifact uploads/downloads
- **Reliability**: More robust error handling and retries
- **Features**: New capabilities like sparse checkout and improved caching
- **Future-proofing**: Based on Node.js 20 with longer support lifecycle

## Timeline

- **2023-10-01**: Actions v4 released
- **2024-01-01**: v3 actions deprecated but still functional
- **2024-12-31**: v3 actions will stop receiving updates

Migrate at your convenience, but plan to complete migration by end of 2024.