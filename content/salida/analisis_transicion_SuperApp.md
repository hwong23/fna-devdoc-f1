# Análisis relacional de transición arquitectónica — SuperApp

## 1. Propósito, alcance y método

**Proyecto:** `SuperApp`. Se analiza el traslado desde la infraestructura transitoria administrada por AND hacia un entorno bajo control del FNA, comparando baseline, certificación, piloto y target. Los estados de la matriz describen la arquitectura por hito; **no constituyen evidencia de que cada despliegue, prueba o aprobación ya se haya realizado**.

Fuentes del proyecto utilizadas: [matriz de transición](../entrada/SuperApp/matriz_transicion_arquitectura_superapp_puntoycoma.csv), [matriz de brechas](../entrada/SuperApp/matriz_brechas_superapp_puntoycoma.csv), [catálogo de sistemas](../entrada/SuperApp/catalogo_sistemas_superapp_puntoycoma.csv), [catálogo de datos](../entrada/SuperApp/catalogo_datos_superapp_puntoycoma.csv), [catálogo de tecnología](../entrada/SuperApp/catalogo_tecnologia_superapp_puntoycoma.csv), [catálogo de requerimientos](../entrada/SuperApp/catalogo_requerimientos_superapp_puntoycoma.csv), [matriz de integraciones](../entrada/SuperApp/matriz_integraciones_superapp_puntoycoma.csv), [matriz de flujos](../entrada/SuperApp/matriz_flujos_datos_superapp_puntoycoma.csv), [descripción del sistema](../entrada/SuperApp/descripcion_sistema_superapp.md) y [requisitos de despliegue](../entrada/SuperApp/requisitos_despliegue_superapp.md). Marco: [guía SDA unificada](../doc/guia_sistema_documental_unificada.md).

La matriz contiene **10 registros**: siete `APP-SA-*`/`TEC-SA-*` específicos de SuperApp y tres registros adicionales de Visualforce, Salesforce y ESB (`APP-001`, `APP-002`, `TEC-001`). Estos últimos se encuentran en la carpeta del proyecto, pero no se incorporan a la hoja de ruta de SuperApp sin validar su alcance. Los tres primeros registros de varias matrices y catálogos también parecen ejemplos ajenos; no se trasladan sus cifras ni sus soluciones a SuperApp.

Se priorizan referencias de las columnas `Nombre_Elemento ->`, `Paquete_Trabajo_Proyecto ->`, origen/destino y componentes afectados. En flujos, brechas y algunos campos del catálogo de datos los encabezados de origen no llevan flecha, aunque la guía señala esos campos como referencias: se citan por su nombre literal y su valor, sin asumir vínculos por identificador. **Verificada** significa que la relación está documentada, no que se haya ejecutado o aprobado. Una relación sin evidencia directa suficiente se presenta solo como hipótesis en «Relaciones inferidas». `PENDIENTE_VALIDAR` indica ausencia o contradicción de evidencia. Los ABB expresan capacidades lógicas y los SBB implementaciones físicas; los IDs de transición no son IDs de catálogo.

## 2. Evolución de componentes y tecnología

Estados, acciones y paquetes resumidos de la [matriz de transición](../entrada/SuperApp/matriz_transicion_arquitectura_superapp_puntoycoma.csv), por `ID_Elemento`. El tipo de objeto se describe a partir del nombre y descripción, pues la matriz no contiene esa columna. En las siete filas el paquete es **Migración Tecnológica Super App (WP por asignar)** y la acción es **Transition / Upgrade**.

| ID | Elemento / tipo | Dominio | Baseline As-Is | Transición 1: certificación | Transición 2: piloto | Target To-Be |
|---|---|---|---|---|---|---|
| APP-SA-001 | Super App móvil; aplicación distribuida en tiendas | Aplicacion | Build 70 en tiendas; backend en AKS administrado por AND | Build con `environment.cert.ts`, TestFlight y Google Play interno | Publicación escalonada desde rama `main` | Tiendas del FNA e infraestructura propia del FNA |
| APP-SA-002 | fnaUXGateway; BFF en contenedor | Aplicacion | Node 16 en AKS de AND | Namespace de certificación con ACR cert | Namespace de producción FNA, RollingUpdate | Clúster del FNA con Node soportado |
| APP-SA-003 | fnaNotificationManager; microservicio | Aplicacion | AKS de AND con MongoDB | Credenciales FCM por variable en certificación | Namespace de producción FNA, RollingUpdate | Clúster del FNA; destino de base de datos por confirmar |
| APP-SA-004 | fnaLiveConnection; servicio de eventos | Aplicacion | AKS de AND con Redis Pub/Sub | Certificación con límite de 1.000 conexiones SSE | Producción FNA con canal de eventos disponible | Clúster del FNA con Redis del FNA |
| TEC-SA-001 | Ory Hydra y Ory Kratos; identidad | Tecnologia | Ory con PostgreSQL en `5apps-dbs-prod` | Por confirmar | Por confirmar | Proveedor de identidad de producción confirmado por el FNA |
| TEC-SA-002 | AKS; infraestructura de contenedores | Tecnologia | Clúster administrado por AND de forma transitoria | Namespace `fna-5app-cert` en clúster de certificación | Namespace de producción del FNA | Entorno de nube propio del FNA |
| TEC-SA-003 | Cuentas y repositorios; activos de distribución y CI/CD | Tecnologia | Azure DevOps, ACR, Firebase, Apple Developer y Google Play bajo cuentas AND | Verificación de vigencias de certificados y llaves | Acta de transferencia parcial | Cuentas y propiedades transferidas al FNA |

**Alcance pendiente:** la [descripción](../entrada/SuperApp/descripcion_sistema_superapp.md) considera los microservicios de negocio, el bus/COBIS y proveedores de identidad como dependencias externas al plan; la matriz incluye además una transición de la decisión sobre identidad. La coordinación y responsabilidad de esas dependencias no demuestran que se migren con el mismo paquete.

## 3. Clasificación por dominios

| Dominio | Evidencia y alcance |
|---|---|
| Negocio | Continuidad del acceso, autogestión y UAT: [descripción](../entrada/SuperApp/descripcion_sistema_superapp.md), secciones 2–3; `REQ-017` y `REQ-018`. No hay fila de transición específica de negocio. |
| Datos | Notificaciones, identidad, retiros, formularios y caché se documentan en `DAT-SBB-002` a `DAT-SBB-005` y `DFLOW-004`, `006`–`010`; no hay fila específica que describa su migración ni reconciliación. |
| Aplicaciones | `APP-SA-001` a `APP-SA-004`: app, gateway, notificaciones y eventos. |
| Tecnología | `TEC-SA-001` a `TEC-SA-003`: identidad, AKS y activos de distribución. |
| Integración | `INT-004` a `INT-017` y `DFLOW-004` a `DFLOW-012` describen interfaces y flujos que requieren continuidad; no existe fila de transición propia para cada interfaz. |
| Gobierno | Gates de las siete filas, `REQ-017`/`REQ-018` y `GAP-SA-01` a `GAP-SA-10`; los estados de las brechas SuperApp son **Propuesto**, no aprobados. |

## 4. Relaciones verificadas con catálogos, flujos y requerimientos

Las correspondencias siguientes están sustentadas por nombre en el campo de referencia indicado o por evidencia documental directa; no implican una relación formal por ID si la fuente no la registra.

| Transición / evidencia | Relación documentada | Impacto para la transición |
|---|---|---|
| `APP-SA-001`, `Nombre_Elemento ->`; sistemas `APP-ABB-002` y `APP-SBB-002`; `INT-004`/`005` | La app física está identificada en la matriz y en los orígenes SBB de las integraciones al gateway y a Hydra. Los campos de datos del catálogo de sistemas declaran consumo de sesión/tokens y dispositivo/token push y creación de radicado. | Verificar publicación y compatibilidad de las rutas y versiones de identidad y gateway. |
| `APP-SA-002`; sistemas `APP-SVC-002`, `APP-SBB-003`; tecnología `TEC-SBB-004`; `INT-004`, `008`–`010` | El gateway es BFF; su componente físico usa Node 16 y las interfaces lo conectan con app, servicios de negocio, bus y Redis. | Validar runtime soportado y conectividad de cada dependencia, no solo el endpoint de salud. |
| `APP-SA-003`; sistemas `APP-SVC-003`; datos `DAT-SBB-002`; `INT-007`/`011`; `DFLOW-008`/`010` | El gestor registra notificaciones/campañas en MongoDB y envía push mediante Firebase. El catálogo no identifica un `APP-SBB` específico para el despliegue del gestor. | El destino de MongoDB y las credenciales de FCM requieren confirmación y prueba. |
| `APP-SA-004`; sistemas `APP-SVC-004`; datos `DAT-SBB-005`; tecnología `TEC-SBB-008`; `INT-006`/`010` | Se documentan distribución de eventos, Redis y canal SSE hacia la app; el dato físico incluye caché del gateway y canal Pub/Sub. | Comprobar conectividad, límites y comportamiento ante desconexiones; Redis Pub/Sub no conserva mensajes en tránsito. |
| `TEC-SA-001`; sistemas `APP-SVC-006`; datos `DAT-SBB-003`; tecnología `TEC-SBB-005`/`007`; `INT-005`, `DFLOW-004` | Hydra/Kratos y PostgreSQL se documentan para identidad; el target exige confirmar el proveedor, sin decidir cuál será. | No asumir migración 1:1 de identidades o tokens ni continuidad de sesiones hasta que Seguridad defina la solución. |
| `TEC-SA-002`; tecnología `TEC-SVC-003` y `TEC-SBB-010`; [despliegue](../entrada/SuperApp/requisitos_despliegue_superapp.md), secciones 3–4 y 12 | El despliegue describe AKS, imágenes ACR y entornos; la matriz distingue certificación y namespace productivo. | Confirmar topología, propiedad, acceso, imágenes y configuración por ambiente. |
| `TEC-SA-003`; tecnología `TEC-SBB-010`–`012`; [despliegue](../entrada/SuperApp/requisitos_despliegue_superapp.md), secciones 5 y 12 | Se documentan ACR, Azure DevOps/Fastlane, Firebase y las plataformas de distribución; la matriz solicita transferir cuentas y propiedades. | Inventariar titularidad, accesos, certificados y evidencias de transferencia; AppGallery está en despliegue, pero no enumerada en la fila de transición. |

### Requerimientos y controles transversales

Fuente: [catálogo de requerimientos](../entrada/SuperApp/catalogo_requerimientos_superapp_puntoycoma.csv), campos `Componentes_Sistemas_Afectados ->` y `Metricas_De_Cumplimiento`. Los requerimientos `REQ-004` a `REQ-021` figuran **Por confirmar**; sus métricas son objetivos o criterios, no resultados medidos.

| Ámbito / referencias | Criterio relevante para la transición |
|---|---|
| `REQ-004`, `REQ-005`; gateway, gestor y servicios indicados en cada registro | Consultas hasta 3 s, transacciones hasta 5 s; disponibilidad objetivo 99,7 %. |
| `REQ-006`–`008`, `REQ-019`–`020`; app, identidad, gateway, gestor y DevOps según cada registro | PKCE, firma ECDSA, TLS/pinning, gestión segura de secretos e integridad del dispositivo. La confirmación del proveedor de identidad condiciona la validación de `REQ-006`. |
| `REQ-009`–`012`; conexiones, notificaciones y retiros | Probar 1.000 conexiones simultáneas y 5 por usuario; persistencia y push, aprobación maker/checker y radicado con PDF. |
| `REQ-013`–`016`; gateway, app y componentes afectados | Validar ruta por bus, timeouts, mantenimiento y calidad: cobertura mínima 73 % app, 80 % gestor y quality gate aprobado. |
| `REQ-017`–`018`; app y servicios | UAT firmada, sin defectos críticos o altos abiertos, respaldos verificados, Go registrado, continuidad y reversa activable. No se aportan actas ni resultados de ejecución entre las fuentes analizadas. |
| `REQ-021`; gateway, gestor y app | Endpoints de salud y métricas disponibles y revisión de Crashlytics. |

## 5. Datos, migración y reconciliación

| Activo y evidencia | Volumetría registrada | Mecanismo y reconciliación para la transición |
|---|---|---|
| `DAT-ABB-004`/`005`, `DAT-SBB-002`; `DFLOW-008`/`010`; MongoDB de notificaciones y campañas | Notificaciones: **Proporcional a las notificaciones por mes**; campañas y componente físico: **Por confirmar**. | Persistencia operativa documentada; destino del gestor por confirmar en `APP-SA-003`. Herramienta de copia, ventana, conteos por colección, integridad y restauración: `PENDIENTE_VALIDAR`. |
| `DAT-ABB-006`; `DFLOW-006`; registros de retiros en `FnaEcosystemProd` | **Unos KB por retiro**. | Flujo operativo vía `fnaEcosystem` y bus/COBIS, no un procedimiento de migración. Destino, responsable, tratamiento de radicados abiertos y conciliación con core: `PENDIENTE_VALIDAR`. No hay `DAT-SBB` específico para esta colección. |
| `DAT-SBB-003`; `DFLOW-004`; PostgreSQL de Ory | **Por confirmar**. | Migración de identidades, correspondencia de usuarios, credenciales y sesiones: `PENDIENTE_VALIDAR`, dependiente de la decisión de proveedor. |
| `DAT-ABB-007`/`DAT-SBB-004`; `DFLOW-007`; formularios en Blob | **Tamaño del formulario por retiros al mes**; volumen físico **Por confirmar**. | Escritura desde el gateway con mecanismo por confirmar. Inventario, copia, correspondencia PDF–radicado y verificación de integridad: `PENDIENTE_VALIDAR`. |
| `DAT-SBB-005`; Redis caché y Pub/Sub | **Por confirmar**. | Caché y eventos no equivalen a almacenamiento persistente de mensajes. Recuperación de sesiones/eventos en tránsito y aceptación del riesgo: `PENDIENTE_VALIDAR`. |

Los flujos `DFLOW-006` y `DFLOW-011` documentan interacción operativa con `fnaIntegrator` y COBIS, no sincronización o conciliación de datos migrados. `DFLOW-008` documenta MongoDB y push en paralelo; esto no demuestra entrega efectiva a todos los afiliados ni recuperación de todos los eventos SSE. No se proporciona herramienta de migración masiva, llave de reconciliación, medición antes/después, política de duplicados ni evidencia de restauración. Los [requisitos de despliegue](../entrada/SuperApp/requisitos_despliegue_superapp.md), secciones 9 y 14, dejan frecuencia y retención de respaldos y RPO/RTO por confirmar o definir. La propuesta de comprobaciones de esta tabla debe formalizarse, no se presenta como procedimiento aprobado.

## 6. Gobierno, gates y riesgos

Fuente: [matriz de transición](../entrada/SuperApp/matriz_transicion_arquitectura_superapp_puntoycoma.csv), `Criterio_Salida_Gate` y `Riesgo_Asociado`. Cada criterio está documentado, pero su cumplimiento es `PENDIENTE_VALIDAR`.

| ID | Gate de salida registrado | Riesgo registrado |
|---|---|---|
| `APP-SA-001` | Inicio de sesión, dashboard, mis productos y notificación de prueba verificados | Revisión de tiendas y vencimiento de certificados |
| `APP-SA-002` | `GET /health` y `/live` en 200 y `/service-health/check` en healthy | Compatibilidad de runtime y variables de entorno |
| `APP-SA-003` | Pods Ready sin reinicios y notificación de prueba entregada | Credenciales FCM y conectividad con MongoDB |
| `APP-SA-004` | Canal disponible y eventos de prueba entregados | Pérdida de eventos en tránsito |
| `TEC-SA-001` | Proveedor confirmado por Seguridad del FNA | Bloqueo de inicio de sesión |
| `TEC-SA-002` | Ventana aprobada por el FNA y Go/No Go registrado | Ventana de mantenimiento y reversa |
| `TEC-SA-003` | Acta de transferencia de cuentas firmada | Pérdida de acceso a cuentas de publicación |

**Paquete:** las siete filas usan el mismo nombre de iniciativa pero indican **WP por asignar**; `GAP-SA-01`/`02`/`04` refieren la misma iniciativa como «Por asignar» y `GAP-SA-05`–`10` no tienen paquete asignado. `GAP-SA-03` identifica `WP-03: Bus de Integraciones`, pero la relación de ese paquete con las filas SuperApp de transición no está definida. Las brechas `GAP-SA-01`–`10` están en estado **Propuesto**. Los requisitos de despliegue están **En revisión**: sus criterios y la transferencia no deben interpretarse como aprobaciones alcanzadas.

## 7. Brechas y prioridades de transición

| Prioridad / evidencia | Hallazgo y acción de cierre |
|---|---|
| Alta — `GAP-SA-01`, `TEC-SA-002`, `REQ-017`/`018` | Formalizar WP, responsable, alcance, plan de corte y reversa, respaldos comprobados, UAT y decisión Go/No Go. Evidencias y aprobación: `PENDIENTE_VALIDAR`. |
| Alta — `GAP-SA-02`, `TEC-SA-001`, `REQ-006` | Resolver discrepancia entre arquitectura V03 y código sobre identidad; definir proveedor, estados de certificación/piloto y tratamiento de identidades y sesiones. Target explícito, pero no define producto ni implementación. |
| Alta — `GAP-SA-03`, `INT-009`/`012`/`013` | Confirmar relación IBM ACE–`fnaIntegrator`, flujo oficial y autenticación pendiente de las interfaces al bus. |
| Alta — `GAP-SA-04`, `APP-SA-002`, `TEC-SBB-004` | Acordar versión soportada de Node y alinear imagen y CI; `TEC-SBB-004` indica Node 16 también para el gestor, mientras la sección 5 de requisitos de despliegue dice Node del gestor **por confirmar**. Validar versión efectiva por servicio. |
| Alta — `GAP-SA-08`–`10`, `TEC-SA-003` | Estabilizar crédito y afiliaciones o aprobar excepción; confirmar host y namespace productivos; verificar vigencias y transferencia de activos, incluyendo AppGallery. |
| Media — `GAP-SA-05`–`07` | Aceptar formalmente o mitigar pérdida de eventos Redis; atender hallazgos de seguridad de compilación; acordar destino corporativo de logs y trazas. |
| Alta — tabla de datos y secciones 9/14 de despliegue | Definir inventario, volúmenes, responsables, método de traslado, conciliación de datos, respaldo/restauración y RPO/RTO; no hay evidencia de conciliación. |
| Trazabilidad — matriz de transición | Ninguna de las siete filas carece literalmente de target o gate; `APP-SA-003` deja el destino de BD por confirmar y `TEC-SA-001` no especifica proveedor. Las siete carecen de WP formal y no hay evidencia de cumplimiento de sus gates. |
| Trazabilidad — matrices y catálogos | Normalizar referencias cruzadas por ID: los IDs `APP-SA-*`/`TEC-SA-*` no coinciden con los de catálogo; el archivo carece de columna de tipo de objeto y de filas de transición explícitas para datos, integraciones y negocio. Separar o justificar los tres registros ajenos a SuperApp. |
| Seguridad — `REQ-008`, `INT-010`/`011` | El requisito exige TLS en toda comunicación, mientras Redis/MongoDB figuran con TLS opcional. Confirmar configuración real y excepción o conformidad por ambiente. |

## 8. Relaciones inferidas

Las siguientes son **hipótesis**, no relaciones aprobadas ni asociaciones directas por ID. Su confirmación permanece `PENDIENTE_VALIDAR`.

| Elementos | Evidencia y criterio | Confianza | Validación necesaria |
|---|---|---|---|
| `APP-SA-002` ↔ `GAP-SA-04` | La matriz describe Node sin soporte y diferencia con CI; la brecha describe el mismo runtime del gateway. Afinidad de componente y problema. | Alta | Añadir ID de transición a la brecha y aprobar responsable y versión destino. |
| `APP-SA-004` ↔ `GAP-SA-05` | Ambos mencionan pérdida de eventos por Redis Pub/Sub. Afinidad de riesgo y tecnología. | Alta | Registrar vínculo formal y decisión de aceptación o mecanismo persistente. |
| `TEC-SA-001` ↔ `GAP-SA-02` | Ambos documentan la discrepancia del proveedor de identidad. Afinidad de problema. | Alta | Decisión de Seguridad y enlace formal en la matriz. |
| `TEC-SA-002`/`003` ↔ `GAP-SA-01` | La brecha describe traslado de plataforma y activos bajo control FNA; las filas tratan infraestructura y cuentas. Afinidad de objetivo. | Media | Confirmar alcance de cada activo y asociar ambos registros al WP aprobado. |
| `APP-SA-003` ↔ `DAT-SBB-002` y `DFLOW-008` como unidad de migración | Nombre compartido del gestor y dependencia operativa MongoDB; no existe campo que ordene migrar esa colección con ese componente. | Media | Inventario de datos en alcance, destino y plan de corte/reconciliación aprobados. |

## 9. Conclusión

La documentación permite trazar siete elementos de transición de SuperApp a aplicaciones, infraestructura, flujos y controles; describe estados objetivo y gates, pero **no demuestra ejecución ni conformidad**. Los principales bloqueos de definición son el WP sin asignar, proveedor de identidad, destino de datos y reconciliación, topología productiva, transferencia de cuentas y evidencia de UAT, respaldos y reversa. Las brechas SuperApp se mantienen propuestas y requieren decisión y seguimiento formal.