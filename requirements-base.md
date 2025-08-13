# Base Requirements and Standards

## Development Environment

### IDE and Tools
- **Primary IDE**: Cursor on macOS
- **Terminal**: Bash
- **Version Control**: GitHub
  - Branch strategy: GitHub Flow (main + feature branches)
  - Commit convention: Conventional Commits
- **CLI Tools**:
  - Claude Code
  - kubectl configured for k3s cluster
  - Poetry for Python projects
  - Docker Desktop / Docker CLI
  - git

### Local Development Standards
- Python version: 3.11+ (or your preference)
- Poetry for dependency management
- Black for code formatting
- Pylint/flake8 for linting
- pytest for testing
- Pre-commit hooks for code quality

## Infrastructure Environment

### Homelab Setup
- **Unraid Server**
  - Version: [your version]
  - IP: [internal IP]
  - Services: [Docker, VMs, shares]
  
- **Kubernetes Cluster**
  - Type: k3s
  - Version: [your k3s version]
  - Host: Ubuntu 24.04 Server
  - IP: [cluster IP]
  - Ingress: [Traefik/nginx]
  - Storage: [local-path, NFS, etc.]

### External Services
- **GitHub**
  - Organization: jeffe78
  - Container Registry: ghcr.io/jeffe78
  
- **Supabase**
  - Project: [project name]
  - URL: [your project URL]
  - Primary use: [database, auth, etc.]

- **Lovely** 
  - Purpose: [how you use it]
  
## Project Standards

### Project Structure
```
project-name/
├── .github/
│   └── workflows/
├── k8s/
│   ├── base/
│   └── overlays/
├── docker/
├── scripts/
├── docs/
├── data/
│   ├── input/
│   └── output/
├── src/
│   ├── __init__.py
│   ├── main.py             # CLI entry point
│   └── [module files]      # Feature-specific modules
├── examples/
│   └── [example files]     # Sample data and outputs
├── tests/
│   ├── __init__.py
│   ├── test_*.py           # Test files
│   └── test_fixtures/      # Test data
├── pyproject.toml
├── README.md
├── REQUIREMENTS.md         # This file
└── .gitignore
```

### Naming Conventions
- Repositories: kebab-case
- Python packages: snake_case
- Kubernetes resources: kebab-case
- Docker images: kebab-case
- Environment variables: UPPER_SNAKE_CASE

### Required Files
- README.md with project description and setup instructions
- .gitignore appropriate for project type
- Dockerfile (if containerized)
- docker-compose.yml (for local development)
- pyproject.toml (for Python projects)
- .env.example (if environment variables are used)

## Version Control Standards

### Branch Strategy: GitHub Flow
- **main** branch is always deployable
- Create feature branches from main
- Branch naming conventions:
  - `feature/` - New features (e.g., `feature/add-monitoring`)
  - `fix/` - Bug fixes (e.g., `fix/memory-leak`)
  - `docs/` - Documentation updates
  - `refactor/` - Code refactoring
- Small, focused pull requests
- Merge to main after review/tests
- Deploy immediately after merge

### Commit Convention: Conventional Commits
Format: `<type>(<scope>): <subject>`

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation only changes
- `refactor:` Code change that neither fixes a bug nor adds a feature
- `test:` Adding missing tests or correcting existing tests
- `chore:` Changes to build process or auxiliary tools
- `ci:` Changes to CI configuration files and scripts

**Examples:**
- `feat(api): add temperature endpoint`
- `fix(k8s): correct resource limits`
- `docs: update deployment instructions`
- `chore(deps): update poetry dependencies`
- `ci: add security scanning workflow`
- `refactor(auth): simplify token validation`

## Deployment Requirements

### Kubernetes Standards
- Namespace per project/environment
- ConfigMaps for configuration
- Secrets for sensitive data
- Resource limits and requests defined
- Health checks (liveness/readiness probes)
- Service and Ingress definitions
- HorizontalPodAutoscaler for production services

### Docker Standards
- Multi-stage builds for smaller images
- Non-root user in containers
- Health checks defined
- Labels for metadata
- .dockerignore file

### CI/CD Requirements
- GitHub Actions for CI/CD
- Tests must pass before merge
- Automated security scanning
- Semantic versioning with tags
- Automated deployment to k3s on main branch

## Security Requirements
- No secrets in code
- Environment variables for configuration
- Secrets management via Kubernetes secrets
- Network policies where applicable
- Regular dependency updates
- Container scanning

## Monitoring and Logging
- Structured logging (JSON format)
- Prometheus metrics endpoint (/metrics)
- Health check endpoint (/health)
- Readiness endpoint (/ready)
- Distributed tracing headers support

## Documentation Requirements
- API documentation (OpenAPI/Swagger for REST APIs)
- Deployment documentation
- Environment setup guide
- Troubleshooting guide
- Architecture Decision Records (ADRs) for significant decisions

## Testing Requirements
- Unit tests (minimum 80% coverage)
- Integration tests for API endpoints
- End-to-end tests for critical paths
- Performance tests for APIs
- Security tests (OWASP top 10)

## Usage with Claude Code

### Basic Project Setup
```bash
# Claude Code will read and understand your requirements
cd my-project
claude code --dangerously-skip-permissions
"Read requirements-base.md, requirements-project.md and create a new Python API service following all specified standards"
```

### Adding to Existing Projects
```bash
# Navigate to project directory first
cd my-project
claude code --dangerously-skip-permissions
"Add Kubernetes manifests following the standards in requirements-base.md"
```
