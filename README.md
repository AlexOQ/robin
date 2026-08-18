# Robin

**The review before the review.** A Claude Code skill that self-reviews your work-in-progress *before* you ask a human — against a profile of what reviewers have historically flagged in **your** work, not a generic checklist.

External reviewers are Batman. Run Robin first.

## Why

Three habits burn most of the review cycle time on any team:

1. **The push-after-review loop** — review starts, you push "one more fix", the approval invalidates, repeat.
2. **Claims that don't match reality** — the comment says one thing, the code does another; "tests added" that CI never actually runs; "validated end to end" with no receipt.
3. **The same finding, again** — each person has 3–5 personal recurring mistakes that every reviewer keeps re-discovering.

Generic checklists don't fix any of these, because nobody's recurring mistakes are generic — and because principle-grade advice ("keep it clean", "follow SOLID") isn't decidable, so it changes nothing. Robin only runs checks that can be **verified against the diff**: claim vs. code, test vs. CI wiring, count vs. re-derivation, your own history vs. this change.

## Install

```bash
git clone https://github.com/AlexOQ/robin ~/.claude/skills/robin
```

Requires [Claude Code](https://claude.com/claude-code) and `gh` (only for fetching review threads you point it at).

## Use

```
/robin              # first run: a 5-question interview builds your profile
/robin              # every run after: reviews your branch, verdict READY or fix-list
/robin --staged     # pre-commit, no branch yet
/robin --learn <review-url>   # fold a fresh external review into your profile
```

The interview asks where you ship, what "done" verifiably means there, and — the important one — for your last three change-requested reviews. Each finding in them is generalized into a reusable check. That's what makes your instance yours.

Your profile lives at `~/.robin/profile.yaml` — outside this repo, never committed, no names or quoted text stored, only generalized checks.

## What it will never do

- Post, push, or comment anywhere. Output is terminal-only.
- Rubber-stamp. `READY` means every check passed or you explicitly waived it. Claims it can't verify are reported `UNVERIFIED`, not passed.
- Grade you on style philosophy. If a check can't be decided by evidence, it isn't a check.

## The loop

Every external review that still catches something is input: `--learn` teaches the profile to catch that class of mistake first next time. Reviewers keep the interesting findings; Robin absorbs the repeat ones.

## License

MIT
