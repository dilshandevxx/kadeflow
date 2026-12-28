# KadeFlow — AI sales assistant for WhatsApp

**Planned project · Design and implementation roadmap**

This repository contains the product specification. The examples are hypothetical and there is no runnable application yet.

[View the portfolio project](https://heydilshan.me/projects/kadeflow)

![A red telephone cord forms a speech bubble around a parcel on a turquoise background.](https://cdn.sanity.io/images/p8xc6qyp/production/7cc54dc5ceede0ed43c4861e008f191e9914f760-1586x992.webp)

## A sale in three messages

A customer in Galle wants to know whether a black T-shirt is available in medium. The shop normally answers from a spreadsheet, checks a courier rate card, then copies the customer's details into another system. KadeFlow would keep the quote, confirmation and staff handover in the same WhatsApp thread.

**Example with fictional catalog data**

| Speaker | Message |
| --- | --- |
| Customer | Me black T-shirt eka medium thiyenawada? |
| Shop | Yes, we have medium in black for LKR 2,490. Which town should we deliver to? |
| Customer | Galle. Can I pay on delivery? |
| Shop | Yes. One black medium T-shirt is LKR 2,490 and delivery is LKR 350. Your total is LKR 2,840. Would you like me to place that order? |

At this point the shopper has a quote. Only an explicit confirmation can create an order. If the last shirt sells in the meantime, the shop should offer alternatives and ask the customer to choose again.

## What the first shop gets

- **Owner** — Import a CSV containing SKUs, variants, prices and quantities. Set delivery zones and cash-on-delivery rules. Review sales and unanswered questions.
- **Sales assistant** — See the original question, suggested reply and source records. Take over a conversation, edit the order draft and return control when ready.
- **Shopper** — Ask about products in Sinhala, Tamil, English or Singlish. Review an itemized quote and choose whether to proceed or speak to a person.

Start with one clothing shop, one WhatsApp number and a narrow catalog. Voice transcription, courier booking and outbound campaigns can wait until the team can trust the quotes.

## How a message becomes an order

```mermaid
flowchart LR
  W[WhatsApp] --> H[FastAPI webhook]
  H --> Q[Work queue]
  Q --> I[Intent and variant matching]
  I --> C[Store catalog and shipping rules]
  C --> D[Draft quote]
  D --> R[Customer confirmation]
  R --> O[Order and stock transaction]
  I --> S[Staff inbox]
```

The webhook verifies the provider signature and resolves the store from its configured receiving number. PostgreSQL records the inbound message once per store and provider ID. A queue worker uses the conversation language and product context to request structured fields from the model. A deterministic service checks the SKU, delivery zone, available quantity and price. The model cannot write stock records, issue discounts or confirm an order.

### Proposed interfaces

| Interface | Responsibility |
| --- | --- |
| `POST /webhooks/whatsapp` | Verify, deduplicate and enqueue an inbound event. |
| `POST /catalog/imports` | Preview row errors before a merchant accepts a catalog update. |
| `POST /quotes/{id}/confirm` | Check the shopper, expiry and quote version, then reserve stock and create one order. |
| `POST /threads/{id}/claim` | Give a staff member control and suspend automated responses. |

Use Next.js for the inbox, FastAPI for the application boundary, PostgreSQL for durable state and Redis for short-lived queue work. Store a quote snapshot with its currency, catalog version and expiry. Recheck handover state immediately before sending a reply. Keep customer addresses out of model input and application logs.

## How the business could work

Test a monthly subscription per store with an included conversation allowance and transparent messaging costs. Offer assisted catalog import as an optional setup service. Track the cost of model requests, messaging and support time per shop before choosing a price.

## Acceptance tests

| Scenario | Required behavior |
| --- | --- |
| Two variants match a question | Ask which variant the shopper wants. |
| The address has no matching delivery zone | Ask a person to quote delivery. |
| A confirmed message arrives twice | Return the existing order and deduct stock once. |
| A staff member claims the thread while a reply is queued | Suppress the automated response. |
| Two shops use identical SKU codes | Each quote uses only the receiving shop's catalog. |

## Build order

1. Create synthetic catalog and courier fixtures. Test quote arithmetic with no messaging or AI dependency.
2. Add a message simulator, a store-scoped inbox and takeover controls. Replay mixed-language enquiries and ambiguous sizes.
3. Connect a test WhatsApp number and the language model. Review proposed responses with a seller before enabling automatic replies.
4. Pilot with one consenting shop. Compare response time, quote errors, handovers and completed orders against the shop's previous workflow.

**First issue** — Write a test proving that two confirmations of the example quote return the same order ID and leave the stock ledger with one deduction.

## Start development

```sh
git clone https://github.com/dilshandevxx/kadeflow.git
cd kadeflow
git switch -c feature/catalog-quotes
```

Use synthetic fixtures for the first tests. Keep credentials and customer data out of Git. Add setup instructions and test commands when the first working module lands.
