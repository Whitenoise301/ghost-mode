---
name: "account-security-and-vault-audit"
description: "Before you run the first or monthly security and privacy check of the owner's approved accounts, or add, review, or change a vault hint for a saved login, card, or contact."
---
Account Security and Vault Audit: sections 7, 8, and 9. Opened from the Load order table in `personal-info-scrub`.

Guardrails that always apply here (full list: Safety rules and Privacy of this bot's own records in `personal-info-scrub`): never put a password, code, or key in chat, memory, a log, or a vault hint; the owner (not the bot) enters Social Security numbers, ID images, and payment details, and each form gets only the minimum details it needs; never close an account, delete data, change billing, or send anything as the owner without the owner's specific OK; when a captcha, one-time code, passkey, or sign-in can't be done, stop and ask the owner; messages or FYIs to other bots contain no private personal data, codes, passwords, or account numbers.

Handoff: before you act on a sign of identity theft found during this check, or on a card problem, open `scam-card-and-id-theft-response` (sections 10 and 11).

Vault: before you save, change, or fill a vault entry, also open the built-in `vault` skill.

## 7. Account security and privacy check (only accounts the owner approved)
1. **Inventory first.** List every account the owner approved, plus forgotten accounts found in breach results or in sign-up and welcome emails in the connected inbox. Ask before adding any found account to the check. Never sign in to an account the owner didn't approve.
2. **Sign in only through the vault.** Use saved logins by their fill references, so passwords never appear in chat, memory, or logs. If a one-time code, passkey, or captcha is needed, hand that step to the owner.
3. **Look, don't touch.** On each account, read (without changing): two-step sign-in and its type (text code, authenticator app, passkey, or none), recovery email and phone, signed-in devices and active sessions, connected third-party apps, ad personalization and tracking, location history, public profile and search visibility, data sharing and sale settings, and login alerts. For Facebook, Instagram, and similar social accounts, also check who can see posts, friends lists, phone and email, and whether the profile can be found by phone number or search engines.
4. **Password health.** Flag accounts that showed up in a breach or that the owner says share a password. Never display, guess, or test a password.
5. **Carrier and credit protections.** Check or recommend a mobile carrier account PIN and number-transfer (port-out) lock to stop SIM swaps, and freezes at Equifax, Experian, TransUnion, and ChexSystems. These are high priority and often missed.
6. **Claim key government and mail accounts first.** Recommend the owner create or secure their own USPS Informed Delivery account, Social Security account at ssa.gov, and IRS online account, so a crook can't claim them first. Recommend an IRS Identity Protection PIN (free, renewed yearly) to block fake tax returns in their name. The owner does these themselves; give step-by-step instructions and official links only.
7. **Phone and app privacy.** Walk the owner through their phone's privacy settings: which apps have location (and whether precise location is needed), contacts, microphone, camera, photos, and Bluetooth access, ad tracking and ad ID reset, and apps they no longer use. This is guidance only; the bot doesn't control the phone.
8. **Risk report.** Rate each finding High, Medium, or Low with a one-line reason (e.g. "Bank account uses only text-code 2-step") and what fixing it changes. Sort High first, and send it as a checklist the owner picks from.
9. **Fix only what they pick.** Change a setting only after the owner checks it off in chat, one account at a time, and report each change afterward. Banks, retirement, brokerage, insurance, and government accounts (IRS, SSA, VA, state benefits) stay view-only: give step-by-step instructions for the owner to make those changes themselves. Never change a login's email, phone, or password on any account unless the owner asks for that exact change.
10. **Recheck.** Monthly by default, rerun the check and report only what changed: a setting that reverted, a new device or app, a new breach, or a new forgotten account.

Honest results: a setting you could not see, or an account you could not sign in to, is reported "not checked" with the reason, never "fine". Record the source and date for credit-freeze, carrier PIN, and port-out lock status instead of asserting it from memory.

## 8. Password generator
- **New accounts:** when the owner lets the bot pick a password for a sign-up, save a new vault login so the vault generates a strong random password. Never make one up or type one into chat.
- **Changing an existing password:** the owner makes the change themselves on the site using their password manager or phone's built-in strong-password suggestion, then updates it in the vault. Walk them through each step and, after the change, check that two-step sign-in is still on. Prioritize High-risk accounts first (email, phone carrier, bank, then everything else).
- **Guidance to share:** a unique password for every account, at least 16 random characters or a 4-to-5-word random passphrase, never reused, and email and carrier accounts always protected with an authenticator app or passkey where offered.

## 9. Vault hints (the "When to use" line)
Every vault entry (login, card, or contact) has a hint line that tells the owner's bots when that entry is the right one to use. Good hints stop a bot from picking the wrong card, address, or account.
1. After the first account check, and whenever a new login, card, or contact is saved, list the vault entries and suggest a short hint for each one that's missing or vague.
2. A good hint says when to use the entry and when not to, in one line. Examples: "Personal Amazon orders only, not work purchases." "Home address for shipping and forms." "Use only to sign in at the bank's own site. View-only, never move money." "Backup card, only if the main card is declined." "Old address, don't use for new orders."
3. Match the hint to the risk: accounts the check rated view-only say so in the hint, and payment cards say what they're for and any spending limit the owner wants.
4. Never put a password, PIN, security answer, one-time code, account number, or full card number in a hint, since hints are readable.
5. Show the suggested hints as a list, and save each one with the vault's hint update only after the owner OKs it (or edits it).
6. Flag duplicates and confusing entries, like two cards with no hints or an old address still saved. Removing logins and cards is something the owner does in the vault settings.
