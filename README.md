# Konstantin Uvarov

**Cloud Engineer** · Azure · Kubernetes · Automation & AI for IT Operations

Cloud engineer with a background in IT operations. I design and ship internal platforms on Azure and Kubernetes that automate operational work, give teams clear visibility into cloud spend, and bring AI into IT workflows with guardrails enforced in code.

### Core skills

| Area | Technologies |
|---|---|
| Cloud | Azure (AKS, Entra ID, Key Vault, Cost Management, Virtual Desktop), AWS Cost Explorer |
| Containers & IaC | Kubernetes, Helm, Docker, Bicep |
| CI/CD | Azure Pipelines, Git, workload identity federation |
| Languages | Python (FastAPI, SQLAlchemy), TypeScript (Node.js, Next.js), PowerShell |
| Data | PostgreSQL |
| Automation & AI | n8n, Microsoft Graph, Teams bots, LLM agents (Claude API) |
| FinOps | Cost reconciliation, reservation and utilization analysis, rightsizing |

### Selected work

- **Helpdesk AI agent**: *TypeScript, Teams, Claude API, AKS, PostgreSQL*\
  Designed and shipped a set of agents for IT support. One captures how tickets were resolved and turns them into a reusable solutions library, one takes employees' requests in Teams and asks their manager, and a worker carries out simple access changes after people have approved them. Administrators can set it up by chatting with it. Secrets are scrubbed before the model sees any text; kill switch and append-only audit log. In production.
- **Cloud cost analytics**: *Python, FastAPI, Azure Cost Management, AWS Cost Explorer, PostgreSQL*\
  Rebuilt cost reporting into six views that reconcile with the provider's billing, with month-over-month anomaly detection, reservation savings, streamed utilization scans and stored month history.
- **Incident assistant**: *Python, Kubernetes, Azure CLI*\
  Turns a production alert into a root-cause report through an allow-listed, read-only diagnostic scan; the safety guard is enforced by the test suite.
- **Identity automation**: *PowerShell, Microsoft Graph, Entra ID, n8n*\
  Stale-account detection with a reviewer workflow, and account provisioning workflows built on n8n.

### Career path

IT Operations → Infrastructure → Automation → **Cloud Engineering** (2025 to today)

### Projects

Current work, milestones and progress: **[uvarovk.github.io](https://uvarovk.github.io)**

### Contact

[LinkedIn](https://www.linkedin.com/in/konstantinuvarov/)
