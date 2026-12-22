# Exercise Walkthrough: AI Assistant Pilot Board

A step-by-step guide to the exercise in [05 - Session Handout](05-session-handout.md).
Each stage lists **what to do**, **ready-to-paste content**, and a **checkpoint**
so you know when to move on.

Repository: `victordjan15/Agile-Kanban-usw.`
Board name: `AI Assistant Pilot Board`

| Stage | Handout part | Time |
| --- | --- | --- |
| 0. Assign roles | Group Roles | 3 min |
| 1. Create and link the Project | Part 1 | 5 min |
| 2. Create the eight issues | Part 2 | 15 min |
| 3. Configure the board columns | Part 3 | 5 min |
| 4. Add the fields | Part 4 | 5 min |
| 5. Set the WIP limit | Part 5 | 2 min |
| 6. Run three rounds | Part 6 | 15 min |
| 7. Lean reflection | Part 7 | 10 min |
| 8. Team recommendation | Part 8 | 5 min |

---

## Stage 0: Assign Roles

Fill this in before opening GitHub.

| Role | Person | Responsibility |
| --- | --- | --- |
| Product lead | | Decides priorities and what is out of scope. |
| Flow manager | | Watches WIP limit, blockers, and column movement. |
| Documentation lead | | Writes issue titles and descriptions. |
| Stakeholder reviewer | | Challenges assumptions and asks for evidence. |

Working alone or in a pair? Combine **Product lead + Stakeholder reviewer** and
**Flow manager + Documentation lead**. When working solo, say out loud which
"hat" you are wearing at each step; it keeps decisions honest.

**Checkpoint:** every role has a name.

---

## Stage 1: Create and Link the Project

1. Go to `https://github.com/victordjan15/Agile-Kanban-usw.`
2. Click your **profile picture** (top right) → **Your projects** → **New project**.
3. Under **Start from scratch**, choose **Board**.
4. Name it `AI Assistant Pilot Board` → **Create project**.
5. Back in the repository, open the **Projects** tab → **Link a project** →
   select `AI Assistant Pilot Board`.
6. Optional for groups: in the Project, click **⋯** (top right) → **Settings** →
   **Manage access** → add your teammates.

**Checkpoint:**

- [ ] Project exists and is named `AI Assistant Pilot Board`
- [ ] It appears in the repository's **Projects** tab
- [ ] It opens in **Board** layout
- [ ] All group members can see it

---

## Stage 2: Create the Eight Issues

The **Documentation lead** creates these. In the repository go to
**Issues → New issue**, paste the title and body, then in the right sidebar
under **Projects** select `AI Assistant Pilot Board`.

> Tip: if you forget to add an issue to the Project, open the board, click
> **+ Add item** at the bottom of a column, type `#` and pick the issue.

### Issue 1

**Title:** `Define pilot user group`

```text
As a product lead,
I want to identify the first pilot user group,
so that the assistant is tested with a clear audience and realistic questions.

Done when:
- The pilot group is named (team or department).
- The group size is agreed (e.g. 10–20 people).
- The main user need is written in one sentence.
- One stakeholder confirms the pilot group is appropriate.
```

### Issue 2

**Title:** `Select approved policy documents`

```text
As a compliance stakeholder,
I want the assistant to use only approved policy documents,
so that answers never come from outdated or unofficial sources.

Done when:
- A list of in-scope documents exists (name, owner, version, last updated).
- Each document is marked approved by its owner.
- Out-of-scope documents are listed explicitly.
- The list is stored where the data specialist can access it.
```

### Issue 3

**Title:** `Draft answer disclaimer`

```text
As a legal reviewer,
I want clear disclaimer wording shown with every answer,
so that users understand answers are guidance, not binding policy.

Done when:
- A draft disclaimer (max. 2 sentences) is written.
- It says where to find the authoritative policy and who to contact.
- The draft is sent to legal with a requested review date.
- Legal has approved or returned comments.
```

### Issue 4

**Title:** `Create feedback path for bad answers`

```text
As a pilot user,
I want to flag an answer as wrong or unclear,
so that the team can fix problems and I trust the assistant more.

Done when:
- Each answer has a "Report a problem" option.
- A report captures the question, the answer, and an optional comment.
- Reports land in one place the team reviews weekly.
- One test report has been submitted and received.
```

### Issue 5

**Title:** `Define success metrics`

```text
As a product lead,
I want agreed success metrics for the pilot,
so that we can decide with evidence whether to continue after four weeks.

Done when:
- 2–4 metrics are defined (e.g. % answers rated helpful,
  number of reported wrong answers, weekly active pilot users).
- Each metric has a target and a way to measure it.
- Stakeholders have agreed on the metrics.
```

### Issue 6

**Title:** `Build first retrieval prototype`

```text
As a pilot user,
I want to ask a question and get an answer from approved policy documents,
so that I can find policy information faster than searching manually.

Done when:
- The prototype answers questions from at least 3 approved documents.
- Each answer shows which document it came from.
- 10 sample questions have been tested and results recorded.
- The disclaimer placeholder is shown with every answer.
```

### Issue 7

**Title:** `Review data quality risks`

```text
As a data specialist,
I want to check the policy documents for quality problems,
so that the assistant does not give answers based on missing,
outdated, or conflicting information.

Done when:
- Each approved document is checked for: outdated content,
  conflicts with other documents, missing sections.
- Problems are listed with severity (high / medium / low).
- High-severity problems have an owner and next step.
```

### Issue 8

**Title:** `Prepare stakeholder demo`

```text
As a stakeholder,
I want to see a short demo of the working prototype,
so that I can give feedback and decide on next priorities.

Done when:
- A 10-minute demo agenda exists (goal, live demo, risks, questions).
- The demo uses real sample questions from the pilot group.
- Open risks (legal, data) are shown honestly.
- Feedback is captured as new or updated issues.
```

### Optional extra issues (realistic additions)

- `Define long-term maintenance owner`: who keeps documents current after the pilot?
- `Plan for data source change after demo`: the scenario says this may happen.

**Checkpoint:**

- [ ] At least 8 issues exist
- [ ] Every issue has a "Done when" list
- [ ] Every issue is on the board (they appear in the first column)

---

## Stage 3: Configure the Board Columns

Board columns come from the **Status** field. A new board starts with
`Todo`, `In Progress`, `Done`. Change them to the six columns below.

1. In the board, click the **⋯** at the top of any column → **Edit details**
   (or click **+** to the right of the last column to add a new one).
2. Rename/add columns so the order is:

   `Backlog` → `Ready` → `In progress` → `Review` → `Blocked` → `Done`

   (Rename `Todo` → `Backlog`, add `Ready`, keep `In progress`, add `Review`,
   add `Blocked`, keep `Done`. Drag columns to reorder.)
3. Add a short description to each column (shown under the column name):

| Column | Description | Entry policy | Exit policy |
| --- | --- | --- | --- |
| Backlog | Useful, not selected yet | May be useful but not ready | Product lead confirms it matters now |
| Ready | Clear enough to start | Has "Done when" + an owner | Owner pulls it when capacity is free |
| In progress | Actively worked on | Work has started | Ready for feedback or approval |
| Review | Waiting for feedback/approval | Needs a named reviewer | Reviewer accepts or requests changes |
| Blocked | Needs outside input | Blocker reason written in the issue | Blocker resolved and documented |
| Done | Meets done criteria | All "Done when" items checked | Reopen only if criteria were wrong |

4. Move all eight issues into **Backlog**.

**Checkpoint:** six columns in the right order; all cards in Backlog.

---

## Stage 4: Add the Fields

1. Switch to **Table** view for a moment (view dropdown, or **+ New view → Table**).
   It is much faster to fill in fields there.
2. Click **+** at the right end of the header row → **+ New field**.
3. Create:

| Field | Type | Options |
| --- | --- | --- |
| Priority | Single select | `High`, `Medium`, `Low` |
| Effort | Number | use 1, 2, 3, 5 |
| Risk | Single select | `Product`, `Technical`, `Legal`, `Data`, `None` |
| Owner | (built-in) | Use **Assignees**; no new field needed |

4. Fill in suggested values (the Product lead has the final say):

| Issue | Priority | Effort | Risk | Owner (role) |
| --- | --- | --- | --- | --- |
| Define pilot user group | High | 1 | Product | Product lead |
| Select approved policy documents | High | 3 | Legal | Data specialist |
| Draft answer disclaimer | High | 2 | Legal | Stakeholder reviewer |
| Define success metrics | High | 2 | Product | Product lead |
| Build first retrieval prototype | High | 5 | Technical | Developer |
| Review data quality risks | Medium | 3 | Data | Data specialist |
| Create feedback path for bad answers | Medium | 3 | Product | Developer |
| Prepare stakeholder demo | Low | 2 | None | Product lead |

5. Back in the **Board** view, click the view's dropdown → **Fields** and
   tick Priority, Effort, Risk so they show on the cards.

**Checkpoint:** every card shows Priority, Effort, Risk, and has an assignee.

> Don't over-design fields. The goal is better decisions, not perfect tracking.

---

## Stage 5: Set the WIP Limit

1. On the **In progress** column, click **⋯** → **Set limit**.
2. Enter `3` (group of 4–6) or `2` (2–3 people or solo).
3. Note: GitHub **does not block** extra cards. The count turns into a warning
   (e.g. `4 / 3`). Treat that as a signal: **stop starting, start finishing**.

When the limit is hit, instead of starting another card, the group should:

1. finish one active card, or
2. unblock one blocked card, or
3. move one card to Review, or
4. split an oversized card.

**Checkpoint:** In progress shows `0 / 3` (or `0 / 2`).

---

## Stage 6: Run Three Rounds (≈ 5 minutes each)

The **Flow manager** keeps time and watches the WIP limit.

### Round 1: Prioritize

1. Product lead picks the most important cards and moves them **Backlog → Ready**.
   Suggested: *Define pilot user group*, *Define success metrics*,
   *Select approved policy documents*, *Draft answer disclaimer*,
   *Build first retrieval prototype*.
2. Check every Ready card has Priority, Effort, Risk, Owner and "Done when".
   If not, it goes back to Backlog.
3. Agree on the **first useful increment** and write it down:

   > *A retrieval prototype that answers questions from a small set of approved
   > policy documents, with the disclaimer and a way to report bad answers.*

### Round 2: Start Work

1. Owners pull cards **Ready → In progress**. Stop at the WIP limit.
   Suggested pulls: *Define pilot user group*, *Select approved policy documents*,
   *Draft answer disclaimer*.
2. Simulate reality:
   - *Select approved policy documents* → **Blocked**. Add an issue comment:
     `Blocked: waiting for document owners to confirm which versions are approved.`
   - Now a slot is free in In progress, so pull *Build first retrieval prototype*.
   - If any card is unclear, rewrite its description or move it back to Backlog.
3. *Define pilot user group* is small: tick its "Done when" items in the
   issue and move it to **Done**.

### Round 3: Review Flow

1. *Draft answer disclaimer* is written → move to **Review**, comment
   `Reviewer: legal team`.
2. *Define success metrics*: complete it and move it to **Done**.
3. Pull *Review data quality risks* into In progress (check the limit first!).
4. The Flow manager asks:
   - Where did cards **wait**? (Blocked, Review)
   - Which card is **too big**? (*Build first retrieval prototype*)
   - Did anyone want to break the WIP limit? What happened instead?
5. **Change one board policy.** Pick one and add it to the column description:
   - A card cannot enter **Ready** without "Done when" criteria.
   - A card in **Blocked** must include the blocker reason.
   - **Review** cards need a named reviewer.
   - **In progress** stays at or below the WIP limit.

**Expected board after Round 3** (yours may differ; that's fine):

| Column | Cards |
| --- | --- |
| Backlog | Prepare stakeholder demo |
| Ready | Create feedback path for bad answers |
| In progress | Build first retrieval prototype; Review data quality risks |
| Review | Draft answer disclaimer |
| Blocked | Select approved policy documents |
| Done | Define pilot user group; Define success metrics |

**Checkpoint:** cards in at least four different columns, In progress ≤ limit,
blocked card has a written reason, one policy was changed.

---

## Stage 7: Lean Reflection

Look at the **board**, not your memory. Fill in the table together.

| Question | Group answer |
| --- | --- |
| Which card creates the clearest user value? | |
| Where did work wait? | |
| Which card was too large or unclear? | |
| Which field helped decision-making most? | |
| Which field or policy was unnecessary? | |
| What should the group stop doing? | |

<details>
<summary>Hints, linked to Lean concepts</summary>

- **Value:** which card lets a real user *try* something? (retrieval prototype)
- **Waste: Waiting:** legal review, document approval.
- **Waste: Rework / too large:** the prototype could be split into
  *document indexing*, *retrieval*, *demo interface*.
- **Flow:** did the Risk field change priorities? Legal and data risks usually do.
- **Overprocessing:** was Effort too detailed for a 1-hour exercise?
- **Pull:** stop starting new cards before Review and Blocked cards move.

</details>

**Bonus:** actually split the prototype issue now. Create three smaller issues,
add them to Ready, and close or convert the original into a tracking issue.

---

## Stage 8: Team Recommendation (2 minutes)

Fill in the template and present it.

```text
We recommend using <Scrum / Kanban / Hybrid> because ...

Our first useful increment is ...

Our GitHub Project board uses these columns: ...

Our WIP limit is ...

The most important blocker or risk is ...

The first process improvement we would try is ...
```

<details>
<summary>How to choose Scrum, Kanban, or Hybrid for this scenario</summary>

| Scenario fact | Points toward |
| --- | --- |
| "Pilot must be useful within four weeks" | Scrum-like goal and cadence |
| Legal review, data approvals happen on others' timelines | Kanban (visible flow, Blocked/Review) |
| "Data source may change after the first demo" | Short feedback loops (both) |
| Part-time subject-matter expert | WIP limits to avoid overloading |
| Stakeholders want visibility into progress and risks | Board + regular review |

Most groups land on **Hybrid**: a four-week goal with weekly reviews,
managed day to day on a Kanban board with WIP limits.

</details>

---

## Discussion Questions

1. Did the GitHub board make the work easier to understand?
2. Which issue should be split before the next iteration?
3. Did the WIP limit change group behavior?
4. What did the board show that a task list would have hidden?
5. Which approach fits this scenario best: Scrum, Kanban, or a hybrid?

## Final Checklist

- [ ] Roles assigned
- [ ] Project `AI Assistant Pilot Board` created and linked to the repo
- [ ] 8+ issues with user story + "Done when"
- [ ] Six columns: Backlog, Ready, In progress, Review, Blocked, Done
- [ ] Fields: Priority, Effort, Risk, assignees
- [ ] WIP limit on In progress
- [ ] Three rounds run; one policy changed
- [ ] Lean reflection table filled in
- [ ] Two-minute recommendation ready

---

## Optional: Create the Issues From the Terminal

If you'd rather not paste eight issues by hand, the GitHub CLI can do it.

```bash
# one-time setup
brew install gh
gh auth login
gh auth refresh -s project   # allows gh to manage Projects

# create the project and note the number it prints
gh project create --owner @me --title "AI Assistant Pilot Board"

# create an issue and add it to the project (repeat per issue)
gh issue create -R "victordjan15/Agile-Kanban-usw." \
  --title "Define pilot user group" \
  --body "As a product lead, ... (paste body from Stage 2)" \
  --project "AI Assistant Pilot Board"

# create the custom fields (replace <N> with the project number)
gh project field-create <N> --owner @me --name Priority \
  --data-type SINGLE_SELECT --single-select-options "High,Medium,Low"
gh project field-create <N> --owner @me --name Effort --data-type NUMBER
gh project field-create <N> --owner @me --name Risk \
  --data-type SINGLE_SELECT --single-select-options "Product,Technical,Legal,Data,None"
```

Columns (Status options) and the WIP limit still need to be set in the web UI
(Stages 3 and 5).
