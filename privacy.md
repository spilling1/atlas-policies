# Atlas — Privacy Policy

**Effective date: July 31, 2026**

Atlas is an AI workout coach. This policy explains what data Atlas handles, where it lives, and what leaves your phone. The short version: **your data lives on your device, there are no accounts, and nothing is sold or used for advertising.**

## No account, no sign-up

Atlas has no user accounts. We don't collect your email, phone number, or identity. There is nothing to sign up for and no credential database to breach.

## Data stored on your device

Everything Atlas knows about you is stored locally on your phone:

- Your profile (name, goals, focus areas, injuries or limits, where you train, equipment, training days)
- Your workout history, weigh-ins, weight goal, and protein log (if you use it)
- Your chat conversation with the coach, including any photos you attach
- The coach's working memory (its notes and its interpretation of you as an athlete)

Deleting the app deletes all of this from the device.

## Optional iCloud backup

If you turn on **Sync with iCloud**, Atlas keeps a backup copy of your data (excluding chat photos) in **your own private iCloud Drive**, tied to your Apple ID. We — the app's developers — have no access to it and no servers that touch it. You can turn sync off at any time, and you can delete the backup file from your iCloud Drive.

Manual backups ("Back up my data") produce a file that you own and store wherever you choose. It contains your data (excluding chat photos) and never includes any secret keys.

## What leaves your phone: AI coaching (shared with OpenAI)

Atlas's coach is powered by a third-party AI service: **OpenAI** (the maker of GPT models). You are asked for your explicit consent in the app, before anything is transmitted, the first time you use the coach.

When you use the coach, your phone sends over HTTPS, via our relay server, to OpenAI:

- Your chat messages, including photos you choose to attach for the coach to look at
- The coaching context the coach needs to reply: your profile (name, goals, focus areas, injuries or limits, training location, equipment, training days), recent workout history, bodyweight and goal figures, protein log entries, and the coach's working memory of you

This is collected from what you type and attach in the chat, and from the workouts and measurements the app records as you train. It is used for exactly one purpose: generating the coach's replies. It is not used for advertising, profiling, or any other purpose.

Our relay (a Cloudflare Worker) exists only to forward these requests securely — **it does not store your conversations or data**. OpenAI processes the content under its API data-usage commitments, which provide protections equivalent to this policy: API content is **not used to train their models**, is retained only briefly for trust-and-safety monitoring, and is then deleted. See OpenAI's API data-usage policies at openai.com for details.

An anonymous, randomly generated device token accompanies requests solely to enforce fair-use rate limits. It contains no personal information and is not linked to your identity.

## What we don't do

- No analytics or tracking SDKs
- No advertising, no ad identifiers
- No sale, sharing, or monetization of your data — ever
- No reading of your data by humans; we couldn't if we wanted to — we don't have it

## Health disclaimer and data sensitivity

Your conversations may include fitness and body information (weight, injuries, how training feels). It is handled exactly as described above: stored on your device, optionally in your iCloud, and transmitted to the AI provider only to generate coaching replies. Atlas is not a medical service and does not create medical records.

## Deleting your data

- In-app: **You → Data & backup** provides granular deletion (workouts and weight tracking, coach memory, profile and chat) with clear warnings.
- Completely: delete the app; then, if you used iCloud sync, delete the backup file from your iCloud Drive.

## Children

Atlas is not directed at children under 13 and should not be used by them.

## Changes

If this policy changes, the current version will always be at this URL, with an updated effective date.

## Contact

Questions or concerns: **spilling@gmail.com**
