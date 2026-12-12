# Developer Conceptual Overview

<br>

## Table of Contents
- [Design Goals](#design-goals)
- [Core Features](#core-features)
- [System Requirements](#core-features)
- [Gemini Pipeline](#gemini-pipeline)
- [Photon 2 Pipepline](#photon-2-pipeline)

## Design Goals
ConnectWork is a personal network map with an AI assistant. The application encompasses the following objectives:

**All data remains local to the user:** All user data is saved locally on their browser’s IndexedDB. There are no accounts, cloud, or server-sided database storage.
The server is only responsible for holding the APIs and sending AI requests. 

**AI writes must be user approved:** AI outputs are never written directly to the local database. All suggestions the AI makes must be approved by the client prior to making that change. 

**The website is fully accessible:** All UI interactions have a keyboard and list-view equivalent. All UI and AI responses are screen-reader accessible, and all elements are clear in contrast.



## Core Features
| Feature      | Function     | File Location(s)     |
|-----------|----------|----------|
| **Network Map**      | Displays user’s connections and edges. Grouped by tags & categories.     | `graph/RingMap.tsx`,<br> `graph/layout.tsx`,<br> `graph/PersonNode.tsx`     |
| **List View**      | An accessible table alternative to the map.      | `components/ListView.tsx`     |
| **Person Details**      | Adds a person, edits details, notes, tags, categories, reminders, and todos.     | `components/QuickAdd.tsx`     |
| **Import Business Card**     | Reads a business card and quickly adds that person to the network map.     | `components/PersonCard.tsx`     |
| **Import CSV Data**      | Reads any provided csv and maps the data to the network map / list view.     | `components/AgentBar.tsx`,<br> `lib/exactMatch.ts`,<br> `lib/networkEdits.ts`     |
| **Agent Queries**      | Answers questions, highlights people on the map, and suggests edits via a Gemini agent.     | `components/AgentBar.tsx`,<br> `lib/exactMatch.ts`,<br> `lib/networkEdits.ts`,<br> `api/ai/classify`,<br> `lib/aiFlows.ts`     |
| **Reminder**      | Flags any upcoming todos and exports calendar files.     | `components/PersonReminders.tsx`,<br> `components/RemindersPanel.tsx`,<br> `components/WeeklyReview.tsx`     |
| **SMS/Texting Queries**     | Lets clients use the ConnectWork agent on mobile devices.     | `apps/server/src/photon`,<br> `lib/relayClient.ts`     |
| **Calendar & Task Arrangement**      | Reads upcoming todos and organizes calendar.     | `lib/googleCalendar.ts`,<br> `lib/meetings.ts`,<br> `api/ai/meeting-brief`     |


## System Requirements
**To develop and run the application locally:**
- OS: macOS, Linux, or Windows WSL 2 are all supported
- Node.js: 22.13+
- pnpm
- Git
- Browser: A current version of Chrome, Edge, Firefox, or Safari
- Free ports: 5173 (web), 8787 (api)

<br>

**To run all AI features, the following additional configurations must be done:**\
(note that none of these are required for running the app locally)

- A Google AI Studio Project must be created
    - A Gemini API key must be provided
        - Free tier works for developement
        - Use paid tier for public deployment
- A Photon 2 Project must be created
    - Requires a secret RELAY_TOKEN

All configuration fields exist in `.env`.\
For more information on how to configure these settings, refer to the [Developer Task Documentation](DevTask.md)

<br>

**To deploy a published version of the application, the following are required:**
- Server: An Ubuntu VM reachable on ports 80 and 443
- Node.js: 22.13+ on the server
- Caddy: Server that builds the web application
- Domain name: Points to the server so Caddy can get an HTTPS certificate


## Gemini Pipeline
All AI features follow the same pathway. The browser holds a compacted summary, the server asks Gemini for a JSON object in a particular format, both sides validate the reply, the code corrects anything the model got wrong, and the user can approve anything that would change their data. 

1. **Browser sends a summary:** `lib/graphSummary.ts` generates a summary of the user’s network map as a compacted pipe-separated line per person\
 `(id | name | ring | tags | company | role | school | …)`

2. **Server speaks with Gemini:** The API keys live in the server’s ‘.env’, so only the server is capable of communicating with Gemini. Every route has instructions in `apps/server/src/prompts.ts`, that state the role, data format, definitions, and output format. 

3. **Gemini returns a JSON object:** The server converts each route to a JSON schema and sends it to Gemini as the required response format. Helper functions in `gemini.ts` parse and validate the reply. If the reply doesn’t match, the helper prompts the AI to retry. A second failure returns a `'bad_ai_response'`. 

4. **Failures/fallbacks:** If the Gemini model times out, is rate-limited, or returns a server error, the call transitions to an available fallback model. Any error that fails on any model (such as a bad request) stops immediately. Each error produces a plain message to the user, such as “the AI is busy”, or “Try again later”. The browser client never throws an error, and all error outputs are invisible to the user. 

5. **Code validates the model’s work:** Before replying, the server drops any person IDs that weren’t in the summary, alongside duplicate people, self-links, nonexistent tags, etc. The browser then validates the reply again.
User approved changes: Read-only answers are shown immediately to the user. Anything that changes their data opens the review sheet, and only accepted items are written through `db/actions.ts`. 



## Photon 2 Pipeline
The Photon 2 pipeline lets users text ConnectWork from their mobile device. Because all the user’s data lives inside the browser, there needs to be communication between the ConnectWork browser tab, the server, and the user’s mobile device.\
The pipeline solves this by making the user's open ConnectWork tab do the work. Photon delivers each text to the server. The server uses Gemini to work out what the text is asking, and passes the request to the open tab. The tab answers from its local data and sends the reply back through the server to the user's phone. 


1. **Photon delivers the text:** Photon 2 connects to the server to a managed iMessaged line. `photon/agent.ts` starts only when Photon credentials are set. 
2. **Only allowed senders receive replies:** The sender of the text message must be listed in `AGENT_ALLOWED_SENDERS`. Phone numbers that are not included in this list receive no reply at all. 
3. **Gemini interprets the text:** `photon/intent.ts’`asks Gemini to sort the text into one of these intents:

| Intent      | Example     |
|-----------|----------|
| `query`  | "Who do I know at Microsoft?"   |
| `add_person`   | "Add John Smith from Stripe" |
| `remind`  | "Remind me to email back John on Friday"   |
| `log_contact`  | "Had a resume review with Chris today"   |
| `digest`  | "What's due this week?"   |
| ...  | ...   |

4. **The server relays the request to the open tab:** The tab keeps a Server-Sent Events connection open to `/api/relay/stream`. The server sends the text and its parsed intent down that connection. If no tab is available, it replies with “Open ConnectWork on your device and I’ll check your network”. Only one tab is connected at a time, and newer tabs replace the older version. 

5. **The tab answers from local data:** `lib/relayClient.ts` handles each intent with the same code the app uses. Answers must match what the user would see on their map. If a name matches more than one person, the tab asks the user to specify which one. 
The server texts the reply back: The tab posts its reply to `/api/relay/reply`, and the server sends it back to the user’s phone. 

**Texts from ConnectWork:** The tab can also initiate a conversation through `/api/relay/notify`. It texts the owner when a follow-up is due or any other related reminders the user has asked for. 

