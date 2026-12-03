# Glasshouse user stories: Account manager

## The role

1. The account manager is a person at the vendor who owns the relationship with companies (glossary, section 2).
2. They trigger a company's provisioning once its agreements are signed; enable repos for a company from those the code owners made available; set limits in units, the code access level and the access restriction level as global defaults with per-company overrides; configure access restriction settings; manage workspaces across companies; watch every company's usage and activity and review the audit; and suspend and offboard companies.
3. They work in the vendor pages of the Glasshouse portal under the account manager role. Invitations and the signing of agreements happen outside Glasshouse; the account manager receives the signed documents there and then triggers provisioning in Glasshouse. They never hold Git administration, Git tokens or Token Factory administration, and never read or edit code in Glasshouse.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Trigger a company's provisioning (agreements are signed outside Glasshouse) | Onboard | P1 |
| 2 | Enable repos for a company | Onboard | P1 |
| 3 | Watch every company's usage; adjust limits and levels | Govern | P1 |
| 4 | Set default limits in units and default levels (global defaults, per-company override) | Govern | P2 |
| 5 | Monitor company activity | Govern | P2 |
| 6 | Review the audit | Govern | P2 |
| 7 | Configure access restriction settings (per company, from global defaults) | Govern | P2 |
| 8 | Manage workspaces across companies | Govern | P2 |
| 9 | Suspend and offboard a company | Offboard | P2 |

## 1. Trigger a company's provisioning (agreements are signed outside Glasshouse) — Onboard — P1

### AM-1 Trigger a company's provisioning

As an account manager, I want to trigger a company's provisioning in Glasshouse once I hold its signed agreements, so that the company can start work in Glasshouse.

Acceptance criteria:

1. The account manager receives the signed agreements outside Glasshouse; Glasshouse records no agreements.
2. In the vendor pages, the account manager enters the company's name and its first company admin, and triggers provisioning.
3. The company takes the global defaults for its limits, code access level, access restriction level, access restriction settings and workspace settings, except where the account manager sets an override before triggering.
4. The vendor pages show the progress and result of provisioning; if it fails, they show why, and the account manager can trigger it again.
5. When provisioning succeeds, the first company admin can sign in to the company pages.
6. Every provisioning is recorded in the audit with the account manager's name and the time.

Open questions:

1. Whether repos must be enabled for the company (AM-2) before its provisioning can be triggered.

## 2. Enable repos for a company — Onboard — P1

### AM-2 Enable repos for a company

As an account manager, I want to enable for a company the repos it may work on, from those available in Glasshouse, so that the company gets those repos and no others.

Acceptance criteria:

1. In the vendor pages, the account manager chooses a company and enables repos for it from the repos the code owners made available.
2. An enabled repo is added to the company's company main.
3. The company sees only the repos enabled for it; no one in the company can enable a repo.
4. Every repo enabled is recorded with the account manager's name, the company, the repo and the time.

Open questions:

1. Whether an account manager can later disable a repo for a company, and what then happens to the feature forks that use it.
## 3. Watch every company's usage; adjust limits and levels — Govern — P1

### AM-3 Watch every company's usage and adjust its limits and levels

As an account manager, I want to see every company's usage against its limits and change its limits and levels, so that each company stays within what the vendor agreed to give it.

Acceptance criteria:

1. The vendor pages show every company's usage side by side, in units: vCPU-hours, GB-RAM-hours, storage GB-days, CI runner-minutes, AI tokens, and the number and size of stagings.
2. For each company, each unit is shown against the company's limit for it.
3. The account manager changes a company's limits, code access level or access restriction level; the change applies at once.
4. A changed value is shown as an override of the global default, and the account manager can return it to the default.
5. Every change is recorded in the audit with the old and new value, the account manager's name and the time.

Open questions:

1. What happens to a company's work when it reaches a limit.

## 4. Set default limits in units and default levels (global defaults, per-company override) — Govern — P2

### AM-4 Set the global default limits and levels

As an account manager, I want to set global default limits in units and default levels, so that every company starts from the same settings and I override only what differs.

Acceptance criteria:

1. In the vendor pages, the account manager sets a global default for each limit in units: vCPU-hours, GB-RAM-hours, storage GB-days, CI runner-minutes, AI tokens, and the number and size of stagings.
2. The account manager sets the global default code access level (read-only or full) and access restriction level (basic or restricted).
3. A newly provisioned company takes the global defaults.
4. Changing a default changes it for every company without an override for that setting; a company with an override keeps it.
5. Every change is recorded in the audit with the old and new value, the account manager's name and the time.

## 5. Monitor company activity — Govern — P2

### AM-5 Monitor company activity

As an account manager, I want to see what happens in each company, so that I know how each company is using Glasshouse.

Acceptance criteria:

1. In the vendor pages, the account manager sees every company with the time of its latest activity.
2. The account manager opens one company and sees its activity over a chosen period, newest first.
3. Activity never shows code.

Open questions:

1. What counts as company activity, and how it differs from the audit (AM-6).

## 6. Review the audit — Govern — P2

### AM-6 Review the audit

As an account manager, I want to review the audit, so that I can see who did what, and when, in each company.

Acceptance criteria:

1. In the vendor pages, the account manager sees the audit entries, each with the person, the action, the company and the time.
2. The account manager filters the entries by company, person, kind of action and period.
3. The account manager cannot change or delete an audit entry.
4. Audit entries never show code.

Open questions:

1. Whether the account manager sees the whole audit, including vendor staff's actions, or only the entries about companies.

## 7. Configure access restriction settings (per company, from global defaults) — Govern — P2

### AM-7 Configure access restriction settings

As an account manager, I want to set default access restriction settings and override them for a company, so that each company's access is restricted as the vendor requires.

Acceptance criteria:

1. In the vendor pages, the account manager sets the global default access restriction settings.
2. The account manager overrides the access restriction settings for one company; the vendor pages show which settings are overrides, and the account manager can return each to the default.
3. Access restriction settings apply only to a company at the restricted access level.
4. Every change is recorded in the audit with the old and new value, the account manager's name and the time.

Open questions:

1. Which settings make up the access restriction settings.

## 8. Manage workspaces across companies — Govern — P2

### AM-8 Manage workspaces across companies

As an account manager, I want to see the workspaces of every company and manage their settings, so that each company's developers have the workspaces the vendor agreed to give them.

Acceptance criteria:

1. The vendor pages list every workspace across companies, with its company, its developer and its state.
2. The account manager sets the global default workspace settings.
3. The account manager overrides the workspace settings for one company; the vendor pages show which settings are overrides, and the account manager can return each to the default.
4. The account manager cannot open a workspace or see its code.
5. Every change is recorded in the audit with the account manager's name and the time.

Open questions:

1. Which settings make up the workspace settings.

## 9. Suspend and offboard a company — Offboard — P2

### AM-9 Suspend and offboard a company

As an account manager, I want to suspend a company and to offboard it, so that a company's access can be stopped at once and, when the company leaves, ended for good.

Acceptance criteria:

1. In the vendor pages, the account manager suspends a company; its users lose access to Glasshouse at once.
2. The account manager lifts a suspension; the company's users regain access, and its work is as it was.
3. The account manager offboards only a suspended company; offboarding a company that is not suspended is refused.
4. Offboarding ends all access for the company and removes its workspaces and stagings; its company main is kept for the retention period.
5. Every suspension, lifted suspension and offboarding is recorded in the audit with the account manager's name and the time.

Open questions:

1. How long an offboarded company's company main is kept, and who sets the retention period.

