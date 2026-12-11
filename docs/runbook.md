# Runbook

How to make, ship and troubleshoot a change.

## One-time setup

1. **Environments:** PCH-Dev, PCH-Test and PCH-Prod, each with Dataverse.
2. **Service principal:** an Entra app registration (`PCH-GitHub-Deploy`) with a client secret. Add it as an application user with System Administrator in all three environments.
3. **Connections:** in Test and Prod, create Dataverse and Approvals connections and share each with the service principal (Can use).
4. **Copilot credits:** allocate credits to each environment in the Power Platform admin center (Licensing, Copilot Studio).
5. **GitHub repository secrets:** `CLIENT_ID`, `TENANT_ID`, `CLIENT_SECRET`, `DEV_URL`, `TEST_URL`, `PROD_URL`.
6. **GitHub environments:** `test`, and `production` with a required reviewer.
7. **Deployment settings:** generate with `pac solution create-settings`, then fill each `Value` and `ConnectionId` in `test.json` and `prod.json`.

## Making a change

1. Confirm the preferred solution in Dev is **Port Commercial Hub**.
2. Make the change inside the solution. For the agent, run **Add required components** on it afterwards.
3. Test it in Dev, from the app and through the agent.
4. **Publish all customizations** and wait for it to finish.
5. Set the version: minor for additions, major for new processes or data.

## Pre-release checklist

**In the solution**
- [ ] Agent components include every tool and topic (run Add required components)
- [ ] All flows are in the solution and On
- [ ] Global choices used by new columns are in the solution
- [ ] The business process flow is activated and its table is in the solution

**Working**
- [ ] Each flow has a recent successful run; inputs show values, not formulas in quotes
- [ ] Created a request from the app and through the agent, and approved each
- [ ] Agent published in Dev; Review shows no issues

**Connections and configuration**
- [ ] Only the expected connection references (Dataverse, Approvals); nothing with a default `crbe0` prefix or a draft name
- [ ] Every connection reference and environment variable is in `test.json` and `prod.json`, with `Value` filled
- [ ] Target connections are shared with the service principal; credits allocated

**Package and release**
- [ ] export-to-repo run; the pull request shows the expected files and version
- [ ] Pull request reviewed and merged
- [ ] release run; Test checked before approving Prod

## Shipping

1. **Actions, export-to-repo, Run workflow** with a change summary.
2. Open a pull request from `solution-update-<run>` to `main`, review the files, merge.
3. **Actions, release, Run workflow.**
4. After **deploy-test**, check PCH-Test (Solutions, Managed): version, component counts, one smoke test.
5. On the run, **Review deployments, Approve and deploy** for production.

## After a Prod release

- [ ] Solution shows the new version under Managed
- [ ] All cloud flows are On
- [ ] In Copilot Studio (PCH-Prod), the agent shows all its tools; connections signed in; agent published
- [ ] Smoke test: one agent lookup, one request above 50,000 created and approved
- [ ] Solution layers on key components show no Active (unmanaged) layer

## Rollback

Download the `managed-solution` artifact from the last good release run and import it into the environment as an upgrade, with the same deployment settings file.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Export fails on the business process flow | Flow not activated, or its table not in the solution | Activate it; add Service Request Process |
| Import fails with ConnectionAuthorizationFailed | Service principal can't use a connection | Share the connection with it (Can use) |
| Pipeline login fails with AADSTS7000215 | Secret ID stored instead of its value | Create a new secret; store the value |
| Pull request shows no changed files | Exported before publishing finished | Publish all customizations, wait, export again |
| Prod deploys without stopping | No required reviewer on `production` | Add one under Settings, Environments |
| Agent in Prod missing a tool | Tool component not in the solution | Add required components on the agent in Dev, release again |
| Agent tool returns a 5xx error | Flow failed, or no Copilot credits | Check the flow's run history first, then credit allocation |
| Flow input shows a formula in quotes | Expression entered as plain text | Use the expression tab, or wrap in `@{...}` |
| Picking a list field creates Apply to each | Field taken from a list output | Use `first(...)` in an expression |
| Approval flow fails on an empty record ID | Request saved without an account | Customer Account is business required |
| Approval: no valid users | Approver outside the tenant | Use a tenant user in Approver Email |
| Prod app has no accounts | Solutions don't move records | Import reference data separately |
