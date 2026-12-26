# QuantumBlack target, requirements map & roadmap

Target roles (re-checked against current QuantumBlack / McKinsey postings):
**Software Engineer / AI Engineer (QuantumBlack Labs)** first;
Data Scientist / Data Engineer as a longer-term alternative requiring
formal statistics/ML depth.

## What QuantumBlack postings ask for

### Software engineer (Labs / AI by McKinsey)
- Degree in CS/maths/physics/engineering **or equivalent practical experience**
- 2-5+ years building production-grade applications (backend, frontend, infra)
- Python, TypeScript/JavaScript, React, Node, SQL; Flask/Django exposure
- LLM frameworks, prompt orchestration, agent frameworks, **MCPs**,
 evaluation frameworks
- Cloud (AWS/GCP/Azure), Docker, Kubernetes, CI/CD
- Automated testing, logging/monitoring, reliability, code review,
 pair programming, Agile collaboration
- Security awareness (OWASP), clean/testable/maintainable code
- Communication: explain complex technical work to non-technical audiences

### Data scientist (additional)
- Strong statistics + ML fundamentals; prototype and evaluate modelswith metrics
- Python data stack (pandas/NumPy/SciPy/scikit-learn), SQL, R a plus
- PySpark/Kedro/Dask/Databricks, cloud data platforms
- GenAI/agentic systems familiarity is a strong plus

## Current evidence (honest)

| Requirement | Evidence today | Gap |
|---|---|---|
| TypeScript/React/Node | Cadence, Expo apps, dashboards | Add production-style web app with tests + CI |
| Python | PiMedia, OmniGotchi, agent tooling, scripts | Need data stack: pandas/NumPy/SQL/statistics projects |
| SQL / data | SQLite in mobile apps + BM25 indexing | Need analytical SQL + ETL/pipeline project |
| LLM/agent/MCP | ContextVM, Symbiont MCP, Traceboard, agent memory | Add eval harness with measured metrics |
| Testing/CI | Vitest/Go/Rust tests; CI added to flagships | Grow coverage; show failing→passing history |
| Docker/cloud/K8s | Local/systemd packaging experience | **Biggest infra gap:** Dockerise a service; deploy one cloud app |
| Security | Android hardening, secret scanning | Keep OWASP/secrets hygiene visible in READMEs |
| Communication | Pitch decks, academic presentations | Write 2-3 technical case studies (problem → design → measured result) |
| Teamwork/code review | Mostly solo so far | Contribute to external OSS; PR reviews count |

## Roadmap checkpoints

1. **Data/statistics foundation:** statistics course projects; pandas/NumPy
 analysis notebooks with reproducible reports (EDA → model → evaluation).
2. **Kedro-style pipeline:** one end-to-end project catalog → has →
 model → evaluation → tests, containerised with Docker.
3. **Cloud deployment:** deploy one small AI/data service (free/study tier)
 with CI, logs, and a public demo link.
4. **Evaluation discipline:** every LLM/agent project ships an eval set and
 reports precision/recall or task-success metrics, not demos only.
5. **OSS teamwork:** regular upstream PRs + reviews on projects like Kedro
 ecosystem tooling; keep contribution links.
6. **Degree path:** CS/maths/engineering degree (QuantumBlack accepts
 equivalent experience, but a degree removes filtering risk).

## Portfolio rule

Flagship repos only on a CV: Cadence, PrixBon/Reelcipe, LinerRS,
Traceboard/ContextVM, Kairos. Everything else is supporting evidence.
Never claim upstream/cloned projects (llama.cpp, NUSspli, upstream Liner,
Riff) as own work, label forks/contributions honestly.
