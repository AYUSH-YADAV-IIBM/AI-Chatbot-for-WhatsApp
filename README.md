# AI Chatbot for WhatsApp

An n8n workflow that connects incoming WhatsApp messages from Turbo Notify to an AI Agent powered by Groq, then sends the generated reply back to the sender.

## Workflow

`WhatsApp by Turbo Notify Polling Trigger → AI Agent → Send a text message`

The AI Agent uses:
- **Groq Chat Model** — `openai/gpt-oss-20b`
- **Simple Memory** — conversation history keyed by the sender's phone number

## Import into n8n

1. Download `n8n/whatsapp-ai-agent-workflow.json` from this repository.
2. In n8n, open **Workflows → Import from File** and select the JSON file.
3. Install the Turbo Notify community node if n8n asks for it.
4. Create/select your own credentials for:
   - WhatsApp by Turbo Notify API (polling trigger and send-message node)
   - Groq API (Groq Chat Model)
5. In the WhatsApp send-message node, confirm the `main` number alias matches the number connected in your Turbo Notify account.
6. Test with a text message before publishing/activating the workflow.

## Current scope

This exported workflow handles text messages using the incoming `data.preview` field. It does **not yet process image attachments**. Image support requires a separate media-download and vision-model path.

## Security

- Credentials and account-specific credential IDs are intentionally excluded from the exported workflow.
- Add your own credentials inside n8n after importing.
- Never commit API keys, webhook signing secrets, access tokens, or other private credentials to this public repository.
- Keep the workflow inactive until you have configured and tested your own credentials and WhatsApp number.

## Requirements

- n8n with the LangChain AI Agent and Groq Chat Model nodes available
- Turbo Notify n8n community node
- A Turbo Notify account with a connected WhatsApp number and an API key with the required scopes
- A Groq API key
