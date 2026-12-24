# Formclick Backend for Claude

Give the HTML forms on your website a working backend, from Claude. [Formclick](https://www.formclick.io/html-forms) saves each submission and emails it to you. You keep your own form and design, and write no server code.

You need a Formclick account. There is a free plan. You sign in through your browser, and there is no API key.

## What it adds

| Skill | Use it for |
|---|---|
| `/formclick-backend:connect-form` | Connect a form in your project, or add a new one |
| `/formclick-backend:update-form-settings` | Change notification emails, the redirect, the success message or webhooks |
| `/formclick-backend:check-submissions` | See what arrived, or find out why a submission is missing |

Claude also uses these when your request matches, for example:

- "My contact form does nothing when I submit it. Make it work."
- "Send booking requests to studio@example.com and redirect people to /thanks."
- "Did my waitlist form get any submissions today?"

## Which Formclick plugin do I need?

Use this one if you only want a backend for forms on your own website. Use **Formclick** if you also want to create shareable, chat and video forms. Both use the same connection, so you don't need both.

## What Claude can do in your account

With full access, the Formclick server's tools can:

- **Create and publish:** `create_form` makes a form and publishes it at a public link, unless you ask for a draft. `create_html_form` makes a form backend that accepts submissions from your website.
- **Change:** `update_form` can rename a form, publish it or take it offline, and change who gets notification emails, the redirect address and the success message.
- **Send data out:** `add_webhook` makes Formclick send every new submission of a form, including personal data in the answers, to the web address you give. Notification emails go to the addresses you set.
- **Remove:** `remove_webhook` deletes a webhook, so submissions stop going to that address.

The other tools only read: your account name and email, plan and usage, forms and their settings, embed code and submissions. No tool can delete forms or submissions, make payments or change who has access to your account. With read-only access, Claude cannot create, change, send or remove anything.

## What it runs, sends and fetches

- It connects to one service, the Formclick MCP server at `https://mcp.formclick.io/mcp`. That server works with your whole Formclick account, including other form types.
- Sign-in happens at `app.formclick.io`. You choose read-only or full access. Connecting a form needs full access.
- What you ask for, such as form names, fields and settings, is sent to Formclick. Forms and submissions you ask about are returned to Claude.
- If you agree to a test submission, it is sent to the form's own endpoint at `https://api.formclick.io/submit`, as a visitor's would be. It is saved in Formclick and may send a notification email.
- If you add a webhook, Formclick sends each new submission to the address you give.
- It has no scripts, hooks or background programs, and it collects no other data.
- The connect skill edits files in your project when you ask for a form.

Remove access at any time in Formclick under **Settings → API & MCP**. Your forms keep working.

## Limits

The MCP server is in beta. It cannot delete forms or submissions. File uploads, captcha and automatic replies depend on your plan and are set up in the Formclick dashboard.

## Links

[Documentation](https://docs.formclick.io/mcp) · [Privacy](https://www.formclick.io/privacy) · [Terms](https://www.formclick.io/terms) · [Support](https://www.formclick.io/contact)

## License

MIT
