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

## 5. Setup, deployment and GitHub (second session, Claude Code on Windows)

The second session ran in Claude Code (Anthropic's terminal coding agent) on my Windows 11 PC, on the project folder from step 3. My messages are quoted as I sent them.

1. > I can install both with winget (OpenJS.NodeJS.LTS and Git.Git). Then from here I can run npm install and check that the project builds. Do this

   Claude checked the folder first and found that Node.js and Git weren't installed, so no `npm` or `git` step could run. It installed both with `winget`, ran `npm install` (0 vulnerabilities), `npm run typecheck`, and `wrangler deploy --dry-run`.

   **Fix 1: blocked install scripts.** npm 11 no longer runs package install scripts unless you allow them, and it held back `esbuild` and `workerd`, which Wrangler needs to bundle and run a Worker. Rather than turning scripts on for everything, Claude allowed only those two (`npm install-scripts approve esbuild workerd`, then `npm rebuild`). It did the same for the global `cf` CLI later (`--allow-scripts=workerd`).

2. I ran `npx wrangler login` and `npm run deploy` myself, approving the new `workers.dev` subdomain. Claude then tested the live Worker: the page returned 200, `/api/history` and `/api/reset` worked, and a real Llama 3.3 answer came back from `/api/chat`. It put the live URL into the README.

   Two network problems along the way were checked rather than guessed at. Windows PowerShell 5.1's default TLS settings failed the first HTTPS check, and `curl` succeeded once DNS for the new subdomain had propagated (`Resolve-DnsName` showed Cloudflare's IPv6 addresses). A GitHub clone timed out once on port 443 while `curl https://github.com` returned 200, so Claude treated it as a transient connection drop and retried.

3. > Fetch and execute the appropriate instructions to set me up for Cloudflare from https://developers.cloudflare.com/agent-setup/prompt.md

   Claude read the page, then installed Cloudflare's skills and MCP server plugin for Claude Code. The first attempt failed because the shell's PATH was older than the Git install; Claude refreshed PATH and retried.

   > npm install -g cf

   > signing in through your browser with cf auth login - lets do this

   Claude installed the `cf` CLI, added Cloudflare's recommended rule to my Claude instructions (use `cf` unless a project has a Wrangler config, so this project still uses Wrangler), and ran `cf auth login` (OAuth device flow, which I approved in the browser).

4. > https://github.com/ellenhenry210/cf_ai_cloud_support_agent

   Claude checked the remote before pushing instead of force-pushing. The repo already had GitHub's "Initial commit" with a `.gitignore` template for C programs, which it replaced with the project's own (it keeps out `node_modules` and `.wrangler`). The project went in as a new commit on top of GitHub's, so no history was overwritten. It used my GitHub no-reply email for the commit, set for this repo only.

   **Fix 2: SHA-256 repository.** The first fetch failed with `fatal: mismatched algorithms: client sha1; server sha256`. The GitHub repo had been created in Git's newer SHA-256 object format, and a plain `git init` makes SHA-1. Claude removed the half-made local `.git` and re-initialised with `git init --object-format=sha256`. The fetch, commit and push then worked, and `git ls-remote` confirmed GitHub's `main` matched the local commit.

5. > Fix the reply glitch … open tickets only when the AI is actually unsure, then redeploy and push.

   **Fix 3: false escalations.** On the live site, "How do I secure an S3 bucket?" got a correct answer that ended with a cut-off sentence ("If you're unsure … or need more specific guidance,") and opened a ticket. The model had put `[ESCALATE]` inside a generic sign-off, and the code treated the token as an escalation wherever it appeared. Claude fixed both sides:
   - **Prompt:** escalate only for low confidence, account or billing access, or an active security incident, never for a how-to question that was fully answered; give the reason in a complete sentence; put the token alone on the last line; no generic "contact support" closers.
   - **Code:** a new `parseReply()` counts an escalation only when the token is alone on the final line. A misplaced token is removed along with the unfinished fragment it leaves behind. Error fallbacks set the escalation flag directly instead of relying on the token, and `max_tokens` went from 700 to 1024 so answers aren't cut short.

   It tested `parseReply()` against the exact broken reply plus four other cases, type-checked, redeployed, and re-tested live. The S3 and site-to-site VPN questions now get complete answers with no ticket, and "I pushed my AWS key to a public repo and see unknown EC2 instances" gets urgent rotation steps plus ticket #1.

6. > Add today's work to PROMPTS.md … do this

   This section.
