# Validature for Claude

Prepare a signature request, find out who still needs to sign, and follow up from the same conversation. Each recipient opens the invitation and signs in [Validature](https://validature.com/en/). Claude never signs for anyone.

## Connect your workspace

Install the plugin, choose Validature, and sign in on validature.app. Review the requested access and select the workspace you intend to use. You need a Validature plan with integrations enabled, such as Standard or Business Pro. In Claude Code, use `/mcp` to connect. No API key is required. If you need a new account, ask Claude for a signup link and finish registration on Validature.

## Try it

- “Which templates can I use, and what roles does the NDA require?”
- “Draft a request from our NDA template for George Demo. Do not send it.”
- “Who has opened the agreement? Show me the people who still need to sign.”
- “Remind the eligible recipients after I confirm the list.”
- “Retrieve the signed PDF and signature certificate for my completed agreement.”

Review the document title, recipients and signing order before confirming a send. Review the affected recipients before confirming a reminder or cancellation. A reminder follows the saved delivery settings and can use email, SMS or both. Cancellation stops further signing.

## Files and encrypted requests

For a local PDF, Word or RTF file, use a client that can read the selected file and run the upload command with your permission. Otherwise, prepare the draft in Validature and ask Claude to find it. Review automatic field placement before sending. Standard download links are private and expire after 30 minutes. Vault status is available to authorized users. Open encrypted documents in Validature with the required key.

## Data and permissions

The plugin includes three skills and one remote MCP server at `https://validature.app/api/v1/mcp`. It uses OAuth to read requests and contacts and to prepare or update requests. The server receives relevant tool inputs such as a search term, contact details, a request identifier or a selected file. Requested actions can send notifications to recipients. Account registration uses a separate link. The plugin includes no background service or install scripts. Keep passwords, verification codes and encryption keys out of the conversation.

[Setup and integrations](https://validature.com/en/integrations/#mcp) · [Privacy policy](https://validature.com/en/privacy/) · [Terms](https://validature.com/en/terms/) · [Support](https://validature.com/en/contact/)
