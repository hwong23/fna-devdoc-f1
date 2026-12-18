# Guía de uso del análisis relacional SDA

## 1. Objetivo y alcance

Esta guía explica cómo solicitar y revisar análisis de arquitectura a partir de los catálogos, matrices y documentos del Sistema Documental de Arquitectura (SDA) de un proyecto. Está dirigida a equipos de arquitectura, líderes técnicos, responsables de datos y demás participantes que preparan o revisan documentación SDA.

La instrucción permite solicitar dos entregables en Markdown:

| Análisis | Propósito |
| --- | --- |
| Relacional de catálogos | Relacionar datos, aplicaciones, servicios, tecnología, integraciones y requerimientos; identificar brechas de trazabilidad. |
| Transición arquitectónica | Examinar la evolución desde el estado inicial hasta el objetivo, los componentes afectados, mecanismos de migración, riesgos y gobierno. |

La instrucción que rige la generación está en [análisis relacional SDA](../.github/instructions/analisis-sda-relacional.instructions.md). La [guía del sistema documental unificada](../guia_sistema_documental_unificada.md) proporciona el marco metodológico y describe los campos de los catálogos y matrices. Esta guía de uso no reemplaza ninguna de las dos.

> Los informes son apoyo para la revisión arquitectónica; no constituyen una aprobación, certificación ni evidencia de que una solución esté implementada. Sus conclusiones deben ser revisadas por los responsables correspondientes.

## 2. Antes de comenzar

1. Abra en VS Code el espacio de trabajo que contiene el repositorio SDA, incluida la carpeta `.github` con la instrucción, la guía metodológica y las carpetas `entrada` y `salida`.
2. Disponga de acceso a GitHub Copilot Chat y de un modo que pueda leer los archivos del espacio de trabajo y crear o modificar archivos, por ejemplo, el modo Agente cuando esté disponible. Revise las solicitudes de aprobación que presente la herramienta.
3. Reúna la documentación SDA pertinente y compruebe que está autorizada para ser utilizada con la herramienta, conforme a las políticas de la empresa. Evite incorporar credenciales, secretos o información personal innecesaria.
4. Verifique que exista una subcarpeta directa por proyecto dentro de `entrada` y conozca su nombre exacto. Los documentos pueden estar en esa carpeta o en subcarpetas interiores.
5. Compruebe que el asistente tenga disponible la instrucción. Si no parece aplicarla, mencione o adjunte explícitamente el archivo de instrucciones en el chat y vuelva a indicar el proyecto y el tipo de análisis.

Las plantillas del repositorio sirven para comprobar la estructura esperada; no reemplazan los datos reales del proyecto. No se exige la presencia de todos los archivos posibles si no corresponden al alcance solicitado.

## 3. Preparar la documentación del proyecto

La siguiente estructura es un **ejemplo ilustrativo** para dos proyectos; los nombres de proyecto y documentos dependen de lo que exista realmente:

```text
repositorio SDA/
├── .github/instructions/analisis-sda-relacional.instructions.md
├── guia_sistema_documental_unificada.md
├── entrada/
│   ├── crm/
│   │   ├── catalogo_datos.csv
│   │   ├── catalogo_sistemas.csv
│   │   ├── matriz_flujos_datos.csv
│   │   └── matriz_transicion_arquitectura.csv
│   └── otro-proyecto/
│       └── documentos SDA del otro proyecto
└── salida/
    ├── analisis_relacioncatalogos_crm.md
    └── analisis_transicion_crm.md
```

Las salidas mostradas son ejemplos de nombres, no archivos que deban existir previamente. Para preparar otro proyecto, cree su propia subcarpeta directa de `entrada` y coloque allí sus documentos. El análisis utiliza únicamente los documentos del proyecto seleccionado, incluidos los que estén en sus subcarpetas; no mezcla documentos de proyectos diferentes ni archivos sueltos en la raíz de `entrada`.

Según el alcance, pueden emplearse catálogos de datos, sistemas, tecnología y requerimientos, y matrices de integraciones, flujos de datos, transición y brechas/soluciones/gobierno. Incluya los documentos disponibles que respalden el análisis solicitado y conserve sus identificadores y referencias.

**Nombre del proyecto:** indique el nombre de la subcarpeta directa, no una ruta. Debe corresponder al nombre real de la carpeta, respetando mayúsculas, minúsculas y espacios. Por ejemplo, si la carpeta se llama `crm`, el nombre del proyecto es `crm`. Si el usuario no lo indica, el asistente debe solicitarlo; si la carpeta no existe o faltan insumos, debe informar la situación y no generar un informe ficticio.

## 4. Solicitar el análisis

En Copilot Chat, indique el proyecto y el entregable. No se requiere un comando especial: estos textos son ejemplos que pueden adaptarse.

### 4.1 Análisis relacional de catálogos

> Aplica la instrucción de análisis relacional SDA al proyecto `crm`. Genera el análisis relacional de sus catálogos y matrices; distingue las relaciones verificadas de las inferidas y documenta las brechas de trazabilidad.

El resultado esperado es `salida/analisis_relacioncatalogos_crm.md`.

### 4.2 Análisis de transición arquitectónica

> Aplica la instrucción de análisis relacional SDA al proyecto `crm`. Genera el análisis de transición arquitectónica con los estados disponibles, componentes afectados, mecanismos de migración, riesgos y brechas, sin inventar información faltante.

El resultado esperado es `salida/analisis_transicion_crm.md`.

### 4.3 Ambos informes

> Aplica la instrucción de análisis relacional SDA al proyecto `crm` y genera tanto el análisis relacional de catálogos como el análisis de transición. Usa solo los documentos de ese proyecto y señala las relaciones inferidas y pendientes de validación.

Se esperan los dos archivos anteriores, siempre que los insumos disponibles sean suficientes para cada análisis. Para otro proyecto, sustituya `crm` por el nombre exacto de su subcarpeta. Ese mismo nombre se conserva como sufijo de los archivos de salida, incluidos sus espacios y mayúsculas.

## 5. Cómo interpretar los resultados

### 5.1 Relaciones verificadas

El análisis prioriza los valores de las columnas de referencia marcadas con flecha en la guía metodológica. En la versión actual se usa `->` en los nombres de estas columnas; también se reconoce `-->` si aparece en otra versión. Algunos ejemplos son `Modulo_LGC_Asociado ->`, `Origen_Registro_Sistema ->`, `Entidades_Datos_Consumidas ->`, `Entidad_Dato_Logica ->` y `Sistema_Origen_SBB ->`.

Una relación también puede estar respaldada por una llave compartida verificable o evidencia documental directa. Revise que las afirmaciones importantes indiquen el archivo y la fila o registro de origen; si no es posible identificar la fila, deben indicar el archivo y el campo utilizado.

### 5.2 Relaciones inferidas

Una relación inferida es una **hipótesis**, no un hecho confirmado. Puede proponerse, por ejemplo, a partir de afinidad semántica, responsabilidades funcionales o un patrón aplicable de arquitectura o software. Debe aparecer separada de las relaciones verificadas, en la sección **Relaciones inferidas**, con:

- Elementos relacionados y evidencia disponible, incluidos archivos y campos de origen.
- Criterio de inferencia y nivel de confianza: alto, medio o bajo.
- Información o validación necesaria para confirmarla o descartarla.

El nivel de confianza no equivale a aprobación. Si no existe evidencia suficiente para sostener siquiera una inferencia razonable, debe quedar una brecha o pendiente, no una relación presentada como cierta.

### 5.3 Brechas y pendientes

`PENDIENTE_VALIDAR` identifica información ausente, inconsistente o no corroborada. Revise qué documento, campo o responsable puede resolverla. Los informes pueden señalar identificadores sin correspondencia, estados objetivo no documentados, componentes sin trazabilidad o acciones de transición sin criterio de salida, según los insumos disponibles.

En las relaciones de datos y aplicaciones, revise quién consume o lee, quién crea o persiste y cuál es el sistema de origen. Verifique también que se diferencien los ABB —componentes lógicos o abstractos— de los SBB —implementaciones o componentes físicos— y que no se mezclen estados de transición.

## 6. Revisión antes de compartir

La persona responsable de la revisión debe comprobar, como mínimo:

- [ ] El proyecto y los documentos utilizados corresponden a la carpeta seleccionada.
- [ ] El nombre de cada informe incluye el sufijo correcto del proyecto.
- [ ] Las relaciones y afirmaciones importantes cuentan con referencias a las fuentes.
- [ ] Las relaciones inferidas están identificadas como hipótesis y tienen criterio, confianza y validación requerida.
- [ ] Las brechas y los campos `PENDIENTE_VALIDAR` tienen un responsable o siguiente paso definido por el equipo.
- [ ] Los nombres, identificadores, estados, fechas y volúmenes coinciden con la documentación de origen.
- [ ] La información puede compartirse con los destinatarios previstos conforme a las políticas de la empresa.

Después de corregir las fuentes o resolver pendientes, solicite nuevamente el análisis para el mismo proyecto y revise los cambios. Como el nombre de salida de un mismo proyecto es estable, revise y conserve la versión anterior si necesita mantener un historial antes de regenerarla.

## 7. Situaciones frecuentes

| Situación | Acción recomendada |
| --- | --- |
| El asistente pregunta por el proyecto. | Indique el nombre exacto de la subcarpeta directa de `entrada`. |
| El proyecto no existe. | Verifique el nombre o cree la subcarpeta y agregue los documentos pertinentes antes de volver a solicitar el análisis. |
| Faltan documentos o campos. | Incorpore la evidencia disponible, solicite el análisis nuevamente y mantenga los faltantes como pendientes hasta validarlos. |
| Una relación aparece como inferida. | Consulte la evidencia y el criterio indicados; solicite a los responsables que la confirmen o descarten. |
| La instrucción no parece aplicarse. | Compruebe que el repositorio y la instrucción estén disponibles en el espacio de trabajo; adjunte o mencione la instrucción y repita la solicitud. |
| El asistente no puede crear el informe. | Compruebe el modo del chat, los permisos de escritura y las aprobaciones requeridas por la herramienta. |

Para otros procesos de revisión y generación documental con SDA-agent, consulte la [guía de uso de SDA-agent](guia_uso_sda.md); sus modalidades y requisitos no sustituyen los pasos específicos de esta guía.