# Architecture & Data Flow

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

- Website: collects basic contact details and optional general inquiry.
- n8n: validates and routes data to GHL.
- GoHighLevel: manages contacts, opportunities, calendars, and messaging.
- AI: administrative FAQs only; no medical advice.
- Clinic staff: make all clinical decisions.
