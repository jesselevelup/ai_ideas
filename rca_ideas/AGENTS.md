# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Automated RCA (Root Cause Analysis) system for CD pipeline failures. Deployed on AKS. Uses Harness for orchestration, PostgreSQL + pgvector for knowledge base, Claude (Anthropic) for analysis, and the Harness MCP server for execution data.

See [ARCHITECTURE.md](ARCHITECTURE.md) for full system diagram and recreation guide.
See [STANDARDS.md](STANDARDS.md) for coding and infrastructure conventions.

### Key Commands

- **Tests**: `pytest tests/ -v`
- **Lint**: `ruff check src/ tests/`
- **Lint fix**: `ruff check --fix src/ tests/`
- **Dev server**: `uvicorn rca_ai.api.app:app --host 0.0.0.0 --port 8000 --reload` (requires venv: `source .venv/bin/activate`)

### Infrastructure (AKS Cluster)

**Cluster lifecycle:**
```bash
az aks start --resource-group rca-lab --name rca-cluster
az aks get-credentials --resource-group rca-lab --name rca-cluster
az aks stop --resource-group rca-lab --name rca-cluster  # ALWAYS stop when done to avoid charges
```

| Component | Namespace | Image |
|-----------|-----------|-------|
| RCA Service | `rca` | `ghcr.io/jesselevelup/rca-ai:latest` |
| Harness MCP Server v2 | `rca` | `node:20-slim` + `npx harness-mcp-v2` |
| PostgreSQL + pgvector | `rca` | `pgvector/pgvector:pg16` (1Gi persistent disk) |
| Harness Delegate | `harness` | `ghcr.io/jesselevelup/harness-delegate:custom` (jq baked in) |
| Tailscale Operator | `tailscale` | Exposes services onto tailnet |

### Tailscale (Cloud Agent Access)

```bash
sudo tailscaled --tun=userspace-networking --outbound-http-proxy-listen=localhost:1054 --socks5-server=localhost:1055 &
sleep 3
sudo tailscale up --auth-key="$TAILSCALE_AUTH_KEY"
export ALL_PROXY=socks5h://localhost:1055/
```

`TAILSCALE_AUTH_KEY` must be set in Cursor personal secrets. After connecting, discover service IPs with `kubectl get svc --namespace rca`.

**In-cluster service URLs (from delegate shell scripts):**
- RCA service: `http://rca-service.rca.svc.cluster.local:8000`
- Harness MCP: `http://harness-mcp.rca.svc.cluster.local:8080`

### Harness MCP — Critical Rules

**ALWAYS call `harness_diagnose` after every pipeline execution before drawing conclusions.**

```
1. harness_execute(...) → get execution ID
2. Wait for completion (poll harness_get)
3. harness_diagnose(url=...) → read stage statuses, errors, script context
4. harness_get(resource_type=execution_log, resource_id=exec_id) → read actual console output
5. ONLY THEN draw conclusions or take action
```

Never assume a pipeline succeeded because `harness_execute` returned. Never assume a step failed without reading the actual logs. The generic "Shell Script execution failed" error tells you nothing — the execution logs have the real output.

### Harness Pipeline Architecture

**Two-pipeline model** — never do RCA inside the same pipeline that failed:

| Pipeline | Purpose |
|----------|---------|
| RCA_Test_Scenarios_v2 | Simulates failures. On failure, the RCA Executor is triggered separately with the failed execution ID. |
| RCA_Executor | Receives `failed_execution_id` as input. Runs: network diagnostics → Claude RCA → human approval. |

The RCA Executor always analyzes a **completed, failed** pipeline — never itself.

### Harness Variable Passing

**Never use `<+pipeline.variables.xxx>` directly in shell scripts.**

Correct Harness input chain:
1. **Step**: input defined as `<+input>`
2. **Stage**: step input cascades up as `<+input>`
3. **Pipeline**: stage input becomes pipeline-level input
4. **Webhook trigger**: supplies the actual value at runtime

This is how the failed execution ID flows from the trigger into the RCA analysis step.

### Delegate Environment

Custom delegate image: `ghcr.io/jesselevelup/harness-delegate:custom` (built from `k8s/delegate/Dockerfile`).

| Tool | Available | Notes |
|------|-----------|-------|
| kubectl | Yes | `/opt/harness-delegate/client-tools/kubectl/v1.33.5/kubectl` — **NOT in PATH** |
| curl | Yes | in PATH |
| jq | Yes | `/usr/local/bin/jq` — baked into custom image |
| python3 | **No** | Not on delegate |
| which | **No** | Not on delegate |
| nslookup | **No** | Not in custom delegate base image |

**Always use full paths**: `KUBECTL=/opt/harness-delegate/client-tools/kubectl/v1.33.5/kubectl`
**Always use jq for JSON**, never python3.
**Delegate service account**: `aks-rca-delegate` in namespace `harness` (not `default`).
**Delegate upgrader**: Harness auto-upgrades the delegate image. After patching to the custom image with `kubectl set image`, the upgrader may revert it. May need to disable auto-upgrade.

### Deployment Workflow

To deploy a new RCA service version:
1. Build: `docker build -t ghcr.io/jesselevelup/rca-ai:latest .`
2. Push: `docker push ghcr.io/jesselevelup/rca-ai:latest`
3. Restart: trigger `Restart_RCA_Service` pipeline via MCP, or `kubectl rollout restart deployment/rca-service -n rca`

To deploy a new delegate:
1. Build: `docker build -t ghcr.io/jesselevelup/harness-delegate:custom k8s/delegate/`
2. Push: `docker push ghcr.io/jesselevelup/harness-delegate:custom`
3. Patch: `kubectl set image deployment/aks-rca-delegate -n harness delegate=ghcr.io/jesselevelup/harness-delegate:custom`
4. Add pull secret: `kubectl patch deployment aks-rca-delegate -n harness -p '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"ghcr-pull-secret"}]}}}}'`

### Lessons Learned (Session Notes)

**"Tachyon" is NOT 1E Tachyon.** At the user's bank, "Tachyon" is the name for an internal AI gateway/LLM proxy. It routes prompts to approved LLMs. It has nothing to do with infrastructure monitoring. Don't confuse the two.

**Simulated data is worse than no data.** The simulated `InfraContextClient` returned fake PostgreSQL OOM data that Claude then analyzed as real. This produced convincing but entirely fictional RCA reports. The infra context was removed — Claude only gets real data now. If data is unavailable, the report says so honestly.

**MCP sessions expire after 30 minutes.** The Harness MCP server drops idle sessions. The `HarnessMCPClient` auto-refreshes on 404, but cloud agents making multiple calls across a long session should be aware of this.

**The RCA service hard-fails without real context.** It returns `error_no_context` with confidence 0.0 if the MCP diagnosis fails. It does NOT fall back to simulated or partial data. This is intentional — sending empty context to Claude wastes money and produces useless analysis.

**Harness MCP `harness_execute` inputs may not map to pipeline variables.** The `inputs` parameter format for triggering pipelines with variables through MCP needs verification. The correct Harness pattern uses `<+input>` cascading, not `<+pipeline.variables.xxx>` in scripts.

**The delegate image gets overwritten.** The Harness delegate upgrader job automatically updates the delegate image. After patching to a custom image, the upgrader may revert it on the next cycle. Consider disabling auto-upgrade or building a custom delegate that extends the latest base.

**ghcr.io packages default to private.** Container images pushed to GitHub Container Registry are private by default. K8s needs an `imagePullSecrets` entry in the deployment spec to pull them. Create `ghcr-pull-secret` in both `rca` and `harness` namespaces.

**Tailscale operator needs specific OAuth scopes.** The Tailscale K8s operator requires an OAuth client with `tag:k8s-operator` in BOTH Devices Core and Auth Keys scopes. Missing either causes the operator to start but fail to create proxy pods for services.

**Cost awareness.** The AKS cluster costs ~$2-3/hour when running. ALWAYS stop it when not in use: `az aks stop --resource-group rca-lab --name rca-cluster`. The Anthropic API costs ~$0.03-0.10 per RCA call. Rate limiting and deduplication are TODO.

### TODO (Next Session)

- Structured JSON output from Claude (not markdown) for downstream AI consumption
- Auto-ingest every RCA into pgvector so the knowledge base grows
- Rate limiting and deduplication of identical failures
- Refactor to use MCP tools natively via LangGraph agent (instead of manual HTTP calls)
- Add `nslookup`/`dig` to the custom delegate image
- Fix Harness pipeline variable passing via MCP
- Disable delegate auto-upgrade or extend latest base image
