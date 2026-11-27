# WhatsApp Automation for Multi-Branch Veterinary Pharmacy

Production-grade WhatsApp chatbot built for a veterinary pharmacy chain with 4 branches, automating customer inquiries, inventory checks, order placement, and appointment booking.

## Problem

The pharmacy's 4 branches (CEDIS, Lirios, Ometepec, Centro) handled all customer communication manually over WhatsApp — inventory questions, pricing, and appointment scheduling. This created slow response times, inconsistent information across branches, and a heavy operational load on staff.

## Solution

I designed and built an AI-powered WhatsApp agent using n8n, combining a conditional routing layer with an AI Agent (LLM + memory + tools) to handle open-ended conversations rather than rigid decision trees. The system:

- Automatically identifies the correct branch from the conversation
- Looks up real-time inventory and pricing
- Books, updates, and cancels appointments directly in Google Calendar
- Sends automated appointment reminders
- Escalates to staff when a query falls outside its scope

## Architecture

- **Workflow engine:** n8n, self-hosted on Railway with a PostgreSQL backend (migrated from n8n Cloud for cost and control)
- **Messaging:** Meta WhatsApp Business API (webhook-based)
- **AI layer:** LLM-driven AI Agent node with conversation memory and multiple tools (Google Calendar, Google Sheets, HTTP requests to the WhatsApp API)
- **Scheduling:** Google Calendar API — one calendar per branch
- **Inventory (current):** Google Sheets, one per branch
- **Inventory (in progress):** Direct connection to each branch's local MySQL database (SICAR POS system) via Cloudflare Tunnel, removing the need for manual sheet syncing

See `workflow.json` for the exported n8n workflow.

## Results

| Metric | Value |
|---|---|
| Average response time | 8 seconds |
| Inquiries resolved fully automatically | 65% |
| Pricing information accuracy | 98% |
| Inventory information accuracy | 95% |
| Correct branch identification | 99% |
| Orders logged correctly | 97% |
| System uptime | 99% |
| Technical error rate | 2% |
| Customer satisfaction | 4.5/5 |
| Reduction in manual service time | 80% |

## Stack

`n8n` · `Railway` · `PostgreSQL` · `Meta WhatsApp Business API` · `Google Calendar API` · `Google Sheets API` · `MySQL` · `Cloudflare Tunnel`

## Status

Live pilot running in production across all 4 branches. Currently migrating the inventory layer from Google Sheets to direct MySQL access for real-time accuracy.

---

*Built as a freelance automation project. Workflow JSON included for reference; API credentials and client-identifying data have been removed.*
