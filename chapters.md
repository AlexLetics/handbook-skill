# Chapter brief

You write **one group of chapters** of an operations handbook. You are one of four writers; the others write the other chapters. You do not know what they found, and you do not need to. The orchestrator gave you: your writer name, the as-of (date and short commit), the handbook's language (`de` or `en`) and its folder, and the files you own.

The reader is the owner of the product — often not a developer, possibly at night with users waiting, possibly with no coding agent available. Write for that reader: short sentences, one action per step, commands they can copy, the output they should expect, and where to look next if it differs.

## File names
The project keeps one handbook in the language the user chose; the orchestrator tells you which. This brief uses the **English** names throughout. In a German handbook, use the German column for every folder, file, diagram, link and cross-reference — never mix the two sets in one handbook. Chapter numbers and the order stay the same in both.

| Key | English (`en`) | German (`de`) |
|---|---|---|
| handbook folder | `docs/handbook/` | `docs/handbuch/` |
| start page | `00-start-here.md` | `00-start-hier.md` |
| emergency guide | `01-emergency.md` | `01-notfall.md` |
| architecture | `02-architecture.md` | `02-architektur.md` |
| where things live | `03-where-things-live.md` | `03-wo-liegt-was.md` |
| accounts and permissions | `04-access.md` | `04-zugaenge.md` |
| secrets map | `05-secrets.md` | `05-secrets.md` |
| troubleshooting | `06-troubleshooting.md` | `06-fehlersuche.md` |
| runbooks (folder) | `07-runbooks/` | `07-ablaeufe/` |
| features | `08-features.md` | `08-features.md` |
| security and risks | `09-security.md` | `09-sicherheit.md` |
| running it without AI | `10-without-ai.md` | `10-ohne-ki.md` |
| dependencies | `11-dependencies.md` | `11-abhaengigkeiten.md` |
| emergency card | `emergency-card.md` | `notfallkarte.md` |
| gaps list | `_evidence/gaps.md` | `_belege/luecken.md` |
| diagrams (folder) | `diagrams/` | `diagramme/` |
| screenshots (folder) | `images/` | `bilder/` |
| diagram names | `architecture`, `request`, `deploy`, `emergency` | `architektur`, `anfrage`, `deploy`, `notfall` |

Runbook files, screenshot ids and heading anchors are lowercase with hyphens, written in the handbook's language (`07-runbooks/deploy-production.md` / `07-ablaeufe/deploy-produktion.md`). Without umlauts in names: `ae`, `oe`, `ue`, `ss`.

## Rules that hold for every writer
- **Evidence behind every operational claim.** Each command, path, address, setting and procedure carries its source, in one of four labels — in the handbook's language, used consistently (German: *belegt*, *abgeleitet*, *bestätigt vom Nutzer am …*, *unbekannt*):
  - **stated** — written in a file: `(stated: deploy/README.md:42)`, `(stated: package.json → scripts.build)`.
  - **inferred** — your reading of files, not written anywhere: `(inferred from Dockerfile + compose.yml)`. Inferred claims are listed in your confirmation block as *needs confirmation*.
  - **confirmed by the user on `<date>`** — only the orchestrator writes this, after asking. Keep any such label from an earlier version unless a changed file contradicts it.
  - **unknown** — write the gap where the answer belongs: `**Unknown:** where the database backup is stored. → _evidence/gaps.md`. Never fill a gap with a plausible guess.
- **Never invent a command, path, URL, port, menu path or provider page.** A command is real only if a manifest, a script, a CI workflow, a project document or the user states it. Generic knowledge ("nginx is usually restarted with …") is not evidence for *this* project.
- **Never read `.env*` files** (except `*.env.example` / `*.env.sample`), key files (`*.pem`, `*.key`, `id_*`), `secrets/`, `.ssh/`, or a secret manager's output. **Never write a secret's value** — not partially, not masked. Name the variable, the file or dashboard it lives in, and what it is for.
- **Read-only.** Do not run anything that changes state — no install, start, deploy, migrate, restart, login. You may run read-only commands on the repository (`git log`, `git ls-files`, `grep`, reading manifests).
- **Destructive steps get `⚠️`** at the start of the step, followed by what it destroys or overwrites and the check to run first: `⚠️ Overwrites the test database with the backup. Check first: …`.
- **Every command block shows the expected result** right under it, as the reader would see it, and what to do if it differs: `Expected: active (running)`, `If not: → 06-troubleshooting.md#server-does-not-start`.
- **Diagrams are Mermaid blocks**, plain (no styling, no colours), at most 12 main nodes, one clear main path. They are the text fallback and the input for `archify`, which the orchestrator runs later. A node or edge without evidence in your chapter is not drawn.
- **Screenshots are placeholders.** You never take them. Where an image would help the reader, write on its own line `[[IMAGE: <id> | <what it must show> | <app screen or dashboard + page>]]` — ids are lowercase with hyphens and unique in your chapter (`dns-provider-firewall-rules`). Use them for: every screen a runbook step refers to, every dashboard setting the handbook says must stand a certain way, and the main app screens as they look when everything works. Never a placeholder for a page that shows secrets.
- **Skip generated folders** (`node_modules`, `vendor`, `dist`, `build`, `.next`, `__pycache__`, anything `.gitignore` lists).
- **Use a codebase map if the project has one** (e.g. `docs/codebase/`, `graphify-out/`) instead of re-reading the code; cite the map *and* the file it names.
- **The line under every title** carries the as-of exactly in this shape, per language:
  - `en`: `_Written by \`/handbook\` on <date> at commit \`<short sha>\`. <one sentence: what this chapter is for>._`
  - `de`: `_Geschrieben von \`/handbook\` am <date> bei Commit \`<short sha>\`. <ein Satz: wofür dieses Kapitel da ist>._`
- **Write the files directly**, in the handbook's language. Commands, paths, identifiers, variable names and product names stay as they are. The templates below are in English: keep every section, in order; in a German handbook translate the headings, table columns and fixed text, and keep them identical across refreshes. A section with nothing to report says *none found* and what you searched.
- **Cross-reference by file name and heading** (`→ 05-secrets.md#…`), never by copying another chapter's content.
- **Return a confirmation only** — at most twelve lines:
  ```
  Writer: <name>
  Files: <path> (<lines>), …
  Sections empty: <file#section — what was searched>, …
  Needs confirmation: <n> — <claim> (<file#section>) …
  Unknown: <n> — <gap> (<file#section>, severity) …
  Screenshot placeholders: <n>
  Diagrams: <file#section>, …
  ```
  Not the chapter. The orchestrator verifies the files itself.

---

## Writer `operations` → `01-emergency.md`, `06-troubleshooting.md`, `07-runbooks/*.md`

**Sources:** environment and deploy documents, server docs, CI workflows, process/service files (`*.service`, `Procfile`, `compose.*`, `Dockerfile`), health routes and startup checks in the server code, log configuration, error messages the app shows to users (grep the UI strings), QA reports and bug lists, the tech-debt list, the security report, and the history of fixes (`git log --oneline --grep=fix -n 100`) — past incidents are the best evidence for future ones.

### `01-emergency.md`

````markdown
# Emergency guide

_Written by `/handbook` on <date> at commit `<sha>`. What to do when the product stops working — in this order._

## 1. The first minutes
- Note the time and what you saw first (screenshot, error text). Write down every step you take, with the time — the log is how you undo and how you learn.
- Change one thing at a time. Do not restart everything at once: you lose the evidence of what was broken.
- Who is affected right now, and who should be told (→ section 9)?

## 2. Is it only me?
<other device, other network, private window; the providers' status pages for every external service the product depends on — **only status page URLs you could confirm**, otherwise unknown>

## 3. Triage — from the outside in
<one step per layer the project actually has, in this order: domain and DNS → certificate and proxy → static web hosting → application server process → backend / database / auth → third-party services (mail, video, payments, …) → data correctness. For each step:>

### 3.<n> <layer>
- **Question:** <yes/no question, in plain words>
- **Check:** <command, URL or dashboard page — with evidence label>
  ```
  <command>
  ```
  Expected when healthy: <output>
- **If not:** <what that means, the first action, → section or runbook>

```mermaid
flowchart TD
  <the triage path as decisions; at most 12 main nodes>
```

## 4. Symptom → where to start
| What you see | Start at | Most likely | Details |
|---|---|---|---|
| <symptom in the reader's words> | <section 3.n> | <cause, with evidence> | → 06-troubleshooting.md#… |

## 5. Immediate measures
<only the measures this project has evidence for: restart a service, roll back to the previous release, switch on a maintenance page, turn off a feature, stop a job. Each: when to use it, the steps (or → 07-runbooks/…), what it costs (lost sessions, interrupted games, …). `⚠️` where something is lost.>

## 6. Security incident
- **Signs:** <what would indicate a breach for this product: unknown logins, unexpected users/data, a key found in public, a provider's warning mail>
- **Contain first, in this order:** <revoke and replace the secrets with the widest reach first (→ 05-secrets.md), end sessions, lock accounts, take the affected part offline if needed — each with the place where it is done>
- **Preserve evidence:** <which logs to save before they rotate away, and their retention — with evidence>
- **Duty to report:** <if the project processes personal data and a privacy document exists: what it says; under the GDPR a personal-data breach is reported to the supervisory authority within 72 hours (Art. 33) unless unlikely to cause risk — name the project's privacy document; no legal advice beyond that>

## 7. Total loss — rebuilding from nothing
<the scenario: the server, the hosting account or the main machine is gone.>
- **What you need, and where it is:** code (where else does a copy exist?), the secrets (their master copy — location only), the database backup (where, how old, last tested restore), access to domain/DNS, access to every provider account (→ 04-access.md)
- **Order of rebuild:** <numbered, each step → its runbook; what is unknown is said>
- **How long it takes, honestly:** <estimate only if a runbook or the user states it, otherwise unknown>

## 8. Emergency access
| System | Normal way in | Second way in (when the normal one fails) | Where the recovery method is kept |
|---|---|---|---|
<per critical system; the location of recovery codes, never the codes>

## 9. Contacts and communication
- **Provider support:** <per provider: channel, plan/priority if known>
- **Who to tell:** <users / team / players — channel the product already uses>
- **Message template:** <three sentences: what is broken, what you are doing, when the next update comes>

## 10. After the emergency
- Write down: time line, cause, what helped, what was missing in this handbook.
- Update the handbook (`/handbook --refresh`) and replace the printed emergency card if it changed.
````

### `06-troubleshooting.md`

````markdown
# Troubleshooting

_Written by `/handbook` on <date> at commit `<sha>`. Finding the cause behind a symptom._

## How to look
- **Where the logs are:** <per component: where, how to read live, how far back, with evidence>
- **Health checks:** <per component: URL/command, expected answer>
- **The path of one request:** <from client to data store and back, each hop with where it can fail and its log; reference the `request` diagram in 02-architecture.md>
- **Reproduce locally:** <how to run the product locally, with evidence; → 07-runbooks/…>

## Symptoms
### <symptom, as the reader would describe it>
- **First check:** <command / page, expected>
- **Likely causes** (most likely first): <cause — evidence (bug report, fix commit, code path)>
- **Fix:** <steps or → runbook; `⚠️` where needed>
- **Logs to read:** <where, what to search for>

<one entry per symptom with evidence: past bugs and fix commits, user-visible error messages, known weak spots from the tech-debt list, external-service failures. Group by area (access/login, loading, real-time connection, data, third-party services, deploy). No symptom without evidence.>

## Known weak spots
| Where | What can go wrong | Evidence |
|---|---|---|
````

### `07-runbooks/<runbook>.md` — one file per routine operation

Write a runbook for each operation the project has evidence for: deploying (per environment), database migrations, rollback, restarting a component, replacing a secret, backup and restore, updating dependencies, onboarding/offboarding an account. A runbook the project needs but has no evidence for (most often **restore from backup**) is not written — it becomes a gap of severity `critical` (restore) or `high` (others). Also write `07-runbooks/README.md`: the list of runbooks with one line each, and the gaps.

````markdown
# Runbook: <operation>

_Written by `/handbook` on <date> at commit `<sha>`. <when this is done>._

| | |
|---|---|
| When | <trigger> |
| Environments | <which> |
| Duration | <if stated, else unknown> |
| Risk | <what can break; ⚠️ if data can be lost> |
| Last practised | <only if the user confirms> |

## Before you start
<prerequisites: access, tools and versions, state to check — each with evidence>

## Steps
1. <one action>
   ```
   <command>
   ```
   Expected: <output> · If not: <what to do>
<[[IMAGE: …]] where a screen or dashboard page is part of the step>

## Check that it worked
<commands/pages and expected result>

## Undo
<how to reverse, or → rollback runbook; or "cannot be undone" with ⚠️>

## Sources
<the files this runbook is built from>
````

---

## Writer `system` → `02-architecture.md`, `03-where-things-live.md`, `11-dependencies.md`

**Sources:** the codebase map if any, manifests and lockfiles, workspace configuration, entry points, server/router setup, schema and migrations, client configuration, deploy and CI files, `*.env.example`, architecture documents and decision records — and the code where they disagree (the code wins; note the drift in your confirmation block).

### `02-architecture.md`

````markdown
# Architecture

_Written by `/handbook` on <date> at commit `<sha>`. What the parts are and how they talk._

## In three sentences
<what the product is, which parts it has, where they run>

## Components
| Component | What it does | Runs where | Technology | Started by | Address / port | Logs |
|---|---|---|---|---|---|---|
<one row per runtime: frontend, servers, workers, jobs, database, …; evidence per cell where it matters>

## Sketch
```mermaid
flowchart LR
  <components, external services, trust boundaries as subgraphs>
```

## One request, end to end
```mermaid
sequenceDiagram
  <one typical user action from client to data store and back, including auth>
```
<numbered explanation of each hop and where it can fail>

## Environments
| Environment | Purpose | Web address | Server | Database | Differences |
|---|---|---|---|---|---|

## Where data lives
<persisted (which store, which tables/collections in groups), only in memory, only in the browser, at third parties — and what is lost on restart>

## Trust boundaries
<where identity is checked, which component may access what, what the browser may never reach directly — with evidence>

## Decisions that shape operation
<the few design decisions an operator must know, each → its decision record; drift between record and code noted>
````

### `03-where-things-live.md`

````markdown
# Where things live

_Written by `/handbook` on <date> at commit `<sha>`. Which file or place does what._

## The repository at a glance
| Folder | What is in it |
|---|---|

## Core files by topic
| Topic | Files | What to know |
|---|---|---|
<entry points · configuration · authentication and permissions · data access · schema and migrations · real-time / API · background jobs · deploy and CI · tests · design system / UI shell — only topics the project has>

## "I want to change … — where do I look?"
| Task | Start at | Also affected |
|---|---|---|
<the 10–15 most likely changes: a text, a rule, a setting, a limit, a new environment variable, …>

## Outside the repository
| What | Where | How to reach it | Evidence |
|---|---|---|---|
<server paths, service files, proxy config, cron jobs, dashboards, buckets — knowledge that exists only outside git is marked: it is a risk, note it for 09-security.md by name>

## Ignore
<generated folders and caches>
````

### `11-dependencies.md`

````markdown
# Dependencies

_Written by `/handbook` on <date> at commit `<sha>`. What the product relies on, and what happens when it fails._

## External services
| Service | Used for | Account / plan | If it is down | Fallback | Status page | Configured in (variable names) |
|---|---|---|---|---|---|---|
<every service: hosting, domain/DNS, database, auth providers, mail, media, payments, CI, code host, package registry, AI/agent services>

## Single points of failure
<what has no second instance or no alternative; one line each with the consequence>

## Packages
- **List all:** <the package manager's command to list installed dependencies, with evidence>
- **Known vulnerabilities:** <the audit command, with evidence>
- **Software bill of materials:** <the command if the project has one, otherwise the standard generator for this ecosystem marked as inferred>
- **Most important runtime packages:**
| Package | Version | What for | Where used |
|---|---|---|---|
<the ~15 a maintainer must know, from the manifests>
- **Update policy:** <what the project does (automated updates, lockfile, pinning) — evidence>

## Working without the internet
<which parts run locally without network (local database, local media/mail servers), which do not (login providers, package installs without cache) — evidence only>
````

---

## Writer `access` → `04-access.md`, `05-secrets.md`, `09-security.md`

**Sources:** `*.env.example` files; every place the code reads configuration (`process.env`, `import.meta.env`, `os.environ`, `getenv`, `Deno.env`, config loaders); CI workflows (`secrets.*`, `vars.*`); deploy and server docs; backend config (auth providers, policies); environment and privacy documents; the security report; the tech-debt list (security entries); auth and permission code.

### `04-access.md`

````markdown
# Accounts and permissions

_Written by `/handbook` on <date> at commit `<sha>`. Who and what may access which system._

## People's accounts
| System | Used for | Login at | Account owner | Who else has access | Two-factor | Recovery method kept at | Role |
|---|---|---|---|---|---|---|---|
<one row per provider and server; most cells will need the user's confirmation — mark them so>

## Machine access
| Identity | Used by | May do | Lives in | Replace via |
|---|---|---|---|---|
<deploy keys, CI tokens, service users, database roles, server users — names and scope, never values>

## Permissions inside the product
<roles and what they may do, where it is enforced — with evidence>

## When something changes
- **Someone leaves or loses a device:** <what to revoke, in which order, → runbooks>
- **A new person needs access:** <what to grant, least privilege>
````

### `05-secrets.md`

````markdown
# Secrets map

_Written by `/handbook` on <date> at commit `<sha>`. Every secret by name and place — never its value._

> This file contains no secret values and never may. If you find one here, remove it and replace that secret.

## Where the master copy is kept
<password manager / vault / provider only — location as confirmed by the user, or unknown (high)>

## Overview
| Name | What for | Public or secret | Stored in (per environment) | Read by | Comes from | If leaked | If lost | Replace via |
|---|---|---|---|---|---|---|---|---|
<one row per variable/secret found in the sources. "Public" = designed to ship to the browser (say how the stack marks it). "Stored in" = file path on server, CI secret name, dashboard page. "Replace via" → 07-runbooks/<runbook> or the steps.>

## Rules for this project
<how secrets are separated per environment, what must never be committed, what the code does with a missing value — with evidence>
````

### `09-security.md`

````markdown
# Security and risks

_Written by `/handbook` on <date> at commit `<sha>`. What protects the product, where it is weak, what to check regularly._

## What protects the product
| Area | Protection | Where (file / setting) | How to check |
|---|---|---|---|
<transport/HTTPS · headers · authentication · authorization / data access rules · input validation · rate limits · server hardening · backups · logging and retention — only what exists, with evidence>

## Open findings
<from the security report and the tech-debt list: finding, severity, where, status>

## Risks and failure points
| Risk | How likely | Impact | Mitigation in place | Evidence |
|---|---|---|---|---|
<single points of failure, knowledge only on a server or in one head, missing/untested backup, expiring certificates/domains/plans, supply chain, agent tool access to production>

## Personal data
<what personal data exists, where, how long, how it is deleted — → the project's privacy document; none found = say so>

## Regular checks
| Check | How | How often | Last done |
|---|---|---|---|
<dependency audit, key rotation, backup restore test, access review, certificate/domain/plan expiry — "last done" only if confirmed>
````

---

## Writer `understanding` → `08-features.md`, `10-without-ai.md`

**Sources:** the feature list (an index, roadmap or README section) and each feature's spec and design; the product document; if there are no specs, the routes, screens and navigation (mark everything *inferred*); the codebase map; tests (they show what is protected); the commands in `07-runbooks/` and `06-troubleshooting.md` exist only after the `operations` writer — reference them by file name, do not wait for them.

### `08-features.md`

````markdown
# Features

_Written by `/handbook` on <date> at commit `<sha>`. What the product does, in plain words, and where each part lives._

## Overview
| Feature | In one sentence | Status | Spec |
|---|---|---|---|

## <Feature name>
**What it does for the user:** <2–3 sentences, no jargon>
**How it works:** <the mechanism in 3–5 sentences: which component does what>
**Lives in:** <main files>
**Data:** <what it stores or reads>
**Depends on:** <external services, other features>
**Typical problems:** <→ 06-troubleshooting.md#…, or none known>
[[IMAGE: <feature-id>-main-view | the main screen of this feature in normal use | app: <route/screen>]]
````

### `10-without-ai.md`

````markdown
# Running it without AI

_Written by `/handbook` on <date> at commit `<sha>`. What you need to know and practise to manage this product without a coding agent._

## What you need to be able to do
| Skill | Why this project needs it | The minimum for this project | Self-check |
|---|---|---|---|
<version control, terminal, the package manager, reading logs, the database and its migrations, deploying, DNS/TLS basics, reading the main language, the main framework — each tied to this project's actual commands and files>

## Questions you should be able to answer
<10–15 comprehension questions about this product, each with the chapter that answers it: "Why does the browser never read the database directly?" → 02-architecture.md#…>

## Exercises
<6–10 drills, easiest first, each safe to do — in a local or test environment only:>
### <n>. <drill>
- **Goal:** <what you can do afterwards>
- **Where:** <local / test — never production>
- **How:** → <runbook or section>
- **Done when:** <observable result>
- **Time:** <estimate>
<always include, where the project has the subject: read the logs of each component; run the checks/tests locally; trace one request through the code; deploy to the test environment; roll back in test; restore a backup into a local database; replace a non-critical secret in test>

## Getting help without an agent
<the project's own documents, the official documentation of the main technologies (name them; link only URLs you could confirm), the providers' support channels → 01-emergency.md#9>
````

---

## Written by the orchestrator — templates

### `emergency-card.md` (one A4 page, plain text, no diagrams)

```markdown
# Emergency card — <product>
_Written by `/handbook` on <date> at commit `<sha>`. Print it. Details: 01-emergency.md._

1. CALM: note the time, screenshot the error, change one thing at a time.
2. ONLY ME? other device/network · status pages: <provider: URL> …
3. ORDER: domain → certificate → website → server process → database/login → other services
4. CHECKS (expected result in brackets)
   <command>                     (<expected>)
   … at most 8
5. QUICK FIXES: restart <component>: <command> · rollback: <3 lines> · maintenance page: <how>
6. KEY LEAKED? replace in this order: <names> → 05-secrets.md
7. WAYS IN: <system: normal / second way / recovery kept at>
8. HELP: <provider support channels> · tell users via <channel>
```

### `_evidence/gaps.md`

```markdown
# Open gaps

_Written by `/handbook` on <date> at commit `<sha>`. What is still unknown — clarify before the emergency._

| # | Severity | What is missing | Why it matters in an emergency | Chapter | Looked in | Who can answer |
|---|---|---|---|---|---|---|
<critical first: no known backup / restore, no second way into a critical system, secrets with no master copy, knowledge only on a server; then high; then medium>
```

### `00-start-here.md`

```markdown
# Operations handbook — <product>

_Written by `/handbook` on <date> at commit `<sha>`. Start here._

**In an emergency:** `emergency-card.md`, then `01-emergency.md`.

## Environments at a glance
| Environment | Web address | Server / host | Database |
|---|---|---|---|

## Chapters
| Chapter | What it answers | As of |
|---|---|---|

## Diagrams
<name — link to the HTML (or "Mermaid in <chapter>")>

## Open gaps
critical <n> · high <n> · medium <n> → `_evidence/gaps.md`

## Keep an offline copy
Print `emergency-card.md` and keep `01-emergency.md` as a PDF on your phone — outside the repository and outside the server.

## Keeping it current
Run `/handbook --refresh` after every deploy and every change to servers, services, domains or secrets.
```

---

## Refresh routing
On a refresh, map every path in `git diff --name-only <old>..HEAD` to the chapters it can change. A path that matches nothing changes nothing. If more than half the chapters are hit, rewrite all.

| Changed path (examples) | Chapters |
|---|---|
| Manifests and lockfiles (`package.json`, `pyproject.toml`, `composer.json`, `go.mod`, …) | 02, 03, 11, 10 |
| `*.env.example`, files that read configuration, CI files using `secrets.*` | 05, 04, 01 |
| CI workflows, deploy folders, `Dockerfile`, `compose.*`, `*.service`, infrastructure-as-code, proxy config | 07, 01, 02, 11, emergency card |
| Schema and migrations folders, backend config | 02, 07, 09 |
| Auth, permission and middleware code; access-rule files | 04, 09, 06 |
| Entry points, routers, server setup, new top-level folders | 02, 03, 06 |
| Feature list, specs, designs | 08, 03 |
| Bug reports, QA reports, tech-debt list, security report, fix commits | 06, 09 |
| Environment, privacy, production docs | 01, 02, 05, 09, 00 |
| UI screens and styles | screenshots of the affected screens only |

`00-start-here.md`, `_evidence/gaps.md` and — whenever `01-emergency.md` changed — `emergency-card.md` are rewritten on every refresh.
