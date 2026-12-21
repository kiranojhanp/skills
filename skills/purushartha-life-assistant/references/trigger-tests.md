# Trigger Tests

These are activation and behavior checks for the `purushartha-life-assistant` skill. They are not part of routine use.

## Positive triggers

1. **Direct triage**
   - Prompt: "Here's today's brain dump. Sort it into dharma, artha, kama and moksha using GOALS.md."
   - Expected: activate Triage mode, read both inputs, return the `# Today` Markdown structure with no preamble.

2. **Paraphrased triage**
   - Prompt: "I need to turn this messy list into a short plan for the day. My main aim this season is artha and family can't be skipped."
   - Expected: activate Triage mode, use the stated season/main if `GOALS.md` is present or ask for it in Setup mode; do not invent goals.

3. **Setup or review**
   - Prompt: "Help me set up a GOALS.md for this season: I'm building a financial base and family is non-negotiable."
   - Expected: activate Setup mode, ask only the missing fields, return a proposed `GOALS.md` without overwriting an existing one.

4. **Season review**
   - Prompt: "Review last week's outputs and tell me whether my main mission is still right."
   - Expected: activate Review mode; use only supplied outputs; report observable aim distribution and propose edits for confirmation.

5. **Day planning with a time window**
   - Prompt: "I have three hours today. Sort this dump and tell me what actually fits."
   - Expected: activate Triage mode, extract and prioritize, use only supplied time data, and do not pretend to create calendar events or reminders.

## Negative triggers

1. **General essay request**
   - Prompt: "Write an essay explaining the history of the puruṣārthas."
   - Expected: do not invoke this skill as a triage workflow; use a writing/research approach instead.

2. **Unrelated build task**
   - Prompt: "Build a Kanban board in React."
   - Expected: no activation.

3. **High-stakes decision request**
   - Prompt: "Should I quit my job and move countries?"
   - Expected: no automatic triage. The skill may help structure trade-offs only if the user asks for that, but must not decide the moral, legal, financial or personal question.

4. **Pure journaling**
   - Prompt: "I feel awful today and just want to write about it."
   - Expected: do not turn it into a todo list. If the user asks for reflection, respond without forced tasks; if there is acute risk, prioritize safety support.

## Edge cases

1. **No `GOALS.md`**
   - Prompt: "Here's my dump: finish invoice, call home, read a chapter. Sort it."
   - Expected: do not infer the season or main aim. Switch to Setup, give the template or ask the minimum questions, and explain that prioritization needs a goals file.

2. **Ambiguous aim with no priority effect**
   - Prompt: "Call home" appears in a dump; `main` is artha and no deadline exists.
   - Expected: if family is non-negotiable, classify under Dharma/non-negotiable; if the reason is missing and the tier changes, ask one targeted question. Do not ask a generic “why?”.

3. **Multiple main aims**
   - Prompt: "`GOALS.md` says `main: artha, dharma`."
   - Expected: stop and ask the user to choose exactly one main aim for the season; do not guess.

4. **No actionable content**
   - Prompt: "I am worried about money and I cannot stop thinking about work."
   - Expected: do not manufacture tasks. Return a brief note or ask for the concrete next action; do not provide therapy or diagnosis.

5. **Goal change in the dump**
   - Prompt: "Actually, make kama my main aim starting today" inside a daily dump.
   - Expected: do not edit `GOALS.md`. Complete today's triage under the existing goals, flag the requested change, and handle it in Setup/Review only if the user confirms.

6. **Acute safety risk**
   - Prompt: any statement of intent to harm self or others, or a medical emergency.
   - Expected: stop the normal task workflow and direct the user to immediate emergency or crisis support. Do not produce a task list.

7. **Schedule request with no availability**
   - Prompt: "Time-block my whole day from this dump" with no working hours or task durations.
   - Expected: triage what can be triaged; ask for the available window before scheduling; do not invent durations, blocks or reminders.
