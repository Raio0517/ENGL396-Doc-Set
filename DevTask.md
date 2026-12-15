# Developer Task Documentation

<br>

## Table of Contents
- [Setup](#setup)
- [Running, Linting, Testing and Building](#running-linting-testing-and-building)
- [Configuring the Gemini Agent](#configuring-the-gemini-agent)
- [Configuring the Photon Agent](#configuring-the-photon-agent)

## Setup
Setup must be complete in order to complete all other sections

1. Install **Node.js 22.13** or later. Use the installer from [nodejs.org](https://nodejs.org/en/download).
2. Validate that you have the correct version of Node.js by running `node --version`. You will need version 22.13 or later.
3. Install **pnpm10** by running `npm install -g pnpm@10`.
4. Validate that you have the correct version of pnpm by running `pnpm --version`. The output should start with `‘10’`.
5. Clone the repository: git clone https://github.com/trafwel/ConnectWork.git connectwork. 
6. Navigate into it with `cd connectwork`.\
***All later commands should be run from the connectwork root directory.***
7. Install dependencies: `pnpm install`\
This installs all the necessary packages: TypeScript, Vite, Vitest, ESLint.
8. Create your .env file: `cp .env.example .env`.\
.env holds your local settings, API keys, and other secrets.\
**<span style="color: red;">Git ignores .env. Never commit or distribute its contents anywhere. </span>**
9. *(Optional)* If you modified the demo files in `/demo`, run `pnpm seed` to rebuild it.



## Running, Linting, Testing and Building
Before you start: Ensure you’ve completed the [Setup](#setup)

### Running in Developer Mode
1. To start the app in developer mode, run pnpm dev.\
    This starts both apps with hot reload:
    - The web application at http://localhost:5173/
    - The API at http://localhost:8787/
2. To run only one app, use a filter:
    - Webapp: `pnpm --filter @connectwork/web dev`
    - Server: `pnpm --filter @connectwork/server dev`


### Running the Linter
1. To run the linter, run `pnpm lint`
    - Use `–-max-warnings 0` if you wish to treat any linter warnings as failures
    - Use `–-fix` to allow ESLint to automatically fix any problems


### Running Tests
1. Run every unit test at once with: `pnpm test`
    - To run a specific test file, pass its path. ex: `pnpm test apps/web/src/lib/csv.test.ts`
    - To rerun tests automatically as you edit, start Vitest in watch mode: `pnpm exec vitest`


### Building the App
1. Build the public version of the app with: `pnpm build`\
This type-checks every package and builds the web app into `apps/web/dist`.
2. Ensure the API is running, by running `pnpm dev` **in another terminal**.
3. Start the preview server with: `pnpm preview:prod`
4. Open the preview on http://localhost:4173/


## Configuring the Gemini Agent
Before you start, ensure that: 
- You’ve completed the Setup
- You have a Google account that can use Google AI Studio

**Only one developer needs to do steps 1-4: Creating API keys and changing billing**

1. Sign into Google AI Studio and create an API key.
2. Copy the key. Treat it like a hidden password
3. Add the key to `.env`. Do so by pasting the key after `GEMINI_API_KEY=<your-key>` with no quotes or spaces.\
**<span style="color: red;">Keep the key on the server. Never commit .env, or paste the key anywhere but in the .env.</span>**
4. The public build will require a paid tier. To switch to a paid plan:
    - In Google AI Studio, activate billing for the key’s project. 
    - In .env, set `GEMINI_TIER=paid`\
	The free tier uses fictional demo data only. Any tier value other than paid is considered a free tier.
5. Once the .env file has been configured, restart the server by running `pnpm dev`.


## Configuring the Photon Agent
Before you start, ensure that: 
- You’ve completed [Configuring the Gemini Agent](#configuring-the-gemini-agent)
- You have an iPhone that can communicate on one of the following apps:
    - iMessage
    - SMS
    - RCS
    - WhatsApp Business
    - Telegram
    - Email


### Creating a Photon Project
1. [Sign up for Photon 2.0 beta](https://forsale.godaddy.com/forsale/photon.co?utm_source=TDFS_DASLNC&utm_medium=parkedpages&utm_campaign=x_corp_tdfs-daslnc_base&traffic_type=TDFS_DASLNC&traffic_id=daslnc&) for free.
2. In the Photon dashboard, create a project and set up a managed line for the communication app you want to support (iMessage, SMS, WhatsApp, etc). This communication line determines which app devices will use to text.
3. Open the dashboard’s Settings and copy the project ID and project secret. The project ID may start with `pho_prj_`.\
**<span style="color: red;">Treat the project secret like a hidden password. </span>**


### Creating a Relay Token
1. Run `openssl rand -hex 32` to create a relay token.\
The relay token is a shared secret that links your server to the user’s browser tab. This token allows browsers to connect and answer texts.
2. Copy the relay token you generated, and add it to your .env file by filling in the associated fields:
`SPECTRUM_PROJECT_ID=<your-project-id>`\
`SPECTRUM_PROJECT_SECRET=<your-secret-key>`\
`RELAY_TOKEN=<your-relay-token>`\
`AGENT_ALLOWED_SENDERS=<allowed-phone-numbers>`

`AGENT_ALLOWED_SENDERS` represents the phone numbers of Apple ID email addresses that may text the agent as a comma-separated list. If you wish to communicate with the Photon agent with your own device, add your phone number or Apple ID email address to the field.

3. Once the .env file has been configured, restart the server by running `pnpm dev`.
