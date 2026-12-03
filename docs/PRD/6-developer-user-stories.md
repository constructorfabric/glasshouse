# Glasshouse user stories: Developer

## The role

1. A developer is a person in a company who writes, tests and ships code in Glasshouse (glossary, section 2).
2. They accept the terms of use, enrol Construct Browser and start working sessions in their own workspace. They plan features by writing the PRD, DESIGN and decomposition with the coding agent; change the code in feature forks with the agent on parallel threads; build and test it, run it in a sandbox and debug it; deploy it to the company's stagings, read logs and query staging data; request and give reviews, including the Glasshouse AI review; merge through the merge queue; and see their own usage and limits. Later they share forks, combine threads, rebase onto the company main, build own services and propose features for upstream inclusion.
3. They work in the company portal and, for code, only in the locked web IDE in Construct Browser on an enrolled device. They never copy, download, clone or export code, never hold Git, model or database credentials, and have no terminal.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Accept the terms of use | Onboard | P1 |
| 2 | Install and enrol Construct Browser | Onboard | P1 |
| 3 | Read the documentation and get started | Onboard | P1 |
| 4 | Start a working session (access pre-check is P2) | Onboard | P1 |
| 5 | Manage my workspace | Onboard | P1 |
| 6 | Start a feature | Plan and design | P1 |
| 7 | Write a PRD | Plan and design | P1 |
| 8 | Write a DESIGN | Plan and design | P1 |
| 9 | Decompose into features and tasks | Plan and design | P1 |
| 10 | See my features and their state | Code | P1 |
| 11 | Switch between features and threads | Code | P1 |
| 12 | Rename a feature and update its description | Code | P1 |
| 13 | Work with the coding agent on parallel threads, attaching documents | Code | P1 |
| 14 | Close a feature after it is merged | Code | P1 |
| 15 | Abandon and delete an unmerged feature | Code | P1 |
| 16 | Build | Build and test | P1 |
| 17 | Run tests | Build and test | P1 |
| 18 | Request review and review colleagues' work | Review and merge | P1 |
| 19 | Merge through the merge queue | Review and merge | P1 |
| 20 | Deploy to a staging (a staging may reach external systems) | Stage | P1 |
| 21 | See own usage and limits | Govern | P1 |
| 22 | Record an architecture decision (ADR) | Plan and design | P2 |
| 23 | Run in a sandbox with mocks | Build and test | P2 |
| 24 | Debug | Build and test | P2 |
| 25 | Get a Glasshouse AI review of my merge request | Review and merge | P2 |
| 26 | Read logs | Stage | P2 |
| 27 | Query staging data in the Data panel | Stage | P2 |
| 28 | Work under restricted access | Govern | P2 |
| 29 | Manage own devices | Onboard | P3 |
| 30 | Share a feature fork with a colleague | Code | P3 |
| 31 | Combine threads | Code | P3 |
| 32 | Build an own service inside Glasshouse | Code | P3 |
| 33 | Publish an own service from outside, as artifacts | Code | P3 |
| 34 | Rebase open forks onto the updated company main | Stay current | P3 |
| 35 | Propose a feature for upstream inclusion | Stay current | P3 |

## 1. Accept the terms of use — Onboard — P1

### DV-1 Accept the terms of use

As a developer, I want to read and accept the terms of use when I first sign in, so that I start working in Glasshouse knowing the rules I work under.

Acceptance criteria:

1. When I first sign in to the company portal, the terms of use are shown to me in full before anything else.
2. The terms of use state what Glasshouse records about my work and who can see that record.
3. Until I accept, I see only the onboarding page: no workspace, no repos, no documentation and no code.
4. My acceptance is recorded in the audit with the version of the terms I accepted.

Open questions:

1. Whether a changed version of the terms of use must be accepted again before I can carry on working.

## 2. Install and enrol Construct Browser — Onboard — P1

### DV-2 Install and enrol Construct Browser

As a developer, I want to install Construct Browser and enrol my device, so that I can open code in Glasshouse.

Acceptance criteria:

1. My home page in the company portal offers Construct Browser for my operating system and a one-time enrolment code tied to me.
2. Entering the code in Construct Browser enrols the device to me.
3. A device that does not meet the device policy is refused, and I am told why.
4. Code opens only in Construct Browser on an enrolled device; any other browser or device is refused.
5. The enrolment is recorded in the audit.

Open questions:

1. How long the enrolment code stays valid, and how I get a new one.

## 3. Read the documentation and get started — Onboard — P1

### DV-3 Read the documentation and get started

As a developer, I want the documentation and a getting-started guide on my home page, so that I understand Glasshouse and the vendor's product before I change it.

Acceptance criteria:

1. My home page in the company portal shows the Glasshouse user guide: the workspace, threads, sandboxes, stagings, reviews, and what is blocked and why.
2. It shows the vendor's project documentation only for the repos I may work on.
3. It shows a getting-started guide that goes step by step from first sign-in to a first feature.
4. No project documentation is shown until I have accepted the terms of use.
5. The documentation stays on my home page after onboarding.

## 4. Start a working session (access pre-check is P2) — Onboard — P1

### DV-4 Start a working session

As a developer, I want to open Glasshouse on my enrolled device and get to my work, so that I can carry on where I left off.

Acceptance criteria:

1. I open Glasshouse in Construct Browser on my enrolled device and sign in with multi-factor authentication; a connection from any other browser or device is refused.
2. The portal shows my features, the reviews waiting for me and the company's stagings.
3. *Open* on a thread starts my workspace if it is stopped, or connects to it if it is running, and opens the thread in the web IDE.
4. (P2) Under restricted access, the IDE opens only after a pre-check passes: camera on, the whole desktop shared, and my face matched to my identity check. If the pre-check fails, I am told what failed.
5. Every sign-in and every refused attempt is recorded in the audit.

## 5. Manage my workspace — Onboard — P1

### DV-5 Manage my workspace

As a developer, I want to see and control my own workspace, so that it is ready when I need it and up to date.

Acceptance criteria:

1. The portal shows my workspace's state (running, stopped or starting), its size, and the image version it runs.
2. I can stop and start my workspace from the portal.
3. When a newer image is available, I can recreate my workspace on it; my features and everything pushed to Git are there afterwards.
4. I see and control only my own workspace; workspaces are never shared between people.
5. Stops, starts and recreations are recorded in the audit.

Open questions:

1. What happens on recreation to changes that are not committed and pushed, and whether I am warned first.

## 6. Start a feature — Plan and design — P1

### DV-6 Start a feature

As a developer, I want to start a feature by naming it, describing its goal and choosing its repos, so that I get a feature fork of the company main to work in.

Acceptance criteria:

1. *New feature* in the portal or the IDE asks for a name, a description of the goal, and the repos the feature touches. No issue tracker is needed.
2. Only repos of the company main that I am permitted to work on are offered; any other repo is refused.
3. Glasshouse creates a feature fork of those repos from the company main and adds it, with a first thread, to my workspace.
4. I am given no repository URL, Git credential or model key.
5. Starting the feature is recorded in the audit.

Open questions:

1. Whether repos can be added to a feature after it is started.

## 7. Write a PRD — Plan and design — P1

### DV-7 Write a PRD with the coding agent

As a developer, I want to write the feature's PRD with the coding agent, so that the feature starts from a written statement of what it must do and for whom.

Acceptance criteria:

1. In a thread of the feature, I describe the feature and the agent drafts the PRD: what the feature must do, for whom, and its requirements.
2. The PRD is a file in the feature fork next to the code, for example under `docs/`, and I commit and push it like any change.
3. I revise the PRD with the agent or by editing it myself.
4. The PRD is reviewed in the merge request like code.
5. The PRD cannot be copied or downloaded out of Glasshouse.

Open questions:

1. Which repo holds the PRD when a feature touches several repos.

## 8. Write a DESIGN — Plan and design — P1

### DV-8 Write a DESIGN with the coding agent

As a developer, I want to write the feature's DESIGN with the coding agent, so that the way the feature is built is agreed before the code is written.

Acceptance criteria:

1. The agent drafts the DESIGN from the PRD, drawing on the vendor's project documentation and the code I may read.
2. The DESIGN says which services the feature changes or adds, which extension points it uses, its data and its interfaces.
3. The DESIGN is a file in the feature fork next to the code, for example under `docs/`, and I revise it with the agent or by editing it myself.
4. The DESIGN is reviewed in the merge request like code.
5. The DESIGN cannot be copied or downloaded out of Glasshouse.

## 9. Decompose into features and tasks — Plan and design — P1

### DV-9 Decompose the work with the coding agent

As a developer, I want the coding agent to help me break the PRD and DESIGN into features and tasks, so that the work can be started piece by piece in a clear order.

Acceptance criteria:

1. The agent proposes a decomposition from the PRD and DESIGN: features and tasks, each with its order and its dependencies.
2. I revise the decomposition with the agent or by editing it myself.
3. The decomposition is a file in the feature fork next to the code, for example under `docs/`, and is reviewed in the merge request like code.
4. Each feature in the decomposition can be started with *New feature*.
5. The decomposition cannot be copied or downloaded out of Glasshouse.

Open questions:

1. How a task in the decomposition maps to work in Glasshouse: a thread of a feature, or a feature of its own.
2. Whether the PRD, DESIGN and decomposition must be merged into the company main before the features they plan can start, since a new feature fork is taken from the company main.

## 10. See my features and their state — Code — P1

### DV-10 See my features and their state

As a developer, I want one view of my features and threads and where each stands, so that I know what needs me next.

Acceptance criteria:

1. The portal lists my open features with their name, description, repos and threads.
2. For each feature it shows the state of its merge request and review, if review was requested, and any staging it is deployed on.
3. The IDE's Threads panel lists each thread with its feature, branch, agent state (working, waiting for you, done) and last test result.
4. A thread whose agent is waiting for my answer raises a notification.
5. A closed feature no longer appears among my open features.

Open questions:

1. The set of states a feature as a whole goes through, for example open, in review, in the merge queue, merged and closed.

## 11. Switch between features and threads — Code — P1

### DV-11 Switch between features and threads

As a developer, I want to move freely between my features and threads, so that I can work on whichever needs me while the agents carry on elsewhere.

Acceptance criteria:

1. *Open* on a thread in the portal opens its checkout in the web IDE.
2. Opening a thread from the Threads panel opens its checkout in its own IDE window.
3. I can have several features open at once.
4. Agents keep working in threads I am not looking at.

## 12. Rename a feature and update its description — Code — P1

### DV-12 Rename a feature and update its description

As a developer, I want to rename my feature and edit its description as the goal sharpens, so that the agent, reviewers and colleagues work from what the feature is now about.

Acceptance criteria:

1. I can rename my feature and edit its description from the portal or the IDE.
2. The new name shows in the portal, the Threads panel and any open merge request.
3. The description is the coding agent's standing brief in the feature fork and the description of its merge request; the agent's next work uses the edited text.
4. Every edit of the description is versioned, and I can see earlier versions.
5. Renames and description edits are recorded in the audit.

Open questions:

1. Whether a rename also changes the feature fork's path and branch names.

## 13. Work with the coding agent on parallel threads, attaching documents — Code — P1

### DV-13 Work with the coding agent on parallel threads

As a developer, I want to work with the coding agent on several threads at once and give it documents, so that I can move between pieces of work while the agents keep going.

Acceptance criteria:

1. *New thread* adds a thread to a feature; each thread has its own branch, checkout, agent chat and sandbox, so agents never edit the same files.
2. Several agents can work at the same time, up to my limit of active threads.
3. I can paste text and images only into the agent chat input; paste is refused everywhere else.
4. *Attach* in the agent chat accepts documents such as PDF, Word, Markdown, spreadsheets and images; each is scanned for malware and secrets, kept against the thread and feature, and given to the agent.
5. Nothing can be copied, downloaded or dragged out of the chat or the editor, and I commit and push from the Source Control panel without holding any Git or model credential.
6. Every paste, attachment and agent conversation is recorded in the audit.

Open questions:

1. What happens when I press *New thread* at my limit of active threads: it is refused, or the new thread waits.
2. Whether I can remove a document I attached by mistake.

## 14. Close a feature after it is merged — Code — P1

### DV-14 Close a merged feature

As a developer, I want to close my feature once it has been merged, so that my workspace holds only open work.

Acceptance criteria:

1. *Close* is offered on a feature once the merge queue has landed it in the company main.
2. Closing removes the feature's threads, checkouts and sandboxes, and archives the feature fork.
3. The feature's history stays in the company main.
4. The closed feature no longer appears among my open features.
5. The close is recorded in the audit.

Open questions:

1. Whether a merged feature is closed by the developer, as here, or by Glasshouse when the merge queue lands it.
2. Whether I can still look at the archived feature fork after it is closed.

## 15. Abandon and delete an unmerged feature — Code — P1

### DV-15 Abandon and delete an unmerged feature

As a developer, I want to close a feature I am abandoning and then delete it, so that it stops using my workspace and no longer clutters the company's work.

Acceptance criteria:

1. I can close my own unmerged feature, giving a reason; closing a colleague's feature is refused.
2. Closing removes the feature's threads, checkouts and sandboxes, and archives the feature fork read-only.
3. I can delete my own archived feature; deleting a colleague's is refused.
4. The feature's audit trail is kept after it is deleted.
5. The close, with its reason, and the delete are recorded in the audit.

Open questions:

1. Whether my delete takes effect at once or waits for a retention period for archived feature forks.
2. Whether a closed feature can be reopened before it is deleted.

## 16. Build — Build and test — P1

### DV-16 Build

As a developer, I want to build my changes from the IDE, so that I can check them without a terminal.

Acceptance criteria:

1. *Build* in the IDE builds the thread's services and shows the output in an IDE panel.
2. A build that fails shows where it failed in the same panel.
3. Every push from the Source Control panel is built in CI, and the result shows against the thread.
4. There is no terminal or shell; *Build* is the way to build.
5. Every build is recorded in the audit.

## 17. Run tests — Build and test — P1

### DV-17 Run tests

As a developer, I want to run the tests whenever I choose and have them run on every merge request, so that only tested work reaches the company main.

Acceptance criteria:

1. *Run tests* in the IDE runs the thread's tests on demand and shows the output in an IDE panel.
2. The last test result shows against the thread in the Threads panel.
3. CI runs the tests on every merge request and on each push that updates it, and the result shows on the merge request.
4. A merge request whose tests fail in CI cannot be merged.
5. Every test run is recorded in the audit.

## 18. Request review and review colleagues' work — Review and merge — P1

### DV-18 Request review and review colleagues' work

As a developer, I want to ask colleagues to review my feature and to review theirs, so that only checked work goes into the company main.

Acceptance criteria:

1. *Request review* opens one merge request from the feature fork into the company main, with the feature description as its description, and I name one or more reviewers from my company.
2. A named reviewer is told a review is waiting, and it appears in their list of reviews in the portal.
3. A review opens in the reviewer's own review workspace: the same locked web IDE, read-only on the merge request.
4. Reviewers comment on lines and finish with *Approve* or *Request changes*; the author answers the comments and pushes fixes to the same merge request.
5. The number of approvals needed follows the company's review rules, and approving my own merge request is refused.
6. Every review request, comment and approval is recorded in the audit.

Open questions:

1. Whether a push after approval resets the approvals.

## 19. Merge through the merge queue — Review and merge — P1

### DV-19 Merge through the merge queue

As a developer, I want to send my approved feature to the merge queue, so that it lands in the company main without breaking it.

Acceptance criteria:

1. A merge request can go to the merge queue only once it has the approvals the company's review rules require and its CI checks pass.
2. The merge queue rebases each feature on the current company main and tests it with everything ahead of it before it lands.
3. Features land one at a time, with the feature description as the merge message.
4. A feature that fails in the queue is dropped from it, and I am told why.
5. Nobody can push to the company main directly.
6. The merge is recorded in the audit.

Open questions:

1. Whether a feature dropped from the queue goes back in after a fix, or needs a new review.

## 20. Deploy to a staging (a staging may reach external systems) — Stage — P1

### DV-20 Deploy to a staging

As a developer, I want to deploy my feature to a staging, so that I can test it in the whole platform.

Acceptance criteria:

1. *Deploy to staging* in the IDE or the portal lets me choose a staging I am permitted to deploy to; any other staging is refused.
2. CI builds the feature's changed services and replaces them in the staging; the rest stays as the company main.
3. The portal shows what is deployed on each staging, by whom and since when, and *Reset* returns a staging to the company main.
4. A staging may reach systems outside Glasshouse, so I can test the feature against them; a destination the staging is not allowed to reach is refused.
5. The staging opens only in Construct Browser on an enrolled device.
6. Every deployment is recorded in the audit.

Open questions:

1. How one developer's deployment is kept from overwriting another's on the same staging.
2. Who allows a staging to reach a given outside system.

## 21. See own usage and limits — Govern — P1

### DV-21 See own usage and limits

As a developer, I want to see my own usage against my limits, so that I can plan my work before a limit stops me.

Acceptance criteria:

1. My usage shows in the company portal and in the IDE status bar.
2. Usage is counted in units: vCPU-hours, GB-RAM-hours, storage GB-days, CI runner-minutes, AI tokens, active threads and workspace size.
3. It is broken down per feature and thread, for today and this month.
4. Each of my limits is shown with my current use against it.
5. I see only my own usage and limits, not my colleagues'.

Open questions:

1. Whether every unit carries its own limit for each developer, or only some of them.

## 22. Record an architecture decision (ADR) — Plan and design — P2

### DV-22 Record an architecture decision

As a developer, I want to record an architecture decision with the coding agent, so that later readers know why the feature is built the way it is.

Acceptance criteria:

1. The agent drafts the ADR with me: the context, the decision, and each rejected option with the reason.
2. The ADR is a file in the feature fork next to the code, for example under `docs/adr/`.
3. I revise the ADR with the agent or by editing it myself, and it is reviewed in the merge request like code.
4. The ADR cannot be copied or downloaded out of Glasshouse.

## 23. Run in a sandbox with mocks — Build and test — P2

### DV-23 Run in a sandbox with mocks

As a developer, I want to run the services I changed with mocks for the rest of the platform, so that I can see them work without deploying to a staging.

Acceptance criteria:

1. *Run in sandbox* builds the selected services of the thread and starts them in the thread's sandbox in my workspace.
2. Other platform services are answered by mocks from the vendor's mock pack.
3. Each running service's database runs in the sandbox with its migrations and seed data.
4. I can edit mock responses for a scenario, and the scenarios are kept with the thread.
5. A sandboxed service with a web interface opens in Construct Browser for me only.
6. The sandbox holds no credentials and has no internet access.

## 24. Debug — Build and test — P2

### DV-24 Debug in the sandbox

As a developer, I want to debug services and tests in my sandbox, so that I can find faults with breakpoints instead of guessing from logs.

Acceptance criteria:

1. *Debug* runs the selected services under the IDE's debugger: breakpoints, stepping, variables, watch expressions and the debug console.
2. Tests can be debugged the same way.
3. The debugger works only in sandboxes; it is not offered on a staging.
4. The debug console reaches nothing beyond the sandbox.

## 25. Get a Glasshouse AI review of my merge request — Review and merge — P2

### DV-25 Get a Glasshouse AI review of my merge request

As a developer, I want a Glasshouse AI review of my merge request, so that I can fix problems before a colleague spends time on it.

Acceptance criteria:

1. When I open a merge request, and each time I push to it, the Glasshouse AI review runs on its changes through Token Factory.
2. The AI review's comments appear on the changed lines, marked as coming from the AI review.
3. For each suggestion I can apply it through the coding agent, or dismiss it.
4. The merge request shows whether the AI review is advisory or a required check under the company's review rules; a required check must pass before the merge.
5. Every AI review, and what I did with each suggestion, is recorded in the audit.

Open questions:

1. What a required AI review needs in order to pass: only that it has run, or that every suggestion is applied or dismissed.

## 26. Read logs — Stage — P2

### DV-26 Read logs

As a developer, I want to read the logs of my services on a staging, so that I can see what went wrong there.

Acceptance criteria:

1. *Show logs* in the IDE shows the logs of a staging's services in an IDE panel.
2. I can choose the service and adjust its log level.
3. Logs cannot be copied or downloaded out of the IDE.

## 27. Query staging data in the Data panel — Stage — P2

### DV-27 Query staging data in the Data panel

As a developer, I want to query the data my feature writes on a staging, so that I can check it behaves as intended.

Acceptance criteria:

1. The Data panel opens only with the *Staging data* permission on that staging, read-only or read-write as granted.
2. Only the tables created by the company's own services and customisations are open; the platform's own tables are closed unless the vendor has opened chosen ones read-only.
3. Queries go through a database proxy, and I hold no database credentials.
4. Only select, insert, update and delete are allowed; schema changes are refused.
5. Results show in the IDE panel and cannot be copied or downloaded.
6. Every query is recorded in the audit with me, the staging and the tables touched.

## 28. Work under restricted access — Govern — P2

### DV-28 Work under restricted access

As a developer in a company under restricted access, I want to know how I am watched and keep working through interruptions, so that I can work under the vendor's rules without losing work.

Acceptance criteria:

1. During onboarding I pass an identity check with an ID document and a photo, and give explicit consent that states what is recorded, who may see it and for how long.
2. Until I have passed the identity check and given consent, I cannot open my workspace.
3. During a session my camera and whole screen are recorded.
4. If the camera or screen share drops, or no face is seen, the IDE blurs and locks until it is restored.
5. The agents keep working while the IDE is locked.

Open questions:

1. What happens when my identity check fails, and whether I can retry it.

## 29. Manage own devices — Onboard — P3

### DV-29 Manage own devices

As a developer, I want to see and manage the devices enrolled to me, so that I can cut off one I have lost or no longer use.

Acceptance criteria:

1. The company portal lists my devices with their name, operating system, Construct Browser version, when each was enrolled and when it was last used.
2. I can rename and revoke my own devices; acting on another person's device is refused.
3. Revoking a device ends its open sessions at once, and it can no longer open Glasshouse.
4. I can enrol another device with a new one-time code, within the company's limit on devices per person.
5. Every enrolment, rename and revocation is recorded in the audit.

## 30. Share a feature fork with a colleague — Code — P3

### DV-30 Share a feature fork with a colleague

As a developer, I want to share my feature fork with a colleague, so that we can work on the same feature.

Acceptance criteria:

1. I can add a colleague to my feature fork in the portal; adding someone who is not permitted on the fork's repos is refused.
2. The colleague gets a checkout of the feature fork in their own workspace; workspaces are never shared.
3. Each of us works in our own threads, on separate branches, and we merge between them in the IDE.
4. The shared feature appears in the colleague's list of features.
5. Each person's actions are recorded in the audit under their own name.

Open questions:

1. Who may close or delete a shared feature fork: only the person who started it, or anyone it is shared with.

## 31. Combine threads — Code — P3

### DV-31 Combine threads

As a developer, I want to combine several threads into one throwaway branch, so that I can see them work together before any of them is merged.

Acceptance criteria:

1. In the Threads panel or the portal I select the threads and press *Combine*.
2. Glasshouse builds a combination: the current company main with each selected thread's branch merged in turn.
3. If two threads conflict, the combination stops and shows where; I can resolve the conflict with the agent's help, drop a thread, or change the order, and the resolution is not pushed into either thread.
4. CI builds and tests the combination, and I can run it in a sandbox or deploy it to a staging.
5. A combination is never merged anywhere; each feature still reaches the company main through review and the merge queue.

Open questions:

1. When a combination is deleted.

## 32. Build an own service inside Glasshouse — Code — P3

### DV-32 Build an own service inside Glasshouse

As a developer, I want to create and develop my company's own service in Glasshouse, so that I can use the agent, sandboxes and reviews for a service the company owns.

Acceptance criteria:

1. *Own services* → *New repo* in the company portal creates an own-service repo, empty or from a template the vendor provides; it is not a fork of the vendor's code.
2. I develop the service like a feature: threads, the coding agent, sandbox, staging, review and the merge queue.
3. The service builds against what the vendor publishes for the purpose (API specifications, SDK, client packages, mock pack), not against the vendor's source.
4. The same code restrictions apply: I cannot copy, download, clone or export the repo.
5. Creating the repo is recorded in the audit.

Open questions:

1. Whether creating an own-service repo needs a permission.

## 33. Publish an own service from outside, as artifacts — Code — P3

### DV-33 Publish an own service from outside

As a developer, I want to publish my company's own service, built outside Glasshouse, into Glasshouse as artifacts, so that it can run next to the platform without its source entering Glasshouse.

Acceptance criteria:

1. My company's pipeline pushes container images and a Helm chart into the company's push target in Glasshouse, with a descriptor: service name and version, ports, extension points used, migrations run, and outside destinations needed.
2. The push credential can only push; it cannot pull, list or read any image.
3. Glasshouse scans each artifact as it arrives, and quarantines one that fails.
4. A passed artifact can be deployed with *Deploy to staging* next to the platform.
5. Every push is recorded in the audit with its digest and scan result.

Open questions:

1. How a developer outside Glasshouse gets the API specifications, SDK, client packages and mock pack, given that nothing can be downloaded from Glasshouse.
2. Who is told why an artifact was quarantined: the company admin only, or also the developer.

## 34. Rebase open forks onto the updated company main — Stay current — P3

### DV-34 Rebase open forks onto the updated company main

As a developer, I want to rebase my open feature forks when the company main moves, so that my work sits on its latest state.

Acceptance criteria:

1. Each open feature fork shows "Main moved" with a description of what changed.
2. *Rebase on main* in the IDE or the portal rebases the fork, after saving a backup of it.
3. A conflict opens in the IDE's merge editor, where the coding agent can propose a resolution.
4. *Abort* restores the fork from the backup.
5. CI builds and tests the rebased fork, and the fork is updated only if they pass.
6. The rebase is recorded in the audit.

## 35. Propose a feature for upstream inclusion — Stay current — P3

### DV-35 Propose a feature for upstream inclusion

As a developer, I want to propose one of my merged features for upstream inclusion, so that the company admin can ask the vendor to take it into the product.

Acceptance criteria:

1. I can propose only features that are merged into the company main.
2. I propose the feature to the company admin with a note on what it does and why it belongs in the product.
3. The company admin decides what is sent to the vendor; sending a request to the vendor myself is refused.
4. I can see the status of a request that includes my feature: *Submitted*, *Needs information*, *Accepted*, *Declined* or *Shipped in <release>*.
5. My proposal is recorded in the audit.

Open questions:

1. Whether I am asked when the vendor needs information about my feature.
