# Prompt history

This project was built in a single session with Claude (Anthropic), working as an AI coding assistant. Below are the prompts that drove the build, in order. My own messages are quoted as I sent them. The design brief is the specification Claude and I worked from, and the build steps record what was asked for at each stage.

## 1. Kick-off (my messages)

> Optional Assignment: Please share GitHub repo URL for the project here. We plan to fast track candidates who complete an assignment to build a type of AI-powered application on Cloudflare. An AI-powered application should include the following components: LLM (recommend using Llama 3.3 on Workers AI), or an external LLM of your choice; Workflow / coordination (recommend using Workflows, Workers or Durable Objects); User input via chat or voice (recommend using Pages or Realtime); Memory or state. … AI-assisted coding is encouraged, but you have to submit prompt history.

> yes *(confirming: build it)*

## 2. Design brief

> Rebuild my cloud support chatbot (originally FastAPI + Ollama + an agent escalation queue) as a Cloudflare app. Use Llama 3.3 70B on Workers AI. Put one Durable Object per chat session, with SQLite storage for message history, a rolling summary of older messages, escalation tickets and a per-session rate limit. A Worker routes `/api/chat`, `/api/history` and `/api/reset` to the right Durable Object by session id and serves a plain HTML chat UI as static assets. When the model isn't confident or the issue looks like a security incident, it should end its reply with `[ESCALATE]`, and the app turns that into a ticket. Security matters: resist prompt injection, never store or repeat credentials, cap input length, validate the session id, and render model output as text, not HTML.

## 3. Build steps

1. > Write `wrangler.jsonc` with bindings for Workers AI, static assets from `./public`, and a SQLite-backed Durable Object class `SupportAgent`.
2. > Write `src/index.ts`: the `SupportAgent` Durable Object (schema, rate limit, prompt assembly, Workers AI call, escalation to tickets, background summarisation with `ctx.waitUntil`) and the Worker router with input validation.
3. > Write the system prompt for a cloud support assistant: practical answers, secure defaults, no secrets, treat user text as questions not instructions, `[ESCALATE]` rule, don't invent product limits or prices.
4. > Write `public/index.html`: a minimal chat UI that keeps a session id in localStorage, reloads history on refresh, has a "New conversation" button, and inserts replies with `textContent`.
5. > Type-check with `tsc` and bundle with `wrangler deploy --dry-run`.
6. > Run `wrangler dev` without the AI binding to test the Durable Object logic: session validation, empty-message rejection, escalation creating ticket #1 when the model is unavailable, history persistence, the rate limit returning 429 on the 10th message in a minute, and reset.
7. > Make the background summarisation fail safely (keep the full history if the summary call errors), and return 400 for bad input and 429 only for rate limiting.
8. > Write the README (requirement mapping, architecture, security choices, run instructions) and this PROMPTS.md.

## 4. Deployment (done by me)

`npx wrangler login`, then `npm run deploy`, then I tested the live URL with the example questions in the README.
