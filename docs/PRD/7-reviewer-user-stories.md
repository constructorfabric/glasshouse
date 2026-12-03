# Glasshouse user stories: Reviewer

## The role

1. A reviewer is a person in a company with read-only code access (glossary, section 2). The vendor sets read-only access for the whole company, or a full-access company gives one user read-only access.
2. They onboard for a review, read and navigate the vendor's code and ask the agent to explain it, send queries to the vendor from the review session, record findings on lines of code, and get the findings report; the company admin submits the review.
3. They work in the company portal and, for code, only in the locked web IDE in Construct Browser on a read-only workspace. They never change, build or ship code, never copy, download, clone or export it, and hold no Git or model credentials; their findings and queries never contain code.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Onboard for a review | Onboard | P3 |
| 2 | Read and navigate the code; ask the agent to explain it | Review and merge | P3 |
| 3 | Send queries to the vendor from the review session | Review and merge | P3 |
| 4 | Record findings on lines of code | Review and merge | P3 |
| 5 | Get the findings report | Review and merge | P3 |

## 1. Onboard for a review — Onboard — P3

### RV-1 Onboard for a review

As a reviewer, I want to get set up for the review once my company is provisioned, so that I can start reading the code.

Acceptance criteria:

1. When I first sign in to the company portal, the terms of use are shown to me in full, and I must accept them before anything else.
2. Until I accept, I see no repos, documentation or code.
3. My home page offers Construct Browser and a one-time enrolment code; code opens only in Construct Browser on my enrolled device.
4. My home page shows the repos the vendor enabled for the review, read-only, and their project documentation.
5. My acceptance, with the version of the terms, and my device enrolment are recorded in the audit.

Open questions:

1. How a reviewer's account is created once the company is provisioned, given that there is no invitation.

## 2. Read and navigate the code; ask the agent to explain it — Review and merge — P3

### RV-2 Read the code and ask the agent to explain it

As a reviewer, I want to read and search the enabled repos and ask the agent about them, so that I can audit how the product is built.

Acceptance criteria:

1. My workspace opens the enabled repos read-only, with search, navigation and history.
2. Edits, commits and pushes are refused, and builds, tests, sandboxes and stagings are not available.
3. I can ask the agent how something works or where a pattern is used; the agent cannot change files.
4. The agent refuses to reproduce the code in bulk.
5. I cannot copy, download, clone or export code, and paste works only into the agent chat.
6. The files I open and my agent conversations are recorded in the audit.

## 3. Send queries to the vendor from the review session — Review and merge — P3

### RV-3 Send a query to the vendor

As a reviewer, I want to ask the vendor about a line of code from the review session, so that I get an answer from the code owner without leaving the code.

Acceptance criteria:

1. I select a line or a range, press *Ask the vendor* and write my question.
2. The query goes at once, without waiting for the company admin, to the request queue of the code owner of that repo in the vendor pages of the Glasshouse portal.
3. The query points to the file and line and never contains code.
4. The answer comes back next to the line as a thread, and I can reply in it.
5. My open queries are listed in the company portal.
6. Every query and answer is recorded in the audit.

Open questions:

1. How Glasshouse stops code from being typed into a query or a finding.

## 4. Record findings on lines of code — Review and merge — P3

### RV-4 Record findings on lines of code

As a reviewer, I want to record findings on lines of code, so that each problem I find is tied to where it is.

Acceptance criteria:

1. I select a line or a range and record a finding with a category (security, defect, quality, licence, question), a severity and a description.
2. The finding points to the file and line and never contains code.
3. Submitting the review is refused for me; the company admin submits it.
4. Once the review is submitted, each finding arrives in the request queue of the code owner of the affected repo.
5. Every finding is recorded in the audit.

Open questions:

1. What the severity scale is.
2. Whether a finding can be edited or withdrawn before the review is submitted.

## 5. Get the findings report — Review and merge — P3

### RV-5 Get the findings report

As a reviewer, I want a findings report from the review, so that the review has a lasting result without any code.

Acceptance criteria:

1. The report holds the findings, the queries, the status of each and the vendor's answers.
2. It refers to the code by file and line and contains no code.
3. Each finding shows its status: *Submitted*, *Needs information*, *Accepted*, *Fixed in <release>* or *Won't fix*.
4. The report is available in the company portal.

Open questions:

1. Whether the report is a snapshot taken at submission or stays up to date as statuses change.
2. Whether the report can be downloaded, or stays in the company portal.
