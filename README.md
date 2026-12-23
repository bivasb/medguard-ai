# MedGuard AI

**Explore how agentic AI can help surface medication-safety questions for qualified clinical review.**

A research and demonstration prototype for medication interaction checks, drug normalization, clinical-context processing, and evidence retrieval with LangGraph, Claude and Model Context Protocol (MCP).

> [!IMPORTANT]
> Educational prototype, not a validated medical device or clinical decision system. Do not use its output to prescribe, change, or discontinue treatment. Use synthetic data only. The presence or absence of adverse-event reports does not establish causation or safety. A qualified clinician must independently verify any real clinical concern.

## 🧭 What you can learn

| Capability | What the prototype demonstrates |
| --- | --- |
| Agent orchestration | Separate drug-name normalization, interaction checks, dosage validation and context assessment into specialized tasks |
| Evidence integration | Explore pharmaceutical information sources, including RxNorm, OpenFDA and DailyMed |
| Clinical context | Represent context alongside medication information in a simulated workflow |
| MCP | Expose drug-information and interaction tools to an agent |
| Observability | Inspect application activity, errors and data-source behavior |

## 🏗️ How it works

```mermaid
flowchart TD
    A[Demo medication list and context] --> B[Web interface and API]
    B --> C[Primary LangGraph agent]
    C --> D[Drug normalization]
    C --> E[Interaction and context subagents]
    D --> M[MCP drug information tools]
    E --> M
    M --> R[External data sources]
    R --> M
    M --> C
    C --> F[Reviewable findings]
    F --> G[Human validation]
```

The diagram shows the logical agent workflow. Data availability and model responses vary; an error or fallback must never be interpreted as an assurance of safety.

## 🚀 Run the local prototype

Install Node.js 20 or a compatible newer version and npm. Use your own model credentials, and review the configuration before starting.

```sh
git clone https://github.com/bivasb/medguard-ai.git
cd medguard-ai
npm install
cp .env.example .env
```

Set your own `CLAUDE_API_KEY` in the local, untracked `.env`. Inspect the example's port and CORS configuration. Start the root application:

```sh
npm run dev
```

Open the URL printed by the server (default port 3000). The root package also offers a separate MCP service:

```sh
npm run mcp:start
```

The separate MCP service defaults to port 3001. The repository also contains additional backend and logging components; inspect their own configurations before running them.

## 🧪 Explore with synthetic data

- Inspect the application with the bundled demonstration scenarios.
- Use the demo interface to explore drug-name normalization and the structure of medication checks.
- Investigate how errors, unavailable sources, and agent output are represented.
- Run the included scenario tests with `npm test`. External services and model calls may require credentials and incur costs.

No clinical accuracy, production readiness, response-time or regulatory compliance claim is made. Review original demonstration documentation as historical prototype material, not medical guidance.

## 🗂️ Repository map

| Path | Purpose |
| --- | --- |
| `src/index.js` | Express API and frontend serving |
| `src/agents/` | Primary agent |
| `src/subagents/` | Specialized tasks |
| `src/mcp/` | Drug-information MCP services |
| `public/` | Browser UI |
| `backend/`, `logger/` | Additional prototype services |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Agent and communication architecture |
| [MCP_SETUP_INSTRUCTIONS.md](MCP_SETUP_INSTRUCTIONS.md) | Historical MCP integration notes |

## 🔒 Privacy and security

Never enter real patient identifiers, clinical records, production credentials or private data. Keep API keys in your own ignored environment file or secret manager. Model calls can transmit input to external providers. Keep the prototype in a local development environment; it has not been assessed for production security or clinical compliance.

## License

[MIT](LICENSE). Third-party datasets, services and components retain their own terms.

[More engineering projects](https://github.com/bivasb)
