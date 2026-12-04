---
name: handbook
description: Write and keep current an operations handbook a human can run the product with when no coding agent is available — components and architecture sketch, where things live, accounts and permissions, a secrets map (names and locations, never values), troubleshooting by symptom, step-by-step runbooks, an emergency guide for "nothing works any more" with a one-page printable emergency card, security points, the features in plain language, and what the owner must be able to do without AI — with archify diagrams and screenshots of the app and of the provider dashboards (the user logs in, the skill only looks). Kept in one language the user chooses on the first run — German or English, file names included; switchable later with `--lang`. Evidence-grounded, never invents a command. Works in any project; run once when something is running, then after every deploy or infrastructure change.
argument-hint: "[--help | --refresh | gaps | emergency | <chapter>] [--lang de|en]"
user-invocable: true
---

# Operations Handbook

## Goal
Write down how this product is run, repaired and rebuilt — so that the person who owns it can keep it alive on a day when no coding agent is available, and so that whoever helps them can find the right place in minutes instead of hours. The reader is the owner, often not a developer, possibly under stress with users waiting: every page must work for that reader. Short sentences, copy-pasteable commands with their expected output, the exact file or dashboard behind every statement.

The handbook is **evidence, not advice**. It says what this project does and where, with the file, script or confirmed answer behind each claim. A handbook that is wrong in one place is worse than none — in an emergency the reader follows it literally — so a step that cannot be proven is written as a **gap**, never as a plausible guess. The gaps are a result of their own: the gaps list is what the owner still has to find out before the emergency, not during it.

One part goes further than description: **the emergency guide and the emergency card**. They turn the evidence into a decision path — which question to ask first, which check answers it, what to do with the answer — because a list of facts does not tell a panicking reader where to start.

## Language and file names
A project has **one handbook in one language — German or English, as the user chooses.** Never both at once.

- **The user chooses, on the first run.** If no handbook exists yet (neither `docs/handbook/` nor `docs/handbuch/`), ask before anything is written: *"Which language should the handbook be kept in — German or English?"* — two options, the project's working language (registry, agent instruction files) first and marked as recommended. `--lang de|en` on the command line counts as that answer; then do not ask. Never decide silently.
- **The choice is recorded by the folder.** `docs/handbuch/` means German, `docs/handbook/` means English; every later run reads the language from the folder that exists and does not ask again.
- **Switching language** (`--lang` naming the other language while a handbook exists) replaces the handbook, it does not add a second one. Confirm first: *"The handbook is kept in <current>. Switch it to <other>? All chapters are rewritten in <other> and `<old folder>` is removed."* On yes: write every chapter fresh in the new folder (answers the user confirmed earlier are carried over with their date, screenshots are moved, not retaken, unless they show language-dependent screens), verify, then delete the old folder — git keeps its history. On no: stop.
- **Both folders exist** (left over from earlier): do not pick one. Ask which language to keep, and offer to remove the other folder; until the user answers, write nothing.
- **File and folder names follow the language.** `chapters.md` → "File names" holds the table: the English and the German name of every folder, chapter, diagram and of the gaps list. **This skill and `chapters.md` always use the English names**; in a German handbook every one of them — including cross-references and links inside the chapters — is replaced by its German counterpart. Never mix the two sets in one handbook.
- Commands, paths, identifiers, variable names and product names stay as they are in either language.

## When to run
- **First time:** as soon as the project runs somewhere other people depend on — before the first production launch at the latest.
- **After every deploy** and after any change to infrastructure: a new external service, a new secret or environment variable, a new domain, server, scheduled job or backup. `/handbook --refresh` (or just `/handbook` again) re-reads only what changed since the handbook's as-of commit.
- **`/handbook emergency`** writes or refreshes only the emergency guide and the emergency card — the minimum worth having before anything goes live.
- **`/handbook <chapter>`** refreshes one chapter. The chapter is named by its file name without number and extension, from either column of the file-name table in `chapters.md`: `emergency`, `architecture`, `where-things-live`, `access`, `secrets`, `troubleshooting`, `runbooks`, `features`, `security`, `without-ai`, `dependencies` — or `notfall`, `architektur`, `wo-liegt-was`, `zugaenge`, `fehlersuche`, `ablaeufe`, `sicherheit`, `ohne-ki`, `abhaengigkeiten`. A name that matches none: list the valid names and stop.
- **`/handbook gaps`** (also `luecken`) works only on the open gaps — see "Closing gaps". Nothing else is re-read or rewritten.
- **`/handbook --help`** prints the usage — see "Help". It reads at most the start page, asks nothing and writes nothing.
- **Not** in a project with nothing running yet: without an environment there is nothing to operate. Say so and stop.

## Help
On `--help` (also `-h` or `help`), whatever else is on the command line: answer with the block below, in the language the user writes in (commands stay as they are), add the handbook's folder and its open gap count if a handbook already exists (read only its start page for that), and stop. No language question, no reading of the project, no file written.

```
/handbook                 first run (asks for the language) or refresh
/handbook --refresh       refresh only what changed since the last run
/handbook gaps            go through the open gaps only, critical first
/handbook emergency       only the emergency guide and the emergency card
/handbook <chapter>       one chapter, e.g. secrets, troubleshooting, runbooks
/handbook --lang de|en    choose or switch the language
/handbook --help          this overview

Chapters: emergency, architecture, where-things-live, access, secrets,
troubleshooting, runbooks, features, security, without-ai, dependencies
(German names accepted: notfall, architektur, wo-liegt-was, zugaenge,
fehlersuche, ablaeufe, sicherheit, ohne-ki, abhaengigkeiten)
```

## Closing gaps
`/handbook gaps` turns open gaps into confirmed answers without re-reading the project for a refresh. It is the run to make before a release, or whenever the owner has time to answer questions.

1. **A handbook must exist.** No handbook folder → say so, point to `/handbook` for the first run, and stop. The language comes from the folder; `--lang` naming the other language is refused here — a switch is its own run.
2. **Read the gaps list** (`_evidence/gaps.md`). No open gap → say so and stop. Take the as-of date for this run (today); the chapters keep their as-of commit.
3. **Check the project first.** For each gap, look once more where the list says it was looked for, and in files changed since the handbook's as-of commit (`git diff --name-only <as-of>..HEAD`). A gap a file now answers is closed with that file as its source (`stated: …`), not asked.
4. **Ask the rest — critical first, then high, then medium.** Use the confirm procedure (step 1 of "Written by you, after the four"): blocks of at most eight, grouped by topic, each as "it looks like X — correct?" or a closed question, never asking for a secret's value. Where a read-only command on a server would answer a gap, give the user the command to run themselves (in Claude Code: `! <command>`). The user may skip a block or stop at any time; what they skip stays open.
5. **Write each answer where its gap stands.** Replace the `**Unknown:** …` line in its chapter with the answer, labelled *confirmed by the user on `<date>`*, in the template's section — change nothing else in that chapter. If an answer contradicts other text in the chapter, do not rewrite it here: note it in the output and recommend `/handbook <chapter>`.
6. **Gaps that are missing screenshots** are closed only by taking the screenshot (step 4 of "Written by you, after the four"), and only if the user agrees to log in now. Otherwise they stay open.
7. **Update the rest of the bookkeeping:** remove every closed gap from the gaps list; on gaps that stay open, update "Who can answer" if the user named someone. Rewrite the gap counts on the start page; rewrite the emergency card if `01-emergency.md` changed.
8. **Verify** with the checks under "Verify before you report" that concern the files touched: no secret values, every new command and path real, every gap in a chapter in the gaps list, counts that add up, nothing written outside the handbook folder.

## Does this project match what this skill assumes?
The skill assumes nothing about the stack. It reads what the project records about itself and writes for that.

1. **Project registry, if there is one.** A workflow kit's registry (e.g. `.ai-eng-kit` → `mode`, `platform`, `stack`, `commands`, `probe`, `layers`, `language`), the agent instruction files (`AGENTS.md`, `CLAUDE.md`), a product document. Where a registry exists, its values win; a `null` there means unknown.
2. **Otherwise the files themselves.** Manifests and lockfiles (`package.json`, `pyproject.toml`, `composer.json`, `go.mod`, …), container and process files (`Dockerfile`, `compose.*`, `*.service`, `Procfile`), CI workflows, deploy folders, infrastructure-as-code, backend config, `*.env.example`, the README.
3. **A codebase map, if one exists** (e.g. `docs/codebase/` written by a mapping skill, or a knowledge graph such as `graphify-out/`). Use it instead of reading the code a second time; compare its date or commit with HEAD and say how old it is. If there is none, read the code directly — do not install a mapping tool and do not make one a prerequisite.

**Where something is not recorded, say so — never improvise the equivalent.** A confident restart command for the wrong process manager is the most dangerous line a handbook can contain, because the reader runs it. Look in the project first, offer what you found as "it looks like X — correct?", and if neither you nor the user can answer, write it into the gaps list with what is needed and where you looked.

**Knowledge that lives outside the repository** — on a server, in a provider dashboard, in a password manager — is the core of an operations handbook and the part an agent cannot see. Never type a password, code or key into a server or a dashboard, and never open a shell on a server yourself. Ask the user; where a read-only command would answer it, give them the command to run themselves (in Claude Code: `! <command>`) and record their answer as **confirmed by the user on `<date>`**. Dashboards are the one exception for *looking*: once the user has logged in themselves in a browser you drive, you may read and screenshot configuration pages (see "Screenshots").

## Safety rules (non-negotiable)
- **Never read `.env*` files** (except `*.env.example` / `*.env.sample`), key files (`*.pem`, `*.key`, `id_*`), `secrets/`, `.ssh/`, server env files, or the output of a secret manager. **Never write a secret, token, password, API key or recovery code into the handbook — not partially, not masked, not "the first four characters".** The secrets chapter names each secret, says where it lives and how to replace it; that is all the reader needs.
- **Never invent a command, a path, a URL or a dashboard menu.** Every command in the handbook is a script in a manifest, a command written in a project file, or one the user confirmed. Anything else is a gap.
- **Read-only.** The skill writes only inside its handbook folder (`docs/handbook/` or `docs/handbuch/`). It does not restart, deploy, migrate or change anything to "test" a runbook — a runbook is verified by its source, and practised by the owner (the without-AI chapter).
- **Destructive steps carry a warning.** Any step that deletes, overwrites, resets or rolls back (a database reset, a forced push, a rollback, a key revocation) is marked `⚠️` with what it destroys and the check to run first.
- **Screenshots are evidence too, and they leak.** A dashboard page can show a key, an env value, a user's e-mail address. Never open a page whose purpose is to reveal a secret (API keys, env variables, connection strings, recovery codes, tokens); never screenshot real users' personal data — app screenshots come from a development or test environment with test accounts. In a dashboard, the browser is **look, never touch**: navigate and scroll only — no save, toggle, delete, create, upgrade or confirm button, not even one that "only opens a dialog". Never save cookies, a session or a browser storage state to a file.
- **The handbook is operational knowledge, not public text.** It names servers, accounts and the location of every secret. If the repository is or becomes public, say so in the output and recommend keeping the handbook folder in a private place instead.

## Before Starting
1. Read the project's registry and instruction files (see above), its product document if any, and its feature list if any (a features index, a roadmap, the README's feature section). Settle the **language** and with it the file-name set (see "Language and file names") — on a first run by asking the user, before anything else is written.
2. Take the **as-of** once: `git rev-parse --short HEAD` and today's date. Every chapter carries both in the line under its title — the same commit in all files. No git repository → the date alone, and say so in the output.
3. Collect the operational sources — whatever of these the project has: an environments document, server and deploy docs, CI workflows, `*.env.example` files, backend and database config, the migrations folder, production / ops / privacy docs, architecture decision records, a tech-debt list, a security report, and each feature's design notes for operational details (dashboard checklists, server settings, manual steps).
4. If the handbook folder already exists (and no language switch was confirmed), this is a **refresh**: read the old as-of commit from its start page, run `git diff --name-only <old>..HEAD`, and map the changed paths to chapters with the table in `chapters.md` → "Refresh routing". Only those chapters are rewritten; the others keep their as-of line. Every answer the user confirmed earlier is carried over unless a changed file contradicts it — then it becomes a question again. A confirmed language switch rewrites every chapter (see "Language and file names").

## The chapters
The brief for every chapter — file names, templates, sources, rules — is `chapters.md` next to this file. The chapters are written by four writers; each owns a group and writes its files directly.

| Writer | Writes | Answers |
|---|---|---|
| `operations` | `01-emergency.md`, `06-troubleshooting.md`, `07-runbooks/*.md` | What to do when something breaks; how each routine operation is done, step by step |
| `system` | `02-architecture.md`, `03-where-things-live.md`, `11-dependencies.md` | What the parts are and how they talk (as a Mermaid sketch, rendered later by `archify`); which file does what; which outside service and package the product depends on, and what happens when one fails |
| `access` | `04-access.md`, `05-secrets.md`, `09-security.md` | Which accounts exist and who may do what; every secret by name and place; the security points and failure risks |
| `understanding` | `08-features.md`, `10-without-ai.md` | What each feature does, in plain words, and where it lives; what the owner must know and practise to manage without an agent |

**Fan out where you can, run in order where you cannot.** If your agent can fork sub-agents, start all four at once, each told explicitly: *read `chapters.md` (full path), your writer is `<name>`, the as-of is `<date>` / `<commit>`, the handbook language is `<de|en>` and its folder `<path>` — use that language's file names from the table, write `<files>`, return the confirmation block and nothing else.* If it cannot, run the four briefs yourself one after the other, writing each file before reading for the next. On `emergency` or `<chapter>`, run only the writer that owns it; on `gaps`, no writer runs. The fan-out is an optimization; the brief is the contract.

**Writers do not share what they found.** Each reads its own sources. Cross-references between chapters use the fixed file names (`see 05-secrets.md`), never content copied from another writer.

## Written by you, after the four
1. **Confirm the gaps — blocks, not a questionnaire.** Collect every claim the writers marked *needs confirmation* and every *unknown* the user could plausibly answer (where a backup lives, which account holds the domain, where recovery codes are kept). Ask in blocks of at most eight, grouped by topic, each as "it looks like X — correct?" or a closed question; never ask for a secret's value. Write each answer into its chapter as *confirmed by the user on `<date>`*. What stays unanswered goes into the gaps list.
2. **The gaps list** (`_evidence/gaps.md`) — every remaining gap: what is missing, why it matters in an emergency, severity (`critical` = an emergency cannot be resolved without it, e.g. no known backup or no second way into the server; `high`; `medium`), where you looked, who can answer. Critical first.
3. **Diagrams — with the `archify` skill when it is installed.** Check the skill listing (or `~/.claude/skills/archify/`, `.claude/skills/archify/`). Writers sketch every diagram in their chapter as a Mermaid block — that sketch is the evidence and the text fallback. If `archify` is available, invoke it (Skill tool, `archify`) once per diagram, passing the Mermaid block and the chapter's sources as the facts, with the labels in the handbook's language, and deliver to `diagrams/<name>.html` inside the handbook folder; keep its JSON specification next to it (`<name>.json`) so a refresh re-renders instead of redrawing. At least these four, where the project has the subject:

   | Diagram | Type | From |
   |---|---|---|
   | `architecture` | architecture | `02-architecture.md` — components, runtimes, external services, trust boundaries |
   | `request` | sequence | `02-architecture.md` — one user request from browser or client to data store and back; the path troubleshooting walks along |
   | `deploy` | workflow | `07-runbooks/` — from commit to running release, including the rollback branch |
   | `emergency` | workflow | `01-emergency.md` — the triage decision path |

   Link each HTML from its chapter, under the Mermaid block. Only a delivery that `archify` reports as passed counts — a non-zero exit or failed validation is not a diagram; keep the Mermaid block, note the failure in the output, and do not retry beyond what `archify` itself prescribes. **If `archify` is not installed**, the Mermaid blocks are the diagrams; say so once in the output, without asking the user to install anything. Diagrams never add facts the chapter does not carry: a box or arrow without evidence in the chapter is removed, not drawn.
4. **Screenshots — one browser session, after the diagrams.** Writers do not take screenshots; they leave a placeholder where one helps the reader, `[[IMAGE: <id> | <what it must show> | <app screen or dashboard + page>]]` — every screen a runbook step refers to, every dashboard setting the handbook says must stand a certain way (auth providers, DNS records, firewall rules, environment *names*, backup schedule, webhook URLs), and the main screens of the app as they look when they work. You collect the placeholders and take them in one session, because a login needs the user at the keyboard.
   - **Tool:** a browser automation tool, in this order — the Playwright MCP server (`mcp__playwright__*`), the project's own Playwright, any other browser tool the session has (e.g. Claude in Chrome). None available → every placeholder becomes a gap with the exact page and what to capture, so the user can take it by hand.
   - **App screens:** start the app the way the handbook's own runbook says (development or test environment, never production with real users), log in with a test account the user names, capture each screen at one fixed desktop viewport (1280×800) and, where the product is used on phones, one mobile viewport (390×844).
   - **Dashboards:** list the dashboards first (provider, page, why), and ask the user once for the whole list. For each, open the login page in a **visible** browser window and tell the user to log in themselves — including two-factor — and to say when they are done. You never see, type or store the credentials. If a login cannot be completed (the provider blocks automated browsers, no access, the user declines), that dashboard's placeholders become gaps with the page and setting to capture by hand; never work around a block.
   - **Before saving, check every screenshot.** Look at the image. If it shows a secret, a token, a full connection string, a recovery code, a payment detail or a real person's personal data — mask the element and retake it (Playwright's `mask` option, or crop to the setting that matters); if it cannot be cleaned, discard it and record a gap. Crop to the part the chapter talks about; a whole-page capture with the one setting somewhere in it helps nobody at night.
   - **Store** as `images/<chapter>/<id>.png` inside the handbook folder, replace the placeholder with the image, a one-line caption, the page it came from (URL without query string or tokens) and the date it was taken — a screenshot is a dated claim, and a refresh retakes those whose screen or setting changed.
   - **End the session:** log out of every dashboard you were let into and close the browser. Say in the output that you did.
5. **The emergency card** (`emergency-card.md`) — from `01-emergency.md` only (template in `chapters.md`). It must fit one printed A4 page: the triage order, the few commands that answer most incidents with their expected output, the emergency accesses, the provider status pages, the rollback in three lines. No diagrams — plain text survives printing and a phone screen.
6. **The start page** (`00-start-here.md`) — what the handbook is, how to use it in an emergency (→ emergency card, then `01-emergency.md`), the table of chapters with one line each and their as-of line, the diagrams with their links, the environments at a glance (name, address, where it runs), the count of open gaps by severity, and the reminder to keep an **offline copy** (see Output).

## Verify before you report
- Every chapter in scope exists in the handbook folder under the name its language prescribes, and carries every section of its template, in order; a section with nothing to report says *none found* and what was searched.
- **One handbook, one language:** only the folder of the chosen language exists (after a switch, the old one is gone), and no file or folder name and no link from the other language's column of the file-name table appears in it.
- The line under every title has the date and the same short commit. A refresh keeps the old as-of line on untouched chapters and the new one on rewritten ones; the start page lists both. A `gaps` run changes no as-of line: its answers carry their own date.
- **Every command and path is real:** each script call exists in a manifest; each repository path exists (`git ls-files`); each server path, server command or dashboard step is written in a project file or marked as confirmed by the user. Spot-check five at random; a writer that invented one has likely invented more — re-run that writer.
- **No secret values anywhere.** Search the written files for anything that looks like one — `eyJ`, `sk_`, `pk_live`, `-----BEGIN`, `ghp_`, `github_pat_`, `glpat-`, `AKIA`, `xox`, `password=`, long base64 or hex strings. If one is found, delete it before anything else and re-brief that writer.
- Every `⚠️` step names what it destroys and the check to run first.
- Every diagram in scope exists either as an `archify` HTML whose delivery passed, with its JSON beside it and a link from its chapter, or — when `archify` is missing or failed — as the Mermaid block alone, with the reason in the output. Every node and edge in a diagram is backed by its chapter.
- **No `[[IMAGE: …]]` placeholder is left** in any chapter — each is an image or a gap. Every saved screenshot was looked at and shows no secret and no real person's data; it carries caption, source page and date. No cookie, session or storage-state file exists anywhere in the project, and every dashboard session was logged out.
- The emergency card fits one page (≤ 70 lines of ≤ 100 characters), and every command on it also appears in `01-emergency.md` with its explanation.
- Every gap in a chapter is listed in the gaps list, and the counts on the start page add up.
- Nothing outside the handbook folder was written. The handbook never edits specs, trackers, registries, maps or code — where it finds another document wrong (e.g. an architecture document naming a library the code does not use), it says so in the output and leaves the fix to the owner or the project's own drift check.

## Output
In the language the user writes in, short:
- which chapters were written or refreshed, the handbook's language and folder, and the as-of commit;
- the open gaps by severity, the critical ones one line each — the things to clarify **now**, before an emergency;
- the three biggest operational risks found (single points of failure, knowledge that exists only on a server or in one person's head, a missing or untested backup), one line each with the chapter;
- the diagrams: which were rendered with `archify` (paths), which stayed Mermaid and why;
- the screenshots: how many taken (app / dashboards), which dashboards could not be opened and why, which were masked or discarded, and that every session was logged out;
- after a language switch: that the old folder was removed;
- drift noticed in other documents;
- the reminder: keep an offline copy of the emergency card and the emergency guide outside the repository and outside the server — printed, or as a PDF on the phone — because the emergency may be the day the laptop, the code host or the server is unreachable;
- one exercise from the without-AI chapter worth practising next, without an agent.

## Handoff
_Say this in the language the user writes in. The quote is the **content**, not the wording — translate it, and use the file names of the handbook's language; only command names and file paths stay as they are._

First run:
> "The handbook is in `docs/handbook/` — start at `00-start-here.md`; in an emergency, `emergency-card.md`. N gaps are open, K of them critical (listed in `_evidence/gaps.md`); close the critical ones before the next release. Print the emergency card. Run `/handbook --refresh` after every deploy or infrastructure change."

Refresh:
> "The handbook is refreshed for the changes since `<old commit>`: <chapters>. N gaps open (K critical). If the infrastructure itself changed — a new service, server or secret — replace the printed emergency card."

Gaps:
> "M gaps closed (J from project files, the rest confirmed by you) in <chapters>. N gaps still open (K critical) — <the critical ones, one line each>. <If the emergency card changed: replace the printed copy.> <If an answer contradicted a chapter: run `/handbook <chapter>`.>"

## Git Commit
After the files are written and verified:
```
docs: write the operations handbook
```
or, on a refresh, `docs: refresh the operations handbook`; after `gaps`, `docs: close handbook gaps`. `--help` writes nothing and commits nothing. Only the handbook folder is in the commit. Follow the project's own commit convention where it has one.
