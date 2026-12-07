# Muhhkam MCP server (مُحكَم)

Muhhkam (مُحكَم) is an integrated cloud accounting system with an Arabic interface. Its MCP server connects ChatGPT, Claude and other MCP clients to your Muhhkam account: ask about your numbers, find documents and prepare drafts from the conversation, with your account's permissions.

[العربية](README.ar.md) · [muhhkam.com/en/mcp](https://muhhkam.com/en/mcp)

This repository holds documentation only. The server runs at `app.muhhkam.com`.

## Server

| | |
| --- | --- |
| Server URL | `https://app.muhhkam.com/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, with your Muhhkam account |
| Plan | MCP is available on the Comprehensive plan only: 99 SAR a month, or 990 SAR a year, excluding VAT. |
| Registry name | `com.muhhkam/accounting` |

You need a Muhhkam subscription on the Comprehensive plan and suitable permissions. Muhhkam's own screens, including sign-in and approving the connection, are in Arabic.

## Connect

### ChatGPT (custom MCP server)

1. **Add a custom server.** In the apps or connectors settings, choose to add a custom MCP server.
2. **Enter the connection details.** Type the name "Muhhkam", paste the server link into Server URL, and choose OAuth.
3. **Log in and approve.** Finish adding the connection, then log in to Muhhkam and approve the connection.

### Claude (custom connector)

1. **Open the connector settings.** In Settings, open Connectors, then choose to add a custom connector.
2. **Add Muhhkam.** Type the name "Muhhkam", and paste the server link into the connection URL field.
3. **Complete the connection with your account.** Choose the connection, then log in to Muhhkam and approve the connection.

### Other MCP agents

Any agent that supports remote MCP servers with OAuth sign-in can connect, such as Gemini, Antigravity, Cursor, GitHub Copilot and Windsurf. Add the server link above as a remote (HTTP) server, then log in to Muhhkam and approve the connection. The steps differ from one tool to another; the ones above are for ChatGPT and Claude.

Menu names may differ depending on the tool's version and your plan. If your account is linked to more than one business, specify the business before your first request.

## What you can do

| Task | What it covers | Try |
| --- | --- | --- |
| A clearer picture of your numbers | A financial summary and a comparison between periods, customer and supplier statements, and income statement, balance sheet and debt aging reports. | "Summarize this month's sales, expenses and available cash." |
| Document details, within reach | Search invoices and documents, review items and amounts due, and ask for a PDF copy of supported documents in your business's template. | "Show the overdue invoices and their due dates." |
| From a clear request to a draft | Prepare a draft sales or purchase invoice, quotation or receipt voucher. Review the items and totals before you ask for approval. | "Prepare a draft quotation for this customer, and show it to me." |
| Data that completes the context of your work | Search customers, suppliers, items and accounts. Add or update a customer's or supplier's details, and add an account, as you request and within your permissions. | "Show this customer's statement since the start of the month." |

## Approval stays your decision

1. **Start with the draft.** Name the customer or supplier and the items you need. The draft is prepared inside Muhhkam.
2. **See the details first.** Review the document as it was saved, with its items, its totals and what approval will post.
3. **Confirm your decision.** The document is approved after your explicit consent in the conversation. Changing the draft requires a new preview.

Every request runs with your account, your membership in the business, your permissions and your Muhhkam subscription.

## Tools

As listed by the server on 7 December 2026.

| Area | Tools |
| --- | --- |
| Businesses and reports | `list_organizations`, `get_financial_summary`, `get_report`, `get_party_statement` |
| Documents | `list_documents`, `get_document`, `get_document_pdf`, `list_letter_templates` |
| Search | `search_parties`, `search_accounts`, `search_items`, `search_projects` |
| Sales drafts | `save_quote_draft`, `save_sales_invoice_draft`, `save_customer_receipt_draft`, `save_credit_note_draft`, `save_delivery_note_draft` |
| Purchase drafts | `save_purchase_order_draft`, `save_purchase_invoice_draft`, `save_goods_receipt_draft`, `save_supplier_payment_draft`, `save_debit_note_draft`, `save_cash_expense_draft` |
| Inventory, treasury, journals and letters | `save_inventory_document_draft`, `save_treasury_transfer_draft`, `save_journal_draft`, `save_letter_draft` |
| Customers, suppliers, accounts, items and projects | `save_party`, `save_account`, `save_item`, `save_project` |
| Approval (preview, then your confirmation) | `preview_approval`, `approve_document` |
| Bank reconciliation | `preview_bank_statement_import`, `import_bank_statement`, `preview_bank_auto_match`, `apply_bank_auto_match` |
| Financing and guarantees | `get_financing`, `save_financing_facility`, `save_guarantee`, `save_financing_contract_draft`, `preview_financing_activation`, `activate_financing_contract`, `preview_financing_payment`, `record_financing_payment`, `preview_financing_accruals`, `run_financing_accruals` |
| Tidying up drafts and moved data | `set_document_number`, `delete_draft`, `assign_project`, `allocate_voucher`, `convert_refund_journals` |

## Help

support@muhhkam.com · [muhhkam.com/en/contact](https://muhhkam.com/en/contact)
