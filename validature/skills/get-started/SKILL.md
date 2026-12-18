---
name: get-started
description: Help a new user create a Validature account from their assistant.
---

When the user wants to sign up, ask for their own email address, first name and last name if they have not already provided them. Call `prepare_signup` and give the user the returned link. They open it, verify their email, choose their password and accept the terms on Validature. Never ask for their password, activation link or verification code in chat.

If they already have an account, use the client's Validature connection flow.
