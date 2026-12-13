# Security notes

## Skill risk ratings

The install output includes automated scores for each skill (from the skills.sh scanners: Gen, Socket and Snyk). In this project the Gen and Socket scanners reported no problems, while Snyk rated some skills Medium, High or Critical.

These are pattern-based scans, not proof of malware. For example, the `deploy` skill was flagged for examples that pass secret values on the command line, and others were flagged because the agent can fetch remote content (a prompt-injection risk). I read the skill's `SKILL.md` to check what it actually instructs. The deploy skill tells the agent to store secrets in Secret Manager by name, to never take a secret value in chat, and to ask for explicit approval before deploying or applying Terraform.

These instructions guide the model but are not technical locks, so human review still matters.

## Practices followed

- **Keep secrets out of prompts and commands.** Create secrets in Secret Manager. Pass only the secret's *name* to deploy flags.
- **Don't use Auto mode for risky work.** `agy` can auto-approve edits and "safe" commands. Use a mode that asks first, especially around deployments.
- **Read every command before approving it**, especially `gcloud`, `terraform` and `agents-cli deploy`.
- **Use a throwaway project** for experiments, with a **budget alert** set in Billing.
- **Least privilege.** Avoid broad roles such as Owner. Grant access on a single secret rather than project-wide.
- **Be careful what the agent reads.** Skills that fetch web pages or clone repos can be fed malicious text. Stop if it proposes something unrelated to the request (deleting resources, changing IAM, sending data out).
- **Shell history.** PowerShell saves typed commands to a history file. Never type a real secret into a command.

## Before committing to GitHub

- Never commit `application_default_credentials.json`, tokens, `.env` files or sign-in codes.
- Replace real project IDs and email addresses with placeholders.
- Blur account details in screenshots.
- If a secret is ever committed, revoke or rotate it immediately. Deleting it in a later commit does not remove it from history.
