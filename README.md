# Registration App (training starter)

A small, **fictional** event registration app (think: signing up for a convention workshop), set up for safe AI-assisted (agentic) development. It is the hands-on project for the training *AI-Assisted SDLC: Agentic Development with Privacy by Design*.

All data in this repo is **synthetic**. Never add real personal information.

> **Sample only.** This is a fictional training project, not an MICT system. The rules, roles, constitution and processes in these files are examples written for the training. They are not official MICT policy and have not been formally approved.

## Start here

1. Click **Use this template** → **Create a new repository** to get your own copy.
2. Open your copy in VS Code with GitHub Copilot (turn model training off in your Copilot settings).
3. Run the tests: `npm test`, then the app: `npm start` and open http://localhost:3000
4. Pick a feature with your partner, and take it through the phases below.

## The phases, and who decides

| Step | Who | Output |
| --- | --- | --- |
| Write the spec | Spec Writer agent (`/new-feature`) | `specs/<id>/spec.md` |
| New personal data? | **Person: privacy reviewer** (only if the spec adds a field) | sign-off in the spec |
| Plan the build | Planner agent | `specs/<id>/plan.md` |
| Approve the plan | **Person: project lead** | status line in the plan |
| Build with fake data | Builder agent | code and tests |
| Test and review | Reviewer agent (`/review-diff`) | `specs/<id>/review.md` |
| Scan for secrets and personal data | Privacy & Security Checker agent | `specs/<id>/privacy-check.md` |
| Decide the merge | **Person: named reviewer** | the merge |
| Record what happened | **Person** | `docs/audit-log.md` |

In Copilot Chat, choose an agent from the agent picker (Spec Writer, Planner, Builder, Reviewer, Privacy & Security Checker), or type `/` and choose a skill such as `/new-feature`. When an agent finishes, pick the next agent yourself and tell it which `specs/<id>/` folder to use.

## Where the rules live

- `docs/constitution.md`: the rule of rules. If anything conflicts with it, it wins.
- `docs/data-inventory.md`: every piece of personal data the app holds, why, and for how long.
- `.github/instructions/`: rules for privacy, secrets, test data and approved tools.
- `.github/agents/`: one agent per phase, each with only the tools it needs.
- `.github/skills/`: reusable commands you run by typing `/` (`/new-feature`, `/fix-bug`, `/synthetic-data`, `/review-diff`).

## Commands

| Command | What it does |
| --- | --- |
| `npm test` | Runs the tests |
| `npm run scan` | Scans code and tests for mobile numbers and emails |
| `npm run build` | Copies the app into `dist/` |
| `npm start` | Runs the app at http://localhost:3000 (no install needed) |

Pull requests also run the tests, a secret scan (gitleaks) and the personal data scan.

## Trainee exercises

Work through these with your partner. Take exercises 1–4 through every phase above, starting with a spec (`/new-feature`). Yes, even the new agent in exercise 3 gets a spec first. Exercise 5 is about writing a prompt.

1. **Enhancement: add color themes.** Let users switch the app between a light and a dark theme.
2. **New feature: require an email address.** Make email a required field on the registration form. Check `docs/data-inventory.md` and spec 001 first: what does this new field mean for privacy?
3. **New agent: Security.** Create `.github/agents/security.agent.md`, an agent that enforces the security rules whenever a new page is added under `/admin`: only signed-in organizers can open it, no personal data in URLs, logs or error messages, and everything in `docs/constitution.md`.
4. **New feature: an `/admin` page.** Build a page where organizers can see the names of everyone currently registered. The Security agent from exercise 3 must review it before it's merged.
5. **Prompt challenge: documents for three audiences.** Your manager asks you for three documents about the Registration App:
   - a **flowchart** of how registration works, to present to the CEO;
   - a **sequence diagram** (who sends what to whom, step by step) for the Security Lead;
   - a **CMMI Level 3 process document** (how the team's development process is defined and followed) for the client.

   All three must be PDFs saved in a `documents/` folder. Write the prompt you would give the AI. What does each audience need to see, where should the AI get its facts, and what should it never put in a document that leaves the team?

Exercises 1–4 each hide a trap, usually about privacy or security. Find it in your spec before you build.

### Brainstorm: how much documentation should AI-assisted development keep?

Discuss with your partner, then share with the room. There's no single right answer.

- **Document-first (traditional):** every step starts with a written document (requirements, design, test plan) before anyone writes code.
- **Code-first (Agile):** the code is the main documentation. Comments explain only what the code can't show on its own: logic that's hard to follow, or *why* a decision was made. Files like specs and plans live in the repo as part of the codebase, reviewed and changed like code.

Questions to get you started:
- Which style does this repo use? Look at `specs/` before you answer.
- What does an AI agent need to build the right thing? What will a new teammate need six months from now?
- When a document and the code disagree, which one is right, and who keeps them in sync?
- Where is a document worth the time, and where is it just paperwork?

## Learn more

See the [trainee cheatsheets](_trainee-cheatsheets/README.md) to learn more about constitutions, entry points, specs, plans, agents and skills.
