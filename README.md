# AI-Assisted Customer Query Triage (n8n + LLM)

An automation that reads incoming customer messages for an online clothing store, uses an LLM to work out what the customer wants, and sends each message down the right path. It sends an instant reply and logs the messages that need follow-up to Google Sheets.

**Tools:** n8n · Webhook (REST API) · Google Gemini (LLM) · Google Sheets

![Workflow](screenshots/workflow.png)

---

## The problem

Small e-commerce stores get the same few questions again and again:

- "Where is my order?"
- "I want to return this."
- "Which size should I get?"

Someone has to read every message, decide what it's about, and reply by hand. That's slow for the customer and repetitive for the team. Returns and unusual questions also get lost in the inbox.

## The process (mapped before building)

| Step | Manual process today | Automated process |
|---|---|---|
| 1 | Message arrives in inbox | Message arrives at a webhook |
| 2 | Person reads it and decides the topic | LLM classifies the intent |
| 3 | Person finds the right answer / link | Matching reply is sent instantly |
| 4 | Returns noted somewhere (or forgotten) | Returns and unclear messages logged to a Google Sheet |

## How it works

```mermaid
flowchart LR
    A[Customer message<br/>via Webhook] --> B[Text Classifier<br/>Google Gemini]
    B -->|order_status| C[Reply: tracking link]
    B -->|sizing| D[Reply: size chart]
    B -->|return| E[Log to Google Sheet] --> F[Reply: return policy]
    B -->|other| G[Log to Google Sheet] --> H[Reply: team will respond]
```

1. **Webhook:** receives a message as JSON (`customer`, `message`) by HTTP POST.
2. **Text Classifier + Gemini:** the LLM reads the message and picks one category: `order_status`, `return`, `sizing`, or `other` (used when there's no clear match).
3. **Routing:** each category has its own branch.
4. **Google Sheets:** returns and "other" messages are added as a row (date, customer, message, category), so a person can follow up.
5. **Respond to Webhook:** the customer gets an instant, personalised reply.

## Test results

| Customer | Message | Classified as | Result |
|---|---|---|---|
| Rahul | "I want to return my jeans, they are too tight" | return | ✅ |
| Priya | "I am 5 feet 4, should I order M or L?" | sizing | ✅ Size-chart reply sent |
| Amit | "The shoes I got are damaged, I want a refund" | return | ✅ Logged + return reply |
| Sara | "Do you ship to Dubai?" | other | ✅ Logged + team reply |

![Reply in terminal](screenshots/replies.png)
![Google Sheet log](screenshots/sheet-log.png)

## Design decisions

- **Category descriptions instead of keywords.** A keyword rule would miss "the shoes are damaged, I want my money back". The LLM understands the meaning.
- **An "other" safety net.** Anything the AI isn't sure about goes to a human instead of getting a wrong automatic answer.
- **Log only what needs action.** Order-status and sizing questions are fully answered by the reply. Only returns and unclear messages go to the sheet, so it works as a to-do list.

## What I'd add next

- Connect a real channel (WhatsApp Business, Instagram DMs, or email) in place of the test webhook
- Pull live order status from the store (Shopify / WooCommerce API) for the tracking reply
- Track volume per category over time to show where customers struggle most
- Measure accuracy on a larger set of real messages and refine the category descriptions

## Run it yourself

1. Install Node.js (v20.19–24) and run `npx n8n`, then open `http://localhost:5678`
2. Import `customer-query-triage.json` (**⋯ → Import from file**)
3. Add your own credentials: a Google Gemini API key and a Google Sheets OAuth connection
4. Create a sheet with the columns `Date | Customer | Message | Category`
5. Click **Execute** and send a test message:

```bash
curl -X POST http://localhost:5678/webhook-test/customer-query \
  -H "Content-Type: application/json" \
  -d '{"customer":"Priya","message":"Should I order M or L?"}'
```

---

**Abhishek Debnath (ADX)** · [LinkedIn](https://www.linkedin.com/in/abhishek-debnath-adx)
