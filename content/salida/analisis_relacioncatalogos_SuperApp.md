# Análisis relacional de catálogos — Proyecto SuperApp

## 1. Introducción metodológica

**Proyecto:** SuperApp  
**Alcance:** Catálogos de datos, sistemas/componentes, tecnología y requerimientos del proyecto Super App FNA.  
**Fuentes principales:**
- `entrada/SuperApp/catalogo_datos_superapp_puntoycoma.csv`
- `entrada/SuperApp/catalogo_sistemas_superapp_puntoycoma.csv`
- `entrada/SuperApp/catalogo_tecnologia_superapp_puntoycoma.csv`
- `entrada/SuperApp/catalogo_requerimientos_superapp_puntoycoma.csv`

Fuentes complementarias utilizadas para interpretar nombres y responsabilidades:
- `entrada/SuperApp/descripcion_sistema_superapp.md`
- `entrada/SuperApp/requisitos_despliegue_superapp.md`

Se priorizaron las columnas de referencia y las llaves compartidas definidas por el SDA. Las relaciones se clasificaron como:
- **Verificada:** cuando existe correspondencia directa por columna de referencia, identificador o nombre verificable en los catálogos.
- **Inferida:** cuando la relación no tiene una llave explícita y depende de afinidad funcional o patrón arquitectónico.
- `PENDIENTE_VALIDAR`: cuando falta evidencia suficiente o existe inconsistencia.

## 2. Resumen ejecutivo

El catálogo permite construir una cadena trazable entre datos, componentes físicos/lógicos y requerimientos. La Super App tiene una cadena principal de datos y servicios alrededor de identidad, notificaciones, retiros y integración con COBIS/ESB.

Hallazgos principales:
- La relación **Sistema → datos consumidos/creados** está explícita en el catálogo de sistemas.
- Los datos físicos se corresponden principalmente con MongoDB, PostgreSQL, Redis y Azure Blob Storage.
- Los requerimientos de seguridad, disponibilidad, observabilidad y transición afectan principalmente a la Super App, `fnaUXGateway`, `fnaNotificationManager`, `fnaLiveConnection`, identidad y tecnologías de publicación/despliegue.
- Persisten brechas importantes de identificación y clasificación: varios propietarios, volumetrías, proveedores, endpoints y tecnologías siguen como `Por confirmar`.
- El catálogo mezcla elementos propios de SuperApp con elementos existentes de CRM/ERP; estas relaciones deben mantenerse separadas por contexto.

## 3. Tabla de mapeo lógico de datos y componentes

| ID lógico/físico | Componente de datos                  | Entidad asociada                       | Componente lógico o módulo | Sistema origen/registro        | Evidencia                                                                                                     |
|------------------|--------------------------------------|----------------------------------------|----------------------------|--------------------------------|---------------------------------------------------------------------------------------------------------------|
| DAT-ABB-001      | Maestro de Clientes                  | DAT-ENT-001 Cliente_Identificacion     | CRM_Core                   | Sistemas CRM / Salesforce SaaS | DAT-ENT-001 refiere `Maestro de Clientes`; el sistema CRM declara consumir y crear ese dato.                  |
| DAT-ABB-002      | Sesión y Tokens del Afiliado         | PENDIENTE_VALIDAR: entidad no incluida | Autenticación Super App    | Ory Hydra y fnaUXGateway       | El dato tiene origen registrado en Ory Hydra/fnaUXGateway; ambos componentes aparecen en sistemas/tecnología. |
| DAT-ABB-003      | Dispositivo y Token Push             | PENDIENTE_VALIDAR: entidad no incluida | Notificaciones Super App   | fnaUXGateway y fnaEcosystem    | DAT-ABB-003 declara el origen y el sistema APP-SBB-002 declara consumir el dato.                              |
| DAT-ABB-004      | Notificaciones y Bandeja del Miembro | DAT-ENT-002 Notificacion               | Notificaciones Super App   | fnaNotificationManager         | Relación directa por módulo y origen de datos.                                                                |
| DAT-ABB-005      | Campañas de Notificación             | PENDIENTE_VALIDAR: entidad no incluida | Notificaciones Super App   | fnaNotificationManager         | Relación directa por módulo y origen de datos.                                                                |
| DAT-ABB-006      | Radicado de Retiro AVC y Cesantías   | DAT-ENT-004 Retiro_AVC_Cesantias       | Retiros Super App          | fnaEcosystem y Super App       | Coincidencia directa con el módulo y el sistema creador declarado por APP-ABB-002/APP-SBB-002.                |
| DAT-ABB-007      | Formulario PDF de Retiro             | PENDIENTE_VALIDAR: entidad no incluida | Retiros Super App          | fnaUXGateway                   | Coincidencia directa con el origen registrado en el catálogo de datos.                                        |
| DAT-ENT-003      | Conexion_Tiempo_Real                 | PENDIENTE_VALIDAR: componente lógico   | Notificaciones Super App   | fnaLiveConnection              | El catálogo de datos asigna explícitamente el origen a fnaLiveConnection.                                     |

## 4. Tabla de mapeo físico y tecnológico

| DAT-SBB     | Objeto físico                         | Tecnología                             | Componentes que producen/persisten | Componentes que consumen           | Evidencia                                                                      |
|-------------|---------------------------------------|----------------------------------------|------------------------------------|------------------------------------|--------------------------------------------------------------------------------|
| DAT-SBB-001 | Base de Datos de Clientes Oracle      | Oracle Database 19c Enterprise Edition | Sistema CRM / Salesforce           | Sistema CRM                        | Datos reales Oracle sin tecnología SDA equivalente en el catálogo recibido.    |
| DAT-SBB-002 | Colección de Notificaciones MongoDB   | MongoDB, TEC-SBB-006                   | fnaNotificationManager             | fnaLiveConnection, fnaUXGateway    | Relación directa por MongoDB y el origen fnaNotificationManager.               |
| DAT-SBB-003 | Base de Datos de Identidad PostgreSQL | PostgreSQL, TEC-SBB-007                | Ory Hydra y Ory Kratos             | Super App, fnaUXGateway, fnaAuthUI | DAT-SBB-003 coincide con PostgreSQL 5apps-dbs-prod y el servicio de identidad. |
| DAT-SBB-004 | Contenedor superapp/retiros           | Azure Blob Storage, TEC-SBB-009        | fnaUXGateway                       | Super App, fnaEcosystem            | DAT-SBB-004 coincide directamente con TEC-SBB-009.                             |
| DAT-SBB-005 | Caché y Canal de Eventos Redis        | Redis, TEC-SBB-008                     | fnaUXGateway y fnaLiveConnection   | fnaLiveConnection, fnaUXGateway    | DAT-SBB-005 coincide directamente con TEC-SBB-008.                             |

## 5. Tabla de sistemas/componentes y datos

| Componente                               | Tipo    | Datos consumidos                           | Datos creados/actualizados             | Relación                                                                                                                                          |
|------------------------------------------|---------|--------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| APP-ABB-001 / APP-SBB-001 CRM/Salesforce | ABB/SBB | Maestro de Clientes, Catálogo de Productos | Maestro de Clientes / Casos de Soporte | Verificada para Maestro de Clientes por correspondencia del catálogo de sistemas y datos.                                                         |
| APP-ABB-002 / APP-SBB-002 Super App      | ABB/SBB | Sesión y Tokens, Dispositivo y Token Push  | Radicado de Retiro AVC y Cesantías     | Verificada por los valores iguales en `Entidades_Datos_Consumidas ->` y `Entidades_Datos_Creadas ->`.                                             |
| APP-SVC-002 / APP-SBB-003 fnaUXGateway   | ABB/SBB | Usuario, Sesión, Formularios, Menús        | Sesión de Usuario, Formulario          | Inferida respecto a DAT-ABB-002/007 por afinidad funcional; falta identificador lógico compartido exacto.                                         |
| APP-SVC-003 fnaNotificationManager       | ABB/SVC | Usuario, Dispositivo                       | Notificación, Campaña                  | Verificada parcialmente con DAT-ABB-003/004/005 por afinidad de nombres y origen; entidad exacta de Usuario/Dispositivo no existe en el catálogo. |
| APP-SVC-004 fnaLiveConnection            | SVC     | Conexión                                   | Evento en tiempo Real                  | Verificada con DAT-ENT-003 por correspondencia funcional y origen `fnaLiveConnection`.                                                            |
| APP-SVC-006 Identidad                    | SVC     | Usuario, Credenciales                      | Sesión de Usuario, Tokens              | Verificada parcialmente con DAT-ABB-002 y DAT-SBB-003 por identidad y persistencia compartida.                                                    |
| APP-SVC-007 fnaIntegrator                | SVC     | Producto, Cliente                          | Trámite de Retiro                      | Inferida; no hay una llave compartida exacta con los datos de cliente/retiro.                                                                     |
| APP-SVC-008 fnaEcosystem                 | SVC     | Retiros AVC y Cesantías, Notificaciones    | Registro de Retiro                     | Verificada con DAT-ABB-003/006 por nombres y origen.                                                                                              |
| APP-SVC-009 fnaCreditEcosystem           | SVC     | Solicitud de Crédito                       | Trámite de Crédito                     | Inferida hasta contar con entidad de solicitud de crédito en el catálogo de datos.                                                                |
| APP-SVC-010 fnaOnboardingProcess         | SVC     | Usuario, Documento                         | Solicitud de Afiliación                | Inferida; no existe entidad de afiliación/solicitud en el catálogo recibido.                                                                      |
| APP-SVC-011 fnaDocManager                | SVC     | Documento                                  | Documento Cargado                      | Inferida; faltan identificadores de documento.                                                                                                    |
| APP-SVC-012 fnaAuditEvents               | SVC     | Evento de Negocio                          | Evento de Auditoría                    | Inferida; no existe entidad de evento en el catálogo de datos.                                                                                    |
| APP-SVC-013 fnaAppOperation              | SVC     | Perfil, Función                            | Sesión de Usuario                      | Inferida; no hay identificador de perfil/función compartido.                                                                                      |
| APP-SBB-004 Firebase                     | SBB     | Dispositivo                                | Token Push                             | Verificada parcialmente con DAT-ABB-003 por dispositivo/token push y la tecnología TEC-SBB-012.                                                   |

## 6. Trazabilidad de requerimientos

| Requerimiento | Tipo                        | Componentes/sistemas afectados                                     | Datos afectados                       | Evaluación                                                                                         |
|---------------|-----------------------------|--------------------------------------------------------------------|---------------------------------------|----------------------------------------------------------------------------------------------------|
| REQ-001       | Seguridad/reposo            | DAT-SBB-001 Oracle                                                 | Maestro de Clientes                   | Verificada por referencia directa.                                                                 |
| REQ-002       | Disponibilidad              | TEC-SBB-001 PostgreSQL AWS RDS                                     | PENDIENTE_VALIDAR                     | Requerimiento heredado de ERP/CRM; no tiene correspondencia con componentes SuperApp del catálogo. |
| REQ-003       | Integración REST            | APP-SVC-001 Servicio de Autenticación                              | PENDIENTE_VALIDAR                     | Referencia directa pero el catálogo no contiene una relación REST al catálogo de datos.            |
| REQ-004       | Rendimiento                 | fnaUXGateway, fnaNotificationManager, fnaAuthUI                    | Sesión, notificaciones, autenticación | Verificada por nombres de componentes; métricas por confirmar.                                     |
| REQ-005       | Disponibilidad              | fnaUXGateway, fnaNotificationManager, fnaLiveConnection            | Sesión, notificaciones y eventos      | Verificada por nombres de componentes; criterios 99,7 % aún por confirmar.                         |
| REQ-006       | Seguridad identidad         | Super App, Ory Hydra, Ory Kratos                                   | DAT-ABB-002, DAT-SBB-003              | Verificada por correspondencia directa entre el requerimiento y los componentes/datos.             |
| REQ-007       | Integridad de peticiones    | Super App, fnaUXGateway                                            | Sesión y operaciones de negocio       | Verificada por nombres de componentes.                                                             |
| REQ-008       | Cifrado de tránsito         | Super App, fnaUXGateway, fnaNotificationManager                    | Sesión, notificaciones                | Verificada por nombres de componentes.                                                             |
| REQ-009       | SSE                         | fnaLiveConnection, fnaUXGateway                                    | DAT-ENT-003 Conexion_Tiempo_Real      | Verificada por correspondencia funcional y tecnológica.                                            |
| REQ-010       | Persistencia push           | fnaNotificationManager, fnaLiveConnection, Firebase                | DAT-ABB-003, DAT-ABB-004              | Verificada parcialmente por nombres y componentes.                                                 |
| REQ-011       | Maker/checker               | fnaNotificationManager                                             | DAT-ABB-005 Campañas                  | Verificada por correspondencia funcional directa.                                                  |
| REQ-012       | Retiros AVC/cesantías       | Super App, fnaUXGateway, fnaEcosystem, fnaIntegrator, Azure Blob   | DAT-ABB-006, DAT-ABB-007, DAT-SBB-004 | Verificada por nombres de componentes y datos.                                                     |
| REQ-013       | Integración interna por bus | fnaUXGateway, fnaIntegrator                                        | Trámite de Retiro, Productos/Cliente  | Verificada por componentes, inferida en datos por ausencia de IDs exactos.                         |
| REQ-014       | Resiliencia                 | fnaUXGateway                                                       | PENDIENTE_VALIDAR                     | Requerimiento sin datos específicos asociados.                                                     |
| REQ-015       | Operación/mantenimiento     | fnaUXGateway, Super App                                            | PENDIENTE_VALIDAR                     | Relación verificada con componentes; dato de mantenimiento no modelado.                            |
| REQ-016       | Calidad                     | Super App, fnaUXGateway, fnaNotificationManager                    | PENDIENTE_VALIDAR                     | Relación verificada por nombres; no existe métrica en catálogos de datos.                          |
| REQ-017       | Criterios de salida         | Super App y plataforma                                             | PENDIENTE_VALIDAR                     | Requiere matriz de transición y acta UAT; no está en los catálogos recibidos.                      |
| REQ-018       | Continuidad de migración    | Super App, fnaUXGateway, fnaNotificationManager, fnaLiveConnection | PENDIENTE_VALIDAR                     | Relación verificada por componentes; requiere matriz de transición.                                |
| REQ-019       | Gestión de secretos         | fnaUXGateway, fnaNotificationManager, Azure DevOps                 | PENDIENTE_VALIDAR                     | Relación verificada por tecnología/nombres; secretos no son entidad de datos.                      |
| REQ-020       | Integridad de dispositivo   | Super App                                                          | DAT-ABB-003                           | Inferida por el dato de dispositivo/token; falta detalle técnico del control.                      |
| REQ-021       | Observabilidad              | fnaUXGateway, fnaNotificationManager, Super App                    | PENDIENTE_VALIDAR                     | Relación verificada por componentes; requiere inventario de métricas/logs.                         |

## 7. Relaciones verificadas

### Datos → sistemas
- DAT-ABB-002 → Ory Hydra / fnaUXGateway.
- DAT-ABB-003 → fnaUXGateway / fnaEcosystem.
- DAT-ABB-004 → fnaNotificationManager.
- DAT-ABB-005 → fnaNotificationManager.
- DAT-ABB-006 → fnaEcosystem / Super App.
- DAT-ABB-007 → fnaUXGateway.
- DAT-ENT-003 → fnaLiveConnection.
- DAT-SBB-003 → Ory Hydra / Ory Kratos.
- DAT-SBB-004 → fnaUXGateway.
- DAT-SBB-005 → fnaUXGateway / fnaLiveConnection.

### Sistemas → datos
- APP-ABB-002 / APP-SBB-002 consume Sesión y Tokens y Dispositivo/Token Push, y crea Radicado de Retiro.
- fnaNotificationManager produce/gestiona notificaciones y campañas.
- fnaLiveConnection gestiona el dato de conexiones en tiempo real.
- Ory Hydra/Kratos soportan sesión y tokens persistidos en PostgreSQL.
- fnaUXGateway crea/gestiona sesión y formularios y persiste el PDF de retiro en Blob.

### Datos → tecnología
- MongoDB → TEC-SBB-006.
- PostgreSQL de identidad → TEC-SBB-007.
- Redis → TEC-SBB-008.
- Azure Blob Storage → TEC-SBB-009.
- Ionic/Angular/Capacitor → TEC-SBB-003.
- Node.js 16 → TEC-SBB-004.
- Firebase → TEC-SBB-012.

### Requerimientos → componentes/datos
- REQ-006: Super App, Ory Hydra/Kratos y DAT-ABB-002/DAT-SBB-003.
- REQ-009: fnaLiveConnection, fnaUXGateway y DAT-ENT-003.
- REQ-010/011: fnaNotificationManager y DAT-ABB-003/004/005.
- REQ-012: Super App, gateway, ecosystem, integrator, DAT-ABB-006/007 y Azure Blob.
- REQ-017/018: componentes de plataforma y matriz de transición, no disponible en los catálogos.

## 8. Relaciones inferidas

| Elementos                                                    | Evidencia                                                                     | Criterio                                                 | Confianza  | Validación requerida                                                                                     |
|--------------------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------------|
| APP-SVC-007 fnaIntegrator ↔ DAT-ENT-004 Retiro_AVC_Cesantias | fnaIntegrator tramita retiros y el dato contiene seguimiento/radicado.        | Afinidad funcional y patrón de bus/ESB.                  | Media      | Agregar ID de entidad o referencia en el catálogo de datos y confirmar el flujo de integración.          |
| fnaCreditEcosystem ↔ solicitud de crédito                    | El componente declara solicitudes de crédito y no existe entidad equivalente. | Afinidad semántica y responsabilidad funcional.          | Baja/Media | Crear o referenciar la entidad de Crédito/Solicitud de Crédito.                                          |
| fnaOnboardingProcess ↔ solicitud de afiliación/documentos    | Los nombres coinciden funcionalmente, pero no existen entidades exactas.      | Afinidad funcional y patrón de microservicio de negocio. | Media      | Agregar entidades de afiliación/documentación al catálogo de datos.                                      |
| fnaDocManager ↔ documento cargado                            | El componente escribe documentos y el catálogo no lista el objeto físico.     | Afinidad funcional.                                      | Media      | Identificar el almacenamiento físico y el ID del documento.                                              |
| fnaAuditEvents/fnaAppOperation ↔ eventos/perfil/sesión       | Los nombres coinciden con entidades generales, pero no tienen IDs en datos.   | Afinidad semántica.                                      | Baja/Media | Incluir entidades y relaciones explícitas en el catálogo de datos.                                       |
| REQ-020 ↔ DAT-ABB-003 Dispositivo y Token Push               | Ambos expresan integridad/dispositivo.                                        | Afinidad funcional y patrón de seguridad móvil.          | Media      | Confirmar que el control gestiona el mismo registro de dispositivo o crear una entidad técnica separada. |

## 9. Brechas de trazabilidad

- Varias referencias usan nombres en texto, no identificadores. Esto impide verificar automáticamente relaciones entre catálogos.
- El catálogo de datos contiene entidades sin mapeo físico: `DAT-ENT-002`, `DAT-ENT-003` y `DAT-ENT-004`.
- DAT-SBB-001 Oracle no tiene representación tecnológica o componente de sistema compatible en los catálogos SuperApp recibidos; parece pertenecer a una línea de CRM distinta.
- Los datos físicos `DAT-SBB-002` y `DAT-SBB-004` no tienen un objeto físico asociado a todas sus entidades lógicas.
- Propietarios, volumetrías y tecnologías siguen `Por confirmar` en múltiples registros.
- Ory Hydra/Kratos tiene discrepancia potencial con proveedor corporativo de identidad pendiente de confirmación.
- El Node.js 16 registrado está fuera de soporte frente a Node 24 de CI; falta confirmar el plan de actualización.
- Los requisitos REQ-002 y REQ-003 corresponden a registros CRM/ERP generales y no están ligados directamente a datos SuperApp.
- Los componentes `fnaIntegrator`, `fnaEcosystem`, `fnaCreditEcosystem`, `fnaOnboardingProcess`, `fnaDocManager`, `fnaAuditEvents` y `fnaAppOperation` no tienen fabricante, versión o líder técnico confirmado.
- No se entrega una llave externa explícita para cliente, afiliado, retiro, notificación y documento en todos los catálogos.
- REQ-017 y REQ-018 requieren evidencias de UAT, reversa y criterios de salida que no están en los catálogos analizados.
- El almacenamiento/retención de datos y la residencia física de MongoDB y Redis siguen pendientes de confirmar.

## 10. Conclusión

SuperApp presenta una arquitectura trazable en torno a identidad, notificaciones, retiros y integración con sistemas del FNA. Las relaciones más sólidas se producen entre los catálogos de sistemas, datos y tecnología para autenticación, identidad, notificaciones, retiros y almacenamiento físico.

El principal riesgo relacional no es la falta de componentes, sino la ambigüedad de nombres y referencias sin identificadores compartidos. Se recomienda normalizar los catálogos con identificadores entre datos, sistemas y requerimientos, confirmar el proveedor de identidad, el runtime, MongoDB/Redis, propietarios y volumetrías, y vincular las entidades funcionales de crédito, afiliación, documentos, eventos y perfiles.

Hasta que esas referencias sean confirmadas, las relaciones identificadas en la sección `Relaciones inferidas` no deben considerarse relaciones verificadas del repositorio SDA.
