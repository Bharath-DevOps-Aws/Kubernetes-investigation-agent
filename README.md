# k8s-investigation-agent

An AI-powered assistant for installing, investigating and troubleshooting Kubernetes clusters, built with Google's agentic tooling and Gemini models.

## What it uses

- Antigravity CLI (`agy`) as the coding agent
- `agents-cli` and ADK skills to scaffold, build and evaluate the agent
- Gemini models on the Gemini Agent Platform (Vertex AI), authenticated with Application Default Credentials

## What it does

- Helps install and configure Kubernetes clusters
- Investigates cluster problems (failing pods, scheduling, networking, resource issues)
- Suggests fixes and the commands to apply them

## Status

Work in progress, built as a learning project.
