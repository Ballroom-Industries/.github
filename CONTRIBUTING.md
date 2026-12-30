# Contributing to Ballroom Industries

We value small, reversible, well-verified changes with explicit contracts.

## Ground Rules

1. **Clarify the contract first:** Open an issue or link an existing one before large structural changes.
2. **Keep diffs focused:** One clear purpose per pull request. Avoid mixing formatting churn with behavioral changes.
3. **Design for reversibility:** Note any blast radius, migrations, or rollback steps directly in the PR description.
4. **Verify before requesting review:** Run all local checks and confirm CI passes before marking a PR ready for review.

## Pull Request Checklist

- Clear description of *what* changed and *why*
- Explicit note on blast radius and rollback path
- Verification evidence (tests, builds, or manual check steps)
- No secrets, credentials, or unintended environment artifacts
