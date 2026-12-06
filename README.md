# AI Agent App Template (Bolt for JavaScript)

This Bolt for JavaScript template demonstrates how to build [AI Apps](https://docs.slack.dev/ai/) in Slack, using models from [OpenAI](https://openai.com).

## App overview

Setting up this app can provide you with an AI agent that enables the following flow:

* Users open the assistant side panel in Slack and see suggested prompts.
* The app calls OpenAI's API when a user selects a prompt or sends a message.
* The app streams in its response, which can be a combination of text and tasks.
* Users provide feedback via buttons.

## Setup

Before getting started, make sure you have a development workspace where you have permissions to install apps. If you don't have one setup, go ahead and [create one](https://slack.com/create).

### Developer Program

Join the [Slack Developer Program](https://api.slack.com/developer-program) for exclusive access to sandbox environments for building and testing your apps, tooling, and resources created to help you build and grow.

## Installation

Add this app to your workspace using either the Slack CLI or other development tooling, then read ahead to configuring LLM responses in the **[Providers](#providers)** section.

<details><summary><strong>  Using Slack CLI </strong></summary>
Install the latest version of the Slack CLI for your operating system:

- [Slack CLI for macOS & Linux](https://docs.slack.dev/tools/slack-cli/guides/installing-the-slack-cli-for-mac-and-linux/)
- [Slack CLI for Windows](https://docs.slack.dev/tools/slack-cli/guides/installing-the-slack-cli-for-windows/)

You'll also need to log in if this is your first time using the Slack CLI.

```sh
slack login
```

#### Initializing the project

Use the `kbtest1` path if you start from this repository; the `slack-samples` path is the upstream template.

```sh
# This repository (fork)
slack create my-bolt-js-assistant --template https://github.com/kbtest1/bolt-js-assistant-template
cd my-bolt-js-assistant
```

```sh
# Upstream template
slack create my-bolt-js-assistant --template slack-samples/bolt-js-assistant-template
cd my-bolt-js-assistant
```

#### Creating the Slack app

Use the following command to add your new Slack app to your development workspace. Choose a "local" app environment for upcoming development:

```sh
slack install
```

After the Slack app has been created you're all set to configure the LLM provider!
</details>

<details><summary><strong>  Using Terminal </strong></summary>

#### Create Your Slack App
1. Open [https://api.slack.com/apps/new](https://api.slack.com/apps/new) and choose "From an app manifest"
2. Choose the workspace you want to install the application to
3. Copy the contents of [manifest.json](./manifest.json) into the text box that says `*Paste your manifest code here*` (within the JSON tab) and click _Next_
4. Review the configuration and click _Create_
5. Click _Install to Workspace_ and _Allow_ on the screen that follows. You'll then be redirected to the App Configuration dashboard.

#### Environment Variables

Before you can run the app with `npm start`, you'll need to store some environment variables.

1. Copy `.env.sample` to `.env`.
2. Open your app's settings page from [this list](https://api.slack.com/apps), click _OAuth & Permissions_ in the left hand menu, then copy the _Bot User OAuth Token_ into your `.env` file under `SLACK_BOT_TOKEN`.

```sh
SLACK_BOT_TOKEN=YOUR_SLACK_BOT_TOKEN
```

3. Click _Basic Information_ from the left hand menu and follow the steps in the _App-Level Tokens_ section to create an app-level token with the `connections:write` scope. Copy that token into your `.env` as `SLACK_APP_TOKEN`.

```sh
SLACK_APP_TOKEN=YOUR_SLACK_APP_TOKEN
```

`SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` are commented out in `.env.sample` because the Slack CLI (`slack run`) supplies them. Uncomment both lines when you start the app with `npm start`.

To use a Slack API base URL other than `https://slack.com/api`, set `SLACK_API_URL` in `.env`.

#### Initializing the project

Use the `kbtest1` path if you start from this repository; the `slack-samples` path is the upstream template.

```sh
# This repository (fork)
git clone https://github.com/kbtest1/bolt-js-assistant-template.git my-bolt-js-assistant
cd my-bolt-js-assistant
```

```sh
# Upstream template
git clone https://github.com/slack-samples/bolt-js-assistant-template.git my-bolt-js-assistant
cd my-bolt-js-assistant
```

#### Install dependencies

```sh
npm install
```
</details>

## Providers

### OpenAI Setup

Unlock the OpenAI models from your OpenAI account dashboard by clicking [create a new secret key](https://platform.openai.com/api-keys), then save your OpenAI key into the `.env` file as `OPENAI_API_KEY` like so:

```zsh
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
```

## Development

### Starting the app

#### Slack CLI

```sh
slack run
```

#### Terminal

```sh
npm start
```

Start talking to the bot! Start a new DM or thread and click the feedback button when it responds.

### Linting and type checking

The `Lint` workflow in `.github/workflows/lint.yml` runs both checks on Node.js 18, 20, and 22 when GitHub Actions is enabled for the repository.

```sh
# Run lint for code formatting and linting
npm run lint

# Apply Biome formatting and safe fixes
npm run lint:fix

# Run the type checker
npm run check
```

## Project Structure

### `manifest.json`

`manifest.json` is a configuration for Slack apps. With a manifest, you can create an app with a pre-defined configuration, or adjust the configuration of an existing app.

### `app.js`

`app.js` is the entry point for the application and the file that `npm start` runs. It reads the environment variables, opens a Socket Mode connection to Slack, and calls `registerListeners(app)` from `listeners/index.js`.

### `/listeners`

Every incoming Slack event, action, or assistant request is routed to a "listener". This directory groups each listener by the Slack Platform feature used, and `listeners/index.js` registers the groups in `registerListeners`.

**`/listeners/actions`**

Handles Block Kit actions. `feedback.js` answers the `feedback` action of the feedback buttons; `index.js` registers each handler with `app.action`.

**`/listeners/assistant`**

Configures the Slack Assistant features, providing a dedicated side panel UI for users to interact with the AI chatbot. This module includes:

- The `assistant_thread_started.js` file, which responds to new app threads with a list of suggested prompts.
- The `assistant_thread_context_changed.js` file, which saves the thread context when the user switches channels.
- The `message.js` file, which responds to user messages sent to app threads or from the **Chat** and **History** tab with an LLM generated response.

**`/listeners/events`**

Handles Slack events. `app_mention.js` answers an `@`-mention with an LLM generated response; `index.js` registers each handler with `app.event`.

**`/listeners/views`**

Holds the Block Kit blocks that listeners attach to messages, such as `feedback_block.js`. This directory has no `index.js`; listeners import the block directly.

### `/agent`

The `llm-caller.js` file calls the OpenAI API with the `gpt-4o-mini` model and streams the generated response into a Slack conversation.

The `tools` directory contains app-specific functions for the LLM to call, with their OpenAI tool definitions. `dice.js` is the example: `rollDice` and `rollDiceDefinition`.
