# Dinesh V — Forward Deployed / AI Systems Engineer

I take messy, ambiguous customer workflows and ship **hardened, production AI & full-stack systems** — from technical discovery to multi-tenant deployment.

- **6+ years** building full-stack & mobile products across **TypeScript, Python, Next.js, Node.js, PostgreSQL, Flutter, Docker**
- **AI Systems:** Streaming Voice Agents · RAG (`pgvector`) · MCP Servers · LLM Evals · Circuit Breakers · Prompt-Injection Defense
- **Security & Reliability:** PostgreSQL `FORCE ROW LEVEL SECURITY` · SSRF/IDOR/XSS Hardening · Incident Response
- **Location:** Chennai, India · Open to **Remote / FDE & Founding AI Engineer roles**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-dineshdlanzer-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/dineshdlanzer)
[![Portfolio](https://img.shields.io/badge/Website-dlanzer.com-111111?style=flat-square)](https://dlanzer.com)
[![Email](https://img.shields.io/badge/Email-dineshbalan001%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:dineshbalan001@gmail.com)

---

### Selected Production Work

| Project | Stack | What It Does |
|---|---|---|
| **[enterprise-rag-eval-kit](https://github.com/Dinesh-DLanzer/enterprise-rag-eval-kit)** | `Python · FastAPI · pgvector · FORCE RLS · OTel · CI Evals` | Multi-tenant, ACL-aware hybrid RAG (`pgvector` + BM25/RRF + reranker) with fail-closed PostgreSQL FORCE RLS, prompt-injection defense, verified citations, calibrated **LLM-as-judge** rubric, and CI-gated regression evals (**0.000 leak rate, 1.000 Recall@5**). |
| **[vpc-deploy-blueprint](https://github.com/Dinesh-DLanzer/vpc-deploy-blueprint)** | `Terraform · AWS · VPC · ECS · RDS · KMS · Secrets Manager` | Zero-trust AWS BYOC deployment blueprint (5 validated modules): 3-tier private VPC, KMS-encrypted RDS/Redis, read-only ECS Fargate, private-only LLM gateway (`:4000` unreachable publicly), CloudWatch alarms & customer Day-0/1/2 runbook. |
| **[Agentic OS](https://dlanzer.com)** *(private)* | `TS · Next.js · Express · Postgres (RLS, pgvector) · Redis · Docker` | Multi-tenant AI CRM & commerce SaaS (**239 Prisma models, 1,100+ tests**): dynamic FORCE RLS, streaming EN/TA/HI voice sales agent + eval harness, LLM circuit breaker & 429 key-rotation failover, MCP server, 30-finding security audit. |
| **[AI Studio](https://github.com/Dinesh-DLanzer/ai-studio)** *(+ private Cloud)* | `Python · PostgreSQL RLS · Docker` | Open-core AI agent & video-generation engine (**138 Python modules, 160+ tests**) + Cloud control plane with non-superuser RLS role isolation, schema-per-workspace tenancy, and metered billing. |
| **[OmniLLM-Gateway](https://github.com/Dinesh-DLanzer/OmniLLM-Gateway)** | `Python · LiteLLM · Docker` | OpenAI-compatible multi-provider LLM gateway with model discovery, routing, and fail-closed localhost-bound Docker deployment. |
| **[daily-task-log-skill](https://github.com/Dinesh-DLanzer/daily-task-log-skill)** | `Python` | Reusable AI coding-agent skill for structured timeline engineering logs. |
| **[boarding_pass_scanner](https://github.com/Dinesh-DLanzer/boarding_pass_scanner)** | `Dart · Flutter` | Cross-platform Android/iOS airline boarding pass QR/barcode scanner plugin (cut manual verification time by 40%). |

> *Architecture walkthroughs & redacted case studies for private production systems are available on request.*

---

### Focus Stack

- **AI & Agents:** LLM Orchestration · Voice AI (STT/TTS) · RAG (`pgvector`) · Eval Harnesses · MCP · Prompt-Injection Defense
- **Backend & Data:** TypeScript · Node.js · Express · Python · Django · PostgreSQL (RLS) · Prisma · Redis
- **Frontend & Mobile:** React · Next.js · Astro · Flutter (Android & iOS)
- **Infra & Ops:** Terraform · AWS (VPC, ECS Fargate, RDS, KMS, Secrets Manager) · Docker / Compose · GitHub Actions CI/CD · OpenTelemetry · Langfuse · Cloudflare R2 · Sentry

