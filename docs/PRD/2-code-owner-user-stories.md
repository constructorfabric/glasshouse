# Glasshouse user stories: Code owner

## The role

1. The code owner is a person at the vendor who owns part of the product's code (glossary, section 2).
2. They push each vendor release into Glasshouse with a description of what changed; configure build recipes, how stagings are deployed and updated, seed data, and the developer kit and mock packs; make repos available in Glasshouse; add packages and registries to the proxy; and set the project documentation and the vanilla data companies may see. They get access to a company's fork to review it and its merge requests, and later answer upstream inclusion requests, review queries and findings.
3. They work in the vendor's own source control and pipeline outside Glasshouse, and in the vendor pages of the Glasshouse portal under the code owner role. They copy, download and clone code only in the vendor's source Git, never in Glasshouse; hold no Git or Token Factory administration; and never merge into a company main.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Configure build recipes | Set up | P1 |
| 2 | Configure how stagings are deployed and updated | Set up | P1 |
| 3 | Make repos available in Glasshouse | Set up | P1 |
| 4 | Push a vendor release into Glasshouse, with a description of what changed | Stay current | P1 |
| 5 | Configure the developer kit and mock packs | Set up | P2 |
| 6 | Add a new package or registry to the proxy | Set up | P2 |
| 7 | Set project documentation and vanilla data exposure | Set up | P2 |
| 8 | Get access to a company's fork to review it and its merge requests | Review and merge | P2 |
| 9 | Configure seed data | Set up | P3 |
| 10 | Answer review queries and findings | Review and merge | P3 |
| 11 | Answer upstream inclusion requests | Stay current | P3 |

## 1. Configure build recipes — Set up — P1

### CO-1 Configure the build recipe for a repo

As a code owner, I want to set the build recipe for each repo I own, so that Glasshouse can build and test it for companies.

Acceptance criteria:

1. In the vendor pages, the code owner sets for each of their repos how it is built, how it is tested and which images it produces.
2. The code owner runs a recipe on the current vendor release and sees whether the build and the tests passed, with the log.
3. A build fetches packages only through the package proxy; if a package is missing, the build fails and the log names it.
4. A changed recipe applies from the next build; every change is recorded with the code owner's name and the time.

## 2. Configure how stagings are deployed and updated — Set up — P1

### CO-2 Configure how stagings are deployed and updated

As a code owner, I want to define how a staging is deployed and how it is updated, so that every company's staging is a working full copy of the platform.

Acceptance criteria:

1. In the vendor pages, the code owner sets the definition by which the whole platform is deployed to a staging.
2. The code owner sets how a fork's changed services replace the company main's in a staging.
3. The code owner sets how a staging is updated when its company moves to a new vendor release, and how a failed update is rolled back.
4. A changed definition applies to stagings deployed or updated after the change; every change is recorded with the code owner's name and the time.

Open questions:

1. Who owns the deployment definition, given that the platform spans repos owned by several code owners.

## 3. Make repos available in Glasshouse — Set up — P1

### CO-3 Make repos available in Glasshouse

As a code owner, I want to make the repos companies may work on available in Glasshouse, so that account managers can enable them for companies.

Acceptance criteria:

1. In the vendor pages, the code owner marks which repos pushed into Glasshouse are available to companies, with a short description of each.
2. A repo that is not made available cannot be enabled for any company.
3. Account managers see the list of available repos with their descriptions.
4. Every change is recorded with the code owner's name, the repo and the time.

Open questions:

1. Whether a code owner can make available only the repos they own, or any repo.
2. Whether a code owner can withdraw a repo's availability, and what then happens to companies that already have it.

## 4. Push a vendor release into Glasshouse, with a description of what changed — Stay current — P1

### CO-4 Push a vendor release with a description of what changed

As a code owner, I want to push each vendor release from the vendor's own source control into Glasshouse with a description of what changed, so that companies get the release and know what it brings.

Acceptance criteria:

1. The code owner starts the push from the vendor's own source control, outside Glasshouse, into Glasshouse.
2. The push carries the description of what changed; a push without one is refused.
3. The push is the only way vendor code reaches Glasshouse; Glasshouse never connects to or pulls from the vendor's Git.
4. The vendor pages show each push with its release, its repos, the time, and whether it was received or refused, with the reason for a refusal.

Open questions:

1. Whether the code owner can correct the description of what changed after the push.

## 5. Configure the developer kit and mock packs — Set up — P2

### CO-5 Publish the developer kit and mock packs

As a code owner, I want to publish the developer kit and a mock pack for each vendor release, so that developers can build and test against the platform without running all of it.

Acceptance criteria:

1. The code owner publishes the developer kit for a vendor release: its API specifications, SDK and client packages.
2. The code owner publishes a mock pack for each vendor release, to stand in for the platform services a sandbox does not run.
3. Each developer kit and mock pack belongs to one vendor release; a company gets the ones for the release its company main is on.
4. The vendor pages show, for each vendor release, whether its developer kit and mock pack are published.

Open questions:

1. Whether a company may use the developer kit and mock pack outside Glasshouse.

## 6. Add a new package or registry to the proxy — Set up — P2

### CO-6 Add a package or registry to the proxy

As a code owner, I want to add a package or a public registry to the package proxy, so that builds and sandboxes that need it can fetch it without access to the internet.

Acceptance criteria:

1. In the vendor pages, the code owner adds a package or a registry to the package proxy.
2. The vendor pages list everything the proxy serves, with who added each entry and when.
3. Once added, builds and sandboxes fetch the package or registry through the proxy, which is read-only for them.
4. A package the proxy does not serve cannot be fetched; workspaces have no other route to the internet.

Open questions:

1. Whether a package is checked before the proxy serves it.
2. Whether an added package or registry is served to every company or only to chosen ones.

## 7. Set project documentation and vanilla data exposure — Set up — P2

### CO-7 Set the project documentation and the vanilla data companies may read

As a code owner, I want to set the project documentation companies see and the vanilla data they may read, so that developers understand the code they work on and see only the platform data the vendor chose to open.

Acceptance criteria:

1. In the vendor pages, the code owner sets the project documentation for each repo.
2. A company sees the documentation only for the repos enabled for it.
3. Vanilla data is closed by default; the code owner chooses which tables or views companies may read on their stagings.
4. Exposed vanilla data is read-only; any write to it is refused.
5. Every change is recorded with the code owner's name and the time.

Open questions:

1. Whether the vanilla data exposed is set once for all companies or per company.

## 8. Get access to a company's fork to review it and its merge requests — Review and merge — P2

### CO-8 Review a company's fork and its merge requests

As a code owner, I want access to a company's fork, so that I can review its code and its merge requests.

Acceptance criteria:

1. Once access is given, the code owner opens the company's fork from the vendor pages.
2. The code owner reads the fork's code and its merge requests, and comments on them.
3. The code owner cannot merge into the company main.
4. In Glasshouse, the code owner cannot copy, download, clone or export the fork's code.
5. Every access is recorded with the code owner, the company, the fork and the time.

Open questions:

1. Who gives a code owner access to a company's fork.

## 9. Configure seed data — Set up — P3

### CO-9 Configure the seed data

As a code owner, I want to provide the seed data that stagings and sandboxes start with, so that companies test on realistic data and never on production data.

Acceptance criteria:

1. In the vendor pages, the code owner adds seed data sets and names each one.
2. Seed data sets hold synthetic data only; production data never comes into Glasshouse.
3. The code owner sets the snapshot a staging returns to when it is reset.
4. A new version of a set applies to stagings deployed or reset after the change; running stagings keep their data until then.
5. Every change is recorded with the code owner's name and the time.

## 10. Answer review queries and findings — Review and merge — P3

### CO-10 Answer review queries and findings

As a code owner, I want to answer the review queries and findings companies send, so that a company reviewing the code gets answers from the person who owns it.

Acceptance criteria:

1. Review queries and findings arrive in the code owner's request queue in the vendor pages.
2. Each item shows the company, the repo, the line of code it refers to and its text.
3. The code owner answers a query or a finding in the queue; the company sees the answer.
4. The queue shows which items are open and which are answered.
5. Every answer is recorded with the code owner's name and the time.

## 11. Answer upstream inclusion requests — Stay current — P3

### CO-11 Answer an upstream inclusion request

As a code owner, I want to answer a company's request to include its changes in the vendor's product, so that the company knows whether the vendor takes its work.

Acceptance criteria:

1. Upstream inclusion requests arrive in the code owner's request queue in the vendor pages.
2. Each request shows the company, the changes, and the company's description of what they do and why.
3. The code owner reviews the changes in Glasshouse and cannot copy, download, clone or export them.
4. The code owner can ask the company a question; the request stays open until it is answered.
5. The code owner accepts or declines the request, with a reason when declining; the company sees the answer.

Open questions:

1. How accepted changes reach the vendor's source Git, given that the code owner never copies code out of Glasshouse and Glasshouse never connects to the vendor's Git.
