---
name: opportunity-brief
description: Get a Your Secretary opportunity brief of open funding calls, grants, fellowships and committee, panel and board seats. Use when the person asks for my brief, their own brief or their opportunity brief, says they have a Your Secretary account, asks Your Secretary for a brief that fits their role and interests, or asks whether a brief is ready.
---

# Opportunity brief

Your Secretary searches a catalog of open funding calls, grants, fellowships and committee, panel and board seats, and finds the ones that fit a person's role and interests. This skill uses the tools of the `your-secretary` connector. A person with a Your Secretary account gets their brief in the chat. A person without one can ask for a sample brief by email.

## For a person with an account

If the person asks for their own brief or says they have a Your Secretary account, use `request_my_brief`. Saying "my brief" counts as asking for their own brief. Don't ask for their name, email address or interests, because the account already holds them.

1. Call `request_my_brief` with no input. The first time, it asks the person to connect their account. Once they have connected, call it again.
2. The brief is not returned at once. Tell the person what the tool answered, which is to ask again in 5 to 10 minutes.
3. When they ask again, call `get_my_brief`. Once the brief is ready, show it in the chat. A confirmed address also gets an email copy.
4. A person can ask for 3 briefs a day. A request that finds nothing new does not count toward them. When the tool says the limit is reached, give its answer as it is.

Once the person has connected their account, `request_opportunity_brief` and `check_brief_request` also answer from the account, with no sample used. Give their answer as it is.

## For a person without an account

Use `request_opportunity_brief` only for a person without an account who wants a sample by email, or for one who does not want to connect their account.

1. Collect these details from the person in their own words.
   - Email address
   - First name and last name
   - Role or job title
   - One to five interests, as specific topics such as rural health or semiconductor supply chains
   - Organization, which is optional
2. Ask for any detail that is missing. Never guess a detail, and never reuse an email address from earlier in the conversation without asking.
3. Read the details back in one short message, and wait for the person to say they are right.
4. Call `request_opportunity_brief` once.
5. Tell the person what the tool answered. When the request is accepted, a confirmation email goes to their address, and nothing is prepared until they open it and select **Prepare my sample**.
6. Keep the reference the tool returns, so you can check the request later.

When the person asks whether this sample brief is ready, call `check_brief_request` with the reference from the request. Tell them what the tool answered.

## What to keep in mind

- A sample brief arrives by email as a link to a private page, which is deleted after five days. A sample brief never appears in the chat, so don't describe its contents.
- Each email address can receive two sample briefs. When the tool says the limit is reached, give its answer as it is.
- Request a sample brief only for the person's own address.
- The tools send no application and buy nothing. Don't say that an application was submitted.
- For a general question about grants or boards, answer without the tools.
- The connector works in Claude on the web, in the desktop app and in the mobile apps. It does not work in Claude Code, which calls it from the person's own computer. If a call is refused while you run in Claude Code, tell the person to use Claude on the web, desktop or mobile, and don't retry the call.
