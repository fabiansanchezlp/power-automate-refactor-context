# Refactorizar un flujo de nube de Power Automate según las buenas prácticas

[English](refactor-powerautomate.en.md) · **Español**

Procedimiento para un agente de IA. **Entrada:** este archivo y la URL de un flujo. **Salida:** el flujo refactorizado, renombrado, descrito, anotado y con Try/Catch/Finally.

Formato de la URL del flujo:
`https://make.powerapps.com/environments/<envId>/solutions/<solutionId>/objects/cloudflows/<flowId>/view`

`envId` es el GUID después de `/environments/`; `flowId`, el GUID después de `/cloudflows/`.

## 1. Fuente de las buenas prácticas

Repositorio: <https://github.com/creativityspark/bestpractices>. Archivo: `Power Automate/Cloud-Flows.md`. El archivo raw supera los 20 KB; recupéralo por páginas, por ejemplo con `start_index: 20000`. Léelo de nuevo en cada ejecución, porque las reglas pueden cambiar.

| Regla | Resumen |
| --- | --- |
| PA-001 | Nombre del flujo: `[App Prefix] - [Connector] - [Data Store] - [Event Code(s)] - [Purpose]`. Conectores: `DV` Dataverse, `SP` SharePoint, `CF` instantáneo/hijo, `SCH` programado, `PA` Power Apps, `OUT` Outlook, `TEA` Teams. Eventos: `NEW`, `MOD`, `DEL`, combinables como `NEWMOD`. Omite el prefijo de aplicación si se comparte entre aplicaciones y el almacén de datos si no existe. |
| PA-002 | Descripción del flujo: finalidad, disparador, contexto de negocio y dependencias, incluidos flujos secundarios y API. |
| PA-003 | Nombre del disparador descriptivo, con verbo y sustantivo, sin abreviaturas, por ejemplo `When an Account Row Is Created`. |
| PA-004 | Renombra todas las acciones con verbo y sustantivo, en Title Case, incluyendo origen de datos o entidad. No dejes nombres como `Condition`, `Apply_to_each` o `Compose`. |
| PA-005 | Variables en camelCase con prefijo de tipo: `str`, `int`, `bool`, `arr`, `obj`, `flt`. |
| PA-007 | Try / Catch / Finally mediante scopes. Catch se ejecuta tras Try en estado `Failed`, `TimedOut` o `Skipped`; registra el error, notifica y termina como Failed. Finally se ejecuta después de Catch en cualquier estado. |
| PA-008 | Inicializa todas las variables al principio, con la excepción técnica indicada abajo. |
| PA-009 | Sustituye URL, correos e ID fijos por variables de entorno. |
| PA-011 | Añade notas para expresiones complejas y reglas de negocio, evitando notas obvias. |
| PA-012 | Los flujos deben pertenecer a una solución. |
| PA-013 | En disparadores de Dataverse, configura filtros de columnas y filas. |
| PA-014 | En consultas de Dataverse, selecciona columnas, filtra filas y limita el número de registros. |

## 2. Herramientas

Servidor MCP `flowagent`, con prefijo `flowagent-` en Copilot CLI, MCP de GitHub / `web_fetch`, Azure CLI y PowerShell.

| Paso | Herramienta |
| --- | --- |
| Leer el flujo | `get_flow(env, flow)`; utiliza `path` para subsecciones como `properties.definition.actions`. |
| Leer las reglas | `github-mcp-server-get_file_contents` para las rutas y `web_fetch` sobre la URL raw para el contenido. |
| Sustituir la definición | `update_flow(env, flow, definition)`, con copia automática; envía la definición completa. |
| Cambios pequeños | `edit_flow`: set/add/remove/merge por ruta. |
| Verificar | `get_flow` con `path`. |
| Renombrar y describir | Dataverse Web API, `PATCH /api/data/v9.2/workflows(<flowId>)`, con `{name, description}` mediante `Invoke-RestMethod`; consulta el script de la sección 4. |
| Obtener la URL de la organización | API BAP, `GET .../scopes/admin/environments/<envId>?$expand=properties.linkedEnvironmentMetadata`; lee `instanceApiUrl` usando PowerShell y un token obtenido con `az`. |
| Obtener tokens | `az account get-access-token --resource <api-or-org-url>`; requiere `az login` previo. |
| Verificar el nombre | Dataverse, `GET workflows(<flowId>)?$select=name,description`. |

## 3. Procedimiento

1. Extrae `envId` y `flowId` de la URL.
2. Lee el flujo con `get_flow` y conserva la definición, `connectionReferences` y la información de solución y estado gestionado. Si `isManaged: true`, detente y pregunta al usuario.
3. Descarga y lee completamente el archivo de buenas prácticas.
4. Construye la definición nueva según la sección 3.1 y envíala con `update_flow`. No envíes `name` aquí: se ignora o falla en flujos de solución.
5. Renombra el flujo y establece su descripción mediante PATCH de Dataverse, según la sección 4.
6. Verifica con `get_flow`, por ejemplo `properties.definition.actions...description`, y con GET de Dataverse para nombre y descripción.
7. Informa del nombre nuevo, el mapa de acciones renombradas, las desviaciones de las reglas y las recomendaciones pendientes.

### 3.1 Construcción de la definición

- Conserva `$schema`, `contentVersion`, los parámetros `$connections` y `$authentication`, `metadata.operationMetadataId`, `inputs.host`, `inputs.parameters` y `authentication: "@parameters('$authentication')"`. No modifiques `connectionReferences`.
- **Renombrar** implica cambiar la clave JSON y todas sus referencias: `runAfter`, `outputs('X')`, `body('X')`, `items('X')`, `result('X')` y `actions('X')`. Utiliza guiones bajos en las claves, como `Get_Customer_Details`; el nombre visible se deriva de ellas. Usa ` - ` en claves de scopes cuando corresponda, como `Try_-_Process_Orders`.
- **Notas:** utiliza la propiedad `description` de cada acción y del disparador, que el diseñador muestra como nota. Explica el motivo o la regla de negocio y evita notas obvias.
- **Descripción del flujo:** establece también `definition.description`, de uso interno, y la columna `description` de Dataverse, que es la que muestra Make.
- **Estructura:**

```text
Disparador renombrado
Initialize <varName>…            # En la raíz, una acción por variable
Scope "Try - <purpose>"          # Lógica de negocio; runAfter: Initialize (Succeeded)
Scope "Catch - Handle Errors"    # runAfter Try: ["Failed","TimedOut","Skipped"]
    Compose "Compose Error Details" = @result('Try_-_<purpose>')
    Registro y notificación del error, según lo indicado abajo
    Terminate "Terminate with Failed Status" # runStatus: Failed y runError con mensaje
Scope "Finally - Cleanup"        # runAfter Catch: ["Succeeded","Failed","TimedOut","Skipped"]
```

- **Excepción técnica a PA-008:** `InitializeVariable` no puede anidarse en un Scope; provoca `InvalidVariableInitialization` al guardar. Mantén las inicializaciones en la raíz, antes de Try, y renombra las variables según PA-005, actualizando `variables('…')` y las referencias de Set/Increment.
- **Mínimo de Catch, PA-007:** registrar, notificar y terminar. Si no se conoce una tabla de registro o un buzón de soporte, no inventes uno. Implementa Compose y Terminate, documenta la carencia en las notas y el informe y pregunta al usuario por el destino.
- `result()` solo funciona dentro de Scope/ForEach/Until/Switch; llámalo desde Catch/Finally haciendo referencia al scope Try.
- No utilices operaciones obsoletas, por ejemplo Outlook `SendEmail`; utiliza `SendEmailV2`.
- Conserva el comportamiento de negocio. Informa de desviaciones PA-009/013/014 como recomendaciones, sin alterar silenciosamente la lógica, salvo petición del usuario.

## 4. Renombrar y describir mediante Dataverse Web API

En flujos de solución, `update_flow` con `name` devuelve HTTP 500, `ArgumentNullException`, y `edit_flow` solo modifica la definición. Utiliza PATCH sobre la tabla `workflows`.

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

Requisito: ejecuta `az login` con un usuario con permisos sobre el entorno; compruébalo con `whoami` / `az account show`. Envía el cuerpo como bytes UTF-8 para conservar los caracteres acentuados.

## 5. Nombrar un flujo según su disparador

1. Identifica el conector y su prefijo, el almacén de datos y el evento. Para Dataverse, la tabla está en `subscriptionRequest/entityname` y el evento en `subscriptionRequest/message`: 1 = Create, 2 = Delete, 3 = Update, 4 = Create or Update, 5 = Create or Delete, 6 = Update or Delete, 7 = Create, Update or Delete. Traduce estos valores a `NEW` / `DEL` / `MOD` o sus combinaciones.
2. Resume la finalidad del flujo.
3. Utiliza el nombre singular de la tabla en PascalCase, como `Account` o `Contact`.

## 6. Ejecución de referencia

Flujo `885951b1-e6e0-f111-84e9-70a8a5800c50`, entorno `bea5cbe6-53a2-e249-beae-84f39565c04a`, "FS1".

- Nombre original: `Copy of - Copy of - Copy of - Copy of - Copy of When a row is added, modified or deleted`.
- Nombre nuevo: `DV - Account - NEW - Send Email to All Accounts`.
- Mapa de cambios:

| Antes | Después |
| --- | --- |
| `When_a_row_is_added,_modified_or_deleted` | `When_an_Account_Row_Is_Created` |
| `Initialize_variable`, variable `SendEmail` | `Initialize_boolSendEmail`, variable `boolSendEmail`, en la raíz |
| Nuevo | `Try_-_Send_Emails_to_Accounts`, Scope |
| `Condition` | `Check_if_Sending_Emails_Is_Enabled` |
| `List_rows` | `List_Account_Rows` |
| `Apply_to_each` | `Apply_to_Each_Account` |
| `Send_an_email_(V2)` | `Send_Email_to_Account` |
| Nuevo | `Catch_-_Handle_Errors`, con `Compose_Error_Details` y `Terminate_with_Failed_Status` |
| Nuevo | `Finally_-_Cleanup`, con `Compose_Final_Status` |

Quedaron como recomendaciones: el evento del disparador es `1`, Create, aunque el nombre original decía "added, modified or deleted"; faltan filtros de columnas/filas en el disparador, PA-013; la consulta `List Account Rows` no tiene select/filter/top, PA-014; el asunto y cuerpo del correo contienen valores fijos, PA-009; y Catch todavía carece de registro centralizado y notificación, PA-007.

## 7. Lista de comprobación final

- [ ] El flujo pertenece a una solución y no está gestionado.
- [ ] El nombre sigue PA-001 y la columna `description` de Dataverse está establecida.
- [ ] El disparador y todas las acciones tienen nombres descriptivos y todas las referencias están actualizadas.
- [ ] Las variables siguen PA-005 y se inicializan en la raíz.
- [ ] Los scopes Try / Catch / Finally tienen los estados `runAfter` correctos.
- [ ] Hay notas mediante `description` en disparador y acciones.
- [ ] `update_flow` se completó y `get_flow` y GET de Dataverse confirman los cambios.
- [ ] El estado del flujo no ha cambiado; no se inicia ni detiene sin petición. Se informa al usuario de las desviaciones.
