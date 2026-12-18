---
description: "Use when generating project-specific relational or transition architecture analyses from SDA catalog and matrix files. Covers project selection under entrada/, ABB/SBB traceability, evidence-based Markdown reports, and project-suffixed salida/ files."
---

# Instrucciones para generar análisis relacionales del SDA

Esta instrucción aplica cuando el usuario solicite analizar archivos del Sistema Documental de Arquitectura (SDA), especialmente catálogos, matrices de integración y flujos, y matrices de transición y gobierno.

## Fuentes de entrada

- La carpeta `entrada/` puede contener subcarpetas, una por proyecto documental (por ejemplo, `entrada/crm/`). Cada subcarpeta contiene los catálogos, matrices y documentos SDA de ese proyecto.
- Antes de iniciar el análisis, recibe el nombre del proyecto, que debe corresponder al nombre de una subcarpeta directa de `entrada/`. Usa exclusivamente `entrada/<proyecto>/` como fuente de datos para ese análisis; no combines archivos de otras subcarpetas ni de la raíz de `entrada/`.
- Si el usuario no indica el proyecto, no inicies ni generes el análisis: solicita el nombre y, cuando sea posible, enumera las subcarpetas disponibles en `entrada/` para que pueda elegir.
- Valida que el nombre recibido corresponda a una subcarpeta existente directamente dentro de `entrada/`. No interpretes rutas con separadores, `..` ni rutas externas como nombre de proyecto.
- Lee `guia_sistema_documental_unificada.md` como marco metodológico.
- Para establecer relaciones, prioriza las columnas que la guía marca con una flecha en el nombre (`->`; reconoce también `-->` si esa variante aparece en la versión fuente). Estas columnas son las referencias relacionales explícitas del SDA.
- Lee las plantillas solo para verificar la estructura esperada de cada archivo CSV o matriz. No sustituyen los datos reales contenidos en `entrada/<proyecto>/`.
- No inventes datos ausentes ni uses ejemplos de las guías como hechos reales del caso. Las inferencias permitidas deben presentarse como hipótesis arquitectónicas, nunca como hechos verificados.
- Si encuentras alguna inconsistencia relacional entre catálogos, matrices o documentos, marca el campo como `PENDIENTE_VALIDAR` y explica la evidencia faltante.
- Si un dato no está disponible, escribe `PENDIENTE_VALIDAR` o deja el campo vacío según corresponda. Explica qué documento o campo permitiría resolver la brecha.

## Insumos esperados

Procesa los archivos SDA disponibles recursivamente en `entrada/<proyecto>/`; no exijas archivos que no estén relacionados con la solicitud. Registra el nombre del proyecto y las rutas de los documentos efectivamente usados.

Según el análisis solicitado, pueden estar disponibles:
- `catalogo_datos*.csv`: entidades de datos, componentes lógicos y objetos físicos.
- `catalogo_sistemas*.csv`: componentes ABB, componentes SBB, servicios de información y sistemas.
- `catalogo_tecnologia*.csv`: plataformas, infraestructura y estándares.
- `catalogo_requerimientos*.csv`: requerimientos y criterios de cumplimiento.
- `matriz_integraciones*.csv`: interfaces, protocolos, endpoints y sincronía.
- `matriz_flujos_datos*.csv`: entidades, operaciones CRUD, cargas y sensibilidad.
- `matriz_transicion_arquitectura*.csv`: baseline, certificación, piloto, target y acciones de cambio.
- `matriz_brechas_soluciones_gobierno*.csv`: brechas, SBB, work packages y aprobaciones.

## Reglas de interpretación SDA

- Diferencia explícitamente **ABB** de **SBB**:
  - ABB: capacidad lógica, abstracta o independiente de proveedor.
  - SBB: implementación física, producto, paquete de software, componente desplegado o proveedor específico.
- Mantén la trazabilidad por identificadores: por ejemplo, `DAT-ABB-*`, `DAT-SBB-*`, `APP-ABB-*`, `APP-SBB-*`, `TEC-*`, `REQ-*`, `INT-*`, `DFLOW-*`, `TRN-*` y `GAP-*`.
- No conviertas un componente físico en ABB ni un concepto abstracto en SBB.
- En relaciones de aplicación-dato, distingue:
  - quién consume/lee,
  - quién crea/escribe/persiste,
  - cuál es el sistema de origen o aplicación de registro,
  - cuál es el objeto físico o entidad lógica correspondiente.
- En servicios de información, relacione siempre que exista evidencia:
  - datos de entrada,
  - datos de salida o persistencia,
  - componentes SBB que ejecutan el servicio,
  - sistemas origen y destino,
  - integraciones o flujos asociados.
- En transición, compare estados reales y no mezcles baseline, certificación, piloto y target.
- En la matriz de transición, preserve el tipo de objeto/componente, dominio TOGAF, acción de cambio y work package.

### Jerarquía y clasificación de evidencia relacional

- Usa como fuente primaria de relaciones los valores de las columnas marcadas con flecha en `guia_sistema_documental_unificada.md`. En la versión actual de la guía se identifican, entre otras, estas referencias:
   - Catálogo de datos: `Modulo_LGC_Asociado ->`, `Origen_Registro_Sistema ->`.
   - Catálogo de sistemas: `Entidades_Datos_Consumidas ->`, `Entidades_Datos_Creadas ->`.
   - Catálogo de requerimientos: `Objetivo_Negocio_Relacionado ->`, `Componentes_Sistemas_Afectados ->`.
   - Matriz de integraciones: `Sistema_Origen_ABB ->`, `Sistema_Origen_SBB ->`, `Sistema_Destino_ABB ->`, `Sistema_Destino_SBB ->`.
   - Matriz de flujos de datos: `Entidad_Dato_Logica ->`, `Componente_Dato_Fisico ->`, `Sistema_Emisor_Origen ->`, `Sistema_Receptor_Destino ->`.
   - Matriz de transición: `Nombre_Elemento ->`, `Paquete_Trabajo_Proyecto ->`.
   - Matriz de brechas: `Solucion_Propuesta_SBB ->`, `Paquete_Trabajo_Asociado ->`.
- Aplica la misma regla a cualquier otra columna marcada con flecha que aparezca en la guía o en una versión más reciente. Si el CSV de entrada usa encabezados distintos, documenta la correspondencia; no asumas equivalencias por similitud de nombre.
- Usa primero estas referencias explícitas para construir y verificar relaciones. Otros campos (nombres, descripciones, tipo, dominio, tecnología, estados, endpoints o patrones) sirven como contexto o evidencia complementaria, pero no sustituyen por sí solos una referencia explícita.
- Clasifica cada relación como **Verificada** cuando esté respaldada por una columna de referencia, identificador/llave compartida verificable o evidencia documental directa; cita archivo, campo y fila/registro siempre que sea posible.
- Se permiten **relaciones inferidas** cuando no exista una referencia directa suficiente, por ejemplo por afinidad semántica, correspondencia de nombres, responsabilidades funcionales, patrones de diseño de arquitectura/software aplicables o consistencia del flujo. Regístralas únicamente en una sección separada titulada `Relaciones inferidas`; no las mezcles con las verificadas ni las uses para completar silenciosamente los datos fuente.
- Para cada relación inferida, indica los elementos relacionados, la evidencia y archivos/campos de origen, el criterio de inferencia (afinidad, patrón u otro), el nivel de confianza (alto/medio/bajo) y qué dato o validación permitiría confirmarla. Señala explícitamente que es una hipótesis y, si corresponde, marca `PENDIENTE_VALIDAR`.
- Si no hay evidencia suficiente ni una inferencia razonable, no propongas la relación: regístrala como brecha o pendiente de trazabilidad.

## Generar `analisis_relacioncatalogos_<proyecto>.md`

Cuando se solicite un análisis relacional de catálogos para el proyecto seleccionado, genera el archivo en `salida/` con este patrón:

`salida/analisis_relacioncatalogos_<proyecto>.md`

Sustituye `<proyecto>` por el nombre exacto de la subcarpeta seleccionada en `entrada/`, conservando mayúsculas, minúsculas, espacios y caracteres válidos para un nombre de archivo. No uses un nombre genérico ni sobrescribas el informe de otro proyecto.

La estructura mínima debe ser:

1. Introducción metodológica
   - Nombre del proyecto analizado (subcarpeta seleccionada).
   - Alcance de los archivos analizados.
   - Archivos reales encontrados en `entrada/<proyecto>/`.
   - Criterios ABB/SBB y TOGAF/ArchiMate aplicados.

2. Tabla de mapeo lógico
   - Identificador ABB de datos.
   - Componente lógico de datos.
   - Entidades de datos asociadas.
   - Componente o módulo lógico de aplicación asociado.
   - Sistema o aplicación de registro.

3. Tabla de mapeo físico
   - Identificador DAT-SBB.
   - Objeto físico de datos.
   - Tecnología de almacenamiento.
   - Componentes de aplicación que consumen.
   - Componentes de aplicación que producen o persisten.

4. Tabla de servicios de información
   - ID del servicio, cuando exista.
   - Servicio o capacidad.
   - Datos consumidos.
   - Datos creados o actualizados.
   - Sistemas o componentes involucrados.

5. Relaciones verificadas
   - Datos -> sistemas.
   - Sistemas -> datos.
   - Datos -> tecnología.
   - Sistemas/servicios -> integraciones o flujos.
   - Requerimientos -> componentes, datos o tecnología.

6. Relaciones inferidas
   - Relaciones hipotéticas no enlazadas mediante una referencia explícita.
   - Evidencia de origen, criterio de inferencia y confianza.
   - Validación requerida para confirmar o descartar cada relación.

7. Brechas de trazabilidad
   - Relaciones pendientes.
   - Identificadores sin correspondencia.
   - Campos con evidencia insuficiente.
   - Impacto arquitectónico o de gobierno.

8. Conclusión
   - Resumen breve de consistencia y hallazgos principales.

## Generar `analisis_transicion_<proyecto>.md`

Cuando se solicite un análisis de transición arquitectónica para el proyecto seleccionado, genera el archivo en `salida/` con este patrón:

`salida/analisis_transicion_<proyecto>.md`

Sustituye `<proyecto>` por el mismo nombre exacto de la subcarpeta seleccionada en `entrada/`, conservando mayúsculas, minúsculas, espacios y caracteres válidos para un nombre de archivo. No uses un nombre genérico ni sobrescribas el informe de otro proyecto.

La estructura mínima debe ser:

1. Propósito y alcance
   - Nombre del proyecto analizado (subcarpeta seleccionada).
   - Baseline, estados intermedios y target disponibles.
   - Archivos reales usados como evidencia desde `entrada/<proyecto>/`.

2. Tabla resumen de componentes transicionados
   - ID de transición o elemento.
   - Componente o elemento.
   - Tipo de objeto/componente.
   - Dominio TOGAF.
   - Estado baseline/as-is.
   - Estado de certificación o transición, si existe.
   - Estado piloto, si existe.
   - Estado target/to-be.
   - Acción de cambio.
   - Work package o proyecto.

3. Clasificación por dominios
   - Negocio.
   - Datos.
   - Aplicaciones.
   - Tecnología.
   - Integración.
   - Gobierno, si existe evidencia.

4. Relación con catálogos
   - Componentes de sistema afectados y sus identificadores.
   - Objetos de datos afectados, su volumetría y su mecanismo de migración.
   - Tecnología, middleware, infraestructura y plataformas afectadas.
   - Requerimientos o criterios asociados.

5. Mecanismos de migración y reconciliación
   - Herramientas o procesos de carga masiva.
   - Llaves externas, identificadores de reconciliación o reglas de integridad.
   - Sincronización con sistemas backend o core.
   - Riesgos de pérdida, duplicidad, retraso o inconsistencia.

6. Gobierno y criterios de salida
   - Work packages.
   - Gates o criterios de salida.
   - Riesgos asociados.
   - Estado de aprobación o excepción, cuando exista evidencia.

7. Brechas de transición
   - Elementos sin estado target.
   - Acciones sin work package.
   - Acciones sin criterio de salida.
   - Datos sin reconciliación o volumetría.

8. Relaciones inferidas
   - Hipótesis de relación entre elementos de transición, catálogos, brechas o work packages.
   - Evidencia de origen, criterio de inferencia, confianza y validación requerida.

9. Conclusión
   - Resultado ejecutivo de la transición y principales riesgos.

## Presentación de tablas y evidencia

- Usa tablas Markdown legibles.
- Resume texto largo sin eliminar identificadores ni relaciones relevantes.
- Usa `<br>` solo cuando la presentación de una celda necesite separaciones claras.
- Para cada afirmación importante, aporta una referencia interna a su archivo y fila o registro de origen.
- Cuando no sea posible identificar la fila, indica el nombre del archivo y el campo utilizado.
- Mantén nombres, identificadores y valores conforme a la fuente; no normalices ni traduzcas datos reales salvo que el encabezado lo requiera.
- Conserva volúmenes, estados y fechas exactamente como aparezcan en los archivos de entrada.
- Marca como `PENDIENTE_VALIDAR` cualquier dato no corroborado por al menos un documento fuente.
- En cualquier informe que incluya relaciones inferidas, agrega una sección separada `Relaciones inferidas`, aunque el análisis solicitado no sea el de catálogos; no las mezcles con relaciones verificadas.

## Validación antes de crear la salida

Antes de escribir cada informe:
1. Confirma que se seleccionó un nombre de proyecto válido y que existe `entrada/<proyecto>/` con al menos un insumo SDA pertinente.
2. Verifica que los identificadores utilizados correspondan a los catálogos o matrices fuente.
3. Comprueba que las relaciones de ABB/SBB tengan evidencia.
4. Comprueba que las referencias explícitas marcadas con flecha en la guía se hayan usado prioritariamente y que toda relación no respaldada por ellas esté clasificada como inferida o pendiente.
5. Verifica que las relaciones inferidas estén en su sección separada, con criterio, fuentes, confianza y validación requerida; ninguna debe presentarse como un hecho fuente.
6. Confirma que los nombres de salida sean exactos:
   - `salida/analisis_relacioncatalogos_<proyecto>.md` para análisis relacional de catálogos.
   - `salida/analisis_transicion_<proyecto>.md` para análisis de transición.
   El sufijo debe corresponder al nombre de la subcarpeta seleccionada y todos los insumos usados deben pertenecer a ese proyecto.
7. Revisa que no existan datos inventados, columnas sin fuente o conclusiones absolutas sin evidencia.

## Manejo de ausencia de información

Si no se indica el proyecto, la subcarpeta `entrada/<proyecto>/` no existe o no contiene archivos suficientes:
- no generes informes ficticios;
- solicita el nombre del proyecto o informa qué archivos y carpetas faltan dentro de la subcarpeta seleccionada;
- indica qué tablas o secciones pueden completarse una vez exista la evidencia;
- no declares los análisis como completos.

## Resultado al usuario

Después de generar uno o ambos informes:
1. Indica el nombre del proyecto seleccionado y lista los archivos creados, incluyendo el sufijo del proyecto.
2. Indica qué documentos de `entrada/<proyecto>/` fueron utilizados.
3. Resume las relaciones más importantes verificadas.
4. Resume por separado las relaciones inferidas, indicando que son hipótesis.
5. Enumera pendientes y datos marcados como `PENDIENTE_VALIDAR`.
6. No incluyas en el resumen conclusiones que no estén respaldadas por el análisis generado.
