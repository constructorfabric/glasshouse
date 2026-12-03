# Glasshouse user stories: Operator

## The role

1. The operator is the vendor's people who install and run Glasshouse (glossary, section 2).
2. They install Glasshouse with the installer on Virtuozzo and set it up with the configuration wizard: the Virtuozzo connection, Token Factory and the vendor's identity provider. They manage the Virtuozzo keys and the Token Factory key, keep the workspace image current and offer different releases to different companies, and rehearse the whole chain with a test company.
3. They work in the vendor pages of the Glasshouse portal under the operator role, and on Virtuozzo. They never connect Glasshouse to the vendor's source Git, never provision or offboard a company, and never set a company's limits or levels; those are the account manager's.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Configure the Virtuozzo connection | Set up | P1 |
| 2 | Configure Token Factory | Set up | P1 |
| 3 | Set up Glasshouse with the configuration wizard | Set up | P1 |
| 4 | Install Glasshouse | Set up | P2 |
| 5 | Connect the vendor identity provider | Set up | P2 |
| 6 | Rehearse the whole chain with a test company and mark the instance ready | Set up | P2 |
| 7 | Update the workspace image | Operate and support | P2 |
| 8 | Manage the Virtuozzo keys | Govern | P2 |
| 9 | Manage the Token Factory key | Govern | P2 |
| 10 | Offer different vendor releases to different companies | Stay current | P3 |

## 1. Configure the Virtuozzo connection — Set up — P1

### OP-1 Configure the Virtuozzo connection

As an operator, I want to configure the connection between Glasshouse and the vendor's Virtuozzo, so that Glasshouse can create and run developer workspaces there.

Acceptance criteria:

1. In the vendor pages, the operator enters the Virtuozzo endpoint and the Virtuozzo keys Glasshouse uses.
2. When the operator saves the connection, Glasshouse tests it and shows the result; if the test fails, it shows why and keeps the previous connection.
3. The vendor pages show the state of the connection at any time.
4. After a key is saved, its value is never shown again.
5. Every change to the connection is recorded in the audit with the operator's name and the time.

## 2. Configure Token Factory — Set up — P1

### OP-2 Configure Token Factory

As an operator, I want to configure the connection between Glasshouse and Token Factory, so that the coding agents in developers' workspaces can use models.

Acceptance criteria:

1. In the vendor pages, the operator enters the Token Factory endpoint and the Token Factory key.
2. When the operator saves the connection, Glasshouse tests it and shows the result; if the test fails, it shows why and keeps the previous connection.
3. The operator chooses which Token Factory models the coding agents may use.
4. The Token Factory key is never shown in the company pages or in a workspace; developers hold no model credentials.
5. Every change is recorded in the audit with the operator's name and the time.

## 3. Set up Glasshouse with the configuration wizard — Set up — P1

### OP-3 Set up Glasshouse with the configuration wizard

As an operator, I want a configuration wizard to take me through setting up Glasshouse, so that I configure every connection Glasshouse needs, in order, before the first company arrives.

Acceptance criteria:

1. The operator opens the configuration wizard from the vendor pages.
2. The wizard takes the operator through the Virtuozzo connection (OP-1), Token Factory (OP-2) and, once it is available, the vendor identity provider (OP-5).
3. Each step checks what the operator entered before the operator can go on to the next one, and says what is wrong.
4. The wizard shows which steps are done and which remain.
5. The operator can return to any finished step later and change its settings.

## 4. Install Glasshouse — Set up — P2

### OP-4 Install Glasshouse on Virtuozzo

As an operator, I want to install Glasshouse on the vendor's Virtuozzo with the Glasshouse installer, so that the vendor has a running Glasshouse to set up.

Acceptance criteria:

1. The operator runs the Glasshouse installer and gives it the Virtuozzo credentials.
2. The installer checks the Virtuozzo credentials before it changes anything, and stops with the reason if they do not work.
3. The installer creates the whole of Glasshouse on Virtuozzo in one run and shows the progress of each step.
4. When the installer finishes, it shows the address of the Glasshouse portal.
5. After installation, the operator opens the vendor pages and starts the configuration wizard (OP-3).

Open questions:

1. How the first operator signs in to the vendor pages before the vendor identity provider is connected (OP-5).

## 5. Connect the vendor identity provider — Set up — P2

### OP-5 Connect the vendor identity provider

As an operator, I want to connect the vendor's identity provider to Glasshouse, so that vendor staff sign in to the vendor pages with their usual work account.

Acceptance criteria:

1. In the vendor pages, the operator enters the settings of the vendor's identity provider.
2. Before the connection is switched on, the operator runs a test sign-in; if it fails, Glasshouse shows why and does not switch the connection on.
3. Once the connection is on, vendor staff sign in to the vendor pages with their usual work account.
4. Someone disabled in the vendor's identity provider can no longer sign in to the vendor pages.
5. Every change to the connection is recorded in the audit with the operator's name and the time.

Open questions:

1. How vendor staff get their role (operator, code owner or account manager) when they sign in through the vendor identity provider.

## 6. Rehearse the whole chain with a test company and mark the instance ready — Set up — P2

### OP-6 Rehearse with a test company and mark the instance ready

As an operator, I want to rehearse the whole chain with a test company and then mark the instance ready, so that no company starts on a Glasshouse that has not worked from end to end.

Acceptance criteria:

1. The vendor pages list the steps of the chain; the operator records each step for the test company as passed or failed.
2. A failed step can be run again and recorded again.
3. The operator can mark the instance ready only when every step has passed; otherwise Glasshouse refuses and names the steps that have not.
4. The vendor pages show whether the instance is ready, who marked it ready and when.

Open questions:

1. Which steps make up the whole chain.
2. Who provisions and later offboards the test company, given that the operator never provisions or offboards a company.
3. Whether provisioning a real company is refused until the instance is marked ready.

## 7. Update the workspace image — Operate and support — P2

### OP-7 Update the workspace image

As an operator, I want to update the workspace image, so that developers' workspaces have the tools the product currently needs.

Acceptance criteria:

1. The operator registers a new version of the workspace image in the vendor pages; the vendor pages list each version with its number, its date and who registered it.
2. New workspaces start from the newest registered version.
3. An existing workspace moves to the new version the next time it is recreated; the developer's work in Git is kept.
4. A workspace started from any version has no internet access and no terminal, and holds no Git or model credentials.

Open questions:

1. Whether the operator can move existing workspaces to a new version at once, without waiting for them to be recreated.

## 8. Manage the Virtuozzo keys — Govern — P2

### OP-8 Manage the Virtuozzo keys

As an operator, I want to add, replace and remove the Virtuozzo keys Glasshouse uses, so that access to Virtuozzo stays under the vendor's control and a key can be changed without reinstalling Glasshouse.

Acceptance criteria:

1. The vendor pages show each Virtuozzo key by name, with when it was set and who set it; its value is never shown after it is saved.
2. The operator replaces a key; Glasshouse checks the new key against Virtuozzo, refuses it if the check fails, and keeps the old key in use.
3. The operator removes a key; Glasshouse stops using it at once.
4. Only the operator role can change the Virtuozzo keys; no other vendor role and no one in a company can see or change them.
5. Every change is recorded in the audit by key name, never by value.

## 9. Manage the Token Factory key — Govern — P2

### OP-9 Manage the Token Factory key

As an operator, I want to replace and remove the Token Factory key Glasshouse uses, so that model access stays under the vendor's control and the key can be changed without reinstalling Glasshouse.

Acceptance criteria:

1. The vendor pages show the Token Factory key by name, with when it was set and who set it; its value is never shown after it is saved.
2. The operator replaces the key; Glasshouse checks the new key against Token Factory, refuses it if the check fails, and keeps the old key in use.
3. The operator removes the key; Glasshouse stops using it at once, and coding agents have no model access until a new key is set.
4. Only the operator role can change the Token Factory key; no other vendor role and no one in a company can see or change it.
5. Every change is recorded in the audit by key name, never by value.

Open questions:

1. Whether replacing the Token Factory key interrupts coding agents that are in use at that moment.

## 10. Offer different vendor releases to different companies — Stay current — P3

### OP-10 Choose the vendor release offered to each company

As an operator, I want to choose which vendor release each company is offered, so that each company moves onto the release chosen for it.

Acceptance criteria:

1. The vendor pages show, for each company, the vendor release offered to it and the vendor release its company main is on.
2. The operator chooses the release offered to a company from the vendor releases the code owners have pushed to Glasshouse.
3. A company sees only the release offered to it, with its description of what changed.
4. Every change is recorded with the operator's name and the time.

Open questions:

1. Whether a company can be offered a release older than the one its company main is on.
2. How many vendor releases Glasshouse keeps available at once.
