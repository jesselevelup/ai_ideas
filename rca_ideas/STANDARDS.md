# Coding and Architecture Standards

Standards for all code in this repository. Follow these when writing new features, fixing bugs, or reviewing PRs.

## Python Code

### Style
- **Formatter/Linter**: ruff (configured in `pyproject.toml`)
- **Line length**: 120 characters max
- **Target Python**: 3.11+
- **Type hints**: Required on all function signatures
- **Docstrings**: Required on all public classes and functions. Explain *why*, not *what*.

### Naming
- Files: `snake_case.py`
- Classes: `PascalCase`
- Functions/variables: `snake_case`
- Constants: `UPPER_SNAKE_CASE` (module level only)
- Private: prefix with `_`

### Imports
- Sorted by ruff (`I` rules enabled)
- Standard library → third party → local (`rca_ai.*`)

### Error Handling
- Use specific exceptions, not bare `except:`
- Log errors with context before re-raising or returning fallback
- External API calls must have timeouts and fallback behavior
- Never silently swallow exceptions in production paths

## Configuration and Secrets

### Rules
- **Never hardcode secrets** (API keys, tokens, passwords) in source code
- **Never commit secrets** to git — use `.env` (gitignored) or K8s secrets
- **Never commit environment-specific identifiers** (account IDs, IPs, hostnames) to shared docs — use placeholders
- All config via `pydantic-settings` in `src/rca_ai/config.py`, loaded from environment variables
- `.env.example` documents all available variables with empty/default values

### Graceful Degradation
- Every external integration MUST work without its API key configured
- Fallback to simulated/fake data for development and testing
- Health endpoint MUST report which integrations are configured vs simulated

## API Design

### FastAPI Endpoints
- All request models use Pydantic with `Field(max_length=...)` bounds
- No mutable defaults (`dict = {}`) — use `Field(default_factory=dict)`
- Path parameters that reference filesystem paths MUST be validated against an allowlist/jail
- Endpoints that trigger external side effects (MCP calls, pipeline executions) should log the action
- Error responses use standard HTTP status codes with descriptive messages

### Authentication (TODO for production)
- Webhook endpoints: verify sender signature/HMAC
- Admin endpoints (KB management): require API key or OAuth
- Health endpoints: unauthenticated is OK but should not expose sensitive config details

## Kubernetes Manifests

### Security
- All pods: `securityContext.allowPrivilegeEscalation: false`
- Application pods: `runAsNonRoot: true`, `runAsUser: 1000`
- Secrets via `secretKeyRef`, never hardcoded in manifests
- `imagePullSecrets` for private registries
- RBAC: least privilege. `cluster-admin` only for learning labs — document as such

### Services
- Internal services: `ClusterIP` (default)
- Tailscale-exposed services: `LoadBalancer` with `loadBalancerClass: tailscale`
- New Tailscale services require annotation: `tailscale.com/tags=tag:k8s-operator`

### Naming
- Deployment names match the app label: `app: rca-service`
- Namespace: `rca` for application workloads, `harness` for delegate, `tailscale` for networking

## Harness Pipelines

### Shell Scripts in Pipelines
- Always use full path for kubectl: `KUBECTL=/opt/harness-delegate/client-tools/kubectl/v1.33.5/kubectl`
- Never assume tools are in PATH on the delegate
- Use `set -e` at the top of multi-step scripts (fail fast on any error)
- Log clearly at each step (`echo "=== Step description ==="`)
- Use Harness expressions (`<+pipeline.executionId>`, `<+pipeline.name>`) for dynamic values

### Pipeline Structure for RCA
```
Stage 1: Deploy/Action (the thing that might fail)
  - Failure strategy: StageRollback or MarkAsFailure

Stage 2: RCA on Failure (when: pipelineStatus == Failure)
  - Call RCA webhook with execution context
  - Log the full RCA report to Harness execution logs

Stage 3: Approval (when: pipelineStatus == Failure)
  - HarnessApproval step — human reviews RCA report
  - Approve → next stage (AI code fix)
  - Reject → pipeline ends, incident logged
```

### Safety
- `HARNESS_SKIP_ELICITATION=true` on the MCP server disables confirmation prompts. This is intentional for automation but means any MCP client can execute pipelines, create resources, etc. without prompts.
- The AI CANNOT merge its own PRs. Two human touchpoints: approval of RCA, and PR merge.

## Testing

### Requirements
- All new code must have corresponding tests
- Tests must pass before PR merge: `pytest tests/ -v`
- Lint must pass: `ruff check src/ tests/`

### Test Structure
- `tests/test_rag.py` — RAG knowledge base (ingestion, search, embeddings)
- `tests/test_workflow.py` — LangGraph RCA workflow (end-to-end state flow)
- `tests/test_api.py` — FastAPI endpoints (webhook, KB management, health)

### Test Guidelines
- Use `FakeEmbeddings` for all tests — no OpenAI dependency in CI
- Use `tmp_path` fixture for ChromaDB persistence in tests
- Test both happy path and error/fallback paths
- API tests use `httpx.AsyncClient` with `ASGITransport`

## Git and PRs

### Branches
- Feature branches: `cursor/<descriptive-name>-<suffix>`
- Always branch from `main`

### Commits
- One logical change per commit
- Message format: `type: description` (e.g., `feat:`, `fix:`, `docs:`, `refactor:`, `test:`)

### PRs
- Create as non-draft (ready for review) unless explicitly WIP
- Include what changed, why, and how it was tested
- Rebase onto main before merge to avoid conflicts
