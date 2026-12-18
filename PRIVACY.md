# Simulacra Privacy Notice

Last updated: 18 December 2026

This notice explains what the Simulacra desktop app sends from your computer, why, and what
happens to it. Questions: admin@simulacra.win.

## What stays on your computer

Everything the app reads from the game (your champions, gear, account details) and everything you
set up in it (builds, teams, plans, settings) stays on your computer, in
`%LOCALAPPDATA%\simulacra`. We never receive it. The app never asks for your game login.

## What the app sends

**1. Game version check.** When the app starts, it sends its own version number and the game's
version number to our server at `simulacra.win`, and downloads the files it needs to read that
version of the game. Like any website, our server sees your IP address to answer the request. It
does not record it, and it keeps no log of these requests. The app works without this check; if
our server can't be reached, you may need to install a new version of the app after a game patch.

**2. Update check.** The app downloads `latest.json` from our GitHub releases page to see
whether a newer version is out, and downloads the update if you choose to install it. GitHub
sees your IP address when it serves these files, under GitHub's own privacy statement.

**3. Error reports.** When the app crashes or a page fails to load, it sends a report to Sentry,
the error tracking service we use, so we can fix the problem. A report contains:

- what went wrong, and where in the app's code;
- the app's version and the game's version;
- your Windows version and processor type.

The app removes your computer's name, your Windows username and your home folder from reports
before they are sent, and attaches no other identifier. We have set Sentry not to store IP
addresses. Reports are stored by Sentry in the European Union and deleted after at most 90 days.

You can turn error reports off on the app's Config page. When they are off, none are sent.

## Why we use this information

We use the version check to keep the app working with the current version of the game, the update
check to deliver updates, and error reports to find and fix bugs. Our legal basis is our
legitimate interest in providing a working app; error reports are also your choice, as you can
turn them off.

We don't sell or share this information, use it for advertising, or try to identify you from it.

## Your rights

Under data protection law (UK GDPR and EU GDPR) you can ask to access, correct or delete
information about you, object to its use, and complain to a data protection authority (in the
UK, the Information Commissioner's Office, ico.org.uk). Because the reports we receive carry
nothing that identifies you, we usually can't find which ones are yours; write to
admin@simulacra.win and we'll help where we can.

## Changes

If this notice changes, the new version will be published at
https://github.com/simulacra-win/simulacra-client/blob/main/PRIVACY.md, with its date above.
