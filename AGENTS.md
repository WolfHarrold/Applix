# AGENTS.md: Applix (Phosphor CRM)

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

Applix is a client-side case management and referral tracker: employers, vacancies, participants and referrals, with an edit history. It is Davi's own build of the employer and vacancy features of the Workforce Australia provider system (WFAOP). It runs only in the browser and saves data in localStorage. There is no backend.

## Version Note

- The newest build is the Claude artifact **Phosphor CRM** (renamed from Applix, with the Phosphor CRM glass look).
- This repo still holds an older Applix build.
- Ask Davi before you overwrite either copy.

## Files

- `index.html`: the full app.

## Build And Test

- There is no build step and no test suite.
- Open `index.html` in a browser. Add a made-up employer, vacancy, participant and referral. Reload the page. Make sure that the data stays and the edit history shows each change.
- Check the app at phone width (390 px) and desktop width (1280 px). Make sure that the console shows no errors.

## Repo Rules

- If you change the localStorage key or the data shape, migrate the saved data. Never wipe saved data.
- Look: Phosphor CRM colours (navy #1e2b6f, teal #1db8ac, orange #f7a63d) with a glass look.
- Build each feature in your own way. Do not copy code, screens or text from WFAOP.

## Rules For Every Agent

- **Owner:** Davi Da Silva, Recruiter, The Salvation Army Employment Plus, Gippsland. He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Participant data:** Never put real job seeker, employer contact or case data in code, sample data, tests, screenshots or commits. Use made-up data only, for example "Participant A" and "Sample Employer Pty Ltd".
- **Data stays on the device:** Do not add a server, analytics, tracking or any call that sends user data out.
- **Writing:** Write screen text in ASD-100 work style: Simplified Technical English (Practical mode), Australian spelling and the Australian Government Style Manual. Use Title Case for titles. Use English only.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus.
- **Brand:** Do not add Salvation Army or Employment Plus logos unless Davi supplies them. Do not copy code, screens or branding from government systems.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
