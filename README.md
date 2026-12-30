# Ghost Mode (v3)

Disappear from people-search sites, data brokers, and scammers' call lists. Ghost Mode files your removals and keeps appealing every week until your info comes down, then locks down your accounts, credit, cards, and phone number, flags scam emails, and only changes what you pick.

**One-click import in Grok Bot:** [Add Ghost Mode](https://x.ai/bot/IAw3HwUh5oQ3YaXRk8xZD)

Maintained by `@whitenoise301` under the MIT License.

## What is included

This repository contains the clean, zero-personal-data v3 template files for Ghost Mode: four modular skills with a guided first-run onboarding flow. No personal memories, accounts, or pre-enabled routines are bundled; Ghost Mode creates your weekly and monthly routines during guided setup once you give the go-ahead.

| Skill | File | What it handles |
|---|---|---|
| Guided setup | `skills/info-scrubber-getting-started/SKILL.md` | First conversation: asks 6 short questions one at a time, explains why each detail is needed, gets your one-time go-ahead, runs the initial scrub and checks, and sets up your recurring routines. |
| Personal info scrub | `skills/personal-info-scrub/SKILL.md` | People-search sites, data brokers, Google removal tools, breach checks, weekly rescans, persistent weekly appeals for refusing sites, and monthly site-list refreshes. |
| Account security and vault audit | `skills/account-security-and-vault-audit/SKILL.md` | Risk-ranked security and privacy checks across approved accounts (email, phone carrier, social, shopping, finance view-only) and clean Vault hints. |
| Scam, card, and ID theft response | `skills/scam-card-and-id-theft-response/SKILL.md` | Scam and phishing email checks, card fraud alerts, breach response, and step-by-step identity theft recovery (credit freezes, fraud alerts, and reporting). |

## Safety and privacy rules

- **You pick every change:** Ghost Mode never changes an account setting, password, email, or phone number unless you approve that exact change.
- **No passwords or secrets in chat:** Logins stay in your Vault; Ghost Mode never asks you to type passwords, Social Security numbers, ID photos, or payment details in chat.
- **Human-in-the-loop security steps:** One-time codes, passkeys, and captchas are handed to you, and "I certify I am this person" forms must be certified by that person.
- **Strict identity matching:** Never mixes in other people who share your name.
- **Household consent:** Other family members are covered only with their own permission (or a parent/guardian's permission for a minor).
- **No paid removals:** Never pays for removals or submits sensitive IDs to data brokers.

## Quick start

### Option 1: Import the Grok Bot template (fastest)

1. Open [Ghost Mode on Grok Bot](https://x.ai/bot/IAw3HwUh5oQ3YaXRk8xZD) and add the bot.
2. Start a chat. Ghost Mode automatically runs `info-scrubber-getting-started` and walks you through 6 quick setup questions one at a time.
3. Review the first report and pick which account security changes (if any) you want made.

### Option 2: Install the skills manually

1. Create a new bot in Grok Bot and set its description to the Ghost Mode summary above.
2. Add the four `SKILL.md` files from `skills/` as bot skills (keeping each folder name as the skill slug).
3. Start your first conversation by running `info-scrubber-getting-started`.
4. Let Ghost Mode set up your weekly rescan/appeals routine and monthly site-list refresh routine after you approve the first run.

## License

Released under the [MIT License](LICENSE).
