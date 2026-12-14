# Kubernetes Investigation Agent

An AI-powered assistant for installing, investigating and troubleshooting Kubernetes clusters, built with Google's agentic tooling and Gemini models.

> **Status:** work in progress, built as a learning project.

## What it uses

- **Antigravity CLI (`agy`)** as the coding agent
- **`agents-cli` and ADK skills** to scaffold, build and evaluate the agent
- **Gemini models on the Gemini Agent Platform (Vertex AI)**, authenticated with Application Default Credentials (ADC)
- **Python** for the investigator itself

## What it does

- Takes Kubernetes logs and events as input
- Parses them, detects known failure patterns (for example CrashLoopBackOff, OOMKilled, ImagePullBackOff) and correlates events
- Produces an analysis with supporting evidence from the logs
- Suggests next checks and fix commands

## Repository layout

```
.
├── README.md
├── requirements.txt
├── k8s_investigator/     # the agent code (models, parser, detectors, agent)
├── samples/              # example input logs and the agent's output
└── docs/                 # setup guides and troubleshooting notes
    ├── 01-gcp-adc-setup.md
    ├── 02-antigravity-cli-windows.md
    ├── 03-agents-cli-skills.md
    ├── 04-security-notes.md
    ├── 05-troubleshooting-log.md
    └── 06-demo-crashloopbackoff.md
```

## Getting started

1. Set up Google Cloud credentials (ADC): see [docs/01-gcp-adc-setup.md](docs/01-gcp-adc-setup.md)
2. Install the Antigravity CLI: see [docs/02-antigravity-cli-windows.md](docs/02-antigravity-cli-windows.md)
3. Install the agent skills: see [docs/03-agents-cli-skills.md](docs/03-agents-cli-skills.md)
4. Run the investigator on a sample log:

```powershell
python -m k8s_investigator.agent samples\crashloop-pod.log
```

(Adjust the command to match how `agent.py` is started.)

## Example

The agent investigated a pod stuck in **CrashLoopBackOff** in a local kind cluster and reported the root cause with evidence:

> The container `api` in pod `crashing-app` exits with code 1 within a second of starting because it cannot
> connect to its database `orders-db:5432` (`connection refused`). Kubernetes is backing off between restarts.
> Suggested fixes: deploy the `orders-db` service, or correct the connection address.

- Step-by-step walkthrough: [docs/06-demo-crashloopbackoff.md](docs/06-demo-crashloopbackoff.md)
- Full analysis with supporting evidence: [samples/crashloop-pod-analysis.md](samples/crashloop-pod-analysis.md)

## What I learned

Building this involved real debugging, all recorded in [docs/05-troubleshooting-log.md](docs/05-troubleshooting-log.md):

- Diagnosing a `404` that came from a retired Gemini model hardcoded in a setup script
- Windows PowerShell 5.1 quirks: UTF-8 without BOM and the `Expect: 100-continue` header
- Setting up Application Default Credentials, quota projects and Vertex AI billing
- Working with a coding agent safely: approval modes, secrets handling, reading skill risk ratings
- Handling model eligibility and rate-limit errors (switching models and regions)

## Safety

Review every command the agent proposes before approving it. Don't give it credentials or access to production clusters, and never commit credentials, tokens or keys to this repository. See [docs/04-security-notes.md](docs/04-security-notes.md).

## Next steps

- [ ] Add a Gemini analysis step on top of the rule-based detectors
- [ ] Add more failure patterns and sample logs
- [ ] Add tests
