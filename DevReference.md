# Developer Reference Documentation

<br>

## Table of Contents
- [Environment Variables](#environment-variables)
- [Troubleshooting](#Troubleshooting)
- [Glossary](#Glossary)

## Environment Variables
| Variable      | Default Value     | Description     |
|-----------|----------|----------|
| `PORT`      | `8787`     | Port the API listens to.     |
| `ALLOWED_ORIGIN`      | http://localhost:5173     | The web origin that’s allowed to call the API from a browser.     |
| `GEMINI_API_KEY`      | *(none)*     | Gemini API key from Google AI Studio. The API key is secret. An API key must be configured for AI features to be functional.      |
| `GEMINI_MODEL`      | `gemini-3.8-flash`     | The main model for all AI requests.     |
| `GEMINI_FALLBACK_MODELS`      | `gemini-3.6-flash,gemini-3.5-flash-lite`      | Backup models for when the main model is rate limited, unresponsive, or too slow.      |
| `GEMINI_TIER`      | `free`     | `free`: Fictional data is used when the free tier is used.<br> `paid`: Used once billing is active.     |
| `DEMO_CACHE`      | `off`     | `off`: records only fictional data. <br> `record`: saves each AI reply to `demo/demo-cache-.json`.<br> `replay`: answers identical requests from that file without calling Gemini.      |
| `SPECTRUM_PROJECT_ID`      | *(none)*     | Photon project ID.     |
| `SPECTRUM_PROJECT_SECRET`      | *(none)*     | Photon project secret.     |
| `RELAY_TOKEN`      | *(none)*     | Shared secret token linking the server to the browser tab that answers texts.      |
| `AGENT_ALLOWED_SENDERS`      | *(none)*     | Comma separated phone numbers or Apple ID emails that may text the agent.     |


## Troubleshooting
| Problem      | Solution     |
|-----------|----------|
| Tests or tools fail right after cloning.      | Install [Node.js]((https://nodejs.org/en/download)) version 22.13 or later.     |
| `npm install` fails with Unsupported URL Type “workspace”.      | Use `pnpm install`.     |
| AI features say *"The AI is not set up yet"* in the application.      | Add the Gemini API key in the `.env` file at the field `GEMINI_API_KEY`, restart, and validate that `/api/health` shows `"aiConfigured": true`.     |
| `/api/health` shows `"aiConfigured": false`.      | Check that the `GEMINI_API_KEY` has a valid key with no quotes in the `.env` file.     |
| AI routes return `503 no_api_key`.      | Check that the `GEMINI_API_KEY` has a valid key with no quotes in the `.env` file.     |
| 404 Not Found at http://localhost:8787.      | Open http://localhost:8787/api/health  instead.     |
| Changes to my .env file have no effect.      | Stop `pnpm dev` and run it again.      |
| I’m frequently getting errors saying `"The agent is busy"`.      | The primary Gemini model is rate limited. Wait a few minutes, then try again.      |
| The texting agent doesn’t start.      | Set the fields for `SPECTRUM_PROJECT_ID`, `SPECTRUM_PROJECT_SECRET`, `RELAY_TOKEN` in your `.env` file. The log should show *"Texting agent on Photon…"* when the texting agent is active.      |
| The texting agent is active, but I’m not receiving any replies.      | Add your phone number or Apple ID email address to the `AGENT_ALLOWED_SENDERS` field.     |


## Glossary

**Actions**\
The primary module that writes to the database. 

**AI Routes**\
A POST /api/ai/* server endpoint that asks Gemini for a response. 

**Caddy**\
The web server used in production. It serves the built web app, provides HTTPS, and forwards /api routes to the API server.

**Demo Cache**\
Records AI replies. 

**Dexie**\
The library ConnectWork uses to work with IndexedDB.

**Gemini**\
Google’s AI model family, used for every AI feature.

**Guardrail**\
Code that checks the model’s reply before it’s used. It removes invalid person values, duplicate fields, etc.

**IndexedDB**\
The browser’s built-in database, where all user data is stored.

**Intent**\
What Gemini decides a text message means. Is defined by the AgentIntent schema.

**Photon 2.0**\
The messaging service that connects the server to an iMessage line for the texting agent.

**Zod Schema**\
A definition of a data shape that’s checked at runtime. Schemas are used for all AI requests/responses. 

