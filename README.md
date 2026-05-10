# Zaptilo WhatsApp for Zoho Books

> Send WhatsApp Business messages from Zoho Books — invoice delivery, payment reminders, payment receipts, statement of accounts. Free extension for Zoho Marketplace; pay-as-you-go INR pricing via Zaptilo.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zaptilo](https://img.shields.io/badge/powered_by-Zaptilo.ai-d97706)](https://zaptilo.ai)
[![Zoho Marketplace](https://img.shields.io/badge/Zoho-Marketplace-c8202f)](https://marketplace.zoho.com/)

## What it does

| Feature | Where |
|---|---|
| **Send WhatsApp** button | On Customer / Invoice / Estimate / Sales Order / Recurring Invoice records |
| **Conversation history** widget | On Customer and Invoice detail pages |
| **Settings** widget | One-time API token setup |
| **Dashboard** widget | 30-day stats: sent / delivered / failed |
| **Custom Deluge functions** | `sendWhatsAppMessage` and `sendWhatsAppTemplate` callable from any Zoho Books workflow |

## Use cases

- Click "Send WhatsApp" on an invoice → customer gets PDF + amount + due date instantly
- Workflow: invoice created → auto-WhatsApp delivery
- Workflow: payment received → auto WhatsApp receipt
- Daily Deluge job: query overdue invoices → WhatsApp reminders at 7 / 15 / 30 days
- Estimate / quote follow-up after 24 hours via scheduled Deluge function

## Install

### From Zoho Marketplace (recommended)

1. Visit [Zoho Marketplace](https://marketplace.zoho.com/) → search "Zaptilo WhatsApp for Books"
2. Click Install → choose your Zoho Books org
3. Open the Settings widget → paste your Zaptilo API token (free signup at [web.zaptilo.ai](https://web.zaptilo.ai))

### Manual install (developer)

```bash
git clone https://github.com/zaptilo/zaptilo-zoho-books-whatsapp.git
cd zaptilo-zoho-books-whatsapp
npm install -g zoho-extension-toolkit
zet validate
zet pack
# Upload the resulting zip via your Zoho Marketplace partner dashboard
```

## Use Deluge functions in workflows

Two custom functions are available in any Zoho Books workflow rule or scheduled function:

- **`sendWhatsAppMessage(phone, message)`** — free-form text inside the 24-hour window
- **`sendWhatsAppTemplate(phone, template_name, language, body_values)`** — approved template (e.g. `invoice_sent`, `payment_received`, `overdue_reminder`)

Drop them into a workflow on **Invoice Created**, **Payment Received**, **Invoice Overdue**, or **Estimate Sent** to send WhatsApp automatically.

## Pricing

The extension is **free**. You pay Zaptilo for the WhatsApp messages you send (from ₹0.04/msg at volume, INR billing with GST invoice).

## Sister extensions

Same pattern, different Zoho apps:

- [Zoho CRM](https://github.com/zaptilo/zaptilo-zoho-crm-whatsapp)
- [Zoho Invoice](https://github.com/zaptilo/zaptilo-zoho-invoice-whatsapp)
- [Zoho Desk](https://github.com/zaptilo/zaptilo-zoho-desk-whatsapp)
- [Zoho Recruit](https://github.com/zaptilo/zaptilo-zoho-recruit-whatsapp)
- [Zoho People](https://github.com/zaptilo/zaptilo-zoho-people-whatsapp)

## Support

- Plugin docs: <https://zaptilo.ai/whatsapp-integration-zoho-invoice>
- Zaptilo signup: <https://web.zaptilo.ai>
- Email: connect@zaptilo.ai
- Issues: open one on this GitHub repo

## License

MIT — see [LICENSE](./LICENSE).
