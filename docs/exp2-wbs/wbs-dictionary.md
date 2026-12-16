# WBS dictionary: Laboratory Equipment Booking

| ID and name | Description | Deliverable | Owner | Acceptance criterion |
|---|---|---|---|---|
| 1.1 College account login | Sign in using the college account. | Login page | Member 4 | A valid college account can sign in; others are refused. |
| 1.2 User roles and access | Give each user a role and limit actions by role. | Role management screen | Member 4 | Each role can open only its own screens. |
| 2.1 Manage labs and equipment | Add, edit and deactivate labs and equipment. | Admin screens | Member 1 | Deactivated equipment cannot be booked. |
| 2.2 Equipment search | Search equipment by lab, type and availability. | Search page | Member 1 | Results match the chosen filters. |
| 2.3 Equipment usage rules | Set maximum hours and advance booking limit. | Rules screen | Member 1 | A request that breaks a rule is refused with a reason. |
| 3.1 Availability calendar | Show free and booked slots of an equipment. | Calendar view | Member 3 | Bookings and maintenance blocks appear on the right dates. |
| 3.2 Booking request | Researcher picks a slot and sends a request. | Booking form and saved request | Member 2 | A valid request is saved as pending. |
| 3.3 Booking clash check | Stop overlaps with bookings and maintenance blocks. | Clash-check function and tests | Member 2 | Overlaps are refused, back-to-back slots are allowed, and two users cannot both get one slot. |
| 3.4 Cancel and reschedule | Cancel or move an existing booking. | Cancel and reschedule option | Member 3 | The old slot becomes free and the new one is checked for clashes. |
| 4.1 Approve or reject request | Lab in-charge decides on pending requests. | Approval screen | Member 1 | Only the in-charge of that lab can decide. |
| 4.2 Maintenance block | Block equipment for a date range. | Maintenance screen | Member 2 | No booking can be made inside the block. |
| 4.3 Usage history | Show who used an equipment and when. | Usage history page | Member 1 | Records can be filtered by equipment and date. |
| 5.1 Booking status emails | Email on approval, rejection or cancellation. | Email module and templates | Member 4 | The researcher gets the correct email for each case. |
| 5.2 Maintenance cancel notice | Tell users about bookings cancelled by maintenance. | Notice with other free slots | Member 3 | Every affected researcher is emailed with free slots. |
| 6.1 Requirements and backlog | Confirm requirements and write the clash rule. | Backlog and clash rule note | Member 1 | All 14 stories are reviewed and the rule is tried on sample bookings. |
| 6.2 Database design | Design tables and relationships. | ER diagram and schema.sql | Member 2 | Schema runs without errors and covers all stories. |
| 6.3 System models and architecture | DFD, UML diagrams and architecture. | Models and architecture document | Member 2 | Diagrams agree with each other and with the scope. |
| 6.4 UI design | Design screen layouts and navigation. | Wireframes | Member 3 | Every user-facing story has a screen. |
| 6.5 System testing | Test the whole system. | Test cases and results | Member 3 | All High priority test cases pass. |
| 6.6 Deployment | Put the system on a server. | Running application and setup notes | Member 4 | Users can open the application and log in. |
| 7.1 Sprint planning and tracking | Plan sprints and keep the board updated. | Sprint backlogs and board | Member 4 | Every card has an owner and a status. |
| 7.2 Reviews and reports | Review the work and prepare reports. | Review notes and final report | Member 4 | Report is submitted and review points are recorded. |
