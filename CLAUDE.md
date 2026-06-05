# CLAUDE.md — Training 3

A chat interface for the Laerdal How-to Guide AI agent.

## What this project is
A single-page chat UI that connects to the Laerdal How-to Guide Azure Functions endpoint. Users paste their API key once per session (key never stored in the file) and can ask questions about Laerdal equipment.

## Endpoint
- **URL:** `https://d-ais-ne-func-howtoguide.azurewebsites.net/api/agents/how-to-guide-agent/run`
- **Method:** POST, `Content-Type: text/plain`, auth via `x-functions-key` header
- **Response:** plain text, ~8 second response time
- **Source docs:** https://api.laerdal.design/guide/

## Guidelines
Follows parent Lifeguard guidelines fully — 8px grid, colour tokens, Lato/Noto Sans, WCAG 2.2 AA.

## Security note
The API key must never be hardcoded in the HTML. It is entered by the user at runtime and kept in memory only.

## What's here
- **`index.html`** — the chat interface
