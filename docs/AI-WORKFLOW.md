# How I build with AI coding agents

I built SMT Portal with an AI coding agent (Claude Code) as a pair programmer. My role was product owner,
architect and reviewer: I decide what to build, set the rules, review every change and own the releases.
The agent writes code under those rules.

## The rules the agent works under

They are written down in the repository and in the agent's long-term memory, so they hold across sessions:

- **Test first.** For every fix or new rule, a test is written first and seen failing, then the code. The
  full suite (360+ tests) runs before anything is called done.
- **Real-data check.** Every change is tried on a copy of real production data, not only on test fixtures.
- **Design review by screenshot.** Every page change is rendered and looked at before it ships. Layout bugs
  are caught there, not by users.
- **Small, surgical changes.** No refactoring that wasn't asked for, no speculative features, and the
  existing style is matched.
- **Docs move with the code.** The changelog, user guide, technical notes and in-app help are updated in the
  same change.
- **Safety rails.** Never publish secrets or personal data. Never touch the live server without approval.
  Never force-push. Stop only processes the agent started itself.
- **Release discipline.** A separate test instance, then one-click release to the live server, only after
  my OK.

## What this gave

- **40+ releases**, each with notes written for the people who use the tool.
- **Security work done properly:** an adversarial review of the app ranked the findings, and each fix came
  with tests that prove it.
- **Fast iteration on real feedback:** a screenshot from a user in the morning becomes a tested, documented
  fix the same day.

## What I take from it

AI agents make one engineer much faster. **Speed without rules turns into debt.** The value is in the
guardrails: tests as the definition of done, review gates, and written instructions the agent cannot
forget. Writing those rules well is what I bring as an AI engineer.
