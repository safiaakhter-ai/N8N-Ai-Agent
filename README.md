# n8n AI Gmail Auto-Reply Agent

An AI-powered email automation workflow built with **n8n**, **Gmail**, and **Groq Llama 3.3 70B**.

This workflow checks Gmail for new messages, sends the message to an AI agent, and replies as a professional online Panjabi seller. A chat trigger is also included for testing the agent directly inside n8n.

## Features

- Checks Gmail for new emails every minute
- Uses an AI Agent to generate customer-friendly replies
- Powered by Groq's `llama-3.3-70b-versatile` model
- Sends replies through Gmail
- Includes an n8n chat trigger for manual testing
- Designed for an online Panjabi clothing business

## Workflow

```text
Gmail Trigger
     |
     v
AI Agent <--- Groq Chat Model
     |
     v
Reply to a Message
```

The workflow also includes:

```text
Chat Trigger ---> AI Agent
```

## Nodes Used

| Node | Purpose |
|---|---|
| Gmail Trigger | Checks Gmail for new messages every minute |
| AI Agent | Generates a reply as a professional Panjabi seller |
| Groq Chat Model | Provides the Llama 3.3 70B language model |
| Reply to a Message | Sends the response through Gmail |
| Chat Trigger | Allows manual testing inside n8n |

## Requirements

Before using this workflow, you need:

- An n8n account or self-hosted n8n instance
- A Google account with Gmail access
- Gmail OAuth2 credentials configured in n8n
- A Groq API account and API key
- Access to the `llama-3.3-70b-versatile` model

## Installation

1. Download the workflow JSON file from this repository.
2. Open your n8n dashboard.
3. Go to **Workflows**.
4. Select **Import from File**.
5. Upload the workflow JSON file.
6. Connect your Gmail OAuth2 credentials.
7. Connect your Groq API credentials.
8. Review the AI Agent prompt.
9. Test the workflow.
10. Activate the workflow.

## AI Agent Instruction

The current AI Agent is instructed to act as a professional online Panjabi seller and respond to customers accordingly.

You can customize the prompt inside the **AI Agent** node for your own business, products, language, tone, delivery information, pricing rules, or return policy.

Example:

```text
You are a professional customer support assistant for an online Panjabi store.
Reply politely and clearly. Help customers with product details, size, price,
delivery, payment, exchange, and order-related questions.
```

## Important Configuration

Before publishing or using the workflow in production, update the following:

### Dynamic Email Message ID

The current Gmail reply node uses a fixed message ID. Replace it with an expression that receives the message ID from the Gmail Trigger.

Example:

```text
{{ $json.id }}
```

The exact field may vary depending on the Gmail Trigger output.

### Dynamic AI Reply

The current Gmail reply node contains a fixed reply message. Replace it with the AI Agent output.

A common expression is:

```text
{{ $json.output }}
```

Confirm the correct output field by checking the AI Agent execution data in n8n.

## Security

- Never upload API keys, OAuth secrets, passwords, or access tokens to GitHub.
- Remove or reconnect credentials after importing the workflow.
- Use environment variables for secrets when self-hosting n8n.
- Review the exported JSON before making the repository public.
- Do not publish customer email content or personal information.

## Current Limitation

The current version contains:

- A fixed Gmail message ID
- A fixed email reply body

Because of this, it may reply to the same message with the same text until those fields are changed to dynamic expressions.

## Future Improvements

- Use the incoming email subject and body as AI input
- Generate fully dynamic replies
- Add conversation memory
- Add product information as a knowledge base
- Detect Bangla and English automatically
- Add order-status lookup
- Add human approval before sending
- Ignore spam, newsletters, and automated emails
- Add error handling and execution logs

## Testing

1. Send a test email to the connected Gmail account.
2. Wait for the Gmail Trigger to detect it.
3. Open the workflow execution.
4. Check the Gmail Trigger output.
5. Check the AI Agent response.
6. Confirm that the Gmail node replies to the correct thread.

You can also test the agent using the **When chat message received** node.

## Repository Files

```text
.
├── README.md
└── my workflow for ai agent.json
```

## Built With

- [n8n](https://n8n.io/)
- [Gmail](https://mail.google.com/)
- [Groq](https://groq.com/)
- Llama 3.3 70B

## License

You may use and modify this workflow for personal, educational, or business purposes.

## Author

Created as an n8n AI automation project for an online Panjabi store.
