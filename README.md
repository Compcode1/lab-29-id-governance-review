# Entitlement Management — SC-300 Exam-First Study Notes

## Purpose and Exam Context

Microsoft Entra Entitlement Management governs **how access is requested, approved, granted, reviewed, and removed**, especially for **non-admin users and external users**. It does not enforce access at sign-in and does not activate privileged roles. Instead, it controls the **access lifecycle** by wrapping existing permissions (groups, apps, sites) in policy-driven workflows.

For the SC-300 exam, Entitlement Management is tested **not as a generic access control feature**, but as the system Microsoft expects you to use whenever **users request access** in a governed, auditable, and least-privilege manner.

---

## Catalogs — The Governance Boundary

A **catalog** is the foundational object in Entitlement Management. It defines the **governance boundary** for resources.

A catalog determines which resources are allowed to participate in:
- access packages,
- access package assignments,
- access reviews related to entitlement management.

If a resource is **not in a catalog**, it:
- cannot be included in an access package,
- cannot be requested via My Access,
- cannot be governed through entitlement workflows.

This is why SC-300 includes questions about **adding a group to a catalog**. The exam is testing whether you understand that governance is **opt-in** and that catalogs are the prerequisite for any entitlement-based access control.

---

## Why Adding a Resource Is a “Request” (PowerShell and Microsoft Graph)

When adding a resource (such as a group) to a catalog, Microsoft Entra requires the action to be submitted as a **request**, even when performed by an administrator.

This is why PowerShell and Microsoft Graph cmdlets include terms such as:
- `ResourceRequest`
- `Catalog`
- `AdminAdd`

For example, the cmdlet:

`New-MgEntitlementManagementAccessPackageResourceRequestCatalog`

does not assign access. It submits an **admin-approved request** to modify the governance boundary by making a resource governable.

SC-300 is not testing PowerShell syntax. It is testing whether you understand:
- that governance changes are workflow-driven,
- that even admins cannot silently expand governance scope,
- that Microsoft Graph enforces auditability and intent for entitlement operations.

---

## Access Packages — Policy Definitions, Not Access

An **access package** is a definition of access, not an assignment of access.

It specifies:
- which resources would be granted if approved,
- but does not grant access by itself.

An access package can include:
- security groups,
- Microsoft 365 groups,
- enterprise applications,
- other supported resources.

The exam frequently distinguishes between:
- creating an access package,
- requesting an access package,
- assigning an access package.

Access is only granted when an **assignment** exists.

---

## Access Package Assignment Policies — Where the Rules Live

Access package assignment policies define:
- who can request access,
- whether approval is required,
- who approves,
- how long access lasts,
- whether access expires automatically,
- whether justification is required.

SC-300 commonly tests this by using phrases such as:
- “approval workflow”,
- “time-limited access”,
- “self-service access with approval”.

If approval, expiration, or justification is mentioned, the question is testing **assignment policy logic**, not the access package itself.

---

## External Users and My Access

External users who are not yet in the tenant cannot be assigned access directly. Instead, they must **request access**.

This is accomplished through:
- the **My Access portal**,
- typically via a **My Access portal link**.

External users authenticate using:
- federation, or
- one-time passcodes.

They do not use OAuth application flows such as authorization code flow or client credentials flow. SC-300 uses this distinction to test whether you can separate **human access governance** from **application authentication**.

---

## Relationship to Access Reviews

Entitlement Management governs **how access is granted**.  
Access Reviews govern **whether granted access should continue**.

Access reviews can be applied to:
- access package assignments,
- groups included in access packages,
- applications included in access packages.

Because access packages and reviews operate on governable resources, **catalogs are the shared prerequisite**. This relationship is fundamental to exam reasoning, even though the portal surfaces these features separately.

---

## Exam Reasoning Rules for Entitlement Management

Use the following elimination logic on SC-300 questions:

- If the question is about **requesting access**, think Entitlement Management.
- If the question is about **external users requesting access**, think Entitlement Management.
- If the question mentions **approval, expiration, or self-service**, think Entitlement Management.
- If the question is about **sign-in enforcement**, do not choose Entitlement Management.
- If the question is about **admin role activation**, choose PIM instead.
- If PowerShell or Microsoft Graph is mentioned alongside governance, expect **request-based cmdlets**, not direct assignment commands.

---

## Exam Lock-In Statement

Entitlement Management in Microsoft Entra is the system used to govern how users—especially external and non-admin users—request, receive, and lose access through catalogs, access packages, approval workflows, and Microsoft Graph request-based operations, and it is tested on SC-300 as an access lifecycle governance feature rather than a sign-in enforcement mechanism.


# Access Reviews — SC-300 Exam-First Study Notes

## Purpose and Exam Context

Microsoft Entra Access Reviews govern **whether existing access should continue to exist**. They do not grant access, do not enforce sign-in behavior, and do not activate roles. Their sole purpose is to **periodically validate access** and remove access that is no longer justified.

For the SC-300 exam, Access Reviews are tested as a **governance validation mechanism**, not as a security enforcement feature.

---

## The First Critical Exam Distinction: Privileged vs Non-Privileged Access

The most important Access Review distinction on SC-300 is **what type of access is being reviewed**.

### Privileged Access Reviews (PIM-Based)

Access reviews for:
- Microsoft Entra roles (Global Administrator, Security Administrator, etc.)
- Azure RBAC roles (Owner, Contributor, etc.)

These reviews are:
- created and managed in **Privileged Identity Management (PIM)**,
- surfaced under Identity Governance but logically owned by PIM.

If the question mentions:
- admin roles,
- eligible assignments,
- privileged access,

the correct mental model is **PIM access reviews**, not standard Access Reviews.

---

### Non-Privileged Access Reviews (Standard Access Reviews)

Access reviews for:
- security group membership,
- Microsoft 365 group membership,
- enterprise application assignments,
- access package assignments.

These reviews are created and managed under:
**Identity Governance → Access Reviews**.

If the question mentions:
- groups,
- apps,
- access packages,
- regular users,

the correct model is **standard access reviews**.

---

## What Objects Can Be Reviewed (Exam-Relevant Only)

SC-300 expects you to know **exactly what access reviews can evaluate**.

Reviewable:
- security group membership,
- Microsoft 365 group membership,
- enterprise application assignments,
- access package assignments,
- privileged role assignments (via PIM).

Not reviewable:
- Conditional Access policies,
- authentication methods,
- individual permissions,
- sign-in events.

If the question is about **removing access**, not blocking sign-ins, Access Reviews are in scope.

---

## Relationship to Entitlement Management (Critical Exam Connection)

Entitlement Management governs **how access is granted**.  
Access Reviews govern **whether granted access continues**.

Key connection:
- Access packages define access.
- Access package assignments grant access.
- Access reviews validate those assignments over time.

Both features rely on **governable resources**, which means:
> **Resources must already be in a catalog to participate in entitlement-based reviews.**

This shared dependency is implicit in many exam questions.

---

## Who Can Create Access Reviews (Frequently Tested)

Access reviews can be created by:
- Global Administrator,
- Identity Governance Administrator,
- Privileged Role Administrator (for PIM reviews),
- other delegated admin roles depending on scope.

Access reviews are not created by:
- regular users,
- reviewers themselves (unless explicitly allowed).

If the question asks **who configures the review**, the answer will always be an **admin role**, not a reviewer.

---

## Who Can Be a Reviewer (Subtle Exam Area)

SC-300 frequently tests reviewer selection.

Valid reviewers include:
- group owners,
- selected users,
- the user’s manager,
- the users themselves (self-review),
- multi-stage reviewers.

### Multi-Stage Reviews (High-Value Exam Topic)

A **multi-stage review** allows:
- one set of reviewers to review first,
- another set to review after.

Later-stage reviewers **can override decisions** made in earlier stages.

If the question mentions:
- “override decisions”,
- “second-level approval”,

the correct answer is **multi-stage review**.

---

## Review Outcomes and Auto-Apply

After a review completes, results can be:
- auto-applied, or
- manually applied.

Auto-apply means:
- approved access remains,
- denied access is removed automatically.

Access Reviews do not:
- block access at sign-in,
- require MFA,
- change authentication behavior.

If the question is about **real-time enforcement**, Access Reviews are not the answer.

---

## Audit Logs — Where Review Decisions Are Recorded

Access review activity, including:
- approve decisions,
- deny decisions,
- reviewer actions,

is recorded in:
**Microsoft Entra audit logs**.

Not in:
- Azure activity logs,
- Conditional Access insights,
- Microsoft Defender portals.

This is a **commonly tested exam detail**.

---

## Exam Elimination Rules (Very High Value)

Use these rules to eliminate wrong answers quickly:

- If the question says **review** → not Conditional Access.
- If it says **deny decision history** → Microsoft Entra audit logs.
- If it says **override earlier reviewer** → multi-stage review.
- If it says **admin role review** → PIM.
- If it says **request access** → Entitlement Management, not Access Reviews.

---

## Exam Lock-In Statement

Access Reviews in Microsoft Entra are used to periodically validate and potentially remove existing access to groups, applications, access package assignments, and privileged roles, with privileged role reviews managed in PIM and all review activity recorded in Microsoft Entra audit logs.


# Privileged Identity Management (PIM) — SC-300 Exam-First Study Notes

## Purpose and Exam Context

Microsoft Entra Privileged Identity Management (PIM) governs **how privileged roles are activated, controlled, reviewed, and revoked**. PIM does not define permissions and does not replace role-based access control (RBAC). Instead, it wraps **existing powerful roles** in controls that reduce standing privilege and enforce just-in-time access.

For the SC-300 exam, PIM is tested as the **primary control system for privileged roles**, both in Microsoft Entra ID and Azure RBAC.

---

## SimplifyDeep: What PIM Really Does

At its core, PIM answers one question:

**“Who is allowed to become powerful, under what conditions, and for how long?”**

PIM exists because permanent admin access is dangerous. Microsoft assumes:
- privileged access should be **temporary**,
- privileged access should be **auditable**,
- privileged access should require **extra verification**.

PIM enforces those assumptions.

---

## Two Role Universes Managed by PIM (Critical Exam Split)

The first and most important exam distinction in PIM is **which type of role is being managed**.

### Microsoft Entra Roles
Examples:
- Global Administrator
- Security Administrator
- User Administrator
- Conditional Access Administrator

These roles:
- control **identity-level operations**,
- are scoped to the Microsoft Entra tenant,
- are reviewed and activated through **Entra PIM**.

---

### Azure RBAC Roles
Examples:
- Owner
- Contributor
- Reader

These roles:
- control **Azure resource access**,
- are scoped to subscriptions, resource groups, or resources,
- are also governed through **PIM**, but applied to Azure scopes.

**Exam insight**:  
PIM manages *both* Entra roles and Azure roles. The phrase “Azure role” in a question does **not** exclude PIM.

---

## Eligible vs Active Assignments (One of the Most Tested Concepts)

### Eligible Assignment
- User **can activate** the role.
- Role is **not active by default**.
- Activation may require:
  - MFA,
  - justification,
  - approval,
  - time limit.

**Exam rule**:  
If approval or just-in-time access is required → **eligible assignment**.

---

### Active Assignment
- Role is **always active**.
- No activation required.
- No approval.
- Least secure option.

**Exam rule**:  
Active assignments are almost never the correct answer when security or least privilege is mentioned.

---

## Role Activation Controls (What the Exam Tests)

When activating an eligible role, PIM can enforce:

- **Multi-factor authentication (MFA)**
- **Approval workflow**
- **Justification**
- **Time-bound activation**
- **Ticket or business reason (optional)**

If a question says:
- “require approval”,
- “temporary elevation”,
- “reduce standing access”,

PIM activation controls are the target.

---

## PIM and Access Reviews (Critical Connection)

Privileged roles are **reviewed differently** from non-privileged access.

### Privileged Role Reviews
- Created and managed **inside PIM**
- Still conceptually access reviews
- Focus on:
  - who should remain eligible,
  - who should remain active.

This explains why SC-300 questions sometimes say:
> “Create an access review for a Microsoft Entra role”

Correct answer:
- **Privileged Identity Management**

Not:
- Access Reviews blade (that is for non-privileged access).

---

## PIM vs Entitlement Management (Exam Boundary)

This distinction is frequently tested.

### Entitlement Management
- Governs **requesting access**
- Focuses on:
  - groups,
  - apps,
  - packages,
  - external users.

### PIM
- Governs **activating power**
- Focuses on:
  - admin roles,
  - Azure RBAC roles,
  - elevation controls.

**Exam elimination rule**:
- If the question mentions **admins or roles** → PIM.
- If the question mentions **requesting access** → Entitlement Management.

---

## Auditability and Monitoring

PIM actions generate audit data, including:
- role activations,
- approvals,
- denials,
- expirations.

These records are available through:
- Microsoft Entra audit logs,
- PIM activity logs.

If the question asks:
- “who activated a role”,
- “when was admin access used”,

PIM logging is implied.

---

## High-Value Exam Elimination Rules

Use these rules to answer quickly:

- Approval required → eligible assignment.
- Temporary elevation → PIM.
- Admin role review → PIM.
- Azure role with approval → PIM.
- Permanent admin access → not least privilege.

---

## Exam Lock-In Statement

Privileged Identity Management in Microsoft Entra governs the activation, approval, time limitation, and review of privileged Microsoft Entra and Azure RBAC roles, enforcing just-in-time access and reducing standing administrative privilege, and is tested on SC-300 as the primary control mechanism for privileged roles.


# Lifecycle Workflows — SC-300 Exam-First Study Notes

## Purpose and Exam Context

Microsoft Entra Lifecycle Workflows automate **identity-related tasks tied to user lifecycle events**, such as onboarding, role changes, and offboarding. Unlike Entitlement Management or Access Reviews, Lifecycle Workflows do **not govern access decisions**. Instead, they automate **administrative actions** that would otherwise be performed manually.

For the SC-300 exam, Lifecycle Workflows are tested as an **automation feature**, not as an access control or security enforcement mechanism.

---

## SimplifyDeep: What Lifecycle Workflows Really Are

At the simplest level, Lifecycle Workflows answer this question:

**“When something happens to a user, what routine identity tasks should happen automatically?”**

They are:
- event-driven,
- time-based,
- task-oriented.

They do not decide *whether* a user should have access.  
They execute actions *after* a lifecycle event occurs.

---

## Lifecycle Events (Triggers)

Lifecycle Workflows are triggered by **user lifecycle signals**, such as:
- user created (joiner),
- user approaching start date,
- user approaching end date,
- user disabled or removed (leaver),
- custom date attributes.

These triggers are **not security signals** and **not risk signals**. They are identity lifecycle milestones.

---

## Tasks (What Workflows Actually Do)

Tasks are predefined administrative actions, such as:
- adding a user to a group,
- removing a user from a group,
- disabling a user account,
- generating a ticket or notification,
- sending email notifications.

Important exam point:
> Lifecycle Workflows **do not create Conditional Access policies**, **do not assign roles**, and **do not approve access**.

They automate *execution*, not *decision-making*.

---

## Relationship to Other Identity Governance Features (Critical Connection)

Lifecycle Workflows **complement** other governance features; they do not replace them.

### Compared to Entitlement Management
- Entitlement Management governs **who can request access** and **who approves it**.
- Lifecycle Workflows automate **post-decision actions** (for example, adding users to groups).

If the question is about **approval or access requests**, Lifecycle Workflows is not the answer.

---

### Compared to Access Reviews
- Access Reviews validate **whether access should continue**.
- Lifecycle Workflows automate **cleanup or setup tasks** when lifecycle events occur.

If the question is about **reviewing or removing access based on decisions**, Access Reviews is the answer.

---

### Compared to Privileged Identity Management (PIM)
- PIM governs **activation of privileged roles**.
- Lifecycle Workflows do not manage role activation or elevation.

If the question mentions **admin roles, elevation, or approvals**, PIM is the answer.

---

## Licensing Reality (Why You Can’t Open It)

Lifecycle Workflows require a **Microsoft Entra ID Governance license**, which is **separate** from Entra ID P2.

This is expected and **not a problem** for exam preparation.

SC-300 tests:
- understanding of purpose,
- when to use it,
- when *not* to use it.

It does **not** test hands-on configuration depth for Lifecycle Workflows.

---

## Exam Question Patterns to Recognize

Lifecycle Workflows is the correct answer when the question includes phrases like:
- “automate onboarding tasks”,
- “automatically remove users from groups when they leave”,
- “perform actions based on a start or end date”,
- “reduce manual identity administration”.

It is **not** the answer when the question mentions:
- approvals,
- access requests,
- access reviews,
- sign-in enforcement,
- MFA,
- admin role activation.

---

## Exam Elimination Rules (High Value)

- If the question is about **automation**, think Lifecycle Workflows.
- If the question is about **deciding access**, think Entitlement Management.
- If the question is about **validating access**, think Access Reviews.
- If the question is about **privileged roles**, think PIM.
- If the question is about **sign-in behavior**, think Conditional Access.

---

## Exam Lock-In Statement

Lifecycle Workflows in Microsoft Entra automate identity-related administrative tasks tied to user lifecycle events, such as onboarding and offboarding, and are tested on SC-300 as an automation feature that complements—but does not replace—Entitlement Management, Access Reviews, or Privileged Identity Management.

# Identity Governance — SC-300 Exam Traps, Patterns, and Non-Obvious Details

## How SC-300 Really Tests Identity Governance

SC-300 does not test Identity Governance as a philosophical or architectural discipline.  
It tests it as a **decision-routing problem**.

Most questions are effectively asking:

“Which governance system owns this situation?”

Incorrect answers almost always come from choosing the **wrong governance surface**, not from misunderstanding the feature itself.

---

## Entitlement Management — Common Exam Traps

### Trap 1: Confusing Requesting Access with Assigning Access

Entitlement Management is tested whenever the question involves:
- requesting access,
- approvals,
- self-service,
- onboarding,
- external users.

Wrong answers often include:
- Access Reviews,
- Privileged Identity Management (PIM),
- Conditional Access.

Exam rule:
- If the question involves **request + approval**, the answer is Entitlement Management.

---

### Trap 2: Catalog Prerequisite (Frequently Tested Indirectly)

Resources cannot participate in Entitlement Management unless they are in a **catalog**.

The exam often hides this requirement by asking about:
- adding a group to an access package,
- using PowerShell or Microsoft Graph to add a resource.

What is being tested:
- Governance is **opt-in**
- Resources must be explicitly made governable

This explains why PowerShell / Graph cmdlets look indirect and “request-based.”

---

### Trap 3: PowerShell and Microsoft Graph Commands

SC-300 does not test PowerShell syntax.

It tests understanding that:
- governance operations are modeled as **requests**,
- even admin actions follow workflow semantics,
- Microsoft Graph enforces auditability and intent.

If a command looks indirect, that is intentional.

---

## Access Reviews — Common Exam Traps

### Trap 4: Reviewing Access vs Enforcing Access

Access Reviews:
- validate whether access should continue,
- operate after access already exists.

They do not:
- block sign-ins,
- enforce MFA,
- apply Conditional Access.

If the question is about preventing or blocking access, Access Reviews is not the answer.

---

### Trap 5: Multi-Stage Reviews

A very common exam pattern.

Key phrase:
- “A later reviewer can override earlier decisions”

Correct answer:
- **multi-stage access review**

Fallback reviewers and approvers are incorrect in this scenario.

---

### Trap 6: Audit Location

Access review decisions are logged in:
- **Microsoft Entra audit logs**

Not in:
- Azure activity logs,
- Conditional Access reports,
- Microsoft Defender portals.

This is a rote but high-value exam fact.

---

## Privileged Identity Management (PIM) — Common Exam Traps

### Trap 7: Azure Roles vs Microsoft Entra Roles

Both are governed by PIM.

The distinction is **scope**, not governance model.

If approval, activation, eligibility, or elevation is mentioned:
- PIM is the correct answer.

---

### Trap 8: Eligible vs Active Assignments

Extremely common exam pattern.

If the question mentions:
- approval,
- MFA at activation,
- temporary elevation,
- just-in-time access,

The correct answer is:
- **eligible assignment**

Active assignments are rarely correct when security is emphasized.

---

### Trap 9: Role Access Reviews Location

If the question says:
- “Create an access review for a Microsoft Entra role” or
- “Review admin role assignments”

The correct blade is:
- **Privileged Identity Management**

Not the standard Access Reviews blade.

---

## Cross-Domain Governance Trap (Very High Value)

SC-300 often presents multiple governance features that all sound plausible.

The correct strategy is to identify the **phase** being tested:

| Phase | Governance Feature |
|-----|--------------------|
| Request | Entitlement Management |
| Validate | Access Reviews |
| Elevate | Privileged Identity Management |
| Automate | Lifecycle Workflows |

Once the phase is identified, incorrect answers collapse quickly.

---

## Lifecycle Workflows — The Only Exam Trick

Lifecycle Workflows automate actions, not decisions.

They are correct when the question mentions:
- onboarding tasks,
- offboarding cleanup,
- scheduled identity actions.

They are incorrect when the question mentions:
- approvals,
- access requests,
- access reviews,
- role activation,
- sign-in enforcement.

That is the full exam scope.

---

## Final Exam Lock-In

SC-300 tests Identity Governance by forcing you to choose the correct governance system for a specific phase of the access lifecycle. Most incorrect answers fail because they confuse requesting, validating, elevating, and automating access.
