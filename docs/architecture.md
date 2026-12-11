# Architecture

One Dataverse foundation, two front doors, one governed release path.

```mermaid
flowchart TB
    staff([Commercial staff]) --> app[Commercial Hub<br/>model-driven app]
    staff --> agent[Port Commercial Assistant<br/>Copilot Studio]
    agent -->|calls tools| tools[Agent flows]
    app -->|reads and writes| dv[(Dataverse: PortCommercialHub)]
    tools --> dv
    dv -->|new row| approval[Approval flow]
    approval -->|above threshold| approver([Approver])
    approver -->|status and notes| dv

    subgraph release[Release path]
        dev[PCH-Dev<br/>unmanaged] --> gh[GitHub<br/>PR and pipeline] --> test[PCH-Test<br/>managed] -->|approval gate| prod[PCH-Prod<br/>managed]
    end
```

## Components

### Dataverse

All components live in one solution, **PortCommercialHub** (publisher prefix `kn`), so they deploy as one unit.

| Table | Purpose |
| --- | --- |
| Account | Customer accounts (the Dynamics 365 CE table, extended) |
| Contact | Customer contacts |
| Service Request | The request: title, type, description, estimated value, priority, status, approval notes, customer account |
| Service Request Process | The business process flow's own table |

**Choices:** Request Type (Lease Inquiry, Facility Issue, Billing Question, Other), Request Status, Priority (High, Medium, Low).

**Environment variables:** Approval Threshold, Approver Email.

**Connection references:** Microsoft Dataverse, Standard Approvals.

### Commercial Hub (model-driven app)

Service Request and Account pages, views (Open Requests, High Value Requests, Pending Approval), a chart by request type, a business process flow, and a Service Requests subgrid on the Commercial Account form. Customer Account is business required.

### Port Commercial Assistant (Copilot Studio)

Generative orchestration chooses the tool from the user's words. Instructions require confirming every detail before creating a request and forbid inventing data. Web search is off.

| Tool | Steps |
| --- | --- |
| Get Requests for Account | Find the account by name, take its ID, list its service requests, select title, status and value, return them to the agent |
| Create Service Request | Find the account, map the request type to its choice value, add the row, return a confirmation |

### Approval flow

Triggers when a Service Request row is added. If the estimated value is above the Approval Threshold, it starts an approval for the Approver Email, waits, then writes the outcome and the approver's comments back to the request.

## Design decisions

| Decision | Why | Alternative considered |
| --- | --- | --- |
| One Dataverse foundation, one solution | One source of truth, relationships and security, deploys as a unit | SharePoint lists: simpler, weaker relationships, security and ALM |
| Model-driven app on Account | Extends CE instead of duplicating customer data | Canvas app: more design freedom, more to build and maintain |
| Approval triggered by the table | Applies to app, agent and imported requests alike | Approval inside the agent flow: would miss app requests |
| Environment variables | Values differ per environment without changing the flow | Hardcoded values: a redeploy for every change |
| Connection references | The same solution binds to each environment's connections | Personal connections: break when people leave |
| Managed solutions in Test and Prod | No direct edits, no drift, clean versioned upgrades | Unmanaged everywhere |
| GitHub Actions with a pull request and approval gate | Source control, review, repeatable releases | Power Platform pipelines: a simpler low-code start |
| Model-driven app, not Power Pages | Users are internal staff with Microsoft 365 sign-in | Power Pages suits external users: planned as a tenant portal |

## Pipelines

| Workflow | Trigger | What it does |
| --- | --- | --- |
| export-to-repo | Manual, with a change summary | Signs in to Dev, exports the solution unmanaged, unpacks it into `src/PortCommercialHub`, pushes a `solution-update-<run>` branch |
| release | Manual | **build:** exports managed from Dev and keeps it as a run artifact. **deploy-test:** imports with `test.json`. **deploy-prod:** waits for a required reviewer, then imports with `prod.json` |

## Known gaps (demo vs production)

| Gap | Production approach |
| --- | --- |
| Release builds from Dev, not from main | Pack from source on main in a clean build environment |
| No automated quality gates | Solution checker and smoke tests in the pipeline |
| One service principal and secret for all environments | One identity per environment, federated credentials or Key Vault |
| Pull requests opened by hand, main unprotected | Workflow opens the PR; branch protection on main |
| Version set by hand | Build number stamped from the pipeline run |
| Connections owned by a person | A service account owns them |
| Reference data entered by hand | Configuration Migration data imported by the pipeline |
| Account names listed in the agent tool | A List Accounts tool reading Dataverse |
