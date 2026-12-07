[**English**](README.md) · [Español](README.es.md)

<p align="center">
  <img src="assets/portada.png" alt="Talk cover in Spanish: If it breaks at 3 a.m., at least make it understandable." width="720">
</p>

# Power Automate Refactor Context

### If it breaks at 3 a.m., at least make it understandable.

Refactor your **Power Automate flows with AI**: names that explain intent, descriptive notes, and errors with context.

A Markdown file you attach when working with [Microsoft's Power Automate plugin](https://github.com/microsoft/power-platform-skills/tree/main/plugins/power-automate). It defines what the agent should change, what it should preserve, and how to verify that changes were saved.

**[View the presentation · Spanish](https://fabiansanchezlp.github.io/power-automate-refactor-context/)** · **[Open the context · Spanish](power-automate-contexto.md)** · **[Quick start](#quick-start)**

English is the default language of this repository. Documentation is also available in Spanish. The context file and presentation are currently in Spanish. The context's `idioma` setting controls the language of names and text generated in the flow, independently of the README language.

## Why this project?

You build a flow in a hurry. It works. Weeks later, you come back to `Condition 7`, `Compose 12`, and `Apply to each 3` and need to remember what each step does.

This context turns that maintenance work into a reusable request. It has evolved through real executions: references that needed updating, display names that did not persist, and errors inside loops that an outer Catch could not explain in detail.

## What it does

| Change | Expected result |
| --- | --- |
| Flow display name | Follows the chosen convention while preserving the flow's identity. |
| Trigger and actions | Descriptive names and updated references, including expressions and dependencies. |
| Notes | Explanations of 1–2 lines per action, where the tools support saving them. |
| Flow description | If empty, explains the flow's purpose without describing the refactoring. |
| Error handling | Adds or completes compatible Try/Catch handling without duplicating equivalent handlers. |
| Verification | Reads back saved content and checks changes; a preview does not count as a write. |
| Potential improvements | Suggests functional changes, such as filtering records or selecting fewer columns, without applying them. |

The context instructs the agent to preserve identifiers, connections, activation state, and useful human-written content. Adding error handling is a behavior change authorized by this task and must be validated accordingly.

## Three naming sources

1. **Another flow:** infer the style of a reference without copying its logic.
2. **Best practices:** consult [creativityspark/bestpractices at a pinned revision](https://github.com/creativityspark/bestpractices/blob/a4814949c2d4d21f5b1ca593d040175ba587fe93/Power%20Automate/Cloud-Flows.md).
3. **Your own convention:** provide a language, format, prefixes, and examples.

You can also configure an automatic priority order. Selecting option 2 does not require the information needed for options 1 or 3.

## Quick start

You need Microsoft's plugin installed in a compatible client, access to the environment, and permission to edit the flow. The Markdown file supplies instructions; it does not install tools or grant permissions.

1. Download [power-automate-contexto.md · Spanish](power-automate-contexto.md) and save it locally.
2. Copy the URL of the flow you want to edit.
3. Run this prompt, replacing the URL and file path:

```text
/power-automate:build-flow
Edit this existing flow: <FLOW_URL>
Context file: "C:\path\power-automate-contexto.md"
Option 2.
```

The command is the one used during this project's development. Check the command and capabilities of your installed plugin version.

The context displays a plan and requests applying, saving, and publishing changes as needed **without additional confirmation**, while preserving the activation state and not running the flow. Start with a test flow and review that scope before using it in your environment.

For names and generated text in English, set `idioma: en` in your local context file, or explicitly request English in the prompt. Writing the prompt in English alone does not override `idioma: es`.

## Naming example

These examples use Spanish output (`idioma: es`), matching the project's current context.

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

The [presentation](https://fabiansanchezlp.github.io/power-automate-refactor-context/) is a self-contained HTML file with animations, an index, keyboard navigation, and interactive examples. You can also download [the HTML](docs/index.html) and open it locally. Its examples are illustrative and do not connect to Power Automate.

## Files

| Path | Contents |
| --- | --- |
| `README.md` / `README.es.md` | English / Spanish documentation. |
| `power-automate-contexto.md` | Agent instructions, currently in Spanish. |
| `docs/index.html` | Self-contained Spanish presentation and GitHub Pages entry point. |
| `assets/portada.png` | Spanish talk cover. |

## Credits

- [Microsoft Power Platform Skills](https://github.com/microsoft/power-platform-skills): Power Automate plugin.
- [creativityspark/bestpractices](https://github.com/creativityspark/bestpractices/blob/a4814949c2d4d21f5b1ca593d040175ba587fe93/Power%20Automate/Cloud-Flows.md): naming guidance used as a reference.
- [Microsoft Learn: work with cloud flows using code](https://learn.microsoft.com/en-us/power-automate/manage-flows-with-code).
- [Microsoft Learn: expression functions reference](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference).

A project by **[Fabian Sánchez](https://github.com/fabiansanchezlp)**. This independent supplementary context is not an official Microsoft feature and does not make the community guide an official product standard.

## Ideas and contributions

Found an execution that does not follow the context? Open an issue with the plugin version, model used, expected result, and an anonymized trace. Omit tokens, email addresses, payloads, and private environment data.
