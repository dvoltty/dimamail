# DIMA MAIL

Public website: https://dvoltty.github.io/dimamail/

## Hosting

The public interface is hosted on GitHub Pages. GitHub Pages serves the static frontend; it does not run the mailbox API, authenticate users, or handle SMTP/IMAP/inbound email.

## Current application status

The current website is a Gmail-inspired frontend preview. It includes sample messages and client-side interactions. It does **not** currently provide real account registration, sign-in, mailbox provisioning, inbound delivery, outbound sending, or persistent server-side mail storage. Sample messages must never be represented as real mail.

## What is required to make it a real email service

1. **Identity:** connect DIMA ONE or another identity provider using OAuth 2.0 Authorization Code with PKCE. The backend must validate tokens and enforce user-level mailbox access.
2. **Mailbox API:** deploy authenticated API endpoints (for example, Cloudflare Workers) for mailbox creation, message listing, reading, composing, drafts, folders, contacts, and account settings.
3. **Database:** provision Cloudflare D1 tables for users, addresses, messages, folders, drafts, and delivery events.
4. **Inbound email:** configure an email provider's inbound route/webhook and verify signatures before accepting messages. Store message bodies and metadata safely.
5. **Outbound email:** configure a provider with verified sender domain, SPF, DKIM, and DMARC; queue and record delivery results.
6. **Attachments:** use private object storage such as Cloudflare R2, with authorization checks and upload limits.
7. **Domain:** a domain controlled by DIMA is required for branded addresses such as name@your-domain. The GitHub Pages hostname is not an owned mail domain and cannot be used as a normal SMTP mailbox domain.
8. **Security and operations:** add rate limits, abuse controls, password/session policies, account recovery, data deletion/export, logging, backups, and privacy disclosures before public signup.

## Deployment notes

Changes committed to the repository's configured GitHub Pages publishing branch are published by GitHub Pages. A successful GitHub commit confirms the source update, not that the Pages build has completed or that the live URL has refreshed. Verify the Pages deployment status and then test the public URL.

## Honest feature status

| Feature | Status |
|---|---|
| Responsive mail-style interface | Available |
| Sample inbox and category tabs | Available (demo data) |
| Search and starring sample messages | Available (browser only) |
| Real sign-up/sign-in | Not connected |
| Generate a deliverable email address | Not connected |
| Receive real emails | Not connected |
| Send real emails | Not connected |
| Server-side mailbox storage | Not connected |
| Attachments and account recovery | Not connected |
