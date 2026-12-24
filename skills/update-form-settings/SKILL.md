---
description: Change what happens after someone submits a website form connected to Formclick, including notification emails, the thank-you redirect, the success message, webhooks, or pausing the form.
---

# Update a form's settings

1. Find the form with `list_forms` and type `html_form`. If several match, ask which one.
2. Read its current settings with `get_form`.
3. Say what will change, from the old value to the new one. Wait for a yes before pausing a form, replacing notification addresses or removing a webhook.
4. Make the change:
   - Name, notification emails, redirect, success message or pausing: `update_form`, passing only the settings that change. The email list is replaced as a whole, so include the addresses to keep.
   - Webhooks: `add_webhook` or `remove_webhook`. The URL must be a public https address the user gave.
5. Confirm the result with `get_form`.

A pause stops the live form from accepting submissions. Webhooks need a paid plan. If Formclick refuses a change because of the plan, say so plainly.
