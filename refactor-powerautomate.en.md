# Refactor a Power Automate cloud flow to best practices

**English** · [Español](contexto-refactorizar-powerautomate.md)

Runbook for any AI agent. **Input:** this file + a flow URL. **Output:** the flow refactored, renamed, described, annotated and wrapped in Try/Catch/Finally.

Flow URL format:
`https://make.powerapps.com/environments/<envId>/solutions/<solutionId>/objects/cloudflows/<flowId>/view`
→ `envId` = GUID after `/environments/`, `flowId` = GUID after `/cloudflows/`.

## 1. Standards source

Repo: <https://github.com/creativityspark/bestpractices> → `Power Automate/Cloud-Flows.md` (raw file is >20 KB; fetch it in pages, e.g. `start_index: 20000`). Re-read it each run; rules may change. Rules used:

| Rule | Summary |
|------|---------|
| PA-001 | Flow name: `[App Prefix] - [Connector] - [Data Store] - [Event Code(s)] - [Purpose]`. Connector: `DV` Dataverse, `SP` SharePoint, `CF` instant/child, `SCH` scheduled, `PA` Power Apps, `OUT` Outlook, `TEA` Teams. Events: `NEW`, `MOD`, `DEL` (combine, e.g. `NEWMOD`). Omit app prefix if shared across apps; skip data store if none. |
| PA-002 | Flow description: purpose, trigger, business context, dependencies (child flows, APIs). |
| PA-003 | Trigger name: verb-noun, descriptive, no abbreviations (e.g. `When an Account Row Is Created`). |
| PA-004 | Rename every action: verb-noun, Title Case, include data source/entity; never leave `Condition`, `Apply_to_each`, `Compose`, etc. |
| PA-005 | Variables: camelCase + type prefix (`str`, `int`, `bool`, `arr`, `obj`, `flt`). |
| PA-007 | Scope-based Try / Catch / Finally. Catch runs after Try `Failed`, `TimedOut`, `Skipped`; logs error, notifies, terminates as Failed. Finally runs after Catch in any state. |
| PA-008 | Initialize all variables at the very top (see the technical exception below). |
| PA-009 | No hardcoded URLs, emails, IDs → use Environment Variables. |
| PA-011 | Notes on complex expressions / business rules (not obvious ones). |
| PA-012 | Flows must live in a solution. |
| PA-013 | Dataverse triggers: set column filter and row filter. |
| PA-014 | Dataverse queries: select columns, filter rows, limit count. |

## 2. Tools

MCP server `flowagent` (Copilot CLI prefix `flowagent-`), GitHub MCP/`web_fetch`, and Azure CLI + PowerShell.

| Step | Tool |
|------|------|
| Read flow | `get_flow(env, flow)` (use `path` for sub-sections, e.g. `properties.definition.actions`) |
| Read standards | `github-mcp-server-get_file_contents` for paths, `web_fetch` on the raw URL for content |
| Replace definition | `update_flow(env, flow, definition)` (auto-backup; whole definition must be sent) |
| Small edits | `edit_flow` (set/add/remove/merge by path) |
| Verify | `get_flow` with `path` |
| Rename / flow description | **Dataverse Web API `PATCH /api/data/v9.2/workflows(<flowId>)`** with `{name, description}` via PowerShell `Invoke-RestMethod` (full script in section 4) |
| Get org URL | BAP API `GET .../scopes/admin/environments/<envId>?$expand=properties.linkedEnvironmentMetadata` → `instanceApiUrl` (PowerShell + `az` token) |
| Auth tokens | `az account get-access-token --resource <api-or-org-url>` (needs prior `az login`) |
| Verify rename | Dataverse `GET workflows(<flowId>)?$select=name,description` |

## 3. Procedure

1. Parse `envId` and `flowId` from the URL.
2. `get_flow` → capture the definition, `connectionReferences`, solution/managed status. If `isManaged: true`, stop and ask the user.
3. Fetch and read the standards file completely.
4. Build the new definition (rules in section 3.1) and send it with `update_flow` (do **not** send `name` here; it is ignored/fails for solution flows).
5. Rename the flow and set its description via Dataverse PATCH (section 4).
6. Verify with `get_flow` (`properties.definition.actions...description`) and a Dataverse GET on name/description.
7. Report to the user: new name, action rename map, deviations from the standards, open recommendations.

### 3.1 Building the definition

- Keep unchanged: `$schema`, `contentVersion`, the `$connections` and `$authentication` parameters, `metadata.operationMetadataId`, `inputs.host`, `inputs.parameters`, `authentication: "@parameters('$authentication')"`. Do not touch `connectionReferences`.
- **Renaming** = change the JSON key **and** update every reference: `runAfter`, `outputs('X')`, `body('X')`, `items('X')`, `result('X')`, `actions('X')`. Action keys use underscores (`Get_Customer_Details`); the display name is derived from them. Use ` - ` in scope keys as needed (`Try_-_Process_Orders`).
- **Notes** = the `description` property on each action and on the trigger (shown as a note in the designer). Explain *why* / the business rule; skip obvious notes.
- **Flow description** = top-level `definition.description` as well (internal only), plus the Dataverse `description` column (section 4), which is what Make displays.
- **Structure:**
  ```
  Trigger (renamed)
  Initialize <varName>…            ← root level, one per variable (see below)
  Scope "Try - <purpose>"          ← all business logic; runAfter: Initialize (Succeeded)
  Scope "Catch - Handle Errors"    ← runAfter Try: ["Failed","TimedOut","Skipped"]
      Compose "Compose Error Details"      = @result('Try_-_<purpose>')
      (log error + notify – see below)
      Terminate "Terminate with Failed Status" (runStatus: Failed, runError with message)
  Scope "Finally - Cleanup"        ← runAfter Catch: ["Succeeded","Failed","TimedOut","Skipped"]
  ```
- **Technical exception to PA-008:** `InitializeVariable` cannot be nested inside any Scope (save error `InvalidVariableInitialization`). Keep initializations at the root, before Try, and rename variables per PA-005 (update all `variables('…')` / `Set`/`Increment` references).
- **Catch minimum (PA-007):** log + notify + terminate. If no logging table / support mailbox is known, do **not** invent one: implement the Compose + Terminate, document the gap in the notes and in the report, and ask the user for the destination.
- `result()` only works inside Scope/ForEach/Until/Switch, so it must be called from Catch/Finally referencing the Try scope.
- Never use deprecated operations (e.g. Outlook `SendEmail` → `SendEmailV2`).
- Do not change business behavior. Flag PA-009/013/014 deviations as recommendations rather than altering logic silently (unless the user asks).

## 4. Rename and describe via Dataverse Web API

`update_flow` with `name` returns HTTP 500 (`ArgumentNullException`) on solution flows, and `edit_flow` only targets the definition. Use a PATCH on the `workflows` table instead.

```powershell
$envId  = "<envId>";  $flowId = "<flowId>"
# 1. Org URL via BAP API
$bap = az account get-access-token --resource https://api.bap.microsoft.com/ --query accessToken -o tsv
$org = (Invoke-RestMethod -Headers @{Authorization="Bearer $bap"} `
  "https://api.bap.microsoft.com/providers/Microsoft.BusinessAppPlatform/scopes/admin/environments/$envId?api-version=2021-04-01&`$expand=properties.linkedEnvironmentMetadata").properties.linkedEnvironmentMetadata.instanceApiUrl
# 2. Dataverse token + PATCH
$t = az account get-access-token --resource $org --query accessToken -o tsv
$h = @{Authorization="Bearer $t"; "Content-Type"="application/json"; "OData-Version"="4.0"}
$body = @{ name = "<new flow name>"; description = "<description>" } | ConvertTo-Json
Invoke-RestMethod -Method Patch -Headers $h -Uri "$org/api/data/v9.2/workflows($flowId)" -Body ([Text.Encoding]::UTF8.GetBytes($body))
# 3. Verify
Invoke-RestMethod -Headers $h -Uri "$org/api/data/v9.2/workflows($flowId)?`$select=name,description"
```

Prerequisite: `az login` with a user that has rights on the environment (check with `whoami` / `az account show`). Send the body as UTF-8 bytes; accented characters can be corrupted otherwise (the example avoided them).

## 5. Naming a trigger-based flow (quick guide)

1. Find the trigger connector → prefix; find the data store (Dataverse table = `subscriptionRequest/entityname`); find the event (Dataverse `subscriptionRequest/message`: 1 = Create, 2 = Delete, 3 = Update, 4 = Create or Update, 5 = Create or Delete, 6 = Update or Delete, 7 = Create, Update or Delete → `NEW`/`DEL`/`MOD`/combinations).
2. Purpose = short summary of what the flow does.
3. Table in PascalCase singular as in the examples (`Account`, `Contact`).

## 6. Reference run (worked example)

Flow `885951b1-e6e0-f111-84e9-70a8a5800c50`, env `bea5cbe6-53a2-e249-beae-84f39565c04a` ("FS1").

- Original name: `Copy of - Copy of - Copy of - Copy of - Copy of When a row is added, modified or deleted`.
- New name: `DV - Account - NEW - Send Email to All Accounts`.
- Rename map:

| Before | After |
|--------|-------|
| `When_a_row_is_added,_modified_or_deleted` | `When_an_Account_Row_Is_Created` |
| `Initialize_variable` (var `SendEmail`) | `Initialize_boolSendEmail` (var `boolSendEmail`), root level |
| *(new)* | `Try_-_Send_Emails_to_Accounts` (Scope) |
| `Condition` | `Check_if_Sending_Emails_Is_Enabled` |
| `List_rows` | `List_Account_Rows` |
| `Apply_to_each` | `Apply_to_Each_Account` |
| `Send_an_email_(V2)` | `Send_Email_to_Account` |
| *(new)* | `Catch_-_Handle_Errors` → `Compose_Error_Details`, `Terminate_with_Failed_Status` |
| *(new)* | `Finally_-_Cleanup` → `Compose_Final_Status` |

- Observations left as recommendations: trigger message is `1` (Create) although the original name said "added, modified or deleted"; trigger has no column/row filter (PA-013); `List Account Rows` has no select/filter/top (PA-014); hardcoded email subject/body (PA-009); Catch has no central log/notification yet (PA-007).

## 7. Final checklist

- [ ] Flow is in a solution and not managed.
- [ ] Flow name follows PA-001; description set (Dataverse `description`).
- [ ] Trigger and all actions renamed; no default names left; all references updated.
- [ ] Variables renamed per PA-005 and initialized at root.
- [ ] Try / Catch / Finally scopes with correct `runAfter` statuses.
- [ ] Notes (`description`) on trigger and actions.
- [ ] `update_flow` succeeded; `get_flow` and Dataverse GET confirm the changes.
- [ ] Flow state unchanged (do not start/stop it unless asked); deviations reported to the user.
