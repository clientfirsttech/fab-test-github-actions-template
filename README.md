# fab-test in GitHub Actions, with telemetry

A GitHub Actions workflow that tests a Power BI semantic model and report on every change. It records each result in Microsoft Fabric.

When you change a semantic model or report under [sample/](sample/) on `main`, the workflow runs three jobs in order:

| Job | What it does | Fails when |
|---|---|---|
| **Static analysis** | `fab-test bpa` checks each semantic model (Best Practice Analyzer). `fab-test pbir` checks each report (PBIR Inspector). | Either finds an error-level issue |
| **Publish and refresh** | Publishes every semantic model and report to a Fabric workspace, then refreshes each model | Publish or any refresh fails |
| **DAX tests** | `fab-test pql-test` runs each model's DAX tests against its published copy | Any test fails or cannot run |

Each job runs only if the one before it passed. Runs [go one at a time](#one-run-at-a-time), so each push is published and tested before the next one starts. Every `fab-test` step sends its result to an Eventhouse and/or Lakehouse, including failed runs. `fab-test` is installed from PyPI as [`cft-fab-test`](https://pypi.org/project/cft-fab-test/).

## What you need

- A GitHub repository with Actions enabled
- A Fabric workspace on a Fabric or Premium capacity
- In that workspace (or any other): an **Eventhouse** with a KQL database, a **Lakehouse**, or both
- A **service principal** (Entra app registration with a client secret)

## Setup

### 1. Grant the service principal access

| Where | Grant |
|---|---|
| Fabric admin portal > Tenant settings | Enable *Service principals can use Fabric APIs* for the service principal (or a security group containing it) |
| Workspace that receives the model and report | **Member** or **Contributor** |
| Eventhouse KQL database | **Database Ingestor**. The first run creates the tables, which also needs **Database Admin**. Grant Admin for that run, or create them yourself with the KQL the run prints. |
| Lakehouse | **Contributor** on its workspace |

The DAX tests connect through the workspace's XMLA endpoint. That endpoint is enabled by default on Fabric and Premium capacities.

### 2. Create your repository

Select **Use this template > Create a new repository** on this repository's GitHub page. Keep `main` as the default branch.

The new repository's first run is skipped, because the workflow does nothing until you set `FABRIC_WORKSPACE_ID` in the next step.

### 3. Add the secrets and variables

In your repository, open **Settings > Secrets and variables > Actions**.

On the **Secrets** tab, add these repository secrets:

| Secret | Value |
|---|---|
| `FABRIC_TENANT_ID` | Entra tenant ID |
| `FABRIC_SERVICE_PRINCIPAL_ID` | Application (client) ID |
| `FABRIC_SERVICE_PRINCIPAL_SECRET` | Client secret value |

On the **Variables** tab, add these repository variables:

| Variable | Value |
|---|---|
| `FABRIC_WORKSPACE_ID` | GUID of the workspace that receives the model and report (from its URL: `/groups/<guid>/`). Add it as a variable, not a secret: the workflow skips every job when the variable is missing. |
| `EVENTHOUSE_URI` | KQL database **Query URI**, `https://<cluster>.kusto.fabric.microsoft.com` |
| `EVENTHOUSE_DATABASE` | KQL database name |
| `LAKEHOUSE_WORKSPACE` | Lakehouse's workspace name or GUID |
| `LAKEHOUSE_NAME` | Lakehouse name or GUID |

Leave out the Eventhouse pair or the Lakehouse pair to send telemetry to just one destination. Each pair turns its destination on; there is no other switch. The service principal in the secrets signs in to both.

### 4. Start the first run

Open **Actions > fab-test**, select **Run workflow**, and run it on `main`.

The workflow runs on a GitHub-hosted Windows runner because the BPA and PBIR Inspector tools ship as Windows binaries. In a private repository, Windows runners use your plan's included minutes faster than Linux runners.

The first run publishes `SampleModel` (semantic model and report) to the workspace. Every later run updates them in place.

## Run it: change the model and the report

1. Open `sample/SampleModel.pbip` in Power BI Desktop.
2. Change the **semantic model**. For example, select the `Current Date Time` measure in `_Measures` and edit its description.
3. Change the **report**. For example, edit a visual's title.
4. Save, then commit and push to `main`:

   ```powershell
   git add sample
   git commit -m "Update model and report"
   git push
   ```

The push starts the workflow. Open the run to watch the three jobs. The **List ... tests** steps print every test, passed and failed. The analysis and test jobs upload their result files as artifacts: `static-analysis` and `dax-tests`.

You can also edit the files under `sample/` directly on GitHub. A push to `main` starts a run only if it changes a file in a `*.SemanticModel` or `*.Report` folder under `sample/`. Other files, such as a `.pbip` file or this README, do not start one. **Run workflow** starts a run at any time. It publishes to the same workspace whichever branch you pick, so pick `main`.

The trigger decides when a run starts, not what it covers: every run tests and publishes all the models and reports in `sample/`, not only the changed ones.

### One run at a time

Every run publishes to the same workspace, so two runs at once could test each other's models. The `concurrency` block in the workflow prevents this, with nothing to set up in GitHub:

| Setting | Effect |
|---|---|
| `group: fab-test`, at workflow level | Only one run is active at a time, from static analysis through the DAX tests. Set on a single job instead, it would let another run publish before the tests finish. |
| `queue: max` | Waiting runs stay queued and each one executes. The default, `single`, cancels all but the newest. |
| `cancel-in-progress: false` | A new run never stops the one in progress |

Up to 100 runs can wait; GitHub cancels any beyond that. Runs normally start in the order they were queued, but GitHub does not guarantee it.

To check it, start two runs close together. The second stays pending until the first finishes, whether the first passes or fails.

GitHub starts one run per **push**, not per commit. If you push three commits together, one run tests the last of them. Push commits separately to test each one.

### See a failure

Open `sample/SampleModel.SemanticModel/definition/functions.tmdl`, find `"MarvelFact should have more than 100 rows"` in `function 'DataQuality.ANY.Tests'`, and change the `100,` on the next line to `100000,`. (Edit this file, not the `.dax` copy: the workflow runs the test functions saved in the model.) Commit and push to `main`. Static analysis and publish pass, and **DAX tests** fails. The failure is still recorded in telemetry with `status` `failed`. Change it back to fix the run.

An error-level BPA or PBIR finding stops the run at the **Static analysis** job, so nothing is published.

## Add another semantic model

Save the new PBIP project in `sample/` or a subfolder of it, then commit and push to `main`. The workflow finds every model and report there, so you don't edit the workflow or `deploy.py`. For each new model:

- **Keep the folder name and display name the same.** A model whose `.platform` file says `"displayName": "Sales"` must be in a folder named `Sales.SemanticModel`. Publishing stops with an error if they differ.
- **Give it access to its data.** If the source needs credentials, the first refresh fails until you set them on the published model in Fabric. Set them, then rerun the failed jobs.
- **Add DAX tests.** Install the [PQL.Assert](https://daxlib.org/package/PQL.Assert/) functions in the model and save at least one test function in it, named `<name>.PROD.Tests` or `<name>.ANY.Tests`. The workflow does not run `<name>.DEV.Tests` functions. In Power BI Desktop's DAX query view, define the function, then select **Update model with changes**. A `.dax` file in `DAXQueries` does not run unless the model has a function with the same name; the run fails if it is missing. A model with no PROD or ANY tests is still published and refreshed, and the run still passes, with a warning on its summary page that the model was not tested.

Models are refreshed one after another. If one refresh fails, the others still run, and then the job fails and names each model that failed.

## See the telemetry

Records from BPA and PBIR go to the `fabric_static_analysis` table. Records from the DAX tests go to `fabric_dynamic_analysis`. Each table has one `Data` column that holds the whole record. Query them in the KQL database:

```kusto
union isfuzzy=true fabric_static_analysis, fabric_dynamic_analysis
| where tostring(Data.origin) == "github-actions"
| project Timestamp = todatetime(Data.timestamp),
          Analyzer  = tostring(Data.analyzer),
          Artifact  = tostring(Data.artifact_name),
          Status    = tostring(Data.status),
          Errors    = toint(Data.error_count),
          Warnings  = toint(Data.warning_count),
          Branch    = tostring(Data.branch),
          Commit    = tostring(Data.commit_sha),
          Run       = tostring(Data.workflow_run_id),
          Actor     = tostring(Data.actor)
| order by Timestamp desc
```

`Run` is the GitHub Actions run ID. `Actor` is the GitHub username that triggered the run. The full findings are in `Data.results`.

In the Lakehouse, each run writes `Files/fab-test-telemetry/<table>/<run_id>.jsonl`. Telemetry never changes a run's outcome. If delivery fails, the step log says why, and so does `telemetry_error` in the `run.json` result file.

## How it works

| File | Purpose |
|---|---|
| [.github/workflows/fab-test.yml](.github/workflows/fab-test.yml) | The three jobs, run one workflow run at a time. `fab-test` reads each record's repository, branch, commit, run and actor from the variables GitHub sets, so `origin` is `github-actions` with nothing to map. |
| [requirements.txt](requirements.txt) | `cft-fab-test` with its Eventhouse and Lakehouse extras, pinned exactly because it is a pre-release |
| [fab-test.yml](fab-test.yml) | `fab-test` settings. `artifact_dir: sample` points it at the sample project. |
| [deployment/deploy.py](deployment/deploy.py) | Publishes every model and report in `sample/` with [`fabric-cicd`](https://pypi.org/project/fabric-cicd/), then refreshes each model through the Power BI REST API and waits for it to finish |
| [deployment/test_models.ps1](deployment/test_models.ps1) | Runs each model's `PROD` DAX tests, then its `ANY` tests, and fails if any test fails or cannot run |
| [scripts/show_results.py](scripts/show_results.py) | Prints every BPA, PBIR Inspector and DAX test to the log. `fab-test` itself prints only counts. |
| [sample/](sample/) | A PBIP project: semantic model in TMDL, report in PBIR, DAX test functions in `SampleModel.SemanticModel/definition/functions.tmdl`, with query copies in `DAXQueries/*.Tests.dax` |

`fab-test` matches the environment in a test's name exactly, so the DAX test job runs it twice: once with `PROD` and once with `ANY`. To run the `DEV` tests instead of `PROD`, change `TEST_ENVIRONMENT` in `.github/workflows/fab-test.yml`. To test your own project, replace the contents of `sample/`.

## Run locally (optional)

Run the same checks on your machine before you push. You need Python 3.12 or later. BPA needs Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
az login                # or set FABRIC_TENANT_ID, FABRIC_SERVICE_PRINCIPAL_ID, FABRIC_SERVICE_PRINCIPAL_SECRET in .fab-test/.env
fab-test doctor         # what is ready, per analyzer and per telemetry destination
fab-test bpa
fab-test pbir
```

A local run sends telemetry only if you set the `EVENTHOUSE_*` or `LAKEHOUSE_*` variables in your shell, or the `telemetry:` section in `fab-test.yml`. It records `origin` as `local`.

## AI agent skills

The `fab-test` CLI reference is installed for AI assistants in `.claude/skills/fab-test/` and `.github/instructions/fab-test/`. After upgrading `cft-fab-test`, reinstall them with `fab-test skill --install claude --force` and `fab-test skill --install copilot --force`.
