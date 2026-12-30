# AI-Powered Dental Clinic Management & Appointment Booking

A portfolio project starter kit demonstrating how **n8n** and **GoHighLevel (GHL)** can work together to streamline dental clinic administration.

## Project overview

The system is designed to support:
- Patient inquiry capture through a website form or webhook
- Input validation and contact creation/update in GoHighLevel
- Lead organization using CRM tags and pipeline stages
- Appointment booking, confirmations, reminders, and follow-ups
- AI-assisted administrative FAQs with clinical-safety boundaries

## Technology stack

- **n8n** — workflow automation and API orchestration
- **GoHighLevel** — CRM, contacts, pipeline, calendar, and messaging workflows
- **OpenAI** — optional administrative assistant and inquiry classification
- **HTTP APIs / Webhooks** — system integration
- **HTML / JavaScript** — demo patient inquiry form

## Architecture

```mermaid
flowchart TD
  A[Patient Intake Form] --> B[n8n Webhook]
  B --> C[Validate Details]
  C --> D{Valid?}
  D -- No --> E[Return Validation Error]
  D -- Yes --> F[GoHighLevel Contact Upsert]
  F --> G[CRM Lead Pipeline]
  G --> H[Clinic Team Reviews]
  H --> I[Appointment Calendar]
  I --> J[Confirmation and Reminders]
  J --> K[Post-Appointment Follow-up]
```

## Repository contents

- `n8n_workflows/` — importable n8n workflow templates
- `docs/` — architecture, setup instructions, AI prompt, and test plan
- `assets/` — demo patient intake form
- `README.md` — project overview and setup guide

## Setup

1. Import the workflow JSON from `n8n_workflows/` into your n8n instance.
2. Create a GoHighLevel Private Integration with minimum required permissions.
3. Configure the GHL Location ID and API credential in n8n Credentials.
4. Configure your GHL pipeline, calendar, clinic timezone, and approved messaging provider.
5. Add the n8n webhook URL to the demo form.
6. Run the test plan with fictional records before activating anything.

See the setup guides in `docs/` for details.

## Security and healthcare safeguards

- Never commit API keys, passwords, access tokens, or real patient data.
- Use synthetic records in demos and screenshots.
- Collect only the minimum contact information needed.
- Obtain appropriate consent before sending email, SMS, or WhatsApp messages.
- Do not send protected health information to an AI model unless the clinic has confirmed the necessary legal, contractual, and technical safeguards.
- The AI assistant must not diagnose, prescribe, triage, or make clinical decisions. Clinical questions must be referred to qualified clinic staff.

## Project status

**Starter template prepared; live deployment is not yet verified.** Account-specific credentials, GHL calendar configuration, messaging-provider setup, security controls, and end-to-end testing are required before production use.

## Author

**Abu Talha Bhatti**  
Computer Science Student | AI Automation & Workflow Development

