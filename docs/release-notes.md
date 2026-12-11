# Release notes

Newest first. Major and minor numbers are set by decision; minor releases add to existing behavior.

## Unreleased

### 1.4.0.0 (planned)
- New optional column on Service Request.

### 1.3.0.0
- Business rule: Lease End Date is required when Request Type is Lease Inquiry.

## 1.2.0.0 (December 10, 2026)

**Added**
- Create Service Request tool on the Port Commercial Assistant agent.
- Lease End Date column (optional) on Service Request.
- High Value Requests view: estimated value above 50,000, not resolved, highest first.

**Changed**
- Agent web search turned off, so answers come only from Dataverse tools and approved knowledge.

**Fixed**
- Agent in Prod was missing the Create Service Request tool. The tool component is now in the solution.

**Pipeline**
- Required reviewer added to the `production` environment. Validated: the release paused at the gate and was approved.

## 1.1.0.0 (December 10, 2026)

**Added**
- Priority column (High, Medium, Low; default Medium).
- Port Commercial Assistant agent and both agent flows, now shipped through the solution.

**Changed**
- Customer Account is business required on Service Request.
- Approval flow triggers only when a request is added.

**Fixed**
- Requests created in the app without an account no longer break the approval flow.
- Removed a draft Work IQ connection reference that would have failed import.

## 1.0.0.3 (December 9, 2026)

**Initial release**
- Account, Contact and Service Request tables; Request Type and Request Status choices.
- Commercial Hub model-driven app with views, a chart, a business process flow and an account subgrid.
- Approval flow with environment variables for threshold and approver.
- export-to-repo and release pipelines, with deployment settings for Test and Prod.
