[English](README.md) · [**Español**](README.es.md)

<p align="center">
  <img src="assets/portada.png" alt="Si se rompe a las 3 de la mañana, que al menos se entienda. Refactoriza tus Power Automate con IA." width="720">
</p>

# Power Automate Refactor Context

### Si se rompe a las 3 de la mañana, que al menos se entienda.

Refactoriza tus flujos de **Power Automate con IA**: nombres que explican su intención, notas descriptivas y errores con contexto.

Un archivo Markdown que adjuntas al trabajar con el [plugin de Power Automate de Microsoft](https://github.com/microsoft/power-platform-skills/tree/main/plugins/power-automate). Define qué debe cambiar el agente, qué debe conservar y cómo comprobar que los cambios se guardaron.

**[Ver la presentación](https://fabiansanchezlp.github.io/power-automate-refactor-context/)** · **[Abrir el contexto](power-automate-contexto.md)** · **[Uso rápido](#uso-rápido)**

El inglés es el idioma principal del repositorio. La documentación también está disponible en español. El contexto y la presentación están, por ahora, en español. La opción `idioma` del contexto controla el idioma de los nombres y textos generados en el flujo.

## ¿Por qué este proyecto?

Creas un flujo deprisa. Funciona. Semanas después vuelves a `Condition 7`, `Compose 12` y `Apply to each 3` y necesitas recordar qué hace cada paso.

Este contexto convierte ese trabajo de mantenimiento en una petición reutilizable. Se ha ido ajustando a partir de ejecuciones reales: referencias que deben actualizarse, nombres que no persistían y errores dentro de bucles que un Catch exterior no detallaba.

## Qué hace

| Cambio | Resultado esperado |
| --- | --- |
| Nombre visible del flujo | Sigue la convención elegida, conservando su identidad. |
| Disparador y acciones | Nombres descriptivos y referencias actualizadas, incluidas expresiones y dependencias. |
| Notas | Explicaciones de 1–2 líneas por acción, cuando las herramientas permitan guardarlas. |
| Descripción del flujo | Si está vacía, explica su finalidad funcional sin detallar el refactor. |
| Manejo de errores | Añade o completa Try/Catch compatible, sin duplicar manejo equivalente. |
| Verificación | Relee lo guardado y comprueba los cambios; no confunde una vista previa con una escritura. |
| Posibles mejoras | Propone cambios funcionales, como filtrar registros o limitar columnas, sin aplicarlos. |

El contexto pide conservar identificadores, conexiones, estado de activación y contenido humano útil. Añadir manejo de errores es un cambio de comportamiento autorizado por esta tarea y debe validarse como tal.

## Tres formas de elegir los nombres

1. **Otro flujo:** inferir el estilo de una referencia sin copiar su lógica.
2. **Buenas prácticas:** consultar la guía de [creativityspark/bestpractices en una revisión fijada](https://github.com/creativityspark/bestpractices/blob/a4814949c2d4d21f5b1ca593d040175ba587fe93/Power%20Automate/Cloud-Flows.md).
3. **Convención propia:** aportar idioma, formato, prefijos y ejemplos.

También puedes configurar una prioridad automática. Si eliges la opción 2, no debes aportar los datos de las opciones 1 o 3.

## Uso rápido

Necesitas el plugin de Microsoft instalado en un cliente compatible, acceso al entorno y permisos para editar el flujo. El Markdown aporta instrucciones; no instala herramientas ni concede permisos.

1. Descarga [power-automate-contexto.md](power-automate-contexto.md) y guárdalo localmente.
2. Copia la URL del flujo que quieres editar.
3. Ejecuta este prompt, sustituyendo la URL y la ruta:

```text
/power-automate:build-flow
Edita este flujo: <URL_DEL_FLUJO>
Contexto: "C:\ruta\power-automate-contexto.md"
Opción 2.
```

El comando corresponde al usado durante el desarrollo de este proyecto. Comprueba el comando y las capacidades de la versión del plugin que tengas instalada.

El contexto muestra el plan y solicita aplicar, guardar y publicar lo necesario **sin confirmación adicional**, conservando el estado de activación y sin ejecutar el flujo. Empieza con un flujo de pruebas y revisa ese alcance antes de usarlo en tu entorno.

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

La [presentación](https://fabiansanchezlp.github.io/power-automate-refactor-context/) es un HTML autónomo con animaciones, índice, navegación por teclado y ejemplos interactivos. También puedes descargar [el HTML](docs/index.html) y abrirlo en local. Los ejemplos incluidos son ilustrativos y no conectan con Power Automate.

## Archivos

| Ruta | Contenido |
| --- | --- |
| `README.md` / `README.es.md` | Documentación en inglés / español. |
| `power-automate-contexto.md` | Instrucciones que se adjuntan al agente. |
| `docs/index.html` | Presentación autónoma y entrada de GitHub Pages. |
| `assets/portada.png` | Portada de la charla. |

## Créditos

- [Microsoft Power Platform Skills](https://github.com/microsoft/power-platform-skills): plugin de Power Automate.
- [creativityspark/bestpractices](https://github.com/creativityspark/bestpractices/blob/a4814949c2d4d21f5b1ca593d040175ba587fe93/Power%20Automate/Cloud-Flows.md): guía de convenciones utilizada como referencia.
- [Microsoft Learn: administrar flujos con código](https://learn.microsoft.com/en-us/power-automate/manage-flows-with-code).
- [Microsoft Learn: referencia de funciones de expresiones](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference).

Proyecto de **[Fabian Sánchez](https://github.com/fabiansanchezlp)**. Contexto complementario independiente; no es una funcionalidad oficial de Microsoft ni convierte la guía comunitaria en normativa del producto.

## Ideas y aportaciones

¿Has encontrado una ejecución que no cumple el contexto? Abre una issue con la versión del plugin, el modelo utilizado, el resultado esperado y una traza anonimizada. Omite tokens, correos, payloads y datos privados del entorno.
