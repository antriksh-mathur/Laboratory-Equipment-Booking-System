# Contributing and Git workflow

## Branch naming

Use short descriptive branches:
- `feature/us-04-booking-request`
- `fix/booking-overlap-validation`
- `docs/exp3-er-diagram`

## Commit message format

Use imperative, scoped messages where possible:

```text
docs(exp1): add process model selection
feat(booking): add booking request validation
fix(booking): reject overlapping maintenance blocks
test(booking): cover adjacent time slots
```

## Pull request workflow

1. Create a branch from the default branch.
2. Make one focused change.
3. Update documentation and tests where relevant.
4. Push the branch and open a pull request.
5. Ask another team member to review it.
6. Confirm the quality lead's consistency check.
7. Merge only after review and checks pass.
8. Update the GitHub Project card and close the issue.

## Review checklist

- [ ] Change matches an approved user story or documented experiment deliverable.
- [ ] No feature outside the semester scope was added without backlog approval.
- [ ] Booking and maintenance overlap rules remain consistent.
- [ ] Documentation/diagrams are updated where affected.
- [ ] Tests or validation evidence are included.
- [ ] No secrets, passwords, tokens or personal credentials are committed.
