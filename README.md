# 🔧 GitHub Actions Templates

> Reusable, production-ready GitHub Actions workflow templates for common CI/CD patterns.
> Copy into your `.github/workflows/` and go.

## Quick Start

1. Copy the workflow file to `.github/workflows/`
2. Adjust secrets/variables as needed
3. Push and watch it run

## Templates

### CI

| Template | Stack | Features |
|----------|-------|----------|
| `node-ci.yml` | Node.js | Matrix, caching, lint + test |
| `python-ci.yml` | Python | Matrix, pip caching, pytest |
| `java-maven-ci.yml` | Java/Maven | Matrix, Maven caching, JDK 11/17 |
| `elixir-ci.yml` | Elixir | Matrix, PostgreSQL service, mix caching |
| `docker-build.yml` | Docker | Layer caching, conditional push |

### Automation

| Template | Purpose | Features |
|----------|---------|----------|
| `stale-issues.yml` | Issue management | Auto-close stale issues/PRs |

## Usage

Each template includes:
- Minimal required secrets
- Appropriate caching strategies
- Matrix builds where applicable
- Clear documentation in comments

## Contributing

Found a bug or want to add a template? Please open an issue or submit a pull request.

## License

MIT