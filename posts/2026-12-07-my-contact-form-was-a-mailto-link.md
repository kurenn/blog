---
title: My contact form was a mailto link with extra steps
date: 2026-12-07
summary: I deleted the contact form on my site because, underneath, all it ever did was open your mail app.
---

My personal site, [kurenn.dev](https://github.com/kurenn/kurenn.dev), had a contact form. It looked like a proper one. It validated your input, saved a draft so you wouldn't lose it on reload, prefilled a topic from a `?topic=` query parameter, and showed a "sent" message at the end.

When I restyled the site, the pull request listed what had to keep working. The line for the form read: validation, saved draft, opens your mail app.

That last part is the whole story. There was no backend and no form service. After all that JavaScript, the form handed your text to your own email client, which is exactly what a `mailto:` link does.

So I removed it, the same day. The change is small:

- `contact.html`: 13 lines out, 1 in
- `js/app.js`: 47 lines out
- `css/styles.css`: 4 lines of styles nobody used anymore

The email address in the contact list is now the way in. It's a link with the subject "Hello from kurenn.dev" already filled in, next to the Copy button that was already there. I checked it in a browser at 1440px and 360px. No form, no JavaScript errors, no horizontal scroll.

The "sent" message is the part I like least in hindsight. It told you something had been sent when nothing had left your machine yet. Your mail app was just open with a draft in it. A plain link doesn't promise anything it can't deliver.

The saved draft and the validation weren't bad ideas. They were good answers to a problem this page didn't have, because the real form, the one that actually sends, is your mail client, and it already saves drafts and checks addresses.

When something on your site wraps something else, it's worth asking what's underneath. Sometimes the thing underneath is good enough on its own, and the wrapper is just 60-odd lines you have to look after.

If you want to say hi, the address is on the contact page. It opens your mail app.
