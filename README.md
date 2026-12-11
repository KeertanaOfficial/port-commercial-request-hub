# Port Commercial Request Hub

A Power Platform concept for a port's commercial team: one request process with two front doors, a person in the loop for high-value work, and a governed release path from Dev to Prod.

> Portfolio project built to demonstrate Copilot Studio, model-driven apps and advanced ALM. All data is fictional. Not affiliated with or endorsed by the Port of Tacoma.

## The problem

Tenants and customers raise lease, facility and billing requests by email and phone. Requests live in inboxes and spreadsheets, high-value commitments are approved informally, and changes to the tooling are made directly in production.

## The solution

| Component | What it does |
| --- | --- |
| **Commercial Hub** (model-driven app) | Log, view and progress requests on the Dynamics 365 CE Account table, with views, a chart and a business process flow |
| **Port Commercial Assistant** (Copilot Studio) | Looks up an account's requests and creates new ones in conversation, confirming every detail first |
| **Service Request: Route for Approval** (Power Automate) | Runs on every new request. Above the threshold, it starts an approval and records the decision and comments |
| **Get Requests for Account**, **Create Service Request** (agent flows) | The agent's tools for reading and writing Dataverse |
| **export-to-repo**, **release** (GitHub Actions) | Capture every change in a pull request, then ship one managed package to Test and, after approval, to Prod |

```mermaid
flowchart TB
    staff([Commercial staff]) --> app[Commercial Hub<br/>model-driven app]
    staff --> agent[Port Commercial Assistant<br/>Copilot Studio]
    agent --> tools[Agent flows<br/>Get Requests / Create Service Request]
    app --> dv[(Dataverse<br/>PortCommercialHub solution)]
    tools --> dv
    dv -->|new request| approval[Approval flow]
    approval --> approver([Approver])
    approver -->|decision and notes| dv
```

See [docs/architecture.md](docs/architecture.md) for the design and its decisions.

## Repository layout

```
.github/workflows/
  export-to-repo.yml     Export unmanaged from Dev, unpack, push a branch for review
  release.yml            Build managed, deploy to Test, approval gate, deploy to Prod
deployment-settings/
  test.json              Connection references and environment variable values for Test
  prod.json              The same for Prod
src/PortCommercialHub/   The unpacked solution: one readable file per component
docs/                    Architecture, runbook and release notes
```

## Environments

| Environment | Type | Solution | Approval threshold |
| --- | --- | --- | --- |
| PCH-Dev | Trial | Unmanaged (source) | 10,000 |
| PCH-Test | Trial | Managed | 10,000 |
| PCH-Prod | Developer | Managed, gated | 50,000 |

## How a change ships

1. Build the change in **PCH-Dev**, inside the Port Commercial Hub solution, and publish all customizations.
2. Set the solution version (major or minor by decision).
3. Run **export-to-repo** with a change summary. It pushes a `solution-update-<run>` branch.
4. Open a pull request, review the diff, and merge.
5. Run **release**. It deploys to Test, waits for a required reviewer, then deploys to Prod.

Step-by-step instructions, the pre-release checklist and troubleshooting are in [docs/runbook.md](docs/runbook.md). Version history is in [docs/release-notes.md](docs/release-notes.md).

## Security

- The pipeline signs in as a service principal (an Entra app registration added as an application user in each environment).
- Credentials and environment URLs are stored only as GitHub repository secrets. Nothing sensitive is committed.
- The `production` GitHub environment requires a reviewer before deployment.

## Roadmap

1. **Finish the CI/CD loop:** build from main, solution checker and smoke tests as gates, auto-open pull requests, branch protection, build numbers stamped from the run.
2. **Power Pages tenant portal:** a third front door where tenants submit and track their own requests on the same tables and approval rules.
3. **v2.0 Rate Card:** a rate card table and an estimate flow.

## Built with

Power Apps (model-driven), Dataverse, Power Automate, Copilot Studio, GitHub Actions, Microsoft Power Platform Actions, Power Platform CLI.
