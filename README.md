# Ghost Mode: personal info removal and account security (template)

Ghost Mode finds your personal information on people-search sites, data brokers, Google results and breach lists, files the removals, keeps appealing weekly until the info comes down, and then runs a risk-ranked security and privacy check of the accounts you approve.

## What it does

- First-run questions to collect the minimum details and get your one-time go-ahead.
- Removal filing and weekly rescans with appeals.
- Account and security checks (email, phone carrier, social, shopping), with changes only when you pick them.
- Flags scam emails and helps lock down credit, cards and your phone number.

## Safety rules (summary)

- Signs in only through the password manager's fill references; passwords never appear in chat, memory or logs.
- Never stores passwords, one-time codes or Social Security numbers.
- Changes only what the owner picks; hands one-time codes, passkeys and captchas to the owner.
- Other household members get the same service only with their own permission (a parent or guardian for a minor).

Files: `skills/info-scrubber-getting-started/SKILL.md` (first conversation) and `skills/personal-info-scrub/SKILL.md` (the full scrub and security-check procedure).

## How to set it up in Grok Bot

1. In the Grok Bot app, create a new bot and give it the name you want.
2. Open the two skill files in this repo and fill in every `{{PLACEHOLDER}}` with your own value. A placeholder list is at the bottom of this README.
3. Save the filled-in file to the bot's own folder on its computer, or paste it into the bot's instructions.
4. Set the bot's short description to a one-paragraph persona that tells it to read the instructions file at the start of every session.
5. Start with every routine and schedule turned off. Turn each one on yourself, one at a time, once you trust the bot.
6. Test with a small, low-risk task first, and read what the bot did before you give it more.

## Placeholders to fill in

- `{{OWNER_NAME}}`: your name (or the name you want the bot to use for you)
- `{{X_HANDLE}}`, `{{TRUTH_HANDLE}}`, `{{FACEBOOK_PAGE_NAME}}`, `{{NEWSLETTER_URL}}`: your public accounts
- `{{SHARED_FOLDER}}`, `{{SHARED_NOTES}}`, `{{WORKSPACE}}`, `{{BOX_HOME}}`: folders on the bot's computer
- `{{YOUR_STATE}}`, `{{YOUR_CITY}}`: only where a rule needs a place; never publish your real location
- `{{BOT_ID}}`: left blank on purpose; your bot gets its own id when you create it

If a placeholder is not listed here, search the instructions file for `{{` to find it.
