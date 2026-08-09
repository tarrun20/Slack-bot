# Dugger Slack Bot 🤖

Dugger is a simple Slack bot built using **Node.js** and the **Slack Bolt framework**. It works in Slack using **Socket Mode** and provides a few useful and fun slash commands.

## Features

Dugger currently supports:

* 🏓 **Ping** – Check the bot's response latency.
* 🐱 **Cat Fact** – Get a random cat fact.
* 😂 **Joke** – Get a random joke.
* ❓ **Help** – Display all available commands.

## Commands

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `/dugger-ping`    | Checks the bot's latency     |
| `/dugger-help`    | Shows all available commands |
| `/dugger-catfact` | Returns a random cat fact    |
| `/dugger-joke`    | Returns a random joke        |

## Tech Stack

* **Node.js**
* **JavaScript**
* **Slack Bolt**
* **Slack Socket Mode**
* **Axios**
* **Cat Fact API**
* **Official Joke API**

## Project Structure

```text
dugger/
│
├── index.js
├── package.json
├── package-lock.json
└── .env
```

## Requirements

Before running the bot, make sure you have:

* Node.js installed
* A Slack workspace
* A Slack App created in the Slack API dashboard
* Bot Token
* App-Level Token with Socket Mode enabled

## Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd dugger
```

### 2. Install dependencies

```bash
npm install
```

If Axios is not already installed:

```bash
npm install axios
```

### 3. Create a `.env` file

Create a `.env` file in the root directory:

```env
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_APP_TOKEN=xapp-your-app-token
```

Make sure you don't upload your `.env` file to GitHub.

Add it to `.gitignore`:

```text
.env
node_modules/
```

## Running the Bot

Start the bot using:

```bash
node index.js
```

If everything is configured correctly, you should see:

```text
bot is running!
```

The bot will then be connected to Slack through Socket Mode.

## How It Works

Dugger listens for slash commands sent in Slack.

For example:

```text
User
  │
  │ /dugger-catfact
  ▼
Slack
  │
  ▼
Dugger Bot
  │
  │ Request
  ▼
Cat Fact API
  │
  │ Random fact
  ▼
Dugger Bot
  │
  ▼
Slack Response
```

For `/dugger-ping`, the bot measures the time taken to acknowledge the Slack command and returns the approximate latency.

## Example

### `/dugger-ping`

```text
Pong!
Latency: 42ms
```

### `/dugger-catfact`

```text
Cat Fact:
Cats have five toes on their front paws.
```

### `/dugger-joke`

```text
Why did the developer go broke?

Because he used up all his cache.
```

### `/dugger-help`

```text
Available Commands:
/dugger-ping - Check bot latency
/dugger-catfact - Get a cat fact
/dugger-joke - Get a joke
```

## Future Improvements

Some possible improvements for Dugger:

* Add an AI-powered chat command
* Add ChatGPT/LLM integration
* Add conversation memory
* Add weather information
* Add reminders
* Add team utilities
* Add AI-powered message summarization
* Add a `/dugger-ask` command for answering questions

## License

This project is for educational and development purposes.
