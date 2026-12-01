# Your Secretary for Claude

Ask Claude for a brief of open funding calls, grants, fellowships and committee, panel and board seats that fit your role and interests. Your Secretary prepares the brief and sends it to your email address.

## What it does

- **Request a brief.** Give your name, email address, role and one to five interests. Your Secretary sends one confirmation email to that address.
- **Check a request.** Ask Claude whether the brief you requested is ready.

Nothing is prepared until you open the confirmation email and select **Prepare my sample**. The brief then arrives by email a few minutes later as a link to a private page, which is deleted after five days. Each opportunity shows who can apply and links to its original source. The brief is not shown in the chat, and no account is created.

Each email address can receive two briefs.

## Set it up

1. Add the plugin in Claude.
2. Open the plugin's **Connectors** tab and connect **your-secretary**. The connector needs no sign-in.
3. Ask Claude, for example, "Ask Your Secretary to send me a brief of open funding calls for my role."

The connector answers calls that come from Claude on the web, in the desktop app and in the mobile apps.

## What it contains

- One skill, `opportunity-brief`, which tells Claude which details to collect and when to call the tools.
- One connector at `https://mcp.your-secretary.com/claude`, with two tools named `request_opportunity_brief` and `check_brief_request`.

## Your data

The connector receives the details you give for the brief and nothing else from your conversation. The [privacy policy](https://your-secretary.com/privacy) says how Your Secretary handles them, and the [terms of service](https://your-secretary.com/terms) apply.

## Support

Write to contact@your-secretary.com or use the [contact page](https://your-secretary.com/contact).

## License

The files in this folder are released under the MIT License. See `LICENSE`.
