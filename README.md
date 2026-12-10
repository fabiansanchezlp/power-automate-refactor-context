[**English**](README.md) · [Español](README.es.md)

<p align="center">
  <img src="assets/cover.png" alt="Talk cover in Spanish: If it breaks at 3 a.m., at least make it understandable." width="720">
</p>

# Power Automate Refactor Context

### If it breaks at 3 a.m., at least make it understandable.

Refactor your **Power Automate flows with AI**: names that explain intent, descriptive notes, and errors with context.

A Markdown file you attach when working with [Microsoft's Power Automate plugin](https://github.com/microsoft/power-platform-skills/tree/main/plugins/power-automate). It defines what the agent should change, what it should preserve, and how to verify that changes were saved.

**[Download the presentation · Spanish](https://github.com/fabiansanchezlp/power-automate-refactor-context/raw/refs/heads/main/docs/index.html)** · **[Open the context](refactor-powerautomate.en.md)** · **[Quick start](#quick-start)**

The context is available in [English](refactor-powerautomate.en.md) and [Spanish](contexto-refactorizar-powerautomate.md). Both versions describe the same procedure. The presentation is in Spanish. Request the desired language for generated names and notes explicitly when needed.

## Why this project?

You build a flow in a hurry. It works. Weeks later, you come back to `Condition 7`, `Compose 12`, and `Apply to each 3` and need to remember what each step does.

This context turns that maintenance work into a reusable request. It has evolved through real executions: references that needed updating, display names that did not persist, and errors inside loops that an outer Catch could not explain in detail.

## What it does

| Change | Expected result |
| --- | --- |
| Flow display name | Follows the chosen convention while preserving the flow's identity. |
| Trigger and actions | Descriptive names and updated references, including expressions and dependencies. |
| Notes | Explanations of 1–2 lines per action, where the tools support saving them. |
| Flow description | Describes purpose, trigger, business context and dependencies. |
| Error handling | Adds or completes compatible Try/Catch/Finally handling without duplicating equivalent handlers. |
| Verification | Reads back saved content and checks changes; a preview does not count as a write. |
| Potential improvements | Suggests functional changes, such as filtering records or selecting fewer columns, without applying them. |

The context instructs the agent to preserve identifiers, connections, activation state, and useful human-written content. Adding error handling is a behavior change authorized by this task and must be validated accordingly.

## Quick start

The context is a complete English runbook. No separate `/power-automate:build-flow` invocation is required.

1. Download the [English context](refactor-powerautomate.en.md) or the [Spanish context](contexto-refactorizar-powerautomate.md).
2. Open Copilot CLI with the `flowagent` and GitHub MCP servers available; check `/mcp` if needed.
3. Run `az login` if Azure CLI authentication is required. Your account needs editing permissions in the target environment.
4. Attach the context using your client's attachment mechanism (for example `@`) and send:

```text
Follow the attached refactor-powerautomate.en.md to refactor this flow:
<FLOW_URL>
At the end, list the remaining recommendations.
```

Expected URL format:

```text
https://make.powerapps.com/environments/<envId>/solutions/<solutionId>/objects/cloudflows/<flowId>/view
```

The runbook reads the community standards each run. It renames the flow, trigger, actions and variables; adds notes and a flow description; and builds Try/Catch/Finally handling. Variable initializations stay at the root. Flow name and description are saved separately through Dataverse PATCH and read back for verification. A managed solution requires stopping and asking the user.

Use a test flow first. The context requests edits directly in the environment. Functional improvements such as filters, row limits and environment variables remain recommendations unless requested. The context does not install tools, grant permissions or run the flow.

## Naming example

These examples illustrate Spanish names. The current runbook uses English examples; explicitly request Spanish output if preferred.

| Before | After, depending on the convention |
| --- | --- |
| `Condition` | `Comprobar_envio_de_correo` |
| `List_rows` | `Listar_cuentas_para_correo` |
| `Apply_to_each` | `Para_cada_cuenta` |
| `Send_an_email_(V2)` | `Enviar_correo_a_cuenta` |

An expression such as `outputs('List_rows')` must become `outputs('Listar_cuentas_para_correo')`. Renaming only the action is not enough.

## What to keep in mind

- **Results depend on available tools.** Writing notes, permissions, and supported operations can vary between installations and flow types. If part of the task fails, the agent should report partial completion.
- **The name and definition are separate changes.** For solution-aware flows, the context specifies a direct Dataverse PATCH for `name` and, where needed, `description`. Action updates use a compatible editing tool.
- **Nested diagnostics have limits.** `result()` returns the first level of the queried container, and `union()` does not traverse the tree automatically. The agent must respect scopes and report partial coverage where applicable.
- **Saving does not prove correct execution.** Definition checks and readback do not replace functional testing.
- **The file is guidance, not an execution guarantee.** Project traces show differences between models and versions. Verify the relevant results.

## The talk

**“If it breaks at 3 a.m., at least make it understandable.”**  
*Refactor your Power Automate flows with AI.*

Material prepared for **Christmas Power Data Platform**, designed for a talk of approximately 20 minutes. The presentation itself is in Spanish.

The presentation is a self-contained HTML file with animations, an index, keyboard navigation, and interactive examples. [Download the HTML](https://github.com/fabiansanchezlp/power-automate-refactor-context/raw/refs/heads/main/docs/index.html), save it and open it in your browser. You can also [view its source](docs/index.html). Its examples are illustrative and do not connect to Power Automate.

## Files

| Path | Contents |
| --- | --- |
| `README.md` / `README.es.md` | English / Spanish documentation. |
| `refactor-powerautomate.en.md` | Complete agent runbook in English. |
| `contexto-refactorizar-powerautomate.md` | Equivalent agent runbook in Spanish. |
| `docs/index.html` | Self-contained Spanish presentation and GitHub Pages entry point. |
| `assets/cover.png` | Repository cover artwork. |

## Credits

- [Microsoft Power Platform Skills](https://github.com/microsoft/power-platform-skills): Power Automate plugin.
- [creativityspark/bestpractices](https://github.com/creativityspark/bestpractices/blob/main/Power%20Automate/Cloud-Flows.md): naming guidance used as a reference.
- [Microsoft Learn: work with cloud flows using code](https://learn.microsoft.com/en-us/power-automate/manage-flows-with-code).
- [Microsoft Learn: expression functions reference](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference).

A project by **[Fabian Sánchez](https://github.com/fabiansanchezlp)**. This independent supplementary context is not an official Microsoft feature and does not make the community guide an official product standard.

## Ideas and contributions

Found an execution that does not follow the context? Open an issue with the plugin version, model used, expected result, and an anonymized trace. Omit tokens, email addresses, payloads, and private environment data.
