# Glasshouse user stories: Company admin

## The role

1. The company admin is the person who runs a company in Glasshouse (glossary, section 2). A company can have more than one.
2. They accept the terms and conditions and complete onboarding; invite developers with permission presets and manage each user's permissions and limits; request, resize, schedule and delete stagings; watch the company's usage; set the company's review rules, including whether the Glasshouse AI review is required; publish company releases; and remove developers. Later they connect the company's identity provider, manage devices, rebase the company main onto a new vendor release, set up own services, request upstream inclusion, view the company audit, and submit read-only code reviews to the vendor.
3. Their access starts once the vendor has provisioned the company. They work in the company portal, in Construct Browser on an enrolled device. They never hold Git admin access, Git tokens, repository URLs, Token Factory admin access or model keys, and can never copy, download, clone or export the vendor's code. They cannot enable repos or change the company's levels or limits; the vendor decides.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Accept the invitation and complete onboarding (scope: accepting the terms and conditions) | Onboard | P1 |
| 2 | Invite developers with permission presets | Onboard | P1 |
| 3 | Manage permissions and limits per user | Govern | P1 |
| 4 | Set the company's review rules | Review and merge | P2 |
| 5 | Request, resize, schedule and delete stagings | Stage | P2 |
| 6 | Publish a company release | Release and install | P2 |
| 7 | Rebase the company main onto a new vendor release | Stay current | P2 |
| 8 | Watch the company's usage | Govern | P2 |
| 9 | Remove a developer | Offboard | P2 |
| 10 | Connect the company identity provider | Onboard | P3 |
| 11 | Set up own services: push-only targets, approve exports | Code | P3 |
| 12 | Submit a read-only code review to the vendor | Review and merge | P3 |
| 13 | Request upstream inclusion of merged features | Stay current | P3 |
| 14 | Manage devices and the company device policy | Govern | P3 |
| 15 | View the company audit | Govern | P3 |

## 1. Accept the invitation and complete onboarding (scope: accepting the terms and conditions) — Onboard — P1

### CA-1 Accept the terms and conditions at first sign-in

As a company admin, I want to accept the terms and conditions when I first sign in to the provisioned company, so that I can start running the company in Glasshouse.

Acceptance criteria:

1. The company admin can sign in only once the vendor has provisioned the company; Glasshouse sends no invitation.
2. At first sign-in, Glasshouse shows the terms and conditions before anything else.
3. Until the company admin accepts them, Glasshouse shows no administration page, repo, workspace, staging or code.
4. Once they are accepted, the company portal opens, and the terms and conditions are not shown again at later sign-ins.
5. Glasshouse records who accepted the terms and conditions, and when.

Open questions:

1. How does the first company admin get their sign-in details, since Glasshouse sends no invitation?
2. Does the first sign-in work in any browser, or only in Construct Browser on an enrolled device, which the company admin has not enrolled yet?
3. When the terms and conditions change, must the company admin accept the new version?

## 2. Invite developers with permission presets — Onboard — P1

### CA-2 Invite a developer with a preset

As a company admin, I want to invite a developer by email with a permission preset, so that they start with suitable access without my setting each permission.

Acceptance criteria:

1. In the company portal, the company admin invites a person by email address and chooses one preset: Developer, Lead or Company admin.
2. The chosen preset sets the person's starting permissions.
3. The invited person appears in the company portal's user list as Invited until they first sign in.
4. No preset grants Git or model credentials, or any way to copy, download, clone or export the vendor's code.

Open questions:

1. What does each preset (Developer, Lead, Company admin) set by default?
2. Can the company admin resend or withdraw an invitation, and does it expire?

## 3. Manage permissions and limits per user — Govern — P1

### CA-3 Set each user's permissions and limits

As a company admin, I want to set each user's permissions and their share of the company's limits, so that each person has the access and resources their work needs.

Acceptance criteria:

1. For each user, the company admin changes any permission in the company portal: repos, code access, review and merge, stagings, staging data, releases and installs, and company administration.
2. A user's code access cannot be set higher than the company's code access level.
3. The company admin splits the company's limits among users, per user, in units: vCPU-hours, GB-RAM-hours, storage GB-days, CI runner-minutes and AI tokens.
4. The company admin sees the company's levels and limits but cannot change them; the vendor sets them.
5. No permission grants Git or model credentials, or any way to copy, download, clone or export the vendor's code.

Open questions:

1. Can the users' limits add up to more than the company's limits, or is that refused?
2. What happens to a user's work when they reach one of their limits?

## 4. Set the company's review rules — Review and merge — P2

### CA-4 Set the company's review rules

As a company admin, I want to set the company's review rules, so that every merge request gets the review the company requires before it lands in the company main.

Acceptance criteria:

1. In the company portal, the company admin sets how many approvals a merge request needs; the default is one, not from the author.
2. The number of approvals cannot be set below one.
3. The company admin sets whether the Glasshouse AI review is advisory or a required check.
4. A merge request that does not meet the company's review rules does not enter the merge queue.

Open questions:

1. Can review rules differ per repo, or is there one set of rules for the whole company?
2. Does a change to the rules apply to merge requests already open, or only to new ones?

## 5. Request, resize, schedule and delete stagings — Stage — P2

### CA-5 Manage the company's stagings

As a company admin, I want to request, resize, schedule and delete the company's stagings, so that the company has the stagings its work needs within its limits.

Acceptance criteria:

1. In the company portal, the company admin requests a staging with a name, a size and a sleep schedule, and the staging is created.
2. The company admin resizes or deletes any of the company's stagings in the company portal.
3. The company admin changes a staging's sleep schedule, and the staging sleeps on that schedule.
4. A request or resize beyond the company's limits on the number and size of stagings is refused.
5. The company admin cannot raise the company's staging limits; the vendor sets them.

Open questions:

1. What happens to a staging's data when the staging is deleted?
2. Can a staging that a developer is using be resized or deleted, and is the developer told?
3. Can the company admin ask the vendor for higher staging limits in Glasshouse, or only outside it?

## 6. Publish a company release — Release and install — P2

### CA-6 Publish a release

As a company admin, I want to publish a release of the company main, so that the company's installations can run its customised product.

Acceptance criteria:

1. In the company portal, the company admin picks a commit of the company main and presses Publish release.
2. The company admin sees the result of each automatic check on the release.
3. The release publishes once its automatic checks pass, with no approval step; a release that fails a check is not published.

Open questions:

1. Which automatic checks run on a company release?
2. Can the company admin withdraw a published release?

## 7. Rebase the company main onto a new vendor release — Stay current — P2

### CA-7 Rebase the company main onto a new vendor release

As a company admin, I want to rebase the company main onto a new vendor release, so that the company's work sits on the vendor's latest code.

Acceptance criteria:

1. When the vendor pushes a new release, the company portal shows the company admin the vendor's description of what changed.
2. Only the company admin can start the rebase of the company main; developers cannot.
3. If the rebase conflicts with the company's work, the company admin resolves the conflicts in the web IDE, or aborts and the company main stays as it was.
4. The company main changes only once the rebased code builds and passes its tests; otherwise it stays as it was.

Open questions:

1. Must the company rebase onto every vendor release, or can it stay on an older one, and for how long?
2. Can developers merge into the company main while a rebase runs?

## 8. Watch the company's usage — Govern — P2

### CA-8 See the company's usage

As a company admin, I want to see the company's usage, so that I can tell how much of the company's limits is used and by whom.

Acceptance criteria:

1. The company portal shows the company's usage in units: vCPU-hours, GB-RAM-hours, storage GB-days, CI runner-minutes, AI tokens, and the number and size of stagings.
2. Usage is shown against the company's limits and against each user's limits.
3. Usage is broken down per user and per staging.
4. Usage is shown in units only, with no money amounts.
5. The company admin sees only the company's own usage, never another company's.

## 9. Remove a developer — Offboard — P2

### CA-9 Remove a developer who leaves

As a company admin, I want to remove a developer from the company, so that they lose all access to the company in Glasshouse at once.

Acceptance criteria:

1. The company admin removes the developer in the company portal, and the developer's state becomes Removed.
2. The removed developer's workspace and devices are revoked, and their open sessions end at once.
3. The removed developer can no longer sign in to the company.
4. The developer's merged work stays in the company main.
5. For each of the developer's open feature forks, the company admin either gives it to another developer or closes it.

Open questions:

1. To whom can an open feature fork be given: any user permitted on its repos?
2. What happens to stagings the removed developer holds?

## 10. Connect the company identity provider — Onboard — P3

### CA-10 Connect the company's identity provider

As a company admin, I want to connect the company's identity provider, so that the company's users sign in to Glasshouse with the accounts the company controls.

Acceptance criteria:

1. The company admin connects the identity provider in the company portal, with SAML or OpenID Connect.
2. A test sign-in confirms the connection works before the company's users depend on it.
3. Connecting the identity provider gives no one access: each user still needs an invitation from the company admin.
4. A user the company disables in its identity provider can no longer sign in to Glasshouse.
5. Signing in through the identity provider does not open code on its own: the user still needs Construct Browser on an enrolled device.

Open questions:

1. What happens to users who already have accounts hosted by Glasshouse when the company connects its identity provider later?
2. Must the vendor approve the connection before it is used?

## 11. Set up own services: push-only targets, approve exports — Code — P3

### CA-11 Bring own services in and approve their export

As a company admin, I want to create a push-only target for the company's own services and approve exports of own-service repos, so that the company can bring its own services into Glasshouse and take its own code out.

Acceptance criteria:

1. In the company portal, the company admin creates a push-only target for the company's own built services and gets a credential for it, shown once.
2. The credential can only push into that target: it cannot pull, list or read any image, the company's or the vendor's.
3. An own-service repo leaves Glasshouse only after the company admin approves its export.
4. An export is refused when its check finds the vendor's code or secrets in it, and the company admin is told why.
5. The company main and feature forks, which hold the vendor's code, can never be exported.

Open questions:

1. Who starts an export that the company admin approves: any developer, or only the company admin?
2. Where does an approved export go: a download, a push to the company's own source control, or both?
3. Must the vendor also approve an export?

## 12. Submit a read-only code review to the vendor — Review and merge — P3

### CA-12 Submit the company's review findings to the vendor

As a company admin of a read-only company, I want to submit the company's code review findings to the vendor, so that the vendor receives them and can answer each one.

Acceptance criteria:

1. The company admin sees the findings the company's reviewers recorded, each referring to a file and line.
2. Only the company admin can submit the review, from the company portal.
3. Each submitted finding reaches the vendor in the vendor pages of the Glasshouse portal.
4. Each finding shows its status as the vendor answers: Submitted, Needs information, Accepted, Fixed in a named release, or Won't fix.
5. A finding never holds code, and the company admin cannot copy, download or export the code under review.

Open questions:

1. Can the company admin edit or remove a reviewer's finding before submitting the review?
2. Is the review submitted as a whole, or can the company admin submit findings in groups?

## 13. Request upstream inclusion of merged features — Stay current — P3

### CA-13 Ask the vendor to include merged features

As a company admin, I want to ask the vendor to include features the company has merged into its company main, so that the company no longer has to carry them on top of each vendor release.

Acceptance criteria:

1. In the company portal, the company admin picks merged features from the company main and sends a request to the vendor.
2. The company admin describes, in their own words, what the change does and why it belongs in the vendor's product.
3. Only the company admin can send a request.
4. Sending a request pushes nothing into the vendor's source control.
5. The request shows the vendor's answer: accepted, with the target release when known, or declined, with the reason.

Open questions:

1. Can the company admin withdraw or change a request after sending it?
2. When the vendor ships its own version of an included feature, what happens to the company's version in the company main?

## 14. Manage devices and the company device policy — Govern — P3

### CA-14 Manage the company's devices and device policy

As a company admin, I want to see and revoke the company's enrolled devices and set the company's device policy, so that code opens only on devices the company trusts.

Acceptance criteria:

1. The company portal lists every enrolled device in the company, each tied to one user, with whether it meets the device policy.
2. The company admin can revoke any device in the company, and revoking ends its open sessions at once.
3. The company admin can make the company's device policy stricter than the vendor's minimum; a change that would make it weaker is refused.
4. A device that does not meet the policy cannot open the company portal until it is fixed, and its user is told why.

Open questions:

1. Which settings can the company's device policy make stricter?
2. When the company tightens its policy, are enrolled devices checked at once or at their next sign-in?

## 15. View the company audit — Govern — P3

### CA-15 View the company's audit

As a company admin, I want to view the company's audit, so that I can answer who did what in the company and when.

Acceptance criteria:

1. The company admin views the company's audit in the company portal.
2. Each entry shows who acted, what they did and when.
3. The company admin sees only the company's own audit, never another company's.
4. The company admin cannot change or delete audit entries.

Open questions:

1. Which events does the company admin see: administrative changes only, or also developers' work, such as files opened and agent conversations?
2. Can the company admin filter or export the audit?
3. How long is the company's audit kept?
