---
name: opportunity-brief
description: Request a Your Secretary opportunity brief by email, or check on one. Use when the person asks Your Secretary for a brief of open funding calls, grants, fellowships or committee, panel and board seats that fit their role and interests, or asks whether a brief they requested is ready.
---

# Opportunity brief

Your Secretary searches a catalog of open funding calls, grants, fellowships and committee, panel and board seats, and finds the ones that fit a person's role and interests. The results arrive by email as a brief. This skill uses the two tools of the `your-secretary` connector.

## Request a brief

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

## Check a request

When the person asks whether the brief is ready, call `check_brief_request` with the reference from the request. Tell them what the tool answered.

## What to keep in mind

- The brief arrives by email as a link to a private page, which is deleted after five days. It never appears in the chat, so don't describe its contents.
- Each email address can receive two briefs. When the tool says the limit is reached, give its answer as it is.
- Request a brief only for the person's own address.
- The tools send no application and buy nothing. Don't say that an application was submitted.
- For a general question about grants or boards, answer without the tools.
