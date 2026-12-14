# Use Case Model

TITLE: Development of a Web-based Compliance Operations Platform using Offline-First Synchronization for Distributed Teams
TEAM: SOL team

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate account
    a. Sign in with Google
    b. Register account
    c. Show authentication error
B. End session
C. Manage member accounts
D. Manage workspace access
E. Manage requirements
F. Assign work
G. Submit evidence
H. Review submissions
    h. Record review decision
    i. Request correction
I. Resolve corrective actions
J. Filter compliance work
K. Export compliance summary
L. Share guest summary
M. Work offline
N. Enforce access and privacy controls
    n. Check role and organization scope
    o. Apply retention and audit controls
    p. Check consent for secondary use
O. Synchronize changes
    q. Reconcile concurrent changes

## Actors
1. System Administrator
2. Administrator
3. Reviewer
4. Contributor
5. Guest
6. Google Sign-In Service

## Generalizations

## Communications
1 -> {A, B, C, D, E, F, H, I, J, K, L, N}
2 -> {A, B}
3 -> {A, B, E, F, G, H, I, M, N, O}
4 -> {A, B, E, F, G, I, M, N, O}
5 -> {A, B, L, N}
A <- 6
C <- 2
D <- 2
E <- 2
F <- 2
G <- 2
H <- 2
I <- 2
J <- 2
K <- 2
L <- {2, 5}
M <- 2
N <- 2
O <- 2

## Relationships
A -> a
b <- a
c <- a
H -> h
i <- H
N -> {n, o}
p <- N
O -> q

## Specifications
A:
- pre-condition: The user can access Google Sign-In.
- post-condition: The account is authenticated with its assigned role and organization scope.
- exception: If Google Sign-In fails, then show an authentication error on the sign-in page.
B:
- pre-condition: The account has an active session.
- post-condition: The authenticated session is ended.
- exception: If the session cannot be ended, then show an error on the sign-out control.
C:
- pre-condition: The administrator is signed in.
- post-condition: The member account and its organization scope and role reflect the requested change.
- exception: If the requested account change cannot be applied, then show an error on the member accounts page.
D:
- pre-condition: The workspace exists and its subscription status is confirmed outside the app.
- post-condition: The workspace access state reflects the administrator's activation or suspension decision.
- exception: If the subscription status is unconfirmed, then show an access error on the workspace page.
E:
- pre-condition: The user is signed in and authorized to manage requirements in the workspace.
- post-condition: The requirement or internal control reflects the requested create, edit, archive, or restore action.
- exception: If the requirement change cannot be saved, then show an error on the requirements page.
F:
- pre-condition: The requirement or corrective action exists in the workspace.
- post-condition: The selected contributors, owner, and due date are recorded for the assignment.
- exception: If the assignment cannot be saved, then show an error on the assignment page.
G:
- pre-condition: The user can access the assigned work.
- post-condition: The evidence links or files, assessment status, and explanation are recorded.
- exception: If the assigned work is unavailable, then show an error on the assignment page.
H:
- pre-condition: A submission is available to an authorized reviewer.
- post-condition: The review decision and any required comment are recorded.
- exception: If a rejection or correction request has no comment, then show a validation error on the review form.
I:
- pre-condition: Rejected or overdue work has a corrective action.
- post-condition: The corrective action's resolution is recorded.
- exception: If the corrective action is unavailable, then show an error on the corrective action page.
J:
- pre-condition: The user can access the compliance work list.
- post-condition: The list displays current or overdue work matching the selected filters.
- exception: If the work list cannot be loaded, then show an error on the work list page.
K:
- pre-condition: The administrator can access workspace compliance records.
- post-condition: A concise summary of status, ownership, evidence coverage, and overdue work is available for export.
- exception: If the summary cannot be generated, then show an error on the summary page.
L:
- pre-condition: A summary is explicitly approved for guest sharing and contains no restricted details.
- post-condition: The guest can access only the shared non-sensitive summary.
- exception: If the summary contains restricted details, then block sharing and show an error on the sharing page.
M:
- pre-condition: The user has assigned work available in the client and the network is unavailable.
- post-condition: The user's changes to assigned work are stored locally for synchronization.
- exception: If the client cannot store an offline change, then show an error on the assigned work page.
N:
- pre-condition: A user or system operation accesses compliance data.
- post-condition: The system enforces role and organization scope, approved retention limits, audit visibility, and privacy controls.
- exception: If the operation exceeds the user's scope, then deny access and show an error on the requested page.
O:
- pre-condition: The client has pending changes and network connectivity is available.
- post-condition: The system synchronizes changes while preserving record identity, soft deletes, actors, timestamps, and concurrent edits.
- exception: If changes cannot be reconciled, then show a synchronization error on the client.

## Basic flow
A:
1. The user opens the sign-in page. -> The system displays Google Sign-In.
2. The user selects Google Sign-In. -> The authentication service verifies the user's identity.
3. The user completes authentication. -> {"The system registers the account if it is new.", "The system establishes a session with the assigned role and organization scope."}
B:
1. The user selects sign out. -> The system ends the authenticated session.
2. The user returns to the sign-in page. -> The system displays the sign-in options.
C:
1. The administrator opens member accounts. -> The system displays accounts the administrator can manage.
2. The administrator creates or selects an account and chooses the requested change, organization scope, and role. -> The system validates the change.
3. The administrator confirms the change. -> The system saves the member account.
D:
1. The system administrator opens a workspace. -> The system displays its access state.
2. The system administrator records the externally confirmed subscription status and chooses to activate or suspend access. -> The system validates the decision.
3. The system administrator confirms the decision. -> The system saves the workspace access state.
E:
1. The authorized user opens the requirements register. -> The system displays workspace requirements and controls.
2. The authorized user creates, edits, archives, or restores a requirement or control. -> The system applies the requested change.
3. The authorized user confirms the change. -> The system saves the requirement or control.
F:
1. The authorized user opens a requirement or corrective action. -> The system displays its assignment details.
2. The authorized user selects contributors and records an owner and due date. -> The system validates the assignment.
3. The authorized user confirms the assignment. -> The system saves the contributors, owner, and due date.
G:
1. The contributor opens assigned work. -> The system displays the assignment.
2. The contributor adds evidence links or files and records an assessment status and explanation. -> The system validates the submission.
3. The contributor submits the assessment. -> The system records the evidence and assessment.
H:
1. The reviewer opens a submission. -> The system displays its assessment and evidence.
2. The reviewer approves, rejects, or requests correction and enters a comment when required. -> The system validates the decision.
3. The reviewer confirms the decision. -> The system records the review decision and comment.
I:
1. The authorized user opens corrective actions. -> The system displays actions for rejected or overdue work.
2. The user records work completed to resolve an action. -> The system updates the action.
3. The user marks the action resolved. -> The system records its resolution.
J:
1. The administrator opens the compliance work list. -> The system displays current and overdue work.
2. The administrator selects owner, status, requirement, or due-date filters. -> The system displays matching work.
K:
1. The administrator opens compliance summaries. -> The system displays summary options.
2. The administrator requests a concise summary for export. -> The system prepares status, ownership, evidence coverage, and overdue information.
3. The administrator exports the summary. -> The system makes the summary available for export.
L:
1. The system administrator selects an explicitly approved summary for guest sharing. -> The system checks that restricted details are omitted.
2. The system administrator shares the summary with a guest. -> The system grants access only to that summary.
3. The guest opens the shared summary. -> The system displays the non-sensitive summary.
M:
1. The contributor opens assigned work while offline. -> The client displays the available assignment.
2. The contributor creates or edits the assigned work. -> The client stores the change locally.
3. The contributor reconnects to the network. -> The client marks the pending change for synchronization.
N:
1. The user requests compliance data. -> The system checks the user's role and organization scope.
2. The system applies approved retention and audit visibility controls. -> The system permits only authorized data access.
3. The system evaluates any secondary use of personal information. -> The system requires explicit consent before allowing that use.
O:
1. The client detects network connectivity and pending changes. -> The system begins synchronization.
2. The client sends pending changes and requests updates. -> The system checks authorization and record identity.
3. The system reconciles concurrent changes and applies soft-delete state. -> The system preserves server-stamped actors and timestamps.
4. The system returns synchronized records. -> The client updates its local records without restoring deleted records or overwriting dirty changes.
```
