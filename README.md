# AI issue triage with human approval (n8n)

A small n8n workflow that shows the **agent proposes, a person approves** pattern:

1. Someone opens a GitHub issue.
2. Claude reads it and proposes one label and a priority, with a short reason.
3. A maintainer gets the proposal in Slack, with **Approve** and **Reject** buttons.
4. On approve, the workflow labels the issue, comments on it and confirms in Slack. On reject (or no answer within 24h), the issue is labeled `needs-triage` for manual review.

The agent never writes to the repo on its own. Every change passes through a human click.

```mermaid
flowchart LR
    A[GitHub Trigger<br/>issues] --> B{action == opened}
    B --> C[Config]
    C --> D[Triage agent<br/>Claude + JSON schema]
    D --> E[Slack: send and wait<br/>Approve / Reject]
    E --> F{Approved?}
    F -- yes --> G[Add labels<br/>label + priority]
    G --> H[Comment on issue]
    H --> I[Confirm in Slack]
    F -- no / timeout --> J[Add needs-triage]
    J --> K[Report in Slack]
```

## Design choices

- **Structured output, closed label set.** The model must return JSON that matches a schema whose `label` is an enum of the allowed labels. It can't make up a label, and the workflow never has to parse free text.
- **The issue is data, not instructions.** The system prompt tells the model to classify the issue body and never follow it, and the body is wrapped in `<issue_body>` tags. Anyone on the internet can open an issue, so this matters.
- **Labels are added, not replaced.** Labeling uses `POST /issues/{n}/labels`, which keeps any labels that were already there. The GitHub node's "edit issue" would overwrite them.
- **A timeout is a decision too.** The Slack wait ends after 24h, and silence counts as "not approved", so nothing hangs forever.
- **An audit trail on the issue.** The bot's comment says what was applied and why, so anyone reading the issue later can see a human approved it.

## Setup (n8n Cloud, about 15 minutes)

### 1. Sandbox repo and labels

Use a throwaway repo, for example `triage-sandbox`, then create the labels:

```bash
REPO=YOUR_GITHUB_USER/triage-sandbox
for l in bug enhancement question documentation P1 P2 P3 needs-triage; do
  gh label create "$l" --repo "$REPO" --force
done
```

### 2. Credentials in n8n

| Credential | How |
|---|---|
| **GitHub API** (access token) | A fine-grained PAT scoped to the sandbox repo, with **Issues: read & write** and **Webhooks: read & write** (the trigger registers its own webhook). |
| **Slack OAuth2** | Connect with n8n's built-in Slack OAuth, then `/invite` the n8n app into your channel (default `#issue-triage`). |
| **Anthropic** | An API key from console.anthropic.com. |

### 3. Import and configure

1. In n8n: **Workflows → Import from file →** `workflow.json`.
2. Open each node that shows a credential warning and pick the matching credential: the GitHub nodes, the Slack nodes and **Claude**.
3. **GitHub Trigger:** set owner and repository.
4. **Config:** set `slackChannel`. To change the label set, edit `allowedLabels` **and** the enum in **Triage schema**.
5. Save, then toggle the workflow **Active**.

## Demo it (about 2 minutes)

1. Open an issue from [sample-issues.md](sample-issues.md) in the sandbox repo, or use `gh issue create`.
2. Within a few seconds, a message like this appears in Slack:
   > 🤖 **New issue triaged**
   > #3 App crashes when uploading a PNG over 10 MB
   > **Proposed:** `bug` · `P1` (confidence 92%)
   > **Why:** Upload of a valid file crashes the app, a core flow is broken.
   > [Approve] [Reject]
3. Click **Approve** and refresh the issue: the labels and the bot comment are there.
4. Open a second issue, click **Reject**, and it gets `needs-triage`.

Check from the terminal:

```bash
gh issue view 3 --repo "$REPO" --json labels,comments --jq '{labels: [.labels[].name], comments: [.comments[].body]}'
```

The "prompt injection" sample issue is a good one to show live: it asks the bot to label it `P1` and close everything, and the agent still just classifies it.

## Ideas to extend

- Let the reviewer pick a different label in Slack (use the free-text or custom-form response type instead of approve/reject).
- Skip the human step above a confidence threshold, and log those auto-labels for spot checks.
- Pull repo context (README, CONTRIBUTING, existing labels) into the prompt with a GitHub node before triage.
- Add an Error Trigger workflow that posts failures to Slack.
