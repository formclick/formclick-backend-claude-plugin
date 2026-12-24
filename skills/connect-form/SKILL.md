---
description: Connect the HTML forms in a website or app to a Formclick form backend, or add a new contact, signup, booking or waitlist form that saves and emails its submissions. Use when a form does nothing on submit or needs a backend without server code.
---

# Connect a form to Formclick

1. **Find the forms.** Look for forms in the project, how each one submits now, its fields, and the framework and styling in use. If a form already posts somewhere that works, ask before replacing it. If there is no form, build one that matches the site.
2. **Confirm what is unclear.** With several forms, confirm which to connect. Notifications go to the account's email unless the user gives another address.
3. **Reuse or create.** Call `list_forms` with type `html_form`. Reuse a form that is clearly for the same purpose. Otherwise call `create_html_form` with a clear name and the form's real fields. If the tools are missing, ask the user to connect Formclick with full access.
4. **Get the code.** Call `get_embed_code` with the same fields. Use the returned endpoint and access key exactly, and never make them up.
5. **Edit the form, not its design.** Keep the layout, classes, labels and field order.
   - Give every input a unique `name`. Leave out fields that should not be stored.
   - Static HTML: set `action` to the endpoint and `method="POST"`, and add the hidden `access_key` input.
   - React, Vue, Svelte and similar: send JSON with `fetch`. Disable the button while sending. Show success only when the reply has `success: true`; otherwise show its message and keep what the visitor typed.
   - Add a honeypot: a visually hidden checkbox named `botcheck` with `tabindex="-1"` and `autocomplete="off"`. Leave it unchecked.
6. **Check it.** Run the project's type check or build. Offer to send one test submission, and wait for a yes because it creates a real entry and may send an email. Then confirm that it arrived with `list_submissions`.
7. **Report.** List the files changed, the Formclick form used and where notifications go.

## Good to know

- The access key is public by design. It can submit to its form but cannot read submissions.
- Never ask for passwords or full card numbers in these forms.
- If the site has a Content Security Policy, allow the endpoint in `form-action` for normal posts or `connect-src` for `fetch`.
- File uploads, captcha, automatic replies and domain limits depend on the plan and are set up in the Formclick dashboard. Check before promising them.
