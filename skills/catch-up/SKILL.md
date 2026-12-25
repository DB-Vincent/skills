---
name: catch-up
description: "Get up to date on an existing repo: what was built, what is broken, what is missing, where work stopped."
argument-hint: "[focus area, or a point in time such as 'last week' or a commit]"
disable-model-invocation: true
---

# Catch up

Brief the user on the state of this repository. Docs, commit messages and tickets are **claims**; code and command output are **evidence**. The value of the briefing is the gap between them.

The catch-up is read-only: leave tracked files, branches and remotes as they are, and offer fixes at the end.

If the user gave an argument, use it to scope every step: an area limits what you trace, a point in time makes "what changed since then" the lead of the briefing.

## 1. Collect the claims

- The file tree, `README`, glossary, decision records, roadmap and changelog.
- Git: recent log, uncommitted changes, stashes, unmerged branches. Without git, use file modification times.
- Open pull requests, open issues and the latest CI runs, when the remote's CLI is logged in.
- Memory and handoff notes for this project.

Done when you can list what the project says it does, what it says is unfinished, and what was worked on last.

## 2. Trace the main flow

Name the one thing the project exists to do. Follow it through the code from entry point to final effect, across every process, container, script and queue boundary. Read the code at each hop.

At each boundary, check that what one side sends is what the other side expects: environment variables, paths, arguments, status values, permissions. Bugs collect here because no unit test covers them.

Also look for states with no way out, errors that are swallowed, and features with a backend but no UI or the reverse.

Done when every hop is either confirmed in code or recorded as a break with its `file:line`. In a large repo, trace the main flow fully and name the areas you did not open.

## 3. Run the checks

Take the commands from the CI config or build files. Run the lint, type-check, test and build steps that work locally, with build output sent outside the repo. Read a script before running it, and leave out any that deploy, publish, migrate or touch a shared service.

Count skipped tests and packages without tests: a green run that skipped the integration tests is a finding.

Done when each check has a result or a reason it did not run.

## 4. Brief the user

Lead with one or two sentences: what the project is, and whether it does its main job today. Then use these sections, leaving out any that are empty:

- **What's built**: a short table of parts and contents.
- **Where work stopped**: last activity, uncommitted work, open branches and pull requests.
- **What's broken**: numbered, most serious first, each with its consequence and location. Say whether you reproduced it or found it by reading.
- **Not built yet**: separate what the docs admit from what you found.
- **Not verified**: checks that did not run and areas you did not open.

Close with the next step you recommend and why, and offer to do it. Keep the briefing to about one screen.
