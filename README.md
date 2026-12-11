# DIMA MAIL
Frontend preview for https://dvoltty.github.io/dimamail/

## Current status
Responsive Gmail-inspired interface with sample inbox messages, category tabs, folder navigation, search, starring, message reading, compose panel, and mobile sidebar.

This is **not yet a live email service**. The displayed messages are sample data. Compose does not send email and there is no real mailbox, inbound email processing, authentication, or attachment storage yet.

## Production plan
- GitHub Pages: frontend.
- DIMA ONE: central sign-in via OAuth authorization code + PKCE.
- Cloudflare Workers: authenticated mailbox API and inbound email webhook/processing.
- Cloudflare D1: users, mailbox metadata, messages, folders, contacts, delivery state.
- Cloudflare R2: attachments.
- Email provider and a domain you control: branded outbound and inbound email.

The GitHub Pages hostname is not a domain you control for SMTP, so it cannot create addresses like user@dvoltty.github.io. A custom domain is required for branded addresses. Resend can provide a temporary inbound test address on its own resend.app domain, but that is not a branded DIMA MAIL address.