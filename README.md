# Your Secretary for Claude

Ask Claude for a brief of open funding calls, grants, fellowships and committee, panel and board seats that fit your role and interests. Without an account the brief arrives by email. With a Your Secretary account it is shown in the chat.

## Without an account

- **Request a brief.** Give your name, email address, role and one to five interests. Your Secretary sends one confirmation email to that address.
- **Check a request.** Ask Claude whether the brief you requested is ready.

Nothing is prepared until you open the confirmation email and select **Prepare my sample**. The brief then arrives by email a few minutes later as a link to a private page, which is deleted after five days. Each opportunity shows who can apply and links to its original source. The brief is not shown in the chat, and no account is created.

Each email address can receive two sample briefs. After that, if you already have an account, ask Claude for your own brief and choose Connect when it offers it. If you don't have one, create an account at https://your-secretary.com first.

## With an account

If you have a single-user account on https://your-secretary.com, ask Claude for your brief. The first time, Claude asks you to connect. You sign in on the Your Secretary page and select Allow, and Claude carries on. Your brief is matched to the interests saved in your account. It is not shown at once, so ask Claude again in 5 to 10 minutes and it shows the brief in the chat. A confirmed address also gets an email copy. It lists open funding calls and committee, panel and board seats, as in these examples.

- https://your-secretary.com/example-brief-board-candidate
- https://your-secretary.com/example-brief-startup-founder

You can ask for up to three briefs in any 24 hours, and a request that finds nothing new does not count toward them. Accounts shared by several people cannot connect.

You can disconnect at any time from your account page under Connected apps.

## Set it up

1. Add the plugin in Claude.
2. Open the plugin's **Connectors** tab and connect **your-secretary**. A brief by email needs no sign-in, and Claude asks you to sign in only when you request the brief for your account.
3. Ask Claude, for example, "Ask Your Secretary to send me a brief of open funding calls for my role." With an account, ask "Get my opportunity brief from Your Secretary."

The connector answers calls that come from Claude on the web, in the desktop app and in the mobile apps. It does not work in Claude Code, because Claude Code calls the connector from your own computer and the connector accepts calls from Anthropic's servers only.

## What it contains

- One skill, `opportunity-brief`, which tells Claude which details to collect and when to call the tools.
- One connector at `https://mcp.your-secretary.com/claude`, with the tools `request_opportunity_brief` and `check_brief_request`, and for connected accounts `request_my_brief` and `get_my_brief`.

## Your data

For a brief by email, the connector receives the details you give and nothing else from your conversation. For a connected account, it receives the connection you approved and reads the interests saved in your account. The [privacy policy](https://your-secretary.com/privacy) says how Your Secretary handles them, and the [terms of service](https://your-secretary.com/terms) apply.

## Support

Write to contact@your-secretary.com or use the [contact page](https://your-secretary.com/contact).

## License

The files in this folder are released under the MIT License. See `LICENSE`.
