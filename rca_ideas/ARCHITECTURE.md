# RCA AI System — Architecture & Recreation Guide

## What This System Does

Automated Root Cause Analysis for CD pipeline failures. When a Harness.io pipeline fails, a separate RCA pipeline is triggered that:
1. Fetches real execution logs from Harness via MCP
2. Searches a knowledge base of past incidents (pgvector)
3. Sends all context to Claude (Anthropic) for analysis
4. Presents the RCA report in Harness with a human approval step

Two human touchpoints: approve/reject the RCA, and approve/reject the eventual code fix PR. The AI cannot self-approve.

## Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Orchestration | Harness.io (SaaS, free tier) | Pipeline execution, failure detection, approval gates |
| RCA Service | Python 3.12, FastAPI, LangGraph | Webhook receiver, RAG search, LLM orchestration |
| Knowledge Base | PostgreSQL 16 + pgvector | Persistent vector storage for past incidents |
| LLM | Claude Sonnet 4.6 (Anthropic API) | Analyzes failure context and writes RCA |
| Embeddings | FakeEmbeddings (hash-based) | Vectorizes incidents for similarity search. Replace with OpenAI embeddings for production. |
| MCP Server | harness-mcp-v2 (Node.js) | Gives the RCA service access to Harness execution data and logs |
| Container Registry | ghcr.io (GitHub Container Registry) | Stores Docker images for RCA service and custom delegate |
| Cluster | AKS (Azure Kubernetes Service) | 2-node cluster, resource group `rca-lab` |
| Networking | Tailscale | Private mesh network exposing K8s services to dev machines and cloud agents |

## Infrastructure Layout

```
AKS Cluster (rca-cluster)
├── namespace: rca
│   ├── rca-service          (FastAPI + LangGraph + pgvector client)
│   │   image: ghcr.io/jesselevelup/rca-ai:latest
│   │   port: 8000
│   │   env: ANTHROPIC_API_KEY, HARNESS_MCP_URL, HARNESS_ACCOUNT_ID, POSTGRES_URL
│   │
│   ├── harness-mcp          (Harness MCP Server v2)
│   │   image: node:20-slim + npx harness-mcp-v2
│   │   port: 8080
│   │   env: HARNESS_API_KEY, HOST=0.0.0.0, HARNESS_SKIP_ELICITATION=true
│   │
│   └── postgres             (PostgreSQL 16 + pgvector)
│       image: pgvector/pgvector:pg16
│       port: 5432
│       storage: 1Gi PersistentVolumeClaim (Azure managed disk)
│       db: rca, user: rca
│
├── namespace: harness
│   └── aks-rca-delegate     (Harness Delegate, custom image with jq)
│       image: ghcr.io/jesselevelup/harness-delegate:custom
│       RBAC: cluster-admin via ClusterRoleBinding
│
└── namespace: tailscale
    └── tailscale-operator   (exposes services onto tailnet)
        OAuth: tag:k8s-operator
```

## Harness Pipelines

| Pipeline | Purpose |
|----------|---------|
| RCA_Test_Scenarios_v2 | Simulates failures (dns_failure, port_blocked, auth_failure, service_start). On failure, triggers RCA Executor. |
| RCA_Executor | Receives failed_execution_id as input. Runs: network diagnostics → Claude RCA analysis → human approval. |
| Restart_RCA_Service | Rolling restart of the RCA service pod. |
| Delegate_Diagnostics | Checks delegate environment (tools, DNS, connectivity). |
| AI_RCA_Test_Pipeline | Deploy pipeline with RCA on failure (uses templates). |

## Harness Templates (versioned)

| Template | Type | Version | Purpose |
|----------|------|---------|---------|
| network_diagnostics | Step | 1.0 | DNS resolution, port checks from delegate |
| rca_trigger | Step | 1.3 | Calls RCA webhook, formats output with jq |
| rca_on_failure | Stage | 1.3 | Combines diagnostics + RCA trigger + approval |

## Database Schema

```sql
-- PostgreSQL with pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE incidents (
    id              SERIAL PRIMARY KEY,
    title           TEXT NOT NULL,
    description     TEXT,
    root_cause      TEXT,
    resolution      TEXT,
    severity        TEXT DEFAULT 'unknown',
    service         TEXT,
    environment     TEXT,
    error_type      TEXT,
    execution_id    TEXT,
    pipeline_name   TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    resolved_at     TIMESTAMPTZ,
    metadata        JSONB DEFAULT '{}',
    embedding       vector(384)
);

CREATE INDEX idx_incidents_embedding ON incidents USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_incidents_service ON incidents (service);
CREATE INDEX idx_incidents_error_type ON incidents (error_type);
CREATE INDEX idx_incidents_created ON incidents (created_at DESC);
```

## Python Service Structure

```
src/rca_ai/
├── api/app.py              FastAPI endpoints: /webhook/harness, /knowledge-base/*, /health
├── config.py               pydantic-settings, reads from env vars
├── llm.py                  Claude (Anthropic) and OpenAI API calls via httpx
├── integrations/
│   ├── harness.py          HarnessMCPClient: calls MCP for execution data + logs
│   └── infra_context.py    Placeholder for observability tool integration
├── rag/
│   ├── embeddings.py       FakeEmbeddings (dev) / OpenAIEmbeddings (prod)
│   └── knowledge_base.py   asyncpg + pgvector: ingest and search incidents
└── workflow/
    └── rca_graph.py         LangGraph state machine: harness → infra → rag → llm → emit
```

## Data Flow

```
1. Pipeline fails in Harness
2. Failure stage triggers RCA_Executor pipeline with the failed execution ID
3. RCA_Executor calls: POST http://rca-service:8000/webhook/harness
4. RCA service:
   a. Calls harness_diagnose via MCP → gets pipeline/stage/step/error/script info
   b. Calls harness_get(execution_log) via MCP → gets actual console output
   c. Searches pgvector for similar past incidents
   d. Sends all context to Claude → gets structured analysis
   e. Returns JSON with rca_report, status, confidence
5. Harness logs the report, presents approval step to human
```

## Key Dependencies (Python)

```
fastapi, uvicorn[standard]    — API server
httpx                         — HTTP client for MCP and LLM calls
asyncpg                       — PostgreSQL async driver
pydantic, pydantic-settings   — Config and request validation
langgraph, langchain*         — Workflow state machine, embeddings
python-dotenv                 — Local .env file loading
```

## Secrets Required

| Secret | Where | Purpose |
|--------|-------|---------|
| ANTHROPIC_API_KEY | K8s secret `rca-secrets` in namespace `rca` | Claude API calls |
| HARNESS_API_KEY | K8s secret `harness-mcp` in namespace `rca` | MCP server auth to Harness |
| GHCR pull secret | K8s secret `ghcr-pull-secret` in namespaces `rca` and `harness` | Pull private container images |
| TAILSCALE_AUTH_KEY | Cursor personal secrets | Cloud agent joins tailnet |
| Harness delegate token | Helm install parameter | Delegate registration |

## Recreating From Scratch

### 1. AKS Cluster
```bash
az group create --name rca-lab --location eastus
az aks create --resource-group rca-lab --name rca-cluster --node-count 2 --node-vm-size Standard_B2s --generate-ssh-keys --enable-managed-identity
az aks get-credentials --resource-group rca-lab --name rca-cluster
kubectl create namespace rca
kubectl create namespace harness
```

### 2. Tailscale
```bash
# Create OAuth client in Tailscale with tag:k8s-operator on Devices Core + Auth Keys
# Define tag:k8s-operator in Access Controls tagOwners
helm repo add tailscale https://pkgs.tailscale.com/helmcharts
helm repo update
helm install tailscale-operator tailscale/tailscale-operator --namespace tailscale --create-namespace --set oauth.clientId=CLIENT_ID --set oauth.clientSecret=CLIENT_SECRET
```

### 3. Harness Delegate (custom image with jq)
```bash
# Build custom delegate
docker build -t ghcr.io/YOUR_USER/harness-delegate:custom k8s/delegate/
docker push ghcr.io/YOUR_USER/harness-delegate:custom

# Create pull secret
kubectl create secret docker-registry ghcr-pull-secret --namespace harness --docker-server=ghcr.io --docker-username=YOUR_USER --docker-password=YOUR_TOKEN

# Install delegate
helm repo add harness-delegate https://app.harness.io/storage/harness-download/delegate-helm-chart/
helm install harness-delegate --namespace harness harness-delegate/harness-delegate-ng --set delegateName=aks-rca-delegate --set accountId=ACCOUNT_ID --set delegateToken=TOKEN --set managerEndpoint=https://app.harness.io/gratis

# Patch to use custom image
kubectl set image deployment/aks-rca-delegate -n harness delegate=ghcr.io/YOUR_USER/harness-delegate:custom
kubectl patch deployment aks-rca-delegate -n harness -p '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"ghcr-pull-secret"}]}}}}'

# RBAC
kubectl create clusterrolebinding harness-delegate-admin --clusterrole=cluster-admin --serviceaccount=harness:aks-rca-delegate
```

### 4. PostgreSQL + pgvector
```bash
kubectl create secret generic postgres-secret --namespace rca --from-literal=POSTGRES_PASSWORD=YOUR_PASSWORD
kubectl apply -f k8s/postgres.yaml

# Create schema (via delegate)
kubectl exec -n rca deploy/postgres -- psql -U rca -d rca -c "CREATE EXTENSION IF NOT EXISTS vector;"
kubectl exec -n rca deploy/postgres -- psql -U rca -d rca -f /dev/stdin < schema.sql
```

### 5. Harness MCP Server
```bash
kubectl create secret generic harness-mcp --namespace rca --from-literal=HARNESS_API_KEY=pat.xxx.xxx.xxx
kubectl apply -f k8s/harness-mcp.yaml
kubectl annotate svc harness-mcp --namespace rca tailscale.com/tags=tag:k8s-operator --overwrite
```

### 6. RCA Service
```bash
# Build and push
docker build -t ghcr.io/YOUR_USER/rca-ai:latest .
docker push ghcr.io/YOUR_USER/rca-ai:latest

# Secrets
kubectl create secret docker-registry ghcr-pull-secret --namespace rca --docker-server=ghcr.io --docker-username=YOUR_USER --docker-password=YOUR_TOKEN
kubectl create secret generic rca-secrets --namespace rca --from-literal=ANTHROPIC_API_KEY=sk-ant-xxx

# Deploy
kubectl apply -f k8s/rca-service.yaml
kubectl annotate svc rca-service --namespace rca tailscale.com/tags=tag:k8s-operator --overwrite
```

### 7. Harness Pipelines and Templates
Create via Harness UI or MCP server. See pipeline YAML definitions in this conversation history or reconstruct from the template descriptions above.

## Known Limitations

- Infra context is a placeholder — no real observability tool connected
- FakeEmbeddings produce low-quality similarity search — replace with OpenAI for production
- RCA results are not auto-ingested into the knowledge base (TODO)
- No rate limiting on LLM calls (TODO)
- No deduplication of identical failures (TODO)
- Delegate upgrader job can overwrite custom image — may need to disable auto-upgrade
- Pipeline variable passing via MCP harness_execute may not propagate inputs correctly — verify in Harness UI

## Delegate Tool Availability

| Tool | Available | Path |
|------|-----------|------|
| kubectl | Yes | /opt/harness-delegate/client-tools/kubectl/v1.33.5/kubectl |
| curl | Yes | in PATH |
| jq | Yes | /usr/local/bin/jq (custom image) |
| nslookup | No | Not in custom delegate base image |
| python3 | No | Not on delegate |
| which | No | Not on delegate |
