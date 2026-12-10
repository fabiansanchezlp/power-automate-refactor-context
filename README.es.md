[English](README.md) · [**Español**](README.es.md)

<p align="center">
  <img src="assets/cover.png" alt="Si se rompe a las 3 de la mañana, que al menos se entienda. Refactoriza tus Power Automate con IA." width="720">
</p>

# Power Automate Refactor Context

### Si se rompe a las 3 de la mañana, que al menos se entienda.

Refactoriza tus flujos de **Power Automate con IA**: nombres que explican su intención, notas descriptivas y errores con contexto.

Un archivo de contexto Markdown que proporcionas directamente a GitHub Copilot CLI, con los servidores MCP `flowagent` y GitHub disponibles. Define qué debe cambiar el agente, qué debe conservar y cómo comprobar que los cambios se guardaron.

**[Descargar la presentación](https://github.com/fabiansanchezlp/power-automate-refactor-context/raw/refs/heads/main/docs/index.html)** · **[Abrir el contexto](contexto-refactorizar-powerautomate.md)** · **[Uso rápido](#uso-rápido)**

El contexto está disponible en [español](contexto-refactorizar-powerautomate.md) y en [inglés](refactor-powerautomate.en.md). Ambas versiones describen el mismo procedimiento. La presentación está en español. Indica expresamente el idioma deseado para los nombres y notas si lo necesitas.

## ¿Por qué este proyecto?

Creas un flujo deprisa. Funciona. Semanas después vuelves a `Condition 7`, `Compose 12` y `Apply to each 3` y necesitas recordar qué hace cada paso.

Este contexto convierte ese trabajo de mantenimiento en una petición reutilizable. Se ha ido ajustando a partir de ejecuciones reales: referencias que deben actualizarse, nombres que no persistían y errores dentro de bucles que un Catch exterior no detallaba.

## Qué hace

| Cambio | Resultado esperado |
| --- | --- |
| Nombre visible del flujo | Sigue la convención elegida, conservando su identidad. |
| Disparador y acciones | Nombres descriptivos y referencias actualizadas, incluidas expresiones y dependencias. |
| Notas | Explicaciones de 1–2 líneas por acción, cuando las herramientas permitan guardarlas. |
| Descripción del flujo | Explica finalidad, disparador, contexto funcional y dependencias. |
| Manejo de errores | Añade o completa Try/Catch/Finally compatible, sin duplicar manejo equivalente. |
| Verificación | Relee lo guardado y comprueba los cambios; no confunde una vista previa con una escritura. |
| Posibles mejoras | Propone cambios funcionales, como filtrar registros o limitar columnas, sin aplicarlos. |

El contexto pide conservar identificadores, conexiones, estado de activación y contenido humano útil. Añadir manejo de errores es un cambio de comportamiento autorizado por esta tarea y debe validarse como tal.

## Uso rápido

### Instalar las herramientas de Power Automate

Instala GitHub Copilot CLI, Node.js 18 o superior y Azure CLI. Tu cuenta de Azure debe tener permisos de edición en el entorno de Power Platform de destino.

Dentro de una sesión de Copilot CLI, instala el plugin de Power Automate de Microsoft:

```text
/plugin marketplace add microsoft/power-platform-skills
/plugin install power-automate@power-platform-skills
```

El plugin incluye las skills de Power Automate y registra el servidor MCP `flowagent`. Abre `/mcp` y comprueba que `flowagent` esté disponible y conectado. Copilot CLI incluye el servidor MCP de GitHub, que se utiliza para consultar las buenas prácticas comunitarias.

Inicia sesión en Azure desde PowerShell o tu terminal:

```powershell
az login
```

Consulta las [instrucciones de instalación del plugin de Microsoft](https://github.com/microsoft/power-platform-skills/blob/main/plugins/power-automate/README.md) y la [configuración MCP de Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers).

### Usar el contexto directamente en Copilot CLI

Descarga el [contexto en español](contexto-refactorizar-powerautomate.md) o el [contexto en inglés](refactor-powerautomate.en.md). Adjunta el archivo en Copilot CLI, por ejemplo mediante `@`, y escribe:

```text
Sigue el archivo adjunto contexto-refactorizar-powerautomate.md para refactorizar este flujo:
<URL_DEL_FLUJO>
Al final dame las recomendaciones pendientes.
```

Copilot sigue el contexto mediante las herramientas MCP disponibles. La instalación del plugin proporciona esas herramientas; no necesitas invocar por separado una skill como `/power-automate:build-flow`.

Formato esperado de URL:

```text
https://make.powerapps.com/environments/<envId>/solutions/<solutionId>/objects/cloudflows/<flowId>/view
```

El procedimiento consulta la guía comunitaria en cada ejecución. Renombra flujo, disparador, acciones y variables; añade notas y descripción; e incorpora Try/Catch/Finally. Las inicializaciones de variables permanecen en la raíz. El nombre y la descripción se guardan por separado mediante PATCH de Dataverse y se releen para verificarlo. Ante una solución gestionada debe detenerse y preguntar.

Empieza con un flujo de pruebas. El contexto solicita cambios directamente en el entorno. Las mejoras funcionales, como filtros, límites de registros y variables de entorno, quedan como recomendaciones salvo petición expresa. El contexto no instala herramientas, concede permisos ni ejecuta el flujo.

## Ejemplo de renombrado

| Antes | Después, según la convención |
| --- | --- |
| `Condition` | `Comprobar_envio_de_correo` |
| `List_rows` | `Listar_cuentas_para_correo` |
| `Apply_to_each` | `Para_cada_cuenta` |
| `Send_an_email_(V2)` | `Enviar_correo_a_cuenta` |

Una expresión como `outputs('List_rows')` debe actualizarse a `outputs('Listar_cuentas_para_correo')`. Cambiar solo el nombre de la acción no basta.

## Qué conviene saber

- **Depende de las herramientas disponibles.** La escritura de notas, los permisos y las operaciones compatibles pueden variar entre instalaciones y tipos de flujo. Si una parte falla, el agente debe informar del resultado parcial.
- **Nombre y definición son cambios separados.** Para flujos de solución, el contexto indica PATCH directo a Dataverse para `name` y, cuando corresponda, `description`. La actualización de acciones utiliza la herramienta de edición compatible.
- **El diagnóstico anidado tiene límites.** `result()` devuelve el primer nivel del contenedor consultado y `union()` no recorre el árbol automáticamente. El agente debe respetar ámbitos y declarar cobertura parcial si corresponde.
- **Guardar no demuestra que la ejecución sea correcta.** Las comprobaciones de definición y persistencia no sustituyen las pruebas funcionales.
- **El archivo es una ayuda, no una garantía de ejecución.** Las trazas del proyecto muestran diferencias entre modelos y versiones. Verifica los resultados relevantes.

## La charla

**«Si se rompe a las 3 de la mañana, que al menos se entienda»**  
*Refactoriza tus Power Automate con IA.*

Material preparado para **Christmas Power Data Platform**, con un recorrido de unos 20 minutos.

La presentación es un HTML autónomo con animaciones, índice, navegación por teclado y ejemplos interactivos. [Descarga el HTML](https://github.com/fabiansanchezlp/power-automate-refactor-context/raw/refs/heads/main/docs/index.html), guárdalo y ábrelo en tu navegador. También puedes [ver su código](docs/index.html). Los ejemplos incluidos son ilustrativos y no conectan con Power Automate.

## Archivos

| Ruta | Contenido |
| --- | --- |
| `README.md` / `README.es.md` | Documentación en inglés / español. |
| `contexto-refactorizar-powerautomate.md` | Procedimiento completo del agente, en español. |
| `refactor-powerautomate.en.md` | Procedimiento equivalente en inglés. |
| `docs/index.html` | Presentación autónoma y entrada de GitHub Pages. |
| `assets/cover.png` | Portada de la charla. |

## Créditos

- [creativityspark/bestpractices](https://github.com/creativityspark/bestpractices/blob/main/Power%20Automate/Cloud-Flows.md): guía de convenciones utilizada como referencia.
- [Microsoft Learn: administrar flujos con código](https://learn.microsoft.com/en-us/power-automate/manage-flows-with-code).
- [Microsoft Learn: referencia de funciones de expresiones](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference).

Proyecto de **[Fabian Sánchez](https://github.com/fabiansanchezlp)**. Contexto complementario independiente; no es una funcionalidad oficial de Microsoft ni convierte la guía comunitaria en normativa del producto.

## Ideas y aportaciones

¿Has encontrado una ejecución que no cumple el contexto? Abre una issue con la versión de Copilot CLI, las versiones de los servidores MCP, el modelo utilizado, el resultado esperado y una traza anonimizada. Omite tokens, correos, payloads y datos privados del entorno.
