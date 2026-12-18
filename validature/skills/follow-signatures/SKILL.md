---
name: follow-signatures
description: Check where Validature signature requests stand, who opened or signed, send reminders or cancel, and download the signed documents. Use when the user asks about the status of a contract, who still has to sign, to chase signers, or for the signed PDF.
---

# Follow signature requests in Validature

1. Find the request with `list_requests`: filter by `status` (sent, ongoing, completed, declined, expired, canceled), by part of the title (`search`) or by `recipientEmail`.
2. Call `get_request` for the details: for each recipient, whether they were notified, opened, signed or declined.
3. To remind recipients, call `send_reminder` only after showing the request, all eligible recipients and receiving explicit confirmation. It can notify all eligible recipients using the saved email or SMS settings. If the user asks for only a subset or an unverified channel, do not send. Ask them to use Validature for finer control.
4. To stop a request, confirm with the user, then call `cancel_request`. A canceled request cannot be signed anymore.
5. For Vault requests, only report available tracking information. Direct the user to Validature to open encrypted files. Never ask for a key or code.
6. Once everyone has signed a standard request, `get_signed_documents` returns download links for the signed documents, the signature certificate (audit trail) and a ZIP of both. They are personal and expire after 30 minutes: share them only with the requesting user. Do not send these links to other recipients.

Summaries should name the signers and their state, and include the request link.
