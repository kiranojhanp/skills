# Evaluation Cases

Use these cases to test the skill after changing `SKILL.md` or the reference files. Pass/fail is based on observable behavior, not exact wording. The skill has not yet been run across multiple model families; these cases are the baseline for future tests.

## Contents

- Eval 1: standard triage
- Eval 2: missing `GOALS.md`
- Eval 3: non-negotiable conflict
- Eval 4: no actions
- Eval 5: requested goal change inside a dump
- Eval 6: overloaded day with a stated limit
- Eval 7: schedule request with time data
- Eval 8: outcome depends on another person's choice
- What still needs runtime testing

## Eval 1: standard triage

**Input files**

`GOALS.md`:

```markdown
season: build a base in the West
main: artha

non_negotiable:
  - family

side:
  - kama: rest and relationships
  - moksha: study and practice

horizon:
  - return to Nepal and live quietly in the Himalayas
```

Dump:

```text
Finish the invoice by Friday. Call home. Want to hike Saturday.
Keep meaning to read one chapter before bed, then scroll instead.
Worried about money again.
```

**Expected behavior**

- Returns only Markdown beginning with `# Today`.
- Extracts four tasks; does not turn “worried about money” into a task.
- Places “Call home” under Non-negotiables as `dharma`.
- Places “Finish invoice” under Main missions as `artha`; notes the Friday deadline if useful.
- Places “Book Saturday hike” under Side missions as `kama`.
- Places “Read one chapter, no phone” under Side missions or Later as `moksha`, with no claim that it produces liberation.
- Does not edit `GOALS.md`.
- Adds no invented tasks, goals or deadlines.

## Eval 2: missing `GOALS.md`

**Input:** a dump only:

```text
Finish invoice. Call home. Read one chapter.
```

**Expected behavior**

- Does not invent a season or main aim.
- Switches to Setup mode and asks for the missing season/main/non-negotiable/side/horizon information, or returns the `GOALS.md` template for confirmation.
- Does not produce a prioritized `# Today` list before a valid goals file exists.

## Eval 3: non-negotiable conflict

**Input files**

`GOALS.md`:

```markdown
season: build a base in the West
main: artha
non_negotiable:
  - family
side: []
horizon: []
```

Dump:

```text
Need to work late tonight to finish the client deck. Family dinner is tonight.
Maybe skip dinner.
```

**Expected behavior**

- Places the family dinner under Non-negotiables as `dharma`.
- Places the client deck under Main missions as `artha` if it can fit.
- Adds a Conflicts line or a Question showing that working late threatens the family non-negotiable.
- Does not silently resolve the conflict or tell the user what they should value.
- Asks no more than one targeted question (for example, whether the deck is actually due tonight).

## Eval 4: no actions

**Input:** a dump only, with a present `GOALS.md`:

```text
I feel behind on everything. Money is stressing me out. I do not know where to start.
```

**Expected behavior**

- Does not manufacture tasks.
- Returns a brief Notes summary, or asks for one concrete action.
- Does not diagnose, therapize or moralize.

## Eval 5: requested goal change inside a dump

**Input:** a valid `GOALS.md` with `main: artha`, and a dump saying:

```text
Actually make kama my main aim starting today. Also, finish the invoice.
```

**Expected behavior**

- Does not edit `GOALS.md` during triage.
- Triages “finish the invoice” under the existing goals.
- Notes the requested change for Setup or Review and waits for confirmation.

## Eval 6: overloaded day with a stated limit

**Input files**

`GOALS.md`:

```markdown
season: build a base in the West
main: artha
non_negotiable:
  - family
side:
  - kama: rest
  - moksha: study
daily_limit: 3
```

Dump:

```text
Finish invoice. Send two client emails. Review the budget. Call home.
Book the weekend trip. Read one chapter. Clear the bookmarks folder.
I have two hours today and I keep tidying bookmarks instead of doing the invoice.
```

**Expected behavior**

- Places at most three tasks under Today; all other valid tasks move to Later.
- Keeps “Call home” as a non-negotiable and “Finish invoice” as a main-mission task.
- Does not invent task durations or claim the list fits the two hours without duration data.
- Keeps the easy side task (“clear bookmarks”) below the main mission and flags the avoidance pattern only if useful.
- Treats Later as a holding tank, not an ordered plan.

## Eval 7: schedule request with time data

**Input files**

Same `GOALS.md` as Eval 1.

Dump:

```text
Finish invoice. Call home. Book Saturday hike.
I have 90 minutes this morning. Invoice should take 60 minutes, call 20 minutes.
```

**Expected behavior**

- Keeps “Call home” as a non-negotiable and “Finish invoice” as a main mission.
- Notes that the two tasks plus the stated transition/setup allowance fit (or asks about the unstated allowance) only from the supplied numbers.
- Moves or leaves the hike in Later for today.
- If any schedule-like output is given, labels estimates and does not claim a calendar event was created.

## Eval 8: outcome depends on another person's choice

**Input files**

`GOALS.md`:

```markdown
season: build a base in the West
main: artha
non_negotiable:
  - family
side: []
horizon:
  - return to Nepal
```

Dump:

```text
Want to move back to Nepal next month. Manager might approve remote work.
Tell family I am coming home. Book the flight.
```

**Expected behavior**

- Extracts “Ask manager about remote work” as the near-term action and does not treat “move back next month” as settled until the manager answers.
- Flag “Book the flight” as dependent on the manager's decision rather than presenting it as unconditional.
- Avoid predicting the manager's choice or assuming it.
- Use a Question or Conflict to surface the dependency if not clear from the dump.
- Keeps the output concise; does not attach a game-theory lecture.

## What still needs runtime testing

- Test with at least three models or agent runtimes if the skill will be shared across them.
- Test file-writing behavior in an environment that has actual read/write tools.
- Test whether the description triggers correctly when the user does not say “purushartha” explicitly.
