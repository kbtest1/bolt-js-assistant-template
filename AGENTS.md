# Agent instructions

This repository is a Slack Bolt for JavaScript app that runs in Socket Mode. Read `README.md` for setup and `manifest.json` for the Slack app configuration.

## Commands

```sh
npm install        # install dependencies
npm start          # run the app (node app.js)
npm run lint       # Biome check for *.js, agent/, listeners/
npm run lint:fix   # Biome check with formatting and safe fixes
npm run check      # tsc --checkJs on app.js
```

`npm run check` runs `tsc --checkJs` on `app.js` and follows its imports, so every module that `app.js` reaches is type-checked. A new file that nothing imports is not checked.

`.github/workflows/lint.yml` defines both checks on Node.js 18, 20, and 22. It runs on pull requests and on pushes to `main` when GitHub Actions is enabled for the repository; this repository reports no workflow runs, so run both checks locally before you open a pull request.

## Environment variables

`.env.sample` lists every variable. The app loads `.env` through `dotenv/config` in `app.js`.

- `OPENAI_API_KEY` — required. The OpenAI client is created when `agent/llm-caller.js` loads.
- `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN` — required for `npm start`. They are commented out in `.env.sample` because the Slack CLI (`slack run`) supplies them.
- `SLACK_API_URL` — optional. Overrides the Slack API base URL in `app.js`.

Do not commit `.env`.

## Add a listener

Register each new listener in the group's `index.js`:

- Actions: create `listeners/actions/<name>.js`, then call `app.action('<action_id>', handler)` in `listeners/actions/index.js`.
- Events: create `listeners/events/<name>.js`, then call `app.event('<event>', handler)` in `listeners/events/index.js`.
- Assistant: build the `Assistant` in `listeners/assistant/index.js` and add the handler under `listeners/assistant/`.
- Block Kit blocks: put them in `listeners/views/`. That directory has no `index.js`; the listener that posts the message imports the block.

`listeners/index.js` registers the `actions`, `events`, and `assistant` groups in `registerListeners`. Add a new group there.

## Add an LLM tool

1. Create `agent/tools/<name>.js` that exports the function and its OpenAI tool definition, as `agent/tools/dice.js` does with `rollDice` and `rollDiceDefinition`.
2. In `agent/llm-caller.js`, import both, add the definition to `tools` in the `openai.responses.create` call, and handle the tool name in both loops: the streaming loop that shows the task and the loop that runs the call.

## Keep the manifest and the code consistent

- When a listener handles a new event, add that bot event to `settings.event_subscriptions.bot_events` in `manifest.json`.
- When the code calls a new Slack Web API method or event, add the bot scope it needs to `oauth_config.scopes.bot` in `manifest.json`.
- When you change `manifest.json`, say in the pull request that the app must be updated or reinstalled in the Slack workspace for the change to take effect.

## If an instruction here is wrong

If a command in this file fails, or a path it names does not exist, and the working tree is at the commit the instruction was written for, report it.
When your session has the `report_instruction_issue` tool, call it with `instruction_type` `repo_instruction_file`, `source` `AGENTS.md`, and `repo_id` `github.com/kbtest1/bolt-js-assistant-template`; include the file path, the line, the command that failed, and the observed output.
If your session has no such tool, tell the user instead. File one report per wrong instruction. Do not rewrite `AGENTS.md` unless the task asks for it.
