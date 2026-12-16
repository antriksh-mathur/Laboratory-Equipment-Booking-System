# Laboratory Equipment Booking System

Team project for **BCSE301P Software Engineering Lab** (Prof Anil Kumar K, SCOPE, VIT Vellore).

**Prepared by:** Antriksh Mathur (Member 1).

## Project summary

A web application for booking shared research lab equipment. A researcher searches for equipment, checks free slots and requests a booking. The lab in-charge approves or rejects the request and blocks equipment for maintenance. The administrator manages labs, equipment and user roles. An external email notification service sends booking updates. The main design feature is handling **conflicting bookings and maintenance blocks**.

**Actors:** Researcher, Lab in-charge, Administrator, Notification service (external system)

**Scope:** equipment and lab listing, availability calendar, booking with clash checking, approval or rejection, maintenance blocks, cancellation, email notifications, role management.

**Out of scope:** payment and billing, purchasing of equipment, inventory management.

## Team

| Member | Reg. no. | Role (Exp 1 to 3) |
|---|---|---|
| Member 1 (Antriksh Mathur) | [reg. no.] | Product owner |
| [Member 2] | [reg. no.] | Architect |
| [Member 3] | [reg. no.] | Quality lead |
| [Member 4] | [reg. no.] | Scrum master and repository owner |

Roles rotate every three experiments.

## Process model

We follow **Scrum** with one-week sprints (one experiment per sprint) and an early risk check for the booking clash rule. The reasoning and the decision matrix are in `docs/exp1-process-model.md` and `docs/exp1-decision-matrix.xlsx`.

## Repository structure

```
lab-equipment-booking/
├── README.md
├── docs/
│   ├── exp1-process-model.md
│   ├── exp1-decision-matrix.xlsx
│   ├── exp2-wbs/            WBS views, ProjectLibre .pod, Gantt PDF
│   ├── exp3-erd/            .mwb model, schema.sql
│   ├── exp4-dfd/            .drawio files, data dictionary
│   ├── exp5-behaviour/      state and activity diagrams
│   ├── exp6-usecase-class/
│   ├── exp7-interaction/
│   ├── exp8-architecture/
│   ├── exp9-testing/
│   └── exp10-ui/
├── src/                     application code (if built)
├── tests/                   JUnit, Selenium, JMeter files
└── .github/workflows/       CI pipeline
```

## Git workflow

1. The `main` branch is protected. Changes come only through pull requests.
2. One branch per task, named after the backlog item, for example `feature/exp6-class-diagram`.
3. Commit messages are like `docs(exp4): add level-2 DFD for booking`.
4. Every pull request is reviewed by at least one teammate. The quality lead reviews every diagram.
5. The final state of each experiment is tagged, for example `git tag exp1-final`. The tag is the version the faculty evaluates.

## Experiment 2

WBS views, dictionary, estimates and schedule are in [`docs/exp2-wbs/`](docs/exp2-wbs/).

## Team board

GitHub Projects with columns Backlog, Sprint, In progress, Review, Done: **Not yet published — add the live board URL after creation.**

## How to run

The application is not built yet. This section will be updated if the team builds the code in `src/`.


## Submission handoff

See [`REPOSITORY-HANDOFF.md`](REPOSITORY-HANDOFF.md) for included deliverables and the remaining steps before final submission.
