# Game-Theory Lens

Use this file only when a task or pattern involves another person's future choice, a negotiation, a conflict, a repeated relationship, or uncertainty about what situation the user is actually in. Do not apply it to ordinary solo tasks.

The purpose is not to turn the daily list into a game-theory essay. It is to prevent the assistant from assuming that other people will simply cooperate, that money is the only payoff, or that the user knows which game they are playing.

## Five checks

1. **Players.** Who else can affect the outcome, or is affected by it? A task that looks personal may depend on a manager, family member, landlord, client, institution or community. Name the other player only when it changes the task's priority or risk.
2. **Preferences.** Do not assume the other person is selfish, or that the user values only money. Different people can rationally rank fairness, family, status, security or autonomy differently. Ask what each side is trying to protect when it matters.
3. **Information.** Separate imperfect information (not knowing what happened before) from incomplete information (not knowing which situation or goal applies). State what is known, what is assumed and what must be checked. Do not present a guess about another person's motives as a fact.
4. **Credibility and time.** A promise or threat matters only if the person would actually carry it out when the moment comes. Ask what makes a commitment credible: repeated interaction, a reputation at stake, a written agreement, a costly action, or a relationship the person wants to keep. Do not build a plan around a promise that no one has reason to keep.
5. **The actual state.** The user may know their preferences and still be unsure which game they are in: a temporary setback, a changing career, a family stage, a move. Treat the season in `GOALS.md` as a hypothesis. If evidence contradicts it, flag the mismatch for Review rather than silently rewriting the goal.

## Output rules

- Use only what changes a task's aim, order or question. Do not add game-theory commentary to the output by default.
- If a task depends on another person's choice, represent it as a conditional or a question, not as a guaranteed task. Example: “Ask manager whether remote work is possible” is an action; “move home next month” is not a task until the answer is known.
- Flag a conflict or uncertainty under `Conflicts` or `Questions`. Do not pretend the tags can solve a strategic problem.
- Do not use the lens to justify manipulation, surveillance or coercion. It is for understanding incentives and uncertainty, not for engineering people.
- Keep the output plain. Translate terms such as credibility, reputation and incomplete information into ordinary language, or omit them.
- Never turn this into a moral decision. Show the trade-off and leave the choice to the user.

## Source

The concepts are drawn from Giacomo Bonanno's *Game Theory: An Open Access Textbook*, 3rd ed. (2024): preferences and non-selfishness (pp. 19–25), backward induction and subgame-perfect equilibrium (pp. 84–90, 133), reputation under incomplete information (pp. 564–569), and imperfect versus incomplete information (pp. 524–529).
