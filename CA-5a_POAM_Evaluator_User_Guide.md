# CA-5(a) POA&M Evaluator

Installation, configuration, execution and reporting | Operator guide

Implementation baseline: November 23, 2026 saved evaluator and companion README. Examples use Windows PowerShell and the Assessment and Authorization Azure DevOps project.

# 1. Purpose and requirements

The evaluator retrieves Azure DevOps (ADO) Plan of Action and Milestones (POA&M) work items and evaluates ten CA-5(a) conditions for pass. It supports live single-item evaluation, bulk retrieval and offline re-evaluation. It is read-only with respect to ADO work items.

Scope: This tool provides structural checks and identifies evidence gaps; it does not independently establish CA-5(a) compliance. The separate conditions for fail are not implemented.

## Prerequisites

| Requirement | Description |
| --- | --- |
| Python 3.10+ | Python available on the command line. |
| requests | HTTP dependency of the ADO client. |
| poam_eval.py | CA-5(a) evaluator script. |
| ADOBoardConnectionClass.py | Extended AzureDevOpsClient with get_work_items(..., include_all_fields=True); preserves WorkItem.fields. |
| Azure DevOps access | Authorized project access and a PAT with Work Items (Read) scope; network connectivity to ADO. |
| Output directory | Write permission for saved reports and snapshots. |

## Prepare the working directory

Open PowerShell in the repository directory containing both Python modules. Activate the approved Python environment, if applicable, then verify dependencies and inspect the CLI.

```powershell
python --version
python -m pip install requests
python .\poam_eval.py --help
```

# 2. Configure Azure DevOps authentication

The ADO client reads the personal access token from ADO_PAT. The evaluator reads ADO_ORG and ADO_PROJECT to resolve the live query target. These examples set variables for the current PowerShell session only.

## Create or obtain a PAT

In Azure DevOps, open User settings > Personal access tokens, then create a token if permitted by organizational policy. Select the appropriate organization, a short approved expiration period and Work Items (Read) scope. Copy the token securely. A PAT does not grant access beyond the issuing account’s permissions.

## Set the organization and project

```powershell
$env:ADO_ORG = "csia-ferc"
$env:ADO_PROJECT = "Assessment and Authorization"
```

## Set the PAT without placing it in command history

```powershell
$pat = Read-Host "Enter Azure DevOps PAT" -AsSecureString
$env:ADO_PAT = [System.Net.NetworkCredential]::new("", $pat).Password
Remove-Variable pat
```

The token is now in the process environment and inherited by Python. Do not print it, include it in screenshots, place it in source code, or commit it to Git. For unattended execution use an approved secret store or protected pipeline secret.

## Verify configuration without exposing the token

```powershell
$env:ADO_ORG
$env:ADO_PROJECT
Test-Path Env:ADO_PAT
```

Expected: the configured organization and project, followed by True. This confirms presence only; the work-item query verifies whether the token is accepted.

## Clear the token when finished

```powershell
Remove-Item Env:ADO_PAT -ErrorAction SilentlyContinue
```

The variable is cleared from this shell; close any child processes that may have inherited it. Revoke or rotate exposed tokens through Azure DevOps.

# 3. Evaluate an individual work item

Use the numerical ADO work-item ID, not the control ID or work-item title. The script retrieves all populated fields through the existing ADO client. Example ID 70538 is illustrative; substitute an authorized POA&M ID.

## Basic evaluation — console output

```powershell
python .\poam_eval.py --work-item 70538
```

With ADO_PROJECT and ADO_ORG configured, no additional target arguments are required. To supply the target explicitly:

```powershell
python .\poam_eval.py --work-item 70538 `
  --organization "csia-ferc" `
  --project "Assessment and Authorization"
```

The default output includes POA&M metadata, assessment status, the ten condition results and structural field check summary. No file is created.

## Display observed values and explanations

```powershell
python .\poam_eval.py --work-item 70538 --show-values
python .\poam_eval.py --work-item 70538 --verbose
python .\poam_eval.py --work-item 70538 --show-values --verbose
```

--show-values adds an observed VALUE column; --verbose adds Reason lines. They operate independently. Long values wrap in aligned columns. Use a wide terminal for demonstrations.

## Illustrative report excerpt (not live results)

```powershell
CONDITION                   STATUS         FIELD / EVIDENCE
01_weakness_recorded        PASS           System.Id
02_weakness_description     PASS           Custom.Weakness
03_point_of_contact         PASS           System.AssignedTo
...
08_finding_source           NOT_EVALUATED  Identification Source
09_poam_status              PASS           Custom.Status
10_finding_reconciliation   NOT_EVALUATED  source finding inventory
```

The report also includes FISMA System, Control ID, ADO State, POAM Status, Assigned To, Externally Facing, Privacy, Risk Acceptance, Identification Source, Severity and POAM Type.

# 4. Export evaluation results to a file

## Human-readable text report

```powershell
python .\poam_eval.py --work-item 70538 --report
python .\poam_eval.py --work-item 70538 --report --show-values --verbose
```

Example generated filename: POAM_CA5a_WorkItem_70538_20261202_140000Z.txt. The report is written to disk; the console displays its path.

## Machine-readable JSON results

```powershell
python .\poam_eval.py --work-item 70538 --output
```

Example generated filename: POAM_CA5a_WorkItem_70538_20261202_140000Z.json. JSON includes the work-item ID, title, metadata, checks (status, details and observed value), field_checks_pass, assessment_status, not_evaluated and evaluated_at_utc. Values are included independently of --show-values.

## Save both formats in a named directory

```powershell
New-Item -ItemType Directory -Force .\reports | Out-Null
python .\poam_eval.py --work-item 70538 --show-values --verbose `
  --report .\reports\ca5a.txt --output .\reports\ca5a.json
```

The script appends the ID and UTC timestamp automatically to supplied names. The parent folder must exist. Both outputs from the same run share a timestamp.

```powershell
Get-ChildItem .\reports
Get-Content (Get-ChildItem .\reports\*.txt | `
  Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
```

## Choose the correct export flag

| Flag | What it saves |
| --- | --- |
| --report [FILE] | Formatted text evaluation report. |
| --output [FILE] | Structured JSON evaluation results. |
| --export FILE | Raw ADO snapshot; only valid with --refresh. |

Handle all files as potentially sensitive assessment data. Store and distribute them only through approved locations and channels; never commit raw exports or reports to source control.

# 5. Bulk retrieval and offline evaluation

## Refresh POA&M records directly from Azure DevOps

```powershell
python .\poam_eval.py --refresh
python .\poam_eval.py --refresh --weeks 2
python .\poam_eval.py --refresh --months 3
```

Refresh queries ADO using WIQL, retrieves all fields in batches, saves a raw timestamped JSON snapshot and generates a text report by default. The optional range filters System.ChangedDate in UTC, not creation date, due date or all still-open items. Weeks and months are mutually exclusive positive integers.

```powershell
python .\poam_eval.py --refresh --weeks 2 `
  --export .\reports\current_poams.json `
  --report .\reports\evaluation.txt `
  --output .\reports\evaluation.json
```

Create the reports folder first. The default snapshot name is POAM_Export_<UTC>.json; the default bulk report is POAM_CA5a_Report_<UTC>.txt. If the WIQL result reaches 20,000 IDs, the script stops without saving a potentially truncated snapshot. Narrow the date range and retry.

## Re-evaluate a saved snapshot offline

```powershell
python .\poam_eval.py --input .\POAM_Export_20261122_120000Z.json
python .\poam_eval.py --input .\POAM_Export_20261122_120000Z.json `
  --show-values --verbose --output
```

Replace the example filename with an existing raw ADO snapshot. Offline evaluation does not need a PAT or ADO connection. A text report is saved by default. Do not use evaluated JSON as the input: the evaluator expects original work-item objects with a fields dictionary.

## Work-item type filtering

By default refresh queries POAM, POA&M and User Story work-item types, then retains eligible POA&M records. Offline mode likewise accepts POAM/POA&M and qualifying User Stories. Add --all-types to consider other work-item types with POA&M fields. A direct single-ID evaluation does not apply the bulk type filter.

# 6. Interpret the evaluation

| Condition | Current implementation |
| --- | --- |
| 01  weakness_recorded | Work-item ID exists; does not verify coverage of all findings. |
| 02  weakness_description | Custom.Weakness is populated. |
| 03  point_of_contact | System.AssignedTo is populated. |
| 04  resources_required | Custom.ResourcesRequired is populated. |
| 05  scheduled_completion | Custom.ScheduledCompletionDate is a valid ISO-format date. |
| 06  milestones_with_dates | Checks populated milestone descriptions and recognizable dates; checks dates against scheduled completion. |
| 07  milestone_changes | Changes to Milestones is populated. Empty fails the presence-only rule, even if no changes were necessary. |
| 08  finding_source | NOT_EVALUATED; source requirement awaits clarification. |
| 09  poam_status | Custom.Status is populated; accuracy is not verified. |
| 10  finding_reconciliation | NOT_EVALUATED; requires source finding inventory and reconciliation. |

## Assessment status

PASS: the implemented condition passed. FAIL: a structural requirement was not met. NOT_EVALUATED: insufficient evidence or undefined evaluation criteria. At record level, any FAIL yields FAIL; otherwise any NOT_EVALUATED yields INCOMPLETE. Since conditions 08 and 10 remain unevaluated, a full record-level PASS is not currently expected.

field_checks_pass is true only when checks 01–07 and 09 all pass. A true result is not a compliance determination. Milestone descriptions do not establish remediation quality; a single NextMilestoneDate cannot establish dates for multiple stages. Missing individual dates with a valid NextMilestoneDate can produce NOT_EVALUATED.

# 7. Troubleshooting and demonstration

| Symptom | Action |
| --- | --- |
| ModuleNotFoundError: requests | Install requests using the same Python interpreter. |
| Cannot import ADO client | Confirm the extended ADOBoardConnectionClass.py is importable from the evaluator directory. |
| 401 / 403 from ADO | Check PAT expiration, Work Items (Read) scope and project permissions. Do not disclose the token. |
| Project required / item not found | Check ADO_PROJECT, organization spelling, work-item ID and permissions. |
| TLS or certificate error | Use the approved CA trust configuration; consult the environment administrator. The saved evaluator does not expose an --insecure flag. |
| No eligible POAM records | Check date filters, input schema and POA&M field/type mapping; consider --all-types. |
| Output write error | Confirm parent directory exists and is writable. |
| Unexpected missing fields | Check ADO custom field reference names and the full-field retrieval behavior. |

## Suggested live demonstration sequence

```powershell
python .\poam_eval.py --help
python .\poam_eval.py --work-item 70538
python .\poam_eval.py --work-item 70538 --show-values --verbose
python .\poam_eval.py --work-item 70538 --report --output
Get-ChildItem .\POAM_CA5a_WorkItem_70538_*
```

Configure the PAT before screen sharing. Explain that the same check engine powers console, text and JSON output. Point out 08 and 10 as intentional evidence gaps, then show the timestamped report and JSON filenames.

## Verification and source baseline

```powershell
python -m unittest -v test_poam_eval_cli.py
```

Run if the companion test module is present. Offline tests use fabricated data and mocked ADO calls; they do not establish live connectivity or validate the deployed field mappings. This guide is based on poam_eval(5).py, README_POAM_EVALUATOR.md (November 23, 2026), and README_ADOBoardConnection.md (October 15, 2026). Live ADO execution and later repository changes have not been verified.
