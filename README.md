# Patrick Simpson — Senior Full-Stack / Product Engineer

I build and improve web applications that help customers and teams get work
done: SaaS products, internal tools, and integrations. I work across TypeScript,
React, Node.js, and PostgreSQL, with a focus on clear user workflows, dependable
APIs, and code that can be maintained as the product grows.

**Employment & ongoing maintenance:** [patricksimpsoon97@gmail.com](mailto:patricksimpsoon97@gmail.com)

## Selected work

The projects below are portfolio work and open-source contributions.

### [ResolveAI](https://github.com/patbyte/resolveai) — support agents review AI drafts alongside customer context

[![ResolveAI support workspace preview](https://raw.githubusercontent.com/patbyte/resolveai/main/docs/assets/product-preview.svg)](https://github.com/patbyte/resolveai#run-locally)

A portfolio support workspace for reviewing conversations, consulting approved
knowledge, and generating editable reply drafts. Every draft is marked for
human review; the current application has no message-sending endpoint.

- **Try the workflow:** deterministic local drafts need no API key. An optional
  OpenAI provider returns structured output with runtime validation and checks
  citations against the ticket's approved knowledge.
- **Inspect the data boundary:** the draft API can read from PostgreSQL using
  forced row-level security and transaction-scoped tenant context. Migrations
  and integration tests cover tenant isolation and connection reuse.
- **Understand the scope:** the inbox uses demo fixtures; production session
  authentication, saved approvals, and document ingestion/retrieval remain
  future work.

[Run locally and follow the demo](https://github.com/patbyte/resolveai#run-locally)
· [Architecture](https://github.com/patbyte/resolveai/blob/main/docs/architecture.md)
· [API contract](https://github.com/patbyte/resolveai/blob/main/docs/api.openapi.yaml)
· [Tests & CI](https://github.com/patbyte/resolveai/actions/workflows/ci.yml)

### [Mailchimp Business Email Validator](https://github.com/patbyte/mailchimp-business-email-validator) — business-email rules for signup forms

A dependency-free JavaScript library for teams that want a configurable
business-email policy while keeping Mailchimp's hosted subscription flow.
It separates email rules, accessible form feedback, and the Mailchimp JSONP
client so each concern can be tested and maintained independently.

The form adapter handles busy states and plain-text errors; the transport uses
unique callbacks, timeouts, and cleanup. Domain filtering is an input policy,
not proof of employment or email ownership.

[Integration example](https://github.com/patbyte/mailchimp-business-email-validator#enhance-a-mailchimp-form)
· [Local policy demo](https://github.com/patbyte/mailchimp-business-email-validator#run-locally)
· [Security model](https://github.com/patbyte/mailchimp-business-email-validator/blob/main/SECURITY.md)

### [cybersemics/em: merged Settings shortcut](https://github.com/cybersemics/em/pull/4676) — improving an established application

Added **Cmd + ,** to open Settings, made the command discoverable in keyboard
help, and added a regression test for keyboard dispatch and modal opening.
The contribution was approved by a maintainer and merged into the existing
TypeScript/React codebase.

## Work with me

I'm interested in senior full-stack and product engineering roles, and in
helping teams maintain SaaS products, internal tools, integrations, and business
web applications over time. I can help with bug fixes, frontend and API changes,
integration troubleshooting, regression tests, and documentation that makes
future changes easier.

For a role or an application that needs ongoing care, email
[patricksimpsoon97@gmail.com](mailto:patricksimpsoon97@gmail.com) with a little
context about the product and what you need.
