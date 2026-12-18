# Plantilla de Descripción del Sistema

## 1. Información General

- Nombre del sistema: Super App FNA (Customer Mobile App FNA – fnaCustomerMobileApp, appId com.fna.movil)
- Versión: 1.0 (build 70 del paquete; commit de referencia d558995 de la app, cdd944b3 del gateway y 9b62a55 del gestor de notificaciones)
- Fecha: 2026-12-10
- Responsable: Durley Cecilia López Alzate (Gerente de Proyecto, AND)
- Estado: En producción

## 2. Propósito del Sistema

El sistema Super App FNA tiene como objetivo ofrecer a los afiliados y ciudadanos un canal móvil institucional, disponible para iOS, Android y Huawei, desde el cual puedan consultar sus productos, solicitar crédito y afiliación, radicar retiros de AVC y cesantías, recibir notificaciones y gestionar sus documentos. Resuelve la necesidad de atención autogestionada desde el dispositivo, sin desplazamientos, con sesión segura y con un único punto de entrada hacia los servicios del FNA.

### Objetivos del negocio
- Ofrecer un canal móvil unificado para crédito, afiliación y consulta de productos, en línea con el Programa 5 Apps.
- Garantizar la continuidad del acceso de los afiliados durante y después de la migración tecnológica, sin interrumpir el servicio.
- Cumplir los niveles de servicio definidos por el FNA: consultas en hasta 3 segundos, procesos transaccionales en hasta 5 segundos y disponibilidad objetivo de 99,7 %.
- Reducir la dependencia de infraestructura transitoria de AND, trasladando plataforma, datos, código y configuraciones al control del FNA.

### Usuarios y actores
- Afiliado / ciudadano: usuario final que inicia sesión con biometría o credenciales, consulta productos, solicita crédito y afiliación, radica retiros de AVC y cesantías y recibe notificaciones.
- Equipo de Seguridad de la Información (FNA): realiza las pruebas de seguridad y valida accesos antes de cada salida a producción.
- Equipo funcional (FNA): aprueba la funcionalidad, ejecuta la UAT y participa en la decisión Go/No Go.
- Equipo técnico y DevOps (AND): desarrolla, despliega, monitorea y transfiere la plataforma.

## 3. Alcance

### Incluye
- Autenticación con OAuth 2.0 + PKCE contra Ory Hydra, renovación de sesión y cierre de sesión.
- Ingreso biométrico local (huella o rostro del dispositivo) y verificación de integridad del dispositivo.
- Formularios dinámicos de crédito y afiliación, renderizados desde el gateway con el motor @tuain/ng-forms.
- Consulta de productos, dashboard y "mis productos".
- Retiros de AVC y cesantías: validación de autorización, generación del formulario PDF, radicación y seguimiento.
- Notificaciones push (Firebase) y notificaciones en tiempo real (SSE), con bandeja del miembro y campañas con aprobación maker/checker.
- Modo de mantenimiento, avisos de sesión y de conectividad.
- Contenido informativo embebido desde el portal público (preguntas frecuentes, condiciones y requisitos de productos).

### Excluye
- Microservicios de negocio fnaEcosystem, fnaCreditEcosystem, fnaOnboardingProcess, fnaDocManager, fnaAuditEvents y fnaAppOperation, que se tratan como dependencias externas en el plan de migración.
- Bus de integración del FNA y core COBIS, que se validan antes de la migración.
- Proveedores de identidad y servicio de captura biométrica facial (GSE), que son dependencias externas.
- CMS Headless y Guía de Administración, que pertenecen a otro proceso.
- Renderizado del contenido del portal público y cualquier interacción directa con el CMS.
- Analítica de Firebase Crashlytics y Analytics (GA4), que operan fuera de Azure.

## 4. Contexto del Sistema

### Diagrama de contexto (Archimate - Nivel 1)

```mermaid
flowchart LR
    actor1[Afiliado / Ciudadano] -->|Interacción| sistema[Super App FNA]
    sistema -->|Integración| sistemaExterno[Bus de servicios FNA / COBIS]
    sistema -->|Integración| servicioIdentidad[Ory Hydra y Ory Kratos]
    sistema -->|Integración| servicioExterno[Firebase: push y analítica]
```

### Actores principales
| Actor           | Rol                          | Relación con el sistema |
|-----------------|------------------------------|-------------------------|
| Afiliado / ciudadano | Usuario final           | Usa la app para consultar, solicitar, radicar retiros y recibir notificaciones |
| Seguridad de la Información (FNA) | Validación de seguridad | Ejecuta pruebas de seguridad y validación de accesos antes de la salida a producción |
| Equipo funcional (FNA) | Aprobación funcional | Ejecuta la UAT y aprueba la funcionalidad en la decisión Go/No Go |

### Sistemas externos
| Sistema           | Tipo                            | Función |
|-------------------|---------------------------------|---------|
| Bus de servicios FNA (fnaIntegrator) y core COBIS | Integración corporativa | Productos, créditos, OTP, biometría, correo y trámites de retiro |
| Ory Hydra y Ory Kratos (con Auth UI) | Identidad OAuth 2.0 / OIDC | Autenticación, emisión de tokens, gestión de identidades y activación de cuenta |
| Firebase (FCM, Crashlytics, Analytics GA4) | Servicio en la nube, fuera de Azure | Push, reporte de fallos y analítica de uso |
| Proveedor de captura biométrica facial (GSE, vía backend) | Servicio de validación | Validación de identidad en crédito y afiliación |
| Google Geocoding y reCAPTCHA v3 | API externa | Conversión de ubicación en dirección y protección de formularios |
| App Store, Google Play y Huawei AppGallery | Distribución | Publicación y actualización de la aplicación |

## 5. Arquitectura del Sistema

### Diagrama de contenedores (Archimate - Nivel 2)

```mermaid
flowchart LR
    subgraph Frontend
        web[Super App móvil: Ionic / Angular / Capacitor]
    end

    subgraph Backend
        gateway[fnaUXGateway: BFF Node.js / Express]
        notif[fnaNotificationManager]
        live[fnaLiveConnection]
        authui[fnaAuthUI]
    end

    subgraph Identidad
        hydra[Ory Hydra / Kratos]
    end

    subgraph Datos
        mongo[(MongoDB: notificaciones y campañas)]
        pg[(PostgreSQL: identidad)]
        redis[(Redis: caché y Pub/Sub)]
        blob[(Azure Blob: formularios de retiro)]
    end

    web --> gateway
    web --> hydra
    gateway --> notif
    gateway --> live
    gateway --> authui
    notif --> mongo
    notif --> live
    live --> redis
    gateway --> redis
    hydra --> pg
    gateway --> blob
```

### Componentes principales
```
catalogo_sistemas_superapp_puntoycoma.csv
```

| Componente     | Función   | Tecnología sugerida |
|----------------|-----------|---------------------|
| Super App móvil (fnaCustomerMobileApp) | Interfaz, formularios dinámicos, sesión, biometría y avisos | Ionic 8.7, Angular 21.2, Capacitor 7 |
| fnaUXGateway | Gateway de experiencia: formularios, sesión de negocio, menús y canal SSE | Node.js 16 (imagen) con Express |
| fnaNotificationManager | Notificaciones, campañas con aprobación maker/checker y envío push | Node.js, Express, MongoDB, Firebase Admin |
| fnaLiveConnection | Registro de conexiones activas y distribución de eventos en tiempo real | Servicio propio con Redis Pub/Sub |
| fnaAuthUI | Activación de cuenta y recuperación de contraseña | Auth UI de Ory |
| Identidad | Autenticación OAuth 2.0 / OIDC y gestión de identidades | Ory Hydra y Ory Kratos con PostgreSQL |

## 6. Flujos Clave de Negocio
```
matriz_flujos_datos_superapp_puntoycoma.csv
```

### Flujo 1: Inicio de sesión con OAuth 2.0 + PKCE
1. El afiliado abre la app y selecciona ingresar; la app genera el código verificador y el desafío PKCE (S256).
2. La app abre la autorización en Ory Hydra y el afiliado se autentica.
3. Hydra devuelve un código a la app, que lo intercambia por tokens y valida el estado de la petición.
4. La app abre la sesión de negocio en fnaUXGateway, que carga menús y funciones del usuario.
5. Resultado esperado: el afiliado accede a su dashboard y a "mis productos" con una sesión de 1.200 segundos renovable.

### Flujo 2: Radicación de retiro de AVC o cesantías
1. El afiliado selecciona el retiro y el gateway valida la autorización, las políticas y los productos activos en el ESB.
2. El gateway consulta el estado del traslado y crea el trámite con sus datos.
3. Se genera el formulario PDF y se almacena en Azure Blob Storage (carpeta superapp/retiros/).
4. El trámite se radica en WorkManager y se traslada documentalmente con GoAnyWhere.
5. Resultado esperado: el retiro queda registrado en la colección de radicados, con número de radicado y seguimiento visibles en la app.

### Flujo 3: Notificación en tiempo real
1. Un microservicio de negocio registra un evento, por ejemplo un cambio de estado en una solicitud de crédito.
2. fnaNotificationManager guarda la notificación en MongoDB y delega la entrega a fnaLiveConnection.
3. fnaLiveConnection publica el evento en el canal Redis de la conexión del destinatario.
4. La instancia de fnaUXGateway que mantiene la conexión SSE lo reenvía a la app.
5. En paralelo se envía una notificación push por Firebase. Resultado esperado: el afiliado recibe el aviso en la app abierta o como notificación push, y lo encuentra en su bandeja.

## 7. Requisitos de Integración

### API internas
- Super App → fnaUXGateway (/ws-citizen): HTTPS POST JSON en sobre firmado con ECDSA P-256.
- fnaUXGateway → fnaEcosystem, fnaCreditEcosystem, fnaOnboardingProcess, fnaDocManager, fnaAuditEvents y fnaAppOperation: HTTP REST / JSON.
- fnaUXGateway → fnaIntegrator → bus y core del FNA: HTTP REST.
- fnaNotificationManager → fnaLiveConnection: HTTP POST JSON.
- fnaLiveConnection ↔ Redis: canal Pub/Sub por conexión.

### Integraciones externas
- Super App → Ory Hydra: OAuth 2.0 / OIDC con PKCE, para autorización, tokens, userinfo y cierre de sesión.
- Super App → Auth UI: navegador del sistema, para activación de cuenta y cambio de contraseña.
- fnaNotificationManager → Firebase Cloud Messaging: notificaciones push Android e iOS.
- Super App → Firebase: SDK nativo para Crashlytics, Analytics y registro del token push.
- fnaUXGateway → Google Geocoding, reCAPTCHA, CMS y n8n: consulta de dirección, captcha, contenido y asistente conversacional.

### Protocolos
- HTTP/REST: llamadas de negocio entre la app, el gateway y los microservicios.
- HTTPS: todas las comunicaciones externas y de la app con el gateway.
- Server-Sent Events (SSE): canal de eventos en tiempo real hacia la app (/liveconnect/stream).
- TCP con TLS opcional: conexiones a MongoDB y Redis.
- OAuth 2.0 / OIDC con PKCE (S256), firma ECDSA P-256 y prueba de posesión de la sesión.
- AMQP / Kafka / RabbitMQ: no aplica; la distribución de eventos usa Redis Pub/Sub.
- SQL / NoSQL: PostgreSQL para identidad y MongoDB para notificaciones, campañas y registro de retiros.

## 8. Modelo de Datos

### Entidades principales
```
catalogo_datos_superapp_puntoycoma.csv
```

| Entidad     | Descripción   | Atributos clave    |
|-------------|---------------|--------------------|
| Notificación | Aviso dirigido a un miembro, con vigencia de un año por defecto | Identificador, estado (activo / cerrado), tipo de visualización, fecha de inicio y vencimiento |
| Bandeja del miembro | Estado de cada notificación para un usuario | Lectura reportada, estado y eliminación |
| Campaña | Mensaje masivo aprobado por un segundo usuario | Estado, propuesta normalizada, revisión (rev) |
| Solicitud de cambio de campaña | Flujo maker/checker de campañas | Estado (draft, pendingApproval, approved, returned, rejected, discarded), solicitante y aprobador |
| Conexión | Registro del canal de eventos de cada sesión | channelId, sessionId, usuario, grupos y expiración TTL |
| Retiro AVC / cesantías | Radicado de retiro generado desde la app | Radicado, documento, seguimiento y último estado |

### Consideraciones de persistencia
- Persistencia principal: MongoDB para notificaciones y campañas (FnaNotificationsProd) y para el registro de retiros (FnaEcosystemProd); PostgreSQL 5apps-dbs-prod para identidad.
- Datos sensibles: el refresh token se guarda en Keychain (iOS) o Keystore (Android); el secreto del ingreso biométrico se guarda en almacenamiento seguro; el access token y el id token viven en sessionStorage durante la sesión.
- Retención y auditoría: el historial de notificaciones y los registros de retiro se conservan en MongoDB; la retención por tipo de dato está por confirmar con el FNA.

## 9. Seguridad

### Requisitos de seguridad
- Autenticación: OAuth 2.0 Authorization Code con PKCE (S256) contra Ory Hydra; cliente público customer-mobile-app; ingreso biométrico local habilitado en todos los ambientes.
- Autorización: control por funciones del usuario en cada ruta (userCanNavigate) y verificación de la sesión al volver a primer plano; introspección de tokens configurable por ambiente.
- Cifrado: TLS en tránsito con pinning de certificados en cert y producción (CERT_PINS_SHA256); almacenamiento seguro de tokens en Keychain y Keystore.
- Auditoría: eventos de negocio y auditoría hacia fnaAuditEvents; reporte de fallos en Crashlytics; registro de sesiones en el gateway.
- Protección: firma de peticiones con ECDSA P-256 (ENFORCE_REQUEST_SIGNATURE), prueba de posesión de la sesión (ENFORCE_SESSION_POP), política de contenido (CSP), detección de dispositivo comprometido activa en cert y producción, reCAPTCHA v3 y límites de conexiones SSE (1.000 en total y 5 por usuario).
- Hallazgos abiertos de la auditoría de la app (3, criticidad baja): ejecución de comandos con execSync en scripts de compilación, uso de print() con información interna en build-app-icons.py y patrones de manipulación de archivos en scripts de pre y post sincronización.

## 10. Consideraciones no funcionales

### Rendimiento
- Consultas de información: respuesta en hasta 3 segundos.
- Procesos transaccionales: respuesta en hasta 5 segundos.
- Consumo de referencia en producción: aproximadamente 0,16 vCPU y 2,4 GB de RAM en los servicios compartidos; proyección a 12 meses de 0,2 vCPU y 3,1 GB con margen de 30 %.
- Picos esperados de carga: por confirmar con el FNA (usuarios con la app abierta al mismo tiempo, notificaciones mensuales y retiros mensuales en meses de mayor demanda).

### Disponibilidad
- Objetivo de disponibilidad: 99,7 %, según el Anexo 1 de Especificaciones Técnicas.
- Tolerancia a fallos: timeouts de 30 segundos hacia microservicios y de 10 segundos hacia Hydra y Kratos; si fnaLiveConnection no responde, la notificación queda registrada y visible en la bandeja; la app reconecta el canal automáticamente.

### Escalabilidad
- Horizontal: fnaUXGateway entre 8 y 16 réplicas (HPA), fnaLiveConnection entre 3 y 4, fnaNotificationManager entre 2 y 4, fnaAuthUI entre 4 y 8, Kratos y Hydra con 2 réplicas cada uno.
- Criterios de crecimiento: usuarios concurrentes con la app abierta (cada uno mantiene una conexión SSE), volumen de notificaciones push y cantidad de retiros radicados desde la app.

### Mantenibilidad
- Separación por servicios: la app no replica lógica de negocio; el gateway concentra la lógica de formularios y cada microservicio tiene su propia API y su dominio.
- Pruebas y despliegue: pruebas unitarias con cobertura mínima de 73 % en la app y 80 % en el gestor de notificaciones; análisis con SonarQube; despliegue con RollingUpdate (maxSurge 1, maxUnavailable 0).

## 11. Decisiones de Arquitectura

### Patrones aplicados
- Application Facade / BFF (UX Gateway): el gateway controla el ciclo de vida de los formularios y devuelve a la app solo información para visualizar.
- Formularios dinámicos (server-driven UI): la estructura de cada pantalla se entrega desde el gateway y la librería @tuain/ng-forms la representa.
- Publicación y suscripción en tiempo real: eventos por SSE alimentados por Redis Pub/Sub, con respaldo persistente en MongoDB y push en paralelo.
- Aprobación maker/checker: las campañas requieren aprobación de un usuario distinto al proponente, con control de concurrencia por revisión.

### Restricciones
- Todas las integraciones con sistemas internos del FNA deben pasar por el bus corporativo (IBM ACE según la arquitectura V03; fnaIntegrator según el código). Pendiente de confirmar.
- Autenticación centralizada con el servicio de identidad definido por el FNA (Ory Hydra y Kratos en el código; proveedor corporativo en la arquitectura V03). Pendiente de confirmar.
- La app no ejecuta contenedores propios; se distribuye por tiendas y la configuración queda incluida en el paquete compilado, por lo que cualquier cambio requiere una nueva versión.

## 12. Riesgos y Suposiciones

### Riesgos
- Vencimiento de certificados y llaves de firma (Apple, Android y Huawei): podría bloquear la publicación de versiones; se valida antes del Go/No Go.
- Revisión de tiendas: los tiempos de aprobación de Apple y Google están fuera del control del equipo.
- Crédito y afiliaciones: si las dos historias de usuario pendientes no se cierran, su alcance sale de la migración como excepción aprobada.
- Proveedor de identidad: la arquitectura V03 y el código no coinciden sobre el proveedor de producción.
- Eventos en tiempo real: Redis Pub/Sub no persiste mensajes; si no hay una conexión activa, el evento se pierde (mitigado con MongoDB y push).
- Runtime del gateway: la imagen node:16 requiere validación frente a Node 24 usado en la CI; Node 16 ya no tiene soporte de la comunidad.
- Ambientes: la documentación de código indica que dev, qa y cert corren en el clúster talento360-dev-aks, mientras el dimensionamiento habla de fna-cluster-prod para producción. Pendiente de confirmar.

### Suposiciones
- Las mediciones de producción del 2026-10-06 son representativas del consumo actual.
- El crecimiento del canal se proyecta con un margen preventivo de 30 %.
- El FNA entregará los datos de usuarios esperados, notificaciones mensuales y retiros mensuales para completar el dimensionamiento.
- La infraestructura de destino del FNA estará disponible antes de la ventana de migración.

## 13. Anexos

### Glosario
- BFF (Backend for Frontend): capa del servidor diseñada para una aplicación cliente específica; en este caso, fnaUXGateway.
- PKCE: extensión de OAuth 2.0 que protege el intercambio de código de autorización en aplicaciones móviles.
- SSE (Server-Sent Events): canal de comunicación de servidor a cliente sobre HTTP, usado para eventos en tiempo real.
- HPA (Horizontal Pod Autoscaler): escalado automático de réplicas en Kubernetes según el consumo.
- Maker/checker: control de cuatro ojos en el que una persona propone un cambio y otra lo aprueba.
- AVC: ahorro voluntario contractual, producto de ahorro del FNA.
- Keychain / Keystore: almacenamiento seguro del sistema operativo en iOS y Android.

### Referencias
- Plan de Migración Tecnológica Super App (GPDSCNFD3V1), noviembre de 2026.
- Documentación de Código Super App (GPDSCNFD4V1), versión 1.1, referencia del código al 22/10/2026.
- Dimensionamiento Superapp 5APPS (GPDSCNFD1V3), versión 01, 10/11/2026.
- Anexo 4: Documento Maestro de Arquitectura y Diseño Técnico 5APPS (GPDSCNFD1V3), versión 03.
- Anexo 3: APIs e Integraciones 5APPS (DSDSCNFX1V1), versión 1.
- Informe de análisis de seguridad de la aplicación móvil FNA (22/09/2026).

---

## Plantilla de Descripción

### Resumen
La Super App FNA es el canal móvil institucional del Fondo Nacional del Ahorro para sus afiliados y ciudadanos, disponible en iOS, Android y Huawei. Permite consultar productos, solicitar crédito y afiliación, radicar retiros de AVC y cesantías, y recibir notificaciones en tiempo real. Opera en producción sobre una arquitectura de gateway de experiencia, microservicios y bus de servicios del FNA, y se encuentra en proceso de migración a la infraestructura propia del FNA, sin interrumpir el acceso de los afiliados.

### Titular
El sistema permite a los afiliados del FNA consultar sus productos, radicar retiros de AVC y cesantías, solicitar crédito y afiliación, y recibir avisos en tiempo real desde su dispositivo móvil, mediante un inicio de sesión seguro con OAuth 2.0 y PKCE y un gateway de experiencia que concentra la lógica de negocio.
