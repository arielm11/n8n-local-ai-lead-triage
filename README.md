# n8n + Local AI Lead Triage (Ollama + ClickUp)

Every message sent through the contact form is read by an AI model running locally with Ollama. It is classified, prioritized and turned into a ClickUp task with a summary and a draft reply, and the team is alerted when something is urgent. **Customer messages never leave the machine**: no data is sent to an external AI provider.

It replaces the routine of someone reading every message in a shared inbox, deciding who should handle it, copying it into the task manager and writing each reply from scratch.

## Demo

▶️ **Demo video:** _coming soon_

![ClickUp task created by the workflow](docs/images/clickup-task.png)

## How it works

1. A customer sends a message through the contact form. The form answers immediately, and the AI works in the background.
2. **Classify Message**: the local model identifies the language and category, answers four yes or no questions about urgency, and writes a neutral one-line summary.
3. **Normalize Result**: code validates the model output and applies the business rules: any urgency signal makes the message High priority.
4. Spam is discarded at this point, before any reply is generated.
5. **Draft Reply**: a second model call writes a draft reply in the customer's language, with the language and first name passed explicitly in the prompt.
6. A ClickUp task is created with the original message, the urgency reasons and the AI draft, waiting for a person to review it.
7. If the message is High priority, the team receives an alert email with a link to the task.

![n8n workflow](docs/images/n8n-workflow.png)

```mermaid
flowchart LR
    Form["Contact form"] --> Classify["Classify Message (Ollama)"]
    Classify --> Normalize["Normalize Result (code)"]
    Normalize --> Spam{"Spam?"}
    Spam -->|"Yes"| Discard["Discard"]
    Spam -->|"No"| Draft["Draft Reply (Ollama)"]
    Draft --> Build["Build Task"]
    Build --> ClickUp["ClickUp task (To Review)"]
    ClickUp --> Urgent{"High priority?"}
    Urgent -->|"Yes"| Alert["Alert email to the team"]
```

## What the AI decides and what the code decides

| Decision | Made by | Why |
|---|---|---|
| Language, category, summary | AI | Requires understanding free text |
| Urgency signals (money at risk, fully blocked, angry customer, large sale) | AI, as yes or no answers | Small models answer specific questions far more reliably than they apply a full policy |
| Final urgency and ClickUp priority | Code | Business rules stay visible, testable and predictable |
| Invalid category or missing data | Code | Falls back to `Needs Review` instead of breaking the flow |
| Sending the reply to the customer | A person | The AI only drafts. Nothing reaches the customer without review |

## Tech stack

| Layer | Technology |
|---|---|
| Workflow automation | n8n (Form Trigger, Information Extractor, Basic LLM Chain, Code, If, ClickUp, Send Email) |
| AI model | Qwen 2.5 7B running locally with Ollama |
| Task management | ClickUp |
| Local email | Mailpit |
| Infrastructure | Docker Compose (n8n and Mailpit), Ollama installed on the host to use the GPU |

## Project structure

```
.
├── docs/images/              Screenshots used in this README
├── n8n/workflows/            Exported n8n workflow
└── docker-compose.yml        n8n and Mailpit
```

## Getting started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Ollama](https://ollama.com)
- A [ClickUp](https://clickup.com) account (the free plan works)

### 1. Download the model

```powershell
ollama pull qwen2.5:7b
```

The workflow was built and tested on a consumer GPU with 6 GB of VRAM. Any similar instruction-following model of 7B to 8B parameters should work: change the model name in the two Ollama Chat Model nodes.

### 2. Start the containers

```powershell
docker compose up -d
```

| Service | URL |
|---|---|
| n8n | http://localhost:5678 |
| Mailpit (local inbox) | http://localhost:8025 |

n8n reaches Ollama on the host at `http://host.docker.internal:11434`. Check the connection with:

```powershell
docker exec triage-n8n wget -qO- http://host.docker.internal:11434/api/tags
```

### 3. Prepare ClickUp

1. Create a Space called `Customer Inbox` with a List called `Incoming Messages`.
2. Set the list statuses to `To Review` (first), `Replied` and `Closed`. New tasks always start in the first status.
3. Generate a personal API token in your ClickUp settings.

### 4. Import the n8n workflow

1. Open n8n, create the owner account and import `n8n/workflows/lead-triage.json`.
2. Create three credentials:
   - **Ollama**: base URL `http://host.docker.internal:11434`.
   - **ClickUp API**: your personal token.
   - **SMTP**: host `mailpit`, port `1025`, SSL/TLS off, any user and password.
3. Assign the credentials to the matching nodes, and select your workspace, space and list in the **Create Task** node.
4. Publish the workflow.

### 5. Try it

Open the production URL shown in the **Contact Form** node and send the messages below.

| Message | Expected result |
|---|---|
| `Hi, we were charged twice for our March invoice. Please fix this as soon as possible.` | Billing, High (money at risk), task and alert |
| `We're opening 3 new offices next month and need 40 monitors and docking stations. Can you send a quote?` | Sales, High (large sales opportunity), task and alert |
| `Olá, meu teclado parou de acender as luzes depois de uma semana de uso. Como faço para resolver?` | Support, Medium, draft reply in Portuguese, no alert |
| `Boost your website traffic 10x with our SEO package! Limited offer, reply now.` | Spam, discarded |

## Design decisions

- **Local model for privacy.** Customer messages often contain personal and commercial data. Running the model with Ollama keeps everything on the company's own machine, which simplifies compliance with LGPD and GDPR.
- **The AI extracts facts, the code applies the rules.** Instead of asking the model "how urgent is this?", it answers four objective questions, and code decides the priority. Every High priority task shows the reason, and the rule can change without touching the prompt.
- **One task per model call.** Classification and reply writing run as two separate calls. With both in a single response, the 7B model sometimes detected the language correctly and still wrote the reply in another one. Passing the detected language explicitly into a dedicated reply prompt fixed it.
- **Never trust raw model output.** Categories are constrained with an enum in the schema and validated again in code. Urgency signals only count when the model returns exactly `true`. When in doubt, the message is not marked as urgent.
- **No promises in drafts.** The reply prompt forbids promising refunds, replacements, technician visits, discounts, prices or deadlines, which are the biggest risks of AI-written customer replies.
- **Human in the loop.** Drafts are stored in the task for review and are never sent to the customer automatically.
- **Spam is filtered before drafting.** No model time is spent writing replies to spam.
- **Predictable output.** Low temperature for classification, slightly higher for replies, and automatic retries for the occasional malformed response.
- **Neutral English summaries.** Task titles follow one language and avoid words like "urgent", so the board stays consistent and the priority field is the single source of urgency.

## Going to production

This repository is a local demo. A production setup would also need a labeled set of real messages to measure classification accuracy before going live, bot protection on the public form, a real SMTP provider, monitoring and an n8n error workflow, and a queue if message volume grows beyond what one GPU handles.

## Author

**Ariel Morais**: .NET developer focused on business process automation.

[LinkedIn](https://www.linkedin.com/in/ariel-morais) · [GitHub](https://github.com/arielm11)
