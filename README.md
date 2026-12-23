# Tianay Razakamanana

Odoo and Python engineer, based in Port Louis, Mauritius.

I build ERP systems for francophone clients across the Indian Ocean, and tooling
that lets AI coding agents work inside an ERP without wrecking it.

---

## Selected work

### [checkbox](https://github.com/Razakamanana-Tianay/CheckBox-Odoo)

An agent plugin that makes an AI coding assistant climb an Odoo fit-gap ladder
before it writes any Odoo code:

```
standard → configure → no-code → existing module → code
```

Every answer is grounded in evidence from the project's real Odoo source, for
its exact version, edition and hosting. Decisions are recorded as cards, and
every change is classified by blast radius, with a deterministic guard that
blocks the edit in strict mode when no card approves it.

Ships as a Claude Code plugin, a stdlib-only Python CLI, an MCP server, and rule
adapters for OpenCode, Cursor, Windsurf and Copilot.

### [odoo-stack-template](https://github.com/Razakamanana-Tianay/odoo-stack-template)

A template to run Odoo Community and OCA for many customers: one shared base
image per Odoo version, one small repo per customer. Each customer repo is
generated with its own CI/CD (test, staging, production), backups with a restore
test, rollback, and sizing checks that run before anything starts.

### [raztech-free-apps](https://github.com/Razakamanana-Tianay/raztech-free-apps)

Three free Odoo apps, with branches for Odoo 17 to 20:

- **WhatsApp Click to Chat**: a WhatsApp button on quotations, invoices and
  contacts, and reminders for overdue invoices.
- **Sale Margin Insights**: margin on every quotation line, and the lowest price
  that still reaches your target.
- **PDF Vendor Bill Starter**: supplier PDFs become draft vendor bills.

### On the Odoo Apps store

[WhatsApp Cloud API Inbox](https://apps.odoo.com/apps/modules/19.0/auto_whatsapp_integration) ·
[Margin Discount Approval](https://apps.odoo.com/apps/modules/19.0/sale_profit_guardian) ·
[PDF Vendor Bill Import](https://apps.odoo.com/apps/modules/19.0/smart_ocr_document_parser)

---

## Stack

Odoo 17 to 20 · Python · PostgreSQL · OWL / QWeb / XML · Flask
Factur-X / CII / UBL e-invoicing · WhatsApp Business API · Docker · GitHub Actions · Git · Linux

---

[tianayrazakamanana0@gmail.com](mailto:tianayrazakamanana0@gmail.com)
