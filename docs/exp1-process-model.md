# Experiment 1: Analysis and identification of suitable process models

**Course:** BCSE301P Software Engineering Lab
**Faculty:** Prof Anil Kumar K, SCOPE, VIT Vellore
**Project:** Laboratory Equipment Booking (Project No. 10)

---

## 1. Project title, team members and roles

**Project title:** Laboratory Equipment Booking System

| Team member | Reg. no. | Role (first three experiments) |
|---|---|---|
| Member 1 | [reg. no.] | Product owner |
| [Member 2] | [reg. no.] | Architect |
| [Member 3] | [reg. no.] | Quality lead |
| [Member 4] | [reg. no.] | Scrum master and repository owner |

Roles will rotate after every three experiments, as told in the lab manual.

| Role | What the person does in our team |
|---|---|
| Product owner | Keeps the requirements and the project scope same across all experiments. Decides the order of the backlog. |
| Architect | Leads the modelling work in Modelio and draw.io. |
| Quality lead | Checks every diagram against the earlier ones. Leads testing in Exp 9. |
| Scrum master and repository owner | Runs the team board, manages the Git repository and submits on time. |

---

## 2. Project description

Research labs in a college have costly equipment such as microscopes, spectrometers, 3D printers and GPU machines, and many researchers want to use the same equipment. In many labs the booking is done on a paper register or by message, which can lead to two people turning up for the same slot and to bookings on days when the equipment is under maintenance. The Laboratory Equipment Booking System is a web application where a researcher can search for equipment, see its free and busy slots, and request a booking. The lab in-charge approves or rejects the request, and also blocks the equipment for maintenance. The administrator manages labs, equipment and user roles. An external email notification service sends the booking updates. The main feature that makes the design interesting is handling **conflicting bookings and maintenance blocks**, because a new booking must never overlap an existing booking or a maintenance block.

**Actors:** Researcher, Lab in-charge, Administrator, and the Notification service (external system).

**Scope for the semester:** equipment and lab listing, availability calendar, booking request with clash checking, approval or rejection by the lab in-charge, maintenance blocks, cancellation, email notifications and role management.

**Out of scope:** payment and billing for equipment use, purchasing of new equipment, and equipment inventory or stock management.

---

## 3. Project characteristics

Each factor is rated from 1 (low) to 5 (high).

| Factor | Rating | Reason |
|---|---|---|
| Requirement clarity | 3 | The basic booking flow is clear, but approval rules and maintenance rules are different for every lab and are not fully known yet. |
| Expected requirement change | 4 | Labs will ask for new rules (maximum hours, priority users, advance booking limit) after they try the system. |
| Technical risk | 3 | Clash detection, and two users booking the same slot at the same time, is the difficult part. The rest is normal CRUD work. |
| Need for early delivery | 4 | Booking problems happen every day, so a working basic version early is more useful than a full version late. |
| Availability of users for feedback | 4 | Researchers and lab in-charges are on campus, so it is easy to show them the system and ask. |
| Need for formal documentation or compliance | 3 | Usage records are needed in case of disputes or audit, and the lab course needs UML models in Exp 3 to 8. No strict regulation applies. |

Average rating: 3.5. In short, the requirements are only partly known and will change, users are easy to reach, and the risk and documentation needs are medium.

---

## 4. Models considered

We shortlisted six models from the table in the manual.

1. **Waterfall:** all phases (requirements, design, code, test, deploy) are done once in sequence. Works when requirements are fixed. Users see the system only at the end.
2. **Incremental:** the system is built and delivered in planned parts, and each part adds more features. Good when the core requirements are known and early delivery helps, but the architecture has to be planned before.
3. **Prototyping:** a quick prototype is shown to users to understand unclear requirements, then it is thrown away or improved. Good for unclear UI, but people may mistake the prototype for the final product.
4. **Spiral:** repeated cycles of planning, risk analysis, engineering and evaluation. Very good for risky and large projects, but heavy for a small team and needs risk analysis skill.
5. **Unified Process (RUP):** use-case-driven and iterative, with inception, elaboration, construction and transition phases. Good for object-oriented projects that need documentation, but heavy for small teams.
6. **Scrum (Agile):** fixed-length sprints that give a working increment each time, with a product backlog, daily stand-up, sprint review and retrospective. Good when requirements change and users are available.

Models not shortlisted, and why:

- **V-Model:** meant for safety-critical or regulated systems. Our system is not safety-critical and change would be costly in it.
- **XP:** its practices (pair programming, test-first) suit a co-located team, but our team will work in different timings because of classes, so we will use only a few of its ideas.
- **Kanban:** better for continuous support and maintenance work. We have fixed lab deadlines, so sprints suit us more.

---

## 5. Weighted decision matrix

**Weights (agreed by the team, total = 100).** Changing requirements and risk control got the highest weight (20 each) because the booking rules will change and because a double booking is the main thing that can go wrong in this system. Early release, user feedback, team fit and documentation got 15 each.

**Scores** are from 1 to 5, given for this project specifically.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | RUP | Scrum |
|---|---|---|---|---|---|---|---|
| Handles changing requirements | 20 | 1 | 3 | 4 | 4 | 3 | 5 |
| Early working release | 15 | 1 | 4 | 3 | 2 | 3 | 5 |
| Frequent user feedback | 15 | 1 | 3 | 5 | 3 | 3 | 5 |
| Risk control (double booking, clashes) | 20 | 2 | 3 | 2 | 5 | 4 | 4 |
| Fits a 4-person student team | 15 | 4 | 4 | 4 | 2 | 2 | 4 |
| Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 5 | 2 |
| **Weighted score (out of 5)** | **100** | **2.25** | **3.30** | **3.30** | **3.45** | **3.35** | **4.20** |

**Calculation:** weighted score = Σ (weight × score) ÷ 100

- Waterfall = (20×1 + 15×1 + 15×1 + 20×2 + 15×4 + 15×5) ÷ 100 = 225 ÷ 100 = **2.25**
- Incremental = (20×3 + 15×4 + 15×3 + 20×3 + 15×4 + 15×3) ÷ 100 = 330 ÷ 100 = **3.30**
- Prototyping = (20×4 + 15×3 + 15×5 + 20×2 + 15×4 + 15×2) ÷ 100 = 330 ÷ 100 = **3.30**
- Spiral = (20×4 + 15×2 + 15×3 + 20×5 + 15×2 + 15×4) ÷ 100 = 345 ÷ 100 = **3.45**
- RUP = (20×3 + 15×3 + 15×3 + 20×4 + 15×2 + 15×5) ÷ 100 = 335 ÷ 100 = **3.35**
- Scrum = (20×5 + 15×5 + 15×5 + 20×4 + 15×4 + 15×2) ÷ 100 = 420 ÷ 100 = **4.20**

The same matrix with formulas is in `docs/exp1-decision-matrix.xlsx` (sheet "Decision Matrix").

**Result:** Scrum is first with 4.20. Spiral is second with 3.45, RUP is third with 3.35. Scrum is ahead by 0.75, so it is not a close result. Still, Spiral scored well in risk control, and the clash-handling feature is our biggest risk, so we will take one idea from Spiral (an early risk check) and add it into Scrum. This is explained in Section 7.

---

## 6. Selected model and justification

**Selected model: Scrum, with an early risk check for the booking clash rule.**

Reasons tied to our project:

1. **Requirements will change.** Every lab has its own rules, such as how many hours one researcher can book, who needs approval, and how far ahead a booking can be made. We will only know these after the lab in-charges see the system. Scrum lets us change the backlog every sprint. Waterfall scored 1 here because it does not allow this.
2. **Users are easy to reach.** Researchers and lab in-charges are on campus, so we can show them the work at the end of each sprint and ask for feedback. Scrum depends on this feedback.
3. **A usable version is needed early.** The booking problem exists every day. With Scrum, the most important stories (login, search equipment, see free slots, request booking, clash check) are done in the first sprints, so a basic system can be used before extras like reports are ready.
4. **It fits our team.** We are four students with a fixed set of roles, and the lab manual already asks for a Scrum board (GitHub Projects) and treats each experiment as a sprint. Spiral and RUP scored only 2 for team fit because they need a lot of planning and risk-analysis effort.
5. **Its weak point (documentation) can be covered.** Scrum scored only 2 for documentation, but the lab course already makes us produce models in every experiment, so we add them into the definition of done (Section 7).

---

## 7. Tailoring

**Iteration length:** One sprint is one lab experiment, about one week, matching our lab slot. This lab (Exp 1) is Sprint 0, where we set up the repository, the board and the first backlog. Exp 2 to Exp 10 are Sprint 1 to Sprint 9.

**Early risk check (from Spiral):** In Sprint 1 the team will write down the booking clash rule and try it on sample bookings before the database and diagrams are made. The rule is: *two bookings for the same equipment clash if the start of one is before the end of the other and the end of the one is after the start of the other.* A maintenance block is treated like a booking that no researcher can override. This one rule will then be used in the ERD, state diagram, class diagram and the test cases.

**Scrum roles in the team:** The three Scrum roles are product owner, Scrum master and the development team. Our product owner and Scrum master (who is also the repository owner) are listed in Section 1. The architect and the quality lead are part of the development team, and all four of us do the work.

**Meetings (the five Scrum events):**

| Event | When and how long | What we do |
|---|---|---|
| Sprint | 1 week | One experiment is completed and tagged. |
| Sprint planning | Start of the sprint, 20 to 30 minutes | Pick stories and tasks for the experiment, and assign an owner to every card. |
| Daily stand-up | 10 minutes, or a short written update in the team group on days we cannot meet | What I did, what I will do, what is blocking me. |
| Sprint review | In the lab session | Show the diagrams and outputs, and take feedback from the faculty and any user we can reach. |
| Sprint retrospective | 15 minutes after the review | What went well, what did not, and one thing to change next sprint. |

**Artefacts:**

- Scrum artefacts: product backlog, sprint backlog, and increment (the model, diagram or code produced in that sprint).
- Experiment outputs that we will produce:

| Sprint / Experiment | Artefact |
|---|---|
| Sprint 1 / Exp 2 | WBS views, ProjectLibre `.pod` file, Gantt chart PDF |
| Sprint 2 / Exp 3 | ER diagram (`.mwb`) and `schema.sql` |
| Sprint 3 / Exp 4 | DFD (`.drawio` files) and data dictionary |
| Sprint 4 / Exp 5 | State diagram and activity diagram |
| Sprint 5 / Exp 6 | Use case diagram and class diagram |
| Sprint 6 / Exp 7 | Interaction diagrams |
| Sprint 7 / Exp 8 | Architecture design |
| Sprint 8 / Exp 9 | Test cases, JUnit, Selenium and JMeter files |
| Sprint 9 / Exp 10 | UI design |

**Tools:** GitHub Projects for the board (columns Backlog, Sprint, In progress, Review, Done), Git and GitHub for the repository, Modelio and draw.io for diagrams, ProjectLibre for the plan, LibreOffice Calc or Excel for the matrix, Google Docs or Word for reports.

**Git workflow:** main branch is protected and changes come only by pull request. One branch per task named after the backlog item (for example `feature/exp6-class-diagram`). Commit messages like `docs(exp4): add level-2 DFD for booking`. At least one teammate reviews each pull request, and the quality lead reviews every diagram. The final state of each experiment is tagged (`git tag exp1-final`, `exp2-final` and so on).

**Definition of done (for every sprint):**

- the output is made in the named tool and exported;
- files are committed through a pull request that was reviewed;
- the quality lead has checked it for consistency with the earlier experiments and the scope in this report;
- every team member can explain every diagram (viva is individual);
- the board cards are in Done and the experiment is tagged.

---

## 8. Risks of the chosen model and how we reduce them

| Risk | How the team will reduce it |
|---|---|
| Scrum does not force documentation, so diagrams may be left outdated. | Updating the models is part of the definition of done. The quality lead checks each pull request against earlier experiments. |
| Scope creep: new ideas such as payment, equipment purchase or a mobile app keep coming. | The product owner keeps the out-of-scope list from Section 2. New ideas go to the backlog and are decided only in sprint planning. |
| The clash rule is wrong or fails when two users book together, and it is found late. | Rule is written and tried in Sprint 1. Test cases for clashes and maintenance blocks are written early and run in Exp 9. The two-users-at-the-same-time case is considered in the Exp 8 design. |
| Roles rotate every three experiments, so the new person may not know earlier decisions. | All decisions are written in `docs/` and the README, and the board cards have owners and comments. Short handover talk when roles change. |
| Our class and exam schedule reduces the time in some weeks. | Pick fewer stories in busy weeks, and use the retrospective to adjust. |
| Users may not be available for feedback. | We will ask the faculty and two or three lab contacts early and keep the feedback short (a quick message or form). |
| Only a few team members understand the work, and the viva is individual. | Everyone explains one diagram in each sprint review. Pair review for diagrams. |

---

## 9. Initial product backlog

Team board: GitHub Projects (Backlog, Sprint, In progress, Review, Done). The live board has not yet been published; add its URL and a board screenshot after creation. Member 1 is Antriksh Mathur. Priority is High, Medium or Low.

| ID | User story | Priority |
|---|---|---|
| US-01 | As a researcher, I want to log in with my college account, so that my bookings are linked to me. | High |
| US-02 | As a researcher, I want to search equipment by lab, type and availability, so that I can find an instrument I can use. | High |
| US-03 | As a researcher, I want to see a calendar of free and booked slots for an equipment, so that I can choose a suitable time. | High |
| US-04 | As a researcher, I want to request a booking for a time slot, so that the equipment is reserved for my work. | High |
| US-05 | As a researcher, I want the system to tell me when my slot clashes with another booking, so that I can choose another time. | High |
| US-06 | As a lab in-charge, I want to approve or reject booking requests, so that only valid use of the equipment is allowed. | High |
| US-07 | As a lab in-charge, I want to block an equipment for maintenance for a date range, so that nobody can book it in that time. | High |
| US-08 | As an administrator, I want to add, edit and deactivate labs and equipment, so that the listing is always correct. | High |
| US-09 | As a researcher, I want to get an email when my booking is approved, rejected or cancelled, so that I do not have to keep checking the system. | Medium |
| US-10 | As a researcher, I want to be told when a maintenance block cancels my booking and be shown other free slots, so that I can rebook quickly. | Medium |
| US-11 | As a researcher, I want to cancel or reschedule my booking, so that the slot is free for others when I do not need it. | Medium |
| US-12 | As an administrator, I want to manage user roles (researcher, lab in-charge, administrator), so that each person can do only what they should. | Medium |
| US-13 | As a lab in-charge, I want to set rules for each equipment (maximum hours per booking, how many days ahead it can be booked), so that the equipment is shared fairly. | Medium |
| US-14 | As a lab in-charge, I want to see the usage history of my lab's equipment, so that I can check who used it and when. | Low |

---

## 10. Deliverables checklist

- [x] Process-model report committed to the repository (`docs/exp1-process-model.md`)
- [x] Decision matrix spreadsheet committed (`docs/exp1-decision-matrix.xlsx`)
- [ ] Team board created (GitHub Projects) with the first product backlog of at least 10 user stories (14 stories in Section 9, to be added as cards)

**Repository tag for this experiment:** `exp1-final`

---

## 11. AI-use declaration

The lab rules say we must record what we asked an AI assistant and what we changed. *(Fill this in with what the team actually did.)*

| What we asked | What we accepted | What we changed and why |
|---|---|---|
| [prompt] | [what was kept] | [what was corrected] |
