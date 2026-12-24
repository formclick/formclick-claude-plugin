# Formclick for Claude

Add working forms to websites, create shareable forms, and review submissions with [Formclick](https://www.formclick.io), from Claude.

You need a Formclick account. There is a free plan. You sign in through your browser, and there is no API key.

## What it adds

| Skill | Use it for |
|---|---|
| `/formclick:add-website-form` | Add a contact or signup form to your site, or connect an HTML form that has no backend |
| `/formclick:create-form` | Create a classic, chat or video form and get its link |
| `/formclick:review-submissions` | Search and summarise the answers you received |

Claude also uses these when your request matches, for example:

- "Add a contact form to this site and email me the submissions."
- "Create an event registration form with name, email and ticket type."
- "Summarise this week's answers to my Pricing enquiry form."

## What it runs, sends and fetches

- It connects to one service, the Formclick MCP server at `https://mcp.formclick.io/mcp`. That server works with your Formclick account.
- Sign-in happens at `app.formclick.io`. You choose read-only or full access.
- What you ask for, such as form names, questions and settings, is sent to Formclick. Forms and submissions you ask about are returned to Claude.
- It has no scripts, hooks or background programs, and it collects no other data.
- The website skill edits files in your project when you ask for a form.

Remove access at any time in Formclick under **Settings → API & MCP**.

## Limits

The MCP server is in beta. It cannot delete forms or submissions, and it cannot change the questions in an existing form.

## Links

[Documentation](https://docs.formclick.io/mcp) · [Privacy](https://www.formclick.io/privacy) · [Terms](https://www.formclick.io/terms) · [Support](https://www.formclick.io/contact)

## License

MIT
