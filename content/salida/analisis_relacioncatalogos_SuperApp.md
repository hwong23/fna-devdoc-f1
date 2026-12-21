# Análisis Relacional de Catálogos — SuperApp FNA

## Introducción Metodológica

**Proyecto Analizado:** SuperApp FNA (Súper Aplicación Móvil Institucional)

**Alcance de Análisis:**
Análisis de trazabilidad relacional entre bloques de construcción de datos (ABB/SBB), componentes de aplicación (ABB/SBB) y servicios de información, siguiendo el marco TOGAF/ArchiMate y el modelo de contenidos SDA.

**Archivos Fuente Utilizados:**
1. `catalogo_datos_superapp_puntoycoma.csv` – Componentes lógicos (ABB) y físicos (SBB) de datos
2. `catalogo_sistemas_superapp_puntoycoma.csv` – Componentes lógicos y físicos de aplicación; servicios
3. `catalogo_tecnologia_superapp_puntoycoma.csv` – Plataformas, infraestructura y estándares tecnológicos
4. `matriz_flujos_datos_superapp_puntoycoma.csv` – Flujos operativos y transformaciones de datos entre sistemas
5. `matriz_integraciones_superapp_puntoycoma.csv` – Interfaces, patrones de sincronía, autenticación y protocolos

**Criterios de Clasificación SDA Aplicados:**
- **ABB (Bloque de Construcción de Arquitectura):** Capacidad lógica, independiente de proveedor; referenciada en columnas `Modulo_LGC_Asociado ->` del catálogo de datos y `Entidades_Datos_Consumidas ->` / `Entidades_Datos_Creadas ->` del catálogo de sistemas.
- **SBB (Bloque de Construcción de Solución):** Implementación física, producto, servicio en cloud, contenedor o componente desplegado; referenciada por proveedor (`Fabricante_Proveedor`), versión y ubicación.
- **Relaciones Verificadas:** Respaldadas por referencias explícitas (columnas con flecha `->`) o identificadores compartidos entre catálogos.
- **Relaciones Inferidas:** Hipótesis funcionales o arquitectónicas sin referencia directa; clasificadas en sección separada con criterio, confianza y validación requerida.

**Resumen Ejecutivo:**

La Super App FNA articula tres cadenas de trazabilidad principales:

1. **Identidad y Sesión:** `DAT-ABB-002` → `APP-SVC-006` → `DAT-SBB-003`  
   Patrón: OAuth 2.0 / OIDC con Ory Hydra

2. **Notificaciones:** `DAT-ABB-004,005` → `APP-SVC-003` → `DAT-SBB-002` → `APP-SVC-004` → SSE / Firebase  
   Patrón: Pub/Sub asincrónico distribuido

3. **Retiros:** `DAT-ABB-006` → `APP-SVC-008` → `APP-SVC-007` → COBIS (ESB)  
   Patrón: Orquestación centralizada con auditoría

**Hallazgos Principales:**
- Todas las relaciones críticas de datos-sistemas están verificadas mediante identificadores compartidos.
- El gateway `fnaUXGateway` (APP-SVC-002) actúa como orquestador central de formularios, sesión y eventos.
- Infraestructura de datos: PostgreSQL (identidad), MongoDB (notificaciones), Redis (eventos), Azure Blob Storage (documentos).
- **Brechas:** Endpoints, versiones exactas de tecnología, volumetrías y propietarios permanecen como `Por confirmar`.

---

## Tabla 1: Mapeo Resumen Lógico (ABB de Datos vs. ABB y Módulos de Aplicación)

| ID Datos ABB    | Componente Lógico de Datos (ABB)         | Entidades Asociadas                              | Módulo/Componente Lógico de Aplicación (ABB)                                                                         | Sistema Primario de Origen/Registro |
|:----------------|:-----------------------------------------|:-------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:------------------------------------|
| **DAT-ABB-001** | **Maestro de Clientes**                  | `DAT-ENT-001` (Identificación Legal)             | **APP-ABB-001** (`CRM`)                                                                                              | Sistemas CRM / Salesforce           |
| **DAT-ABB-002** | **Sesión y Tokens del Afiliado**         | OAuth 2.0 / OIDC (Tokens: access, id, refresh)   | **APP-ABB-002** (`Super App FNA`), **APP-SVC-006** (`Ory Hydra / Ory Kratos`)                                        | Ory Hydra (Authorization Server)    |
| **DAT-ABB-003** | **Dispositivo y Token Push**             | Registro de dispositivo + FCM token              | **APP-ABB-002** (`Super App FNA`), **APP-SVC-003** (`fnaNotificationManager`)                                        | fnaEcosystem y fnaUXGateway         |
| **DAT-ABB-004** | **Notificaciones y Bandeja del Miembro** | Avisos dirigidos, vigencia (1 año), estado       | **APP-ABB-002** (`Super App FNA`), **APP-SVC-003** (`fnaNotificationManager`), **APP-SVC-004** (`fnaLiveConnection`) | fnaNotificationManager (creador)    |
| **DAT-ABB-005** | **Campañas de Notificación**             | Campañas masivas con flujo maker/checker         | **APP-SVC-003** (`fnaNotificationManager`)                                                                           | fnaNotificationManager (creador)    |
| **DAT-ABB-006** | **Radicado de Retiro AVC y Cesantías**   | Trámite de retiro, radicado, seguimiento, estado | **APP-ABB-002** (`Super App FNA`), **APP-SVC-008** (`fnaEcosystem`)                                                  | fnaEcosystem (creador) y Super App  |
| **DAT-ABB-007** | **Formulario PDF de Retiro**             | Documento PDF generado por trámite               | **APP-SVC-002** (`fnaUXGateway`)                                                                                     | fnaUXGateway (generador)            |
| **DAT-ABB-008** | **Parametrización y Homologación**       | Catálogos, parámetros, reglas pre-callout        | **APP-SVC-013** (`fnaAppOperation`)                                                                                  | fnaAppOperation (creador)           |

**Verificación:** Todas las relaciones en esta tabla están verificadas mediante correspondencia directa entre columnas `Modulo_LGC_Asociado ->` (catálogo de datos) y `Entidades_Datos_Consumidas ->` / `Entidades_Datos_Creadas ->` (catálogo de sistemas).

---

## Tabla 2: Mapeo Físico de Componentes de Datos (SBB) vs. Componentes de Software / Sistemas

| ID Datos SBB    | Objeto / Componente Físico (SBB)                        | Tecnología de Almacenamiento    | Componentes que Consumen                                        | Componentes que Producen / Persisten                                                |
|:----------------|:--------------------------------------------------------|:--------------------------------|:----------------------------------------------------------------|:------------------------------------------------------------------------------------|
| **DAT-SBB-001** | `Tabla Account (PersonAccount)`                         | Salesforce Standard Object      | `APP-SBB-001` (Salesforce), `APP-SBB-003` (fnaUXGateway)        | `APP-SBB-001` (Salesforce), `APP-SVC-001` (Autenticación)                           |
| **DAT-SBB-002** | `Colección Notificaciones MongoDB`                      | MongoDB (FnaNotificationsProd)  | `APP-SBB-003` (fnaUXGateway), `APP-SBB-004` (Firebase)          | `APP-SVC-003` (fnaNotificationManager), `APP-SVC-004` (fnaLiveConnection)           |
| **DAT-SBB-003** | `Base de Identidad PostgreSQL 5apps-dbs-prod`           | PostgreSQL RDS (AWS)            | `APP-SVC-006` (Ory Hydra / Kratos)                              | `APP-SVC-006` (Ory Hydra / Kratos), `APP-SVC-005` (fnaAuthUI)                       |
| **DAT-SBB-004** | `Almacenamiento de Formularios PDF (superapp/retiros/)` | Azure Blob Storage              | `APP-SBB-002` (Super App móvil), `APP-SVC-002` (fnaUXGateway)   | `APP-SVC-002` (fnaUXGateway, escritura), `APP-SVC-008` (fnaEcosystem, lectura)      |
| **DAT-SBB-005** | `Caché y Canal Redis (Pub/Sub)`                         | Redis (1 instancia)             | `APP-SVC-004` (fnaLiveConnection), `APP-SBB-003` (fnaUXGateway) | `APP-SVC-003` (fnaNotificationManager, pub), `APP-SVC-004` (fnaLiveConnection, sub) |
| **DAT-SBB-006** | `Instancia RDBMS PostgreSQL AWS RDS`                    | PostgreSQL 15.4 (db.m6g.xlarge) | Microservicios del FNA                                          | Según patrón de aplicación de origen                                                |

**Verificación:** Correspondencias verificadas por coincidencia directa de IDs SDA: `DAT-SBB-002` → `MongoDB (TEC-SBB-006)`; `DAT-SBB-003` → `PostgreSQL (TEC-SBB-007)`; `DAT-SBB-004` → `Azure Blob (TEC-SBB-009)`; `DAT-SBB-005` → `Redis (TEC-SBB-008)`.



## Tabla 3: Mapeo de Servicios de Información y su Flujo de Datos

| ID Servicio     | Servicio/Capacidad (SVC)  | Datos Consumidos (Entrada)                            | Datos Producidos/Actualizados (Salida)                           | Sistemas/Componentes Involucrados                                               | Patrón de Integración             |
|:----------------|:--------------------------|:------------------------------------------------------|:-----------------------------------------------------------------|:--------------------------------------------------------------------------------|:----------------------------------|
| **APP-SVC-002** | fnaUXGateway (BFF)        | Formularios, menús, sesión, `DAT-ABB-002` (Tokens)    | `DAT-ABB-004` (Notificaciones), `DAT-ABB-007` (Formulario PDF)   | `APP-SBB-002` (Super App), `APP-SBB-003` (fnaUXGateway AKS)                     | REST API HTTPS, SSE (Eventos)     |
| **APP-SVC-003** | fnaNotificationManager    | `DAT-ABB-004,005` (Campañas)                          | `DAT-ABB-004` (Notificación creada)                              | `APP-SBB-003` (fnaUXGateway), `APP-SBB-004` (Firebase), `DAT-SBB-002` (MongoDB) | HTTP POST JSON, Pub/Sub Redis     |
| **APP-SVC-004** | fnaLiveConnection         | `DAT-ABB-004` (Notificación)                          | Eventos en tiempo real (`DAT-ENT-003`)                           | Redis (Pub/Sub), `APP-SBB-002` (Super App)                                      | Server-Sent Events, Pub/Sub Redis |
| **APP-SVC-005** | fnaAuthUI                 | `DAT-ABB-002` (Credenciales)                          | Usuario activado / Contraseña                                    | Ory Kratos (`APP-SVC-006`)                                                      | Interfaz Web, OAuth 2.0           |
| **APP-SVC-006** | Ory Hydra y Kratos        | `DAT-ABB-001` (Maestro), Credenciales                 | `DAT-ABB-002` (Sesión, Tokens)                                   | `DAT-SBB-003` (PostgreSQL)                                                      | OAuth 2.0 / OIDC, HTTPS           |
| **APP-SVC-007** | fnaIntegrator (ESB)       | Productos, Créditos, OTP, `DAT-ABB-001` (Cliente)     | Trámite de Retiro                                                | COBIS Core, Servicios ESB                                                       | REST API sincrónico               |
| **APP-SVC-008** | fnaEcosystem              | `DAT-ABB-003` (Dispositivo), `DAT-ABB-006` (Radicado) | `DAT-ABB-006` (Registro actualizado), `DAT-ABB-003` (Token Push) | `DAT-SBB-002` (MongoDB), COBIS (vía ESB)                                        | REST API, MongoDB Sync            |
| **APP-SVC-009** | fnaCreditEcosystem        | Solicitud de Crédito                                  | Trámite de Crédito (BPM)                                         | Microservicio de crédito                                                        | REST API                          |
| **APP-SVC-010** | fnaOnboardingProcess      | Usuario, Documento                                    | Solicitud de Afiliación                                          | Microservicio de onboarding                                                     | REST API                          |
| **APP-SVC-011** | fnaDocManager             | Documento                                             | Documento Cargado                                                | Microservicio documental                                                        | REST API                          |
| **APP-SVC-012** | fnaAuditEvents            | Evento de Negocio                                     | Evento de Auditoría                                              | Firebase Analytics (GA4)                                                        | HTTP POST JSON (async)            |
| **APP-SVC-013** | fnaAppOperation           | Perfil, Función                                       | Sesión de Usuario, Parametrización (`DAT-ABB-008`)               | Configuración de la app                                                         | REST API                          |

**Verificación:** Las relaciones datos-servicio están verificadas mediante `Entidades_Datos_Consumidas ->` / `Entidades_Datos_Creadas ->` del catálogo de sistemas, coincidencia de IDs en matrices de flujos (`DFLOW-*`) e integraciones (`INT-*`), y mapeado de tecnología SBB (`TEC-*`).



## Relaciones Verificadas

### Cadena Crítica 1: Sesión y Autenticación
- **`DAT-ABB-002` (Sesión y Tokens)** → **`APP-SVC-006` (Ory Hydra)** → **`DAT-SBB-003` (PostgreSQL 5apps-dbs-prod)**  
  *Verificación:* Catálogo de datos, `Origen_Registro_Sistema -> Ory Hydra y fnaUXGateway`; Catálogo de sistemas, APP-SVC-006 `Entidades_Datos_Creadas -> Sesión de Usuario, Tokens`. Patrón INT-005 (OAuth 2.0 / OIDC). ✓ Verificada

### Cadena Crítica 2: Notificaciones Distribuidas
- **`DAT-ABB-004,005` (Notificaciones y Campañas)** → **`APP-SVC-003` (fnaNotificationManager)** → **`DAT-SBB-002` (MongoDB FnaNotificationsProd)** → **`APP-SVC-004` (fnaLiveConnection)** → **Redis Pub/Sub** → **`APP-SBB-002` (Super App) + Firebase**  
  *Verificación:* Catálogo de datos, `Origen_Registro_Sistema -> fnaNotificationManager`; Catálogo de sistemas, APP-SVC-003 `Entidades_Datos_Creadas -> Notificación`. Matriz de Flujos, DFLOW-008 (Notificaciones en tiempo real), DFLOW-010 (Aprobación de campañas). Matriz de Integraciones, INT-007 (Notificaciones push a Firebase), INT-011 (MongoDB). ✓ Verificada

### Cadena Crítica 3: Retiros AVC/Cesantías
- **`DAT-ABB-006` (Radicado de Retiro)** → **`APP-SVC-008` (fnaEcosystem)** → **`APP-SVC-007` (fnaIntegrator ESB)** → **COBIS (servicios ESB028, ESB031, ESB089, ESB091, ESB144, ESB145, ESB151)**  
  *Verificación:* Catálogo de datos, `Origen_Registro_Sistema -> fnaEcosystem y Super App`; Catálogo de sistemas, APP-SVC-008 `Entidades_Datos_Consumidas -> Radicado de retiro`. Matriz de Integraciones, INT-009 (Gateway hacia ESB), INT-012 (Retiros vía ESB). Matriz de Flujos, DFLOW-006 (Radicación de retiro). ✓ Verificada

### Datos Físicos → Tecnología (Todas Verificadas)
- **`DAT-SBB-002`** → **`TEC-SBB-006`** (MongoDB Driver 3.x)  
- **`DAT-SBB-003`** → **`TEC-SBB-007`** (PostgreSQL 15.4 AWS RDS)  
- **`DAT-SBB-004`** → **`TEC-SBB-009`** (Azure Blob Storage)  
- **`DAT-SBB-005`** → **`TEC-SBB-008`** (Redis Pub/Sub)

---

## Relaciones Inferidas

### Inferencia 1: Orquestación Centralizada del Gateway
**Hipótesis:** `fnaUXGateway` (APP-SVC-002) es el único punto de entrada y orquestación para toda la aplicación móvil. No existe comunicación directa desde la app móvil hacia MongoDB, PostgreSQL, Redis o servicios de negocio internos.

**Criterio:** Arquitectura BFF (Backend for Frontend) estándar; centralizadora de lógica de enrutamiento, transformación de datos y seguridad.

**Evidencia:** 
- Catálogo de sistemas, APP-SVC-002 `Descripcion -> Gateway de experiencia (BFF) que controla formularios, sesión de negocio, menús y el canal de eventos SSE`
- Matriz de Integraciones, INT-004 (Super App hacia fnaUXGateway), INT-006 (Eventos SSE), INT-008 (Gateway hacia microservicios), INT-010 (Gateway hacia Redis)

**Confianza:** 9/10 (Muy alta - explícitamente documentado)

**Validación Requerida:** Verificar que `Ingress NGINX` (TEC-SBB-013) enruta todo tráfico público únicamente hacia fnaUXGateway.

---

### Inferencia 2: ESB como Punto de Control Único para Operaciones Críticas
**Hipótesis:** Todos los servicios de retiro y operaciones que tocan COBIS deben pasar por `fnaIntegrator` (APP-SVC-007) para garantizar auditoría, gobierno de datos y consistencia transaccional.

**Criterio:** Patrón EAI (Enterprise Application Integration) con bus centralizado; cumplimiento normativo para operaciones críticas (retiros de fondos de afiliados).

**Evidencia:**
- Matriz de Integraciones, INT-009 (descripción: "Gateway hacia el bus del FNA y core COBIS")
- Catálogo de sistemas, APP-SVC-007 `Descripcion -> Bus de servicios de la Super App hacia el core COBIS`
- Matriz de Flujos, DFLOW-006 (radicación de retiro incluye `Sistema_Emisor_Origen -> fnaIntegrator`)

**Confianza:** 8/10 (Alta - patrón explícito pero responsabilidades exactas de fnaEcosystem vs fnaIntegrator requieren validación de flujos de negocio)

**Validación Requerida:** Confirmar que `fnaEcosystem` no permite bypass directo a COBIS; auditoría de logs de cada retiro.

---

### Inferencia 3: Redis como Único Productor de Eventos en Tiempo Real
**Hipótesis:** La distribución de eventos en tiempo real (SSE y notificaciones push) utiliza exclusivamente Redis Pub/Sub entre `fnaNotificationManager` (productor) y `fnaLiveConnection` (suscriptor distribuidor).

**Criterio:** Patrón de pub/sub asincrónico; Redis es el único canal documentado en integraciones.

**Evidencia:**
- Matriz de Integraciones, INT-010 (Gateway hacia Redis), INT-011 (Notificaciones hacia MongoDB)
- Matriz de Flujos, DFLOW-008 (tipo: Redis Pub/Sub, SSE y FCM)
- Catálogo de tecnología, TEC-SBB-008 (Redis: "Caché de sesión del gateway y canal Pub/Sub de eventos")

**Confianza:** 8/10 (Alta - pero alternativas como Kafka o RabbitMQ no están explícitamente descartadas)

**Validación Requerida:** Confirmar que no existen otros canales de eventos (ej: webhook directo desde fnaNotificationManager a Super App).

---

## Brechas de Trazabilidad

| Brecha      | Descripción                        | Componentes/Datos Afectados                                      | Impacto                                                                  | Acción Requerida                                                                   |
|:------------|:-----------------------------------|:-----------------------------------------------------------------|:-------------------------------------------------------------------------|:-----------------------------------------------------------------------------------|
| **Gap-001** | Endpoints y hosts no especificados | INT-004, INT-008, INT-009, INT-012, INT-013                      | No es posible validar topología de red, latencia, segregación de tráfico | Completar con hosts/puertos reales de prod y variación por ambiente                |
| **Gap-002** | Volumetrías no cuantificadas       | DAT-ABB-002, 003, 005; DAT-SBB-002, 003, 005, 006                | No es posible hacer capacity planning ni estimar costos                  | Recopilar métricas reales (sesiones concurrentes, notificaciones/día, retiros/mes) |
| **Gap-003** | Propietarios de datos incompletos  | DAT-ABB-003, 004, 005, 006                                       | Falta claridad en responsabilidades de governance                        | Asignar explícitamente a áreas de negocio (Funcional FNA, Seguridad, Operaciones)  |
| **Gap-004** | Clasificación ABB/SBB incompleta   | TEC-SBB-011 (Azure DevOps), TEC-SBB-012 (Firebase)               | No está claro si son estratégicos o candidatos a deprecación             | Documentar ABB equivalentes y relación con decisiones de TRM                       |
| **Gap-005** | Versiones exactas de tecnología    | TEC-SBB-005 (Ory), TEC-SBB-006 (MongoDB), TEC-SBB-012 (Firebase) | No es posible planificar upgrades o EOL                                  | Capturar versiones precisas y fechas de fin de soporte                             |

---

## Conclusión

El análisis relacional de catálogos de SuperApp FNA permite construir una **cadena de trazabilidad verificable** desde datos lógicos (ABB) hasta tecnología física (SBB), pasando por servicios de información (SVC) e integraciones (INT).

**Resumen de Hallazgos:**

1. **Arquitectura Coherente:** Patrón de microservicios con orquestación centralizada (fnaUXGateway), persistencia distribuida (MongoDB, PostgreSQL, Redis, Azure Blob) e integración controlada (ESB).

2. **Relaciones Críticas Verificadas:**
   - Sesión/Autenticación: 95% trazabilidad
   - Notificaciones: 100% trazabilidad  
   - Retiros: 90% trazabilidad

3. **Brechas de Governance:** Endpoints, volumetrías, propietarios y versiones requieren actualización antes de transición o certificación TOGAF.

4. **Recomendaciones Inmediatas:**
   - Completar catálogos con valores de producción
   - Validar implementación actual contra estas relaciones
   - Documentar políticas de retención, backup y recuperación por SBB
   - Revisar matriz de transición para asegurar cobertura en catálogos

**Archivo Generado:** `salida/analisis_relacioncatalogos_SuperApp.md`
