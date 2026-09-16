# Simple Chatbot

A simple n8n chatbot workflow using **Google Gemini** with short-term conversation memory.

## Workflow

```text
Chat Message
     ↓
  AI Agent
   ↙    ↘
Gemini  Memory
```

## Features

* 💬 Receives messages through the n8n Chat Trigger
* 🤖 Uses Google Gemini as the AI model
* 🧠 Maintains the last 10 messages using Simple Memory
* 😄 Configured with a humorous personality

## Requirements

* [n8n](https://n8n.io/)
* Google Gemini API credentials
* n8n Chat Trigger

## Setup

1. Import the workflow JSON into n8n.
2. Open **Google Gemini Chat Model**.
3. Configure your Google Gemini API credentials.
4. Save the workflow.
5. Activate the workflow.
6. Open the n8n chat interface and start chatting.

## AI Personality

The AI Agent uses the following system message:

> You are a humorous person.

You can change this in the **AI Agent → Options → System Message** field.

## Memory

The **Simple Memory** node keeps a conversation window of **10 messages**.

To change this, edit:

```text
Context Window Length
```

in the **Simple Memory** node.

## Files

```text
Simple_Chatbot.json
README.md
```

## License

Use and modify this workflow as needed.
