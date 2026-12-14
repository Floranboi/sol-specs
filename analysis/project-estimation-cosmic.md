# Project Estimation (COSMIC)

TITLE: Development of a Web-based Compliance Operations Platform using Offline-First Synchronization for Distributed Teams
TEAM: SOL team

## Estimate

```
# Project Estimation (Target)
Development of a Web-based Compliance Operations Platform using Offline-First Synchronization for Distributed Teams

## Data List
Account
Workspace
Requirement
Assignment
Evidence
Assessment
Review
Corrective Action
Compliance Summary

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate account,Resolve account access,Back-end,Google Sign-In returns a verified identity,Google Sign-In Service
Authenticate account: Sign in with Google,Start Google sign-in,,User selects Google Sign-In,User
Authenticate account: Register account,Register new account,Back-end,First successful sign-in for a new account,Google Sign-In Service
Authenticate account: Show authentication error,,,,
End session,,,,
Manage member accounts,View member accounts,Back-end,Administrator opens member accounts,Administrator
Manage member accounts,Create member account,Back-end,Administrator confirms a new member account,Administrator
Manage member accounts,Update member account,Back-end,Administrator confirms account details or role changes,Administrator
Manage member accounts,Deactivate member account,Back-end,Administrator confirms account deactivation,Administrator
Manage workspace access,View workspace access,Back-end,System Administrator opens a workspace,System Administrator
Manage workspace access,Provision workspace,Back-end,System Administrator confirms workspace creation,System Administrator
Manage workspace access,Record subscription status,Back-end,System Administrator records externally confirmed subscription status,System Administrator
Manage workspace access,Activate workspace access,Back-end,System Administrator confirms workspace activation,System Administrator
Manage workspace access,Suspend workspace access,Back-end,System Administrator confirms workspace suspension,System Administrator
Manage requirements,View requirements register,Back-end,Authorized user opens the requirements register,Administrator
Manage requirements,Create requirement,Back-end,Authorized user confirms a new requirement,Administrator
Manage requirements,Edit requirement,Back-end,Authorized user confirms requirement changes,Administrator
Manage requirements,Archive requirement,Back-end,Authorized user confirms requirement archival,Administrator
Manage requirements,Restore requirement,Back-end,Authorized user confirms requirement restoration,Administrator
Assign work,View assignment details,Back-end,Authorized user opens an assignment,Administrator
Assign work,Create assignment,Back-end,Authorized user confirms an assignment,Administrator
Assign work,Update assignment,Back-end,Authorized user confirms contributor owner or due-date changes,Administrator
Submit evidence,View assigned work,Back-end,Contributor opens assigned work,Contributor
Submit evidence,Attach evidence,Back-end,Contributor confirms evidence links or files,Contributor
Submit evidence,Record assessment,Back-end,Contributor saves assessment status and explanation,Contributor
Submit evidence,Submit assessment,Back-end,Contributor submits assigned work for review,Contributor
Review submissions,View submission,Back-end,Reviewer opens a submission,Reviewer
Review submissions: Record review decision,Approve submission,Back-end,Reviewer confirms approval,Reviewer
Review submissions: Record review decision,Reject submission,Back-end,Reviewer confirms rejection,Reviewer
Review submissions: Request correction,Request correction,Back-end,Reviewer submits a correction request with a comment,Reviewer
Resolve corrective actions,View corrective actions,Back-end,Authorized user opens corrective actions,Contributor
Resolve corrective actions,Update corrective action,Back-end,User records corrective-action work,Contributor
Resolve corrective actions,Resolve corrective action,Back-end,User marks a corrective action resolved,Contributor
Filter compliance work,Filter work list,Back-end,Administrator applies work-list filters,Administrator
Export compliance summary,Generate compliance summary,Back-end,Administrator requests a compliance summary,Administrator
Export compliance summary,Export compliance summary,Back-end,Administrator exports a generated summary,Administrator
Share guest summary,Share approved summary,Back-end,System Administrator shares an approved summary,System Administrator
Share guest summary,View shared summary,Back-end,Guest opens a shared summary,Guest
Work offline,Save offline assigned-work changes on Android,Front-end (Android),Contributor saves assigned-work changes while offline,Contributor
Work offline,Save offline assigned-work changes on Web,Front-end (Web),Contributor saves assigned-work changes while offline,Contributor
Enforce access and privacy controls,Enforce scoped data access,Back-end,User requests compliance data,User
Enforce access and privacy controls: Check role and organization scope,Check requested record scope,Back-end,User requests an organization-scoped record,User
Enforce access and privacy controls: Apply retention and audit controls,,,,
Enforce access and privacy controls: Check consent for secondary use,,,,
Synchronize changes,Push pending changes,Back-end,Client sends pending changes after reconnecting,Contributor
Synchronize changes,Pull server changes,Back-end,Client requests updates after reconnecting,Contributor
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Back-end,Server receives changes conflicting with stored records,Contributor

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate account,Resolve account access,Entry,Account
Authenticate account,Resolve account access,Read,Account
Authenticate account,Resolve account access,Exit,Account
Authenticate account: Sign in with Google,Start Google sign-in,Entry,Account
Authenticate account: Sign in with Google,Start Google sign-in,Exit,Account
Authenticate account: Register account,Register new account,Entry,Account
Authenticate account: Register account,Register new account,Write,Account
Authenticate account: Register account,Register new account,Exit,Account
Manage member accounts,View member accounts,Entry,Account
Manage member accounts,View member accounts,Read,Account
Manage member accounts,View member accounts,Exit,Account
Manage member accounts,Create member account,Entry,Account
Manage member accounts,Create member account,Write,Account
Manage member accounts,Create member account,Exit,Account
Manage member accounts,Update member account,Entry,Account
Manage member accounts,Update member account,Read,Account
Manage member accounts,Update member account,Write,Account
Manage member accounts,Update member account,Exit,Account
Manage member accounts,Deactivate member account,Entry,Account
Manage member accounts,Deactivate member account,Read,Account
Manage member accounts,Deactivate member account,Write,Account
Manage member accounts,Deactivate member account,Exit,Account
Manage workspace access,View workspace access,Entry,Workspace
Manage workspace access,View workspace access,Read,Workspace
Manage workspace access,View workspace access,Exit,Workspace
Manage workspace access,Provision workspace,Entry,Workspace
Manage workspace access,Provision workspace,Write,Workspace
Manage workspace access,Provision workspace,Exit,Workspace
Manage workspace access,Record subscription status,Entry,Workspace
Manage workspace access,Record subscription status,Read,Workspace
Manage workspace access,Record subscription status,Write,Workspace
Manage workspace access,Record subscription status,Exit,Workspace
Manage workspace access,Activate workspace access,Entry,Workspace
Manage workspace access,Activate workspace access,Read,Workspace
Manage workspace access,Activate workspace access,Write,Workspace
Manage workspace access,Activate workspace access,Exit,Workspace
Manage workspace access,Suspend workspace access,Entry,Workspace
Manage workspace access,Suspend workspace access,Read,Workspace
Manage workspace access,Suspend workspace access,Write,Workspace
Manage workspace access,Suspend workspace access,Exit,Workspace
Manage requirements,View requirements register,Entry,Requirement
Manage requirements,View requirements register,Read,Requirement
Manage requirements,View requirements register,Exit,Requirement
Manage requirements,Create requirement,Entry,Requirement
Manage requirements,Create requirement,Write,Requirement
Manage requirements,Create requirement,Exit,Requirement
Manage requirements,Edit requirement,Entry,Requirement
Manage requirements,Edit requirement,Read,Requirement
Manage requirements,Edit requirement,Write,Requirement
Manage requirements,Edit requirement,Exit,Requirement
Manage requirements,Archive requirement,Entry,Requirement
Manage requirements,Archive requirement,Read,Requirement
Manage requirements,Archive requirement,Write,Requirement
Manage requirements,Archive requirement,Exit,Requirement
Manage requirements,Restore requirement,Entry,Requirement
Manage requirements,Restore requirement,Read,Requirement
Manage requirements,Restore requirement,Write,Requirement
Manage requirements,Restore requirement,Exit,Requirement
Assign work,View assignment details,Entry,Assignment
Assign work,View assignment details,Read,Assignment
Assign work,View assignment details,Exit,Assignment
Assign work,Create assignment,Entry,Assignment
Assign work,Create assignment,Read,Requirement
Assign work,Create assignment,Write,Assignment
Assign work,Create assignment,Exit,Assignment
Assign work,Update assignment,Entry,Assignment
Assign work,Update assignment,Read,Assignment
Assign work,Update assignment,Write,Assignment
Assign work,Update assignment,Exit,Assignment
Submit evidence,View assigned work,Entry,Assignment
Submit evidence,View assigned work,Read,Assignment
Submit evidence,View assigned work,Exit,Assignment
Submit evidence,Attach evidence,Entry,Evidence
Submit evidence,Attach evidence,Write,Evidence
Submit evidence,Attach evidence,Exit,Evidence
Submit evidence,Record assessment,Entry,Assessment
Submit evidence,Record assessment,Write,Assessment
Submit evidence,Record assessment,Exit,Assessment
Submit evidence,Submit assessment,Entry,Assessment
Submit evidence,Submit assessment,Read,Evidence
Submit evidence,Submit assessment,Write,Assessment
Submit evidence,Submit assessment,Exit,Assessment
Review submissions,View submission,Entry,Assessment
Review submissions,View submission,Read,Assessment
Review submissions,View submission,Read,Evidence
Review submissions,View submission,Exit,Assessment
Review submissions,View submission,Exit,Evidence
Review submissions: Record review decision,Approve submission,Entry,Review
Review submissions: Record review decision,Approve submission,Read,Assessment
Review submissions: Record review decision,Approve submission,Write,Review
Review submissions: Record review decision,Approve submission,Exit,Review
Review submissions: Record review decision,Reject submission,Entry,Review
Review submissions: Record review decision,Reject submission,Read,Assessment
Review submissions: Record review decision,Reject submission,Write,Review
Review submissions: Record review decision,Reject submission,Exit,Review
Review submissions: Request correction,Request correction,Entry,Review
Review submissions: Request correction,Request correction,Read,Assessment
Review submissions: Request correction,Request correction,Write,Review
Review submissions: Request correction,Request correction,Exit,Review
Resolve corrective actions,View corrective actions,Entry,Corrective Action
Resolve corrective actions,View corrective actions,Read,Corrective Action
Resolve corrective actions,View corrective actions,Exit,Corrective Action
Resolve corrective actions,Update corrective action,Entry,Corrective Action
Resolve corrective actions,Update corrective action,Read,Corrective Action
Resolve corrective actions,Update corrective action,Write,Corrective Action
Resolve corrective actions,Update corrective action,Exit,Corrective Action
Resolve corrective actions,Resolve corrective action,Entry,Corrective Action
Resolve corrective actions,Resolve corrective action,Read,Corrective Action
Resolve corrective actions,Resolve corrective action,Write,Corrective Action
Resolve corrective actions,Resolve corrective action,Exit,Corrective Action
Filter compliance work,Filter work list,Entry,Assignment
Filter compliance work,Filter work list,Read,Assignment
Filter compliance work,Filter work list,Read,Requirement
Filter compliance work,Filter work list,Read,Assessment
Filter compliance work,Filter work list,Read,Corrective Action
Filter compliance work,Filter work list,Exit,Assignment
Filter compliance work,Filter work list,Exit,Assessment
Filter compliance work,Filter work list,Exit,Corrective Action
Export compliance summary,Generate compliance summary,Entry,Compliance Summary
Export compliance summary,Generate compliance summary,Read,Requirement
Export compliance summary,Generate compliance summary,Read,Assignment
Export compliance summary,Generate compliance summary,Read,Evidence
Export compliance summary,Generate compliance summary,Read,Assessment
Export compliance summary,Generate compliance summary,Read,Corrective Action
Export compliance summary,Generate compliance summary,Write,Compliance Summary
Export compliance summary,Generate compliance summary,Exit,Compliance Summary
Export compliance summary,Export compliance summary,Entry,Compliance Summary
Export compliance summary,Export compliance summary,Read,Compliance Summary
Export compliance summary,Export compliance summary,Exit,Compliance Summary
Share guest summary,Share approved summary,Entry,Compliance Summary
Share guest summary,Share approved summary,Read,Account
Share guest summary,Share approved summary,Read,Compliance Summary
Share guest summary,Share approved summary,Write,Compliance Summary
Share guest summary,Share approved summary,Exit,Compliance Summary
Share guest summary,View shared summary,Entry,Compliance Summary
Share guest summary,View shared summary,Read,Compliance Summary
Share guest summary,View shared summary,Exit,Compliance Summary
Work offline,Save offline assigned-work changes on Android,Entry,Assignment
Work offline,Save offline assigned-work changes on Android,Write,Assignment
Work offline,Save offline assigned-work changes on Android,Entry,Evidence
Work offline,Save offline assigned-work changes on Android,Write,Evidence
Work offline,Save offline assigned-work changes on Android,Entry,Assessment
Work offline,Save offline assigned-work changes on Android,Write,Assessment
Work offline,Save offline assigned-work changes on Web,Entry,Assignment
Work offline,Save offline assigned-work changes on Web,Write,Assignment
Work offline,Save offline assigned-work changes on Web,Entry,Evidence
Work offline,Save offline assigned-work changes on Web,Write,Evidence
Work offline,Save offline assigned-work changes on Web,Entry,Assessment
Work offline,Save offline assigned-work changes on Web,Write,Assessment
Enforce access and privacy controls,Enforce scoped data access,Entry,Account
Enforce access and privacy controls,Enforce scoped data access,Read,Account
Enforce access and privacy controls,Enforce scoped data access,Read,Workspace
Enforce access and privacy controls,Enforce scoped data access,Exit,Account
Enforce access and privacy controls: Check role and organization scope,Check requested record scope,Entry,Account
Enforce access and privacy controls: Check role and organization scope,Check requested record scope,Read,Account
Enforce access and privacy controls: Check role and organization scope,Check requested record scope,Read,Workspace
Enforce access and privacy controls: Check role and organization scope,Check requested record scope,Exit,Account
Synchronize changes,Push pending changes,Entry,Assignment
Synchronize changes,Push pending changes,Write,Assignment
Synchronize changes,Push pending changes,Entry,Evidence
Synchronize changes,Push pending changes,Write,Evidence
Synchronize changes,Push pending changes,Entry,Assessment
Synchronize changes,Push pending changes,Write,Assessment
Synchronize changes,Push pending changes,Exit,Assignment
Synchronize changes,Pull server changes,Entry,Assignment
Synchronize changes,Pull server changes,Read,Assignment
Synchronize changes,Pull server changes,Read,Requirement
Synchronize changes,Pull server changes,Read,Evidence
Synchronize changes,Pull server changes,Read,Assessment
Synchronize changes,Pull server changes,Read,Corrective Action
Synchronize changes,Pull server changes,Exit,Assignment
Synchronize changes,Pull server changes,Exit,Requirement
Synchronize changes,Pull server changes,Exit,Evidence
Synchronize changes,Pull server changes,Exit,Assessment
Synchronize changes,Pull server changes,Exit,Corrective Action
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Entry,Assignment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Read,Assignment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Write,Assignment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Exit,Assignment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Entry,Evidence
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Read,Evidence
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Write,Evidence
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Exit,Evidence
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Entry,Assessment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Read,Assessment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Write,Assessment
Synchronize changes: Reconcile concurrent changes,Reconcile concurrent changes,Exit,Assessment
```
