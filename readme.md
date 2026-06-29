# Demo Recording Script — Engineering Ops Agent

Read the **bold "SAY THIS"** lines out loud while running the command right after.
Everything else is for your own understanding, not to be read aloud.

> ⚠️ **CRITICAL — READ THIS FIRST:**
> Anywhere you see something like `<PR_ID_HERE>` or `<TICKET_ID_HERE>` in a
> command below — that is NOT something to type literally. It means:
> "put the real `id` here that you got back from the `record create`
> command right before it." The `id` looks like a long string of letters
> and numbers, e.g. `0953e956-3c76-4a5c-93c5-32e01ca55b14`. Copy that exact
> value from the previous command's output and paste it in place of the
> whole `<...>` placeholder, including removing the `<` and `>` and
> `_HERE` text. If you ever see literal text like `<PR_ID_HERE>` in a
> command's output afterward (in the `intake:` section), that's a sign
> the substitution didn't happen — stop, create a fresh record, and copy
> its real id carefully this time.

---

## PART 1 — Opening (show the dashboard)

Open: `http://engineering-ops-dashboard.127-0-0-1.sslip.io:8711`

**SAY THIS:** "This is Engineering Ops Agent — one pod, three connected
workflows built on Lemma SDK: Bug Triage, PR Review, and Support Desk.
Right now it's showing 7 total records across 3 workflows. Let me show you
each one actually working, live."

---

## PART 2 — Bug Triage

### Command 1 — Create a new bug report

```bash
lemma record create issues -d '{"source": "github", "title": "Search results show stale data after filter change", "description": "When I change a filter on the search page, the results list does not update - it keeps showing old results. Have to refresh the whole page to see correct results.", "status": "new"}'
```

**What this does:** Adds one new row to the `issues` table — simulating a bug
report that just came in. `status: "new"` means no AI has looked at it yet.

**What it returned (real output):**
```
id 3a554ed5-34a8-4cad-8709-ad6ff0e5f563
Status new
Severity medium   <- just the default, AI hasn't touched it yet
```

**SAY THIS:** "Here's a fresh bug report coming in — a search filter bug.
Right now it just has default values, nothing's been triaged yet."

---

### Command 2 — Run the triage workflow

```bash
lemma workflow run bug-intake-to-triage -d '{"record_id": "3a554ed5-34a8-4cad-8709-ad6ff0e5f563", "title": "Search results show stale data after filter change", "description": "When I change a filter on the search page, the results list does not update - it keeps showing old results. Have to refresh the whole page to see correct results."}'
```

**What this does:** Triggers the 3-step workflow:
1. The `triage` **agent** reads the title/description, decides severity,
   priority, and writes repro steps, and checks for duplicates.
2. A **function** parses the agent's JSON answer into clean fields.
3. A **function** writes those fields back into the `issues` table.

**What it returned (real output):**
```
Status COMPLETED
parse_step:
  priority: 2
  severity: medium
  repro_steps: 1. Open the search page, 2. Apply a filter,
               3. Change the filter, 4. Verify the results list updates
  is_duplicate: no
```

**SAY THIS:** "The triage agent read that bug report and decided: medium
severity, priority 2, not a duplicate — and it wrote out reproduction
steps on its own, just from the description."

> NOTE: if this fails once with "Agent conversation FAILED" — that's a
> transient Groq API hiccup, not a real bug. Just run the exact same
> command again.

---

### Command 3 — Verify it's actually saved

```bash
lemma record get issues 3a554ed5-34a8-4cad-8709-ad6ff0e5f563
```

**What this does:** Reads the row directly from the table — proves the
agent's decision was actually written to the database, not just printed
to the screen.

**What it returned (real output):**
```
Status triaged
Severity medium
Priority 2
Repro Steps 1. Open the search page, 2. Apply a filter, ...
```

**SAY THIS:** "And it's permanently saved — status is now 'triaged'."

Then: refresh the dashboard in the browser, point at the Bug Triage panel
— record count goes from 4 to 5, new issue appears in the list.

**SAY THIS:** "And there it is on the dashboard — live, no refresh of any
backend needed, the SDK just reads the table directly."

---

## PART 3 — PR Review

### Command 1 — Create a new PR record

```bash
lemma record create prs -d '{"repo": "asad/engineering-ops-agent", "pr_number": 7, "title": "Refactor authentication middleware to support OAuth", "status": "new"}'
```

**What this does:** Adds one new row to the `prs` table — simulating a PR
that just got opened. Picked an auth-related change on purpose since it's
a realistic high-risk scenario.

---

### Command 2 — Run the PR review workflow

```bash
lemma workflow run pr-review-to-release -d '{"record_id": "<PR_ID_HERE>", "title": "Refactor authentication middleware to support OAuth", "diff_summary": "Rewrites the authentication middleware to support OAuth login alongside existing password login. Changes the session token format. No tests were added for the new OAuth flow. Existing password login tests still pass."}'
```

**What this does:** The `release` agent reads the diff summary and decides
risk level, risk flags, a test plan, and release notes — then functions
write that back to the `prs` table.

**What it returned (real output):**
```
Status COMPLETED
risk_level: high
risk_flags: untested OAuth flow, changed session token format
test_plan: 1. Test OAuth login flow with various providers.
           2. Verify session token format change does not break
              existing functionality. 3. Ensure password login tests...
release_notes: Refactored authentication middleware to support OAuth
               login alongside password login.
```

**SAY THIS:** "The release agent looked at this PR and flagged it high
risk — untested OAuth flow, changed session format — and wrote out an
actual test plan, not just a label."

> NOTE: same as before, if "Agent conversation FAILED" shows up once,
> just rerun the exact same command.

---

### Command 3 — Verify it's saved

```bash
lemma record get prs <PR_ID_HERE>
```

**What it returned (real output):**
```
Status blocked     <- automatically set because risk_level was "high"
Risk Level high
Risk Flags untested OAuth flow, changed session token format
Test Plan 1. Test OAuth login flow with various providers. ...
Release Notes Draft Refactored authentication middleware to support
                    OAuth login alongside password login.
```

**SAY THIS:** "And it's automatically marked 'blocked' — a human has to
clear this before it ships."

---

## PART 4 — Support Desk + the connection

### Command 1 — Check the issues count BEFORE (for comparison)

```bash
lemma record list issues
```

**What this does:** Just a snapshot — note how many issues exist right
now. After this section, that count will go up by one, automatically.

---

### Command 2 — Create a new support ticket (that's actually a bug)

```bash
lemma record create tickets -d '{"customer": "fatima.k@example.com", "channel": "email", "subject": "App keeps logging me out every few minutes", "body": "I am getting logged out automatically every 3-4 minutes while using the app. Have to keep logging back in. This started happening yesterday, very frustrating.", "status": "new"}'
```

**What this does:** Adds a new customer message to the `tickets` table.
This one is deliberately a real bug report, not a billing question — the
point of this demo beat is to show it auto-creating a linked Issue.

---

### Command 3 — Run the support workflow

```bash
lemma workflow run ticket-intake-to-escalation -d '{"record_id": "<TICKET_ID_HERE>", "subject": "App keeps logging me out every few minutes", "body": "I am getting logged out automatically every 3-4 minutes while using the app. Have to keep logging back in. This started happening yesterday, very frustrating."}'
```

**What this does:** The `support` agent reads the ticket and decides:
escalate or draft a reply, AND whether this is a real bug report. If it
is, a function automatically creates a brand-new row in the `issues`
table and links it back to this ticket.

**What it returned (real output):**
```
Status COMPLETED
escalate: yes
is_bug_report: yes
escalation_reason: Customer is experiencing a frustrating issue...
created_issue_id: 3c0fcf28-8271-4b5a-ae74-8884e685f6fe   <- THE PROOF
```

**SAY THIS:** "It recognized this as a real bug — and look, it just
created a brand new row in the issues table on its own, with that
created_issue_id. The support desk just fed the bug triage system,
automatically."

---

### Command 4 — Confirm the issues count went up

```bash
lemma record list issues
```

**What it returned (real output):** count went from 5 to 6, with "App
keeps logging me out every few minutes" now appearing in the issues list.

**SAY THIS:** "That's the connection — one system, three workflows,
feeding each other."

---

## PART 5 — Close

**SAY THIS:** "One more thing — building this, I hit a few real platform
bugs since the SDK launched just days before the hackathon. I documented
all of them with root causes and fixes in KNOWN_ISSUES.md, including one
the Lemma team helped me resolve directly on Discord."

(Briefly show/scroll KNOWN_ISSUES.md)

**SAY THIS:** "That's Engineering Ops Agent — bug triage, PR review, and
support desk, all connected through one pod on Lemma SDK."
