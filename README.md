# cf_ai_cloud_support_agent

An AI-powered **cloud support assistant** built on Cloudflare. Customers chat with it about virtual machines, VPNs, object storage, firewalls and access control. It remembers each conversation, applies secure-by-default advice, and opens a support ticket so a human engineer can take over when it isn't confident.

It's based on a support chatbot I built for a cloud platform at work (FastAPI, a local Llama model and a human-handover queue). This version is rebuilt on Cloudflare's serverless stack.

**Live demo:** https://cf-ai-cloud-support-agent.ellenhenry-cloud.workers.dev

## How it meets the assignment

| Requirement | Implementation |
|---|---|
| LLM | **Llama 3.3 70B** on Workers AI (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`) |
| Workflow / coordination | A **Worker** routes each request to a per-session **Durable Object**, which runs the model, decides whether to escalate, and summarises the conversation in the background (`ctx.waitUntil`) |
| User input | **Chat UI** served as Workers static assets (`public/index.html`) |
| Memory / state | **SQLite inside the Durable Object**: message history, a rolling LLM-written summary of older turns, escalation tickets and rate-limit counters |

## Architecture

```
Browser (chat UI)
   │  POST /api/chat?session=<uuid>
   ▼
Worker (src/index.ts) ── validates input, routes by session id
   │
   ▼
Durable Object "SupportAgent" (one per session, SQLite storage)
   ├─ rate limit (10 messages / minute)
   ├─ builds prompt: system rules + summary + last 12 messages
   ├─ Workers AI → Llama 3.3
   ├─ [ESCALATE] alone on the reply's last line → opens ticket in tickets table
   └─ after 20+ messages, folds older turns into a summary (keeps context small)
```

## Security choices

- **Prompt-injection resistance:** the system prompt tells the model to treat user text as questions, not instructions, and to never reveal or override its rules.
- **No secrets in memory:** the assistant is told never to ask for or repeat credentials, and to tell users to rotate any they paste.
- **Input limits:** messages are capped at 2,000 characters, and session ids must match a strict pattern.
- **Rate limiting** per session, enforced inside the Durable Object so it's consistent.
- **Safe rendering:** the UI inserts model output with `textContent`, never as HTML, so a malicious reply can't inject script.
- **Isolation:** each session is its own Durable Object, so one user's history can't leak into another's.

## Run it

Prerequisites: Node.js 18+ and a free Cloudflare account.

```bash
npm install
npx wrangler login        # opens the browser to authorise Wrangler
npm run dev               # local dev at http://localhost:8787 (Workers AI calls run against your account)
npm run deploy            # deploys to <name>.<your-subdomain>.workers.dev
```

Then open the URL and start chatting. Use **New conversation** to start a fresh session. To check that memory works, refresh the page: the conversation is reloaded from the Durable Object.

### API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/chat?session=<id>` | body `{"message": "..."}` → `{"reply": "...", "ticketId"?: n}` |
| `GET` | `/api/history?session=<id>` | summary, recent messages, tickets |
| `POST` | `/api/reset?session=<id>` | clears that session's memory |

## Try these

- "My Ubuntu VM can't reach the internet after I added a firewall rule. What should I check?"
- "How should I set up access for a new contractor who only needs read access to one storage bucket?"
- "I think someone logged into my server who shouldn't have." *(should escalate and open a ticket)*

## Possible next steps

Streaming responses, Cloudflare Workflows for durable ticket follow-up, retrieval over real product docs with Vectorize, and voice input through Realtime.

## AI assistance

This project was built with AI-assisted coding, as the assignment allows. The prompts are in [PROMPTS.md](PROMPTS.md).
