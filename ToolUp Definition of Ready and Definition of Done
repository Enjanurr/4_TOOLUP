# ToolUp Definition of Ready and Definition of Done

## Definition of Ready

### A. Planning DoR
- [ ] The user story or task supports ToolUp objectives, fits the approved scope (Cebu City, Plumbing/Electrical/IT trades, responsive web platform), and is traced to an Epic (E1–E8) and Feature (F1.1–F8.2) with a unique ID.
- [ ] The requirement is written in the user story format ("As a [role], I want [goal], so that [benefit]") for an identified role (Client, Technician, Admin, System) and is clearly understood by the PO, BA, and team.
- [ ] At least 3 draft acceptance criteria are specified with checkable values (e.g., 6-digit OTP valid for 5 minutes), covering both normal flows and error/validation cases.
- [ ] The PO has assigned a MoSCoW priority (Must, Should, Could) along with a short value comment explaining the benefit to stakeholders.
- [ ] Known dependencies (e.g., Login S1.2.1 depending on Registration S1.1.1, payment requiring GCash/PayMongo), constraints, assumptions, and risks are documented.
- [ ] Reference materials and business rules needed for planning are available, and open questions are logged with an assigned owner and due date.
- [ ] The item passes all six INVEST criteria, fits within a single sprint, and has a designated responsible team member for the planning deliverable.

### B. Development DoR
- [ ] The story is documented in the approved Product Backlog with PO approval, a value comment, review date, and all INVEST criteria passed (all six marked Y).
- [ ] Acceptance criteria are complete (3 to 6 criteria) covering happy paths, edge cases, validation rules, and failure scenarios (e.g., wrong/expired OTP, oversized file, overlapping booking).
- [ ] Approved UI/UX wireframes or mockups for desktop and mobile screens are systematically attached or linked to the story card during sprint planning for any story with a user interface.
- [ ] Technical details and security edge cases (such as 15-minute login rate-limiting lockout after 5 failed attempts and database transaction locking for double-booking prevention) are fully specified, documented, and attached or linked to the story card during sprint planning.
- [ ] Prerequisite stories are Done or in the same sprint, implementation sequence is established, and development environment/sandbox integrations (SMS OTP, GCash/PayMongo, Google Maps, WebRTC) are ready.
- [ ] The development team has estimated the story in story points, broken it into tasks, assigned a developer and reviewer, and confirmed it fits within the sprint scope.

## Definition of Done

### A. Planning DoD
- [ ] Requirements, objectives, and scope across all 8 Epics and 20 Features align strictly with the Project Proposal and Charter.
- [ ] All 32 user stories include unique IDs, standard role-goal-benefit statements, MoSCoW priorities, and dependencies.
- [ ] Every story contains at least 3 specific, measurable acceptance criteria covering standard flows, validation, and permissions.
- [ ] All stories pass the 6 INVEST criteria with any raised concerns addressed and evaluated.
- [ ] Product Backlog, User Story List, WBS, Gantt, Charter, and Cost Estimate maintain consistent IDs, terminology, and scope.
- [ ] The Product Owner has reviewed every story, setting an Approved/Rework status with value comments and review dates.
- [ ] Final planning deliverables follow required templates and naming formats, stored in shared folders upon team consensus.

### B. Development DoD
- [ ] Features and user stories are fully implemented according to requirements without mock data, incomplete paths, or debug code.
- [ ] All acceptance criteria and failure cases pass testing across Chrome and mobile devices for Client, Technician, and Admin roles.
- [ ] Source code is peer-reviewed and approved via GitHub pull requests before merging, adhering to team standards.
- [ ] All core module integrations (Notifications, SMS OTP, GCash/PayMongo, Google Maps) function seamlessly, including sandbox modes.
- [ ] Security, RBAC, input validation, encryption, and Data Privacy Act compliance are strictly enforced, with critical/high defects resolved.
- [ ] Documentation is updated, the build is deployed to the test environment, and final sign-off is granted by the PO at Sprint Review.
- [ ] Core API response times (such as directory search and message delivery) remain under 1 second under normal operating conditions.
