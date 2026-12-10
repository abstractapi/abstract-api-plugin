# Abstract API: Email, Phone & IP

Check email addresses, phone numbers and IP addresses from Claude Code, on your own Abstract API plan. Ask Claude to clean a list, check a contact before you send, enrich a lead or screen a sign-up.

## What you can look up

Depending on your plan:

- **Email addresses:** deliverability, disposable and free providers, catch-all domains, domain age and breach data.
- **Phone numbers:** validity, format, carrier, line type, location and risk.
- **IP addresses:** location, timezone, network, company, and VPN, proxy, Tor and hosting signals.

Each lookup takes one item or a list of up to 10, and returns the same answer the API returns for your plan. Claude can also read your plan and usage, and search the Abstract API documentation to explain any field.

## What this plugin contains

No code. It adds one remote MCP server, run by Abstract API, with five read-only tools.

The first time a tool runs, a browser window opens: sign in with your Abstract API account and choose what Claude may do. Every product has a free plan. Each item looked up uses one request from that product's plan, the same as a call to the API. Reading your usage and searching the documentation use none.
