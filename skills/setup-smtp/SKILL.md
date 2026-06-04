---
name: set up smtp settings
description: Use when adding email sending capability to a project. Covers Brevo SMTP for test/prod, Gmail for local dev, required env variable names, and NestJS Mailer module configuration.
---

Use Brevo for test env and prod env. Use Gmail for local development.

## Required env variables

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=your-mailbox@domain.com
SMTP_PASS=your-app-password
MAIL_TO=your-mailbox@domain.com
```

## Optional but recommended

```
MAIL_FROM="No-reply <no-reply@domain.com>"
CORS_ORIGIN=https://domain.com
```

`SMTP_USER` and `SMTP_PASS` should be taken from GitHub Secrets. All other env variables go in the `.env` file for local development and production.

## Brevo credentials

| Setting     | Value                        |
|-------------|------------------------------|
| SMTP server | smtp-relay.brevo.com         |
| Port        | 587                          |
| Login       | a793f7001@smtp-brevo.com     |
| Password    | q1CLzA9sxXWhVa3B             |

Sender name and sender email must be configured per project in Brevo dashboard.
