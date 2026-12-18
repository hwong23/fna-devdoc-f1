# Plantilla de Requisitos para el Despliegue

## 1. Información del Documento

- Proyecto: Super App FNA (fnaCustomerMobileApp, fnaUXGateway, fnaNotificationManager y fnaLiveConnection)
- Versión: 1.0
- Fecha: 2026-12-10
- Responsable: Durley Cecilia López Alzate (Gerente de Proyecto, AND) / Juan Diego Varón (Líder técnico, AND)
- Estado: En revisión

## 2. Objetivo

Este documento define los requisitos necesarios para desplegar la Super App FNA en el entorno de ejecución seleccionado, incluyendo infraestructura, dependencias, seguridad, configuración, operación y validación. Cubre el despliegue actual en AKS y el traslado al entorno de nube propio del FNA, según el Plan de Migración Tecnológica Super App.

## 3. Alcance del Despliegue

### Entorno objetivo
- DEV (desarrollo): rama develop; configuración environment.dev.ts; namespace fna-5app-dev.
- QA (pruebas): rama test; configuración environment.test.ts; namespace fna-5app-qa.
- CERT (certificación): rama cert; configuración environment.cert.ts; namespace fna-5app-cert.
- PROD (producción): rama main; configuración environment.prod.ts; namespace de producción (por confirmar con AND).

### Componentes a desplegar
- Frontend / UI: aplicación móvil Super App (iOS, Android y Huawei), distribuida por tiendas; no se despliega como contenedor.
- API gateway: fnaUXGateway (BFF), ruta pública /ux-gateway, con sesión de hasta 1.200 segundos.
- Microservicios: fnaNotificationManager, fnaLiveConnection y fnaAuthUI, además de Ory Hydra y Ory Kratos para identidad.
- Broker / mensajería: Redis Pub/Sub para la distribución de eventos en tiempo real; no se usa broker externo.
- Bases de datos: MongoDB (notificaciones, campañas y registro de retiros) y PostgreSQL 5apps-dbs-prod (identidad).
- Storage / blob / object storage: Azure Blob Storage, carpeta superapp/retiros/ para los formularios PDF de retiro.
- Servidores externos: bus de servicios del FNA (fnaIntegrator y COBIS), Firebase (FCM), Google Geocoding y proveedor de captura biométrica.

## 4. Requisitos de Infraestructura

### Infraestructura base
| Requisito         | Detalle                                |
|-------------------|----------------------------------------|
| Plataforma        | Kubernetes (Azure Kubernetes Service) con imágenes en Azure Container Registry |
| Cluster / entorno | Producción: fna-cluster-prod (6 nodos de 4 vCPU y 16 GB). DEV, QA y CERT: talento360-dev-aks (por confirmar) |
| Namespace         | fna-5app-dev, fna-5app-qa, fna-5app-cert y namespace de producción (por confirmar) |
| Region / zona     | Por confirmar con AND (la documentación de producción no detalla región) |
| Red               | Ingress NGINX como punto de entrada público; servicios internos sin acceso directo desde Internet |

### Recursos mínimos
| Componente      | CPU      | Memoria | Disco   | Observaciones |
|-----------------|----------|---------|---------|---------------|
| fnaUXGateway    | 5m por pod (request), 50m (limit); ~90m agregados | 90 Mi por pod (request), 300 Mi (limit); ~1,7 GB agregados | Por confirmar | 8 a 16 réplicas (HPA); todas las llamadas de negocio y la conexión SSE |
| fnaAuthUI       | 5m por pod (request), 50m (limit); ~5m agregados | 16 Mi por pod (request), 32 Mi (limit); ~25 MB agregados | Por confirmar | 4 a 8 réplicas (HPA); recuperación de contraseña y activación |
| fnaLiveConnection | 5m por pod (request), 20m (limit); ~20m agregados | 70 Mi por pod (request), 128 Mi (limit); ~260 MB agregados | Por confirmar | 3 a 4 réplicas; eventos en tiempo real |
| fnaNotificationManager | 5m por pod (request), 20m (limit); ~18m agregados | 90 Mi por pod (request), 160 Mi (limit); ~235 MB agregados | Por confirmar | 2 a 4 réplicas; notificaciones push |
| Kratos e Hydra  | Por confirmar por pod; ~10m agregados | ~150 MB agregados | Por confirmar | 2 réplicas cada uno |
| Redis           | ~12m agregados | ~30 MB agregados | Por confirmar | 1 instancia documentada |
| MongoDB         | Por confirmar | Por confirmar | Por confirmar | Base de notificaciones, campañas y registro de retiros |
| PostgreSQL (identidad) | Por confirmar | Por confirmar | Por confirmar | Base 5apps-dbs-prod para Kratos e Hydra |

### Requisitos de alta disponibilidad
- Número de réplicas: fnaUXGateway 8 a 16; fnaAuthUI 4 a 8; fnaLiveConnection 3 a 4; fnaNotificationManager 2 a 4; Kratos y Hydra 2 cada uno; Redis 1 instancia documentada.
- Balanceador / ingress: Ingress NGINX hacia el gateway.
- Persistencia por componente: MongoDB y PostgreSQL con persistencia; Redis sin persistencia de mensajes (solo caché y canal de eventos).
- Tolerancia a fallos: RollingUpdate con maxSurge 1 y maxUnavailable 0; sonda de disponibilidad TCP; timeouts de 30 s hacia microservicios y de 10 s hacia Hydra y Kratos.

## 5. Requisitos de Software Base y Dependencias

### Runtime / Framework
| Componente      | Tecnología                                | Versión   |
|-----------------|-------------------------------------------|-----------|
| fnaUXGateway    | Node.js con Express                       | Node 16 en imagen; CI con Node 24 (por definir la versión final) |
| fnaNotificationManager | Node.js con Express, Firebase Admin y MongoDB (driver nativo) | Node por confirmar; driver MongoDB 3.x |
| Frontend (Super App) | Angular con Ionic y Capacitor       | Angular 21.2, Ionic 8.7, Capacitor 7, TypeScript 5.9 |
| Base de datos (notificaciones) | MongoDB                    | Por confirmar |
| Base de datos (identidad) | PostgreSQL                      | Por confirmar |

### Dependencias externas
- Ory Hydra y Ory Kratos (con Auth UI): autenticación OAuth 2.0 / OIDC e identidades.
- Firebase (Cloud Messaging, Crashlytics y Analytics GA4): notificaciones push, reportes de fallos y analítica.
- Google Geocoding y reCAPTCHA v3: conversión de ubicación y protección de formularios.
- Proveedor de captura biométrica facial (GSE, a través del backend): validación de identidad.
- Bus de servicios del FNA (fnaIntegrator) y core COBIS: productos, créditos, OTP, biometría, correo y retiros.
- Proveedor de correo y notificaciones: Firebase Cloud Messaging para push; correo seguro a través del bus del FNA.
- Almacén de objetos / cloud storage: Azure Blob Storage (superapp/retiros/).
- Distribución: App Store Connect y TestFlight, Google Play Console y Huawei AppGallery Connect.

## 6. Topología de Despliegue

### Diagrama de despliegue

```mermaid
flowchart LR
    Usuario[Afiliado / Cliente] --> Web[Super App móvil]
    Web --> Ingress[Ingress NGINX]
    Ingress --> Gateway[fnaUXGateway]
    Web --> Hydra[Ory Hydra / Kratos]
    Gateway --> Notif[fnaNotificationManager]
    Gateway --> Live[fnaLiveConnection]
    Gateway --> Bus[fnaIntegrator / COBIS]
    Notif --> Mongo[(MongoDB)]
    Notif --> Firebase[Firebase FCM]
    Live --> Redis[(Redis Pub/Sub)]
    Gateway --> Blob[(Azure Blob Storage)]
    Hydra --> Pg[(PostgreSQL)]
```

### Descripción
- Frontend: aplicación móvil nativa generada con Ionic, Angular y Capacitor; se publica desde Azure DevOps con Fastlane hacia TestFlight, Google Play, Huawei AppGallery y las tiendas públicas.
- API Gateway: fnaUXGateway (Node.js con Express) expone /ux-gateway, controla formularios, sesión, mantenimiento y el canal SSE; tiene 8 a 16 réplicas con escalado automático.
- Microservicios: fnaNotificationManager gestiona notificaciones y campañas con aprobación maker/checker; fnaLiveConnection distribuye eventos en tiempo real; fnaAuthUI atiende activación y recuperación de contraseña.
- Base de datos: MongoDB para notificaciones, campañas y registros de retiro; PostgreSQL para la identidad de Hydra y Kratos.
- Storage: Azure Blob Storage almacena los formularios PDF de retiro en la carpeta superapp/retiros/.
- Broker: Redis Pub/Sub enruta los eventos a la instancia del gateway que mantiene la conexión del destinatario; no persiste mensajes.

## 7. Requisitos de Red

### Puertos
| Componente      | Puerto            | Protocolo      | Uso   |
|-----------------|-------------------|----------------|-------|
| Super App / Ingress | 443 (por confirmar) | HTTPS       | Acceso público al gateway /ux-gateway y a la autenticación |
| fnaUXGateway    | Por confirmar (PUBLIC_PORT y DEPLOY_PORT) | HTTP / HTTPS | Formularios, sesión, SSE en /liveconnect/stream |
| fnaLiveConnection | Por confirmar   | HTTP           | Registro de conexiones y envío de eventos |
| fnaNotificationManager | Por confirmar (DEPLOY_PORT) | HTTP | Notificaciones y despacho interno |
| Ory Hydra / Kratos | Por confirmar | HTTPS          | Autorización, tokens e identidades |
| MongoDB         | Por confirmar (DB_PORT) | TCP con TLS opcional | Notificaciones, campañas y registro de retiros |
| Redis           | Por confirmar (REDIS_PORT) | TCP        | Caché y canal Pub/Sub |
| PostgreSQL      | Por confirmar   | SQL            | Base de identidad |

### Reglas de acceso
- Permitir tráfico desde la app y el Ingress NGINX hacia fnaUXGateway, y desde fnaUXGateway hacia los microservicios internos.
- Bloquear acceso directo desde Internet a MongoDB, Redis, PostgreSQL y a los microservicios internos.
- Exponer solo los endpoints autorizados: /ux-gateway, /auth y /services y endpoints de salud internos.

## 8. Requisitos de Seguridad

### Seguridad operativa
- Autenticación de usuarios: OAuth 2.0 con PKCE (S256) mediante Ory Hydra; ingreso biométrico local en todos los ambientes.
- Autorización: control por funciones del usuario en cada ruta de la app y validación de la sesión en el gateway (ENFORCE_SESSION_BINDING y ENFORCE_SESSION_POP por ambiente).
- Cifrado en tránsito: TLS con pinning de certificados en cert y producción (CERT_PINS_SHA256); firma de peticiones con ECDSA P-256.
- Cifrado en reposo: Keychain (iOS) y Keystore (Android) para el refresh token; cifrado nativo de MongoDB y PostgreSQL según la configuración del ambiente (por confirmar).
- Gestión de secretos: Azure DevOps (grupos de variables BuildVariables, fnaUXGatewayVariables, fnaNotificationManagerVariables y fastlane-secrets, con Secure Files para el keystore y las llaves de tienda); Azure Key Vault recomendado según el Anexo 4 (por confirmar).

### Requisitos de cumplimiento
- Protección de datos personales y datos sensibles de afiliados, según la clasificación de datos del catálogo del proyecto.
- Auditoría de accesos y eventos de negocio hacia fnaAuditEvents.
- Detección de dispositivo comprometido activa en cert y producción; política de contenido (CSP) en la app.
- Resultados de pruebas de seguridad de la Oficina de Seguridad de la Información del FNA antes de la salida a producción.

## 9. Persistencia y Datos

### Bases de datos
| Base de datos | Tipo          | Volumen estimado | Persistencia |
|---------------|---------------|------------------|--------------|
| MongoDB (FnaNotificationsProd) | NoSQL | Proporcional a notificaciones por mes; por confirmar | Sí |
| MongoDB (FnaEcosystemProd, colección SuperAppWithdrawalRadications) | NoSQL | Unos KB por retiro; proporcional a retiros por mes | Sí |
| PostgreSQL (5apps-dbs-prod, Hydra y Kratos) | SQL | Por confirmar | Sí |

### Sistemas de almacenamiento
- Bucket / blob / almacenamiento de archivos: Azure Blob Storage, carpeta superapp/retiros/ para formularios PDF de retiro; tamaño por formulario por retiros al mes.
- Retención de backups: por confirmar con AND e Infraestructura del FNA.
- RPO / RTO objetivo: por definir con el FNA (ver sección 14).

### Backups y restauración
- Frecuencia: por confirmar con AND.
- Retención: por confirmar con el FNA.
- Método: por confirmar; el respaldo de cada componente debe verificarse antes de cualquier despliegue (respaldos previos de la fase 1 del plan de migración).

## 10. Observabilidad y Operación

### Monitoreo
- Métricas de infraestructura: kubectl get pods por namespace; estado Running y Ready; reinicios; consumo de CPU y memoria.
- Métricas de aplicaciones: GET /metrics (Prometheus) en fnaUXGateway; métricas de notificaciones.
- Trazabilidad distribuida: por confirmar; el Anexo 4 define Otel y Tempo como stack oficial.
- Alertas por umbral: por definir con el FNA; tasa de errores HTTP 5xx con umbral pendiente.

### Logs
- Formato: JSON / texto según la configuración del logger (por confirmar).
- Retención: por confirmar con el FNA.
- Centralización: ELK (variables ELASTIC_LOGGER) según la configuración actual; el Anexo 4 define Loki como estándar corporativo (por confirmar).

### Verificación de Actividad (health checks)
- Endpoint / readiness / liveness: GET /health y GET /live en fnaUXGateway; GET /service-health/check (healthy, degraded o down) para el estado del bus del FNA; GET /version/all para versiones desplegadas.
- Frecuencia de revisión: /health y /live cada 1 a 5 minutos; /service-health/check cada 5 minutos.
- Acciones en fallo: revisar logs del pod nuevo y redesplegar la imagen anterior (por BuildId); reiniciar el Deployment con kubectl rollout restart; escalar al equipo responsable del bus si el estado es degraded o down.

## 11. Configuración y Variables de Entorno

| Variable     | Descripción                | Requerida |
|--------------|----------------------------|-----------|
| NODE_ENV, DEPLOY_ENV | Modo de ejecución y ambiente de despliegue | Sí |
| BASE_PATH, DEPLOY_PORT, PUBLIC_PORT | Ruta base y puertos del gateway | Sí |
| HYDRA_ADMIN_HOST, HYDRA_PUBLIC_HOST, KRATOS_ADMIN_HOST, KRATOS_PUBLIC_HOST | Hosts de Ory Hydra y Kratos | Sí |
| APP_MANAGER_HOST, ECOSYSTEM_MANAGER_HOST, NOTIFICATIONS_HOST, LIVE_CONNECTION_HOST, FNA_INTEGRATOR_HOST | Hosts y puertos de los microservicios | Sí |
| REDIS_HOST, REDIS_PORT, REDIS_PWD, REDIS_SSL | Conexión a Redis para caché y canal de eventos | Sí |
| DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_DATABASE | Conexión a MongoDB del gestor de notificaciones | Sí |
| FCM_PROJECT_ID y FCM_CREDENTIALS_JSON o FCM_CREDENTIALS_PATH | Credenciales de Firebase Cloud Messaging | Sí |
| INTERNAL_NOTIFY_SECRET | Secreto del endpoint interno de despacho | Sí |
| SESSION_EXPIRATION_TIME | Duración de la sesión (1.200 segundos) | Sí |
| MAX_SSE_CONNECTIONS, MAX_SSE_PER_USER | Límites de conexiones en tiempo real (1.000 y 5) | Sí |
| CAPTCHA_SITE_KEY, CAPTCHA_SECRET_KEY | Claves de reCAPTCHA v3 | Sí, si CAPTCHA_ENABLED está activo |
| ENFORCE_REQUEST_SIGNATURE, ENFORCE_SESSION_POP, OAUTH_INTROSPECTION_ENFORCE | Controles de seguridad por ambiente | Sí |

### Reglas
- No guardar secretos en el repositorio; las credenciales se administran en los grupos de variables de Azure DevOps y en Secure Files.
- Usar variables de entorno o un gestor de secretos; el gateway no arranca si falta una variable obligatoria.
- Definir valores por ambiente; en la app, cualquier cambio de configuración requiere generar y publicar una nueva versión.

## 12. Requisitos de Despliegue y CI/CD

### Flujo de despliegue
1. Build del código: generate-version.js, ionic build por ambiente y generación de artefactos (.ipa, .aab y .apk); imagen Docker de los servicios.
2. Validación automática: lint, Prettier, pruebas unitarias con Karma/Jasmine y Jest, y control de duplicados (jscpd) en la CI sobre la rama develop.
3. Escaneo de seguridad: análisis de SonarQube con quality gate; revisión de hallazgos abiertos de seguridad de la app.
4. Empaque de artefactos: imágenes en Azure Container Registry como <repositorio>-<ambiente>, con etiquetas BuildId y latest; firma iOS con fastlane match y firma Android con keystore.
5. Despliegue a entorno: pipelines manuales (no se disparan por push); RollingUpdate con maxSurge 1 y maxUnavailable 0; publicación en TestFlight, Google Play (canal interno) y AppGallery según la rama.
6. Verificación funcional: inicio de sesión, dashboard, mis productos y notificación de prueba.

### Criterios de aprobación
- Pruebas unitarias y de integración: cobertura mínima de 73 % en la app y 80 % en el gestor de notificaciones.
- Health check OK: GET /health y /service-health/check en estado healthy.
- Validación manual del negocio: acta de conformidad UAT firmada, con cero defectos críticos o altos abiertos.
- Sin alertas críticas en Crashlytics ni en los pods durante la estabilización.
- Decisión Go registrada por la Gerencia de TI del FNA.

## 13. Capacidad y Escalado

### Carga esperada
- Usuarios concurrentes: por confirmar con el FNA (cada usuario con la app abierta mantiene una conexión SSE; límite configurado de 1.000 conexiones).
- Volumen transaccional diario: por confirmar; retiros de AVC y cesantías radicados desde la app, con del orden de 12 consultas al ESB por retiro.
- Tamaño de archivos / volumen de documentos: formulario PDF por retiro; tamaño por confirmar.

### Estrategia de escalado
- Escalado horizontal por microservicio: fnaUXGateway 8 a 16 réplicas; fnaAuthUI 4 a 8; fnaLiveConnection 3 a 4; fnaNotificationManager 2 a 4.
- Autoescalado de infraestructura: HPA sobre el pool de aplicaciones compartido de 6 nodos de 4 vCPU y 16 GB.
- Ajuste de volumen de almacenamiento: Azure Blob Storage según el número de retiros; MongoDB según notificaciones y retiros.

## 14. Requisitos de Recuperación y Continuidad

### Objetivos
- RTO: por definir con el FNA.
- RPO: por definir con el FNA.

### Procedimiento
- Backup regular: por confirmar con AND, con respaldos verificados antes de cada despliegue.
- Restauración de entorno: redespliegue de la imagen anterior por BuildId; para la app, publicación de una versión corregida o retiro de la versión en el track de pruebas.
- Validación post-recuperación: GET /health en 200; /service-health/check en healthy; inicio de sesión; dashboard y mis productos; notificación de prueba.

## 15. Validación del Despliegue

### Checklist de aceptación
- [ ] El sistema inicia correctamente
- [ ] Los servicios responden a health checks
- [ ] La conexión a la base de datos está operativa
- [ ] Las integraciones externas responden
- [ ] Se verifican permisos y credenciales
- [ ] Se realizan pruebas funcionales básicas
- [ ] Se registran logs y métricas

## 16. Riesgos y Mitigaciones

| Riesgo     | Impacto   | Mitigación   |
|------------|-----------|--------------|
| Vencimiento de certificados y llaves de firma (Apple, Google, Huawei y Firebase) | Bloqueo de la publicación de versiones | Validar fechas de vencimiento documentadas antes del Go/No Go |
| Proveedor de identidad de producción no confirmado (Ory frente a corporativo) | Imposibilidad de iniciar sesión | Confirmar el proveedor con Seguridad del FNA antes de la auditoría |
| Redis Pub/Sub no persiste eventos | Eventos en tiempo real perdidos si no hay conexión activa | Respaldo en MongoDB y push en paralelo; confirmar que la pérdida es aceptable |
| Runtime node:16 sin soporte frente a Node 24 en la CI | Fallos de ejecución o de compilación en producción | Unificar la versión de Node y validarla antes del despliegue |
| Dependencia del bus del FNA y del core COBIS | Consultas de negocio sin respuesta | Monitoreo con /service-health/check y escalamiento al equipo responsable |
| Revisión de tiendas de Apple y Google fuera del control del equipo | Retraso en la publicación | Planificar con margen y usar despliegue escalonado en tiendas |
| Discrepancia de ambientes (talento360-dev-aks frente a fna-cluster-prod) | Despliegue en un clúster no previsto | Confirmar la topología de cada ambiente con AND antes de la ventana |
| Hallazgos de seguridad de baja criticidad en scripts de compilación | Riesgo futuro de inyección de comandos y fuga de información en logs | Sustituir execSync, eliminar print() con información interna y sanitizar logs |
| Crédito y afiliaciones con historias de usuario pendientes | Reducción del alcance de la migración | Documentar la excepción aprobada por el FNA |

## 17. Documentación Complementaria

- Plan de Migración Tecnológica Super App (GPDSCNFD3V1)
- Documentación de Código Super App (GPDSCNFD4V1), versión 1.1
- Dimensionamiento Superapp 5APPS (GPDSCNFD1V3), versión 01
- Anexo 4: Documento Maestro de Arquitectura y Diseño Técnico 5APPS, versión 03
- Anexo 3: APIs e Integraciones 5APPS, versión 1
- Informe de análisis de seguridad de la aplicación móvil FNA (22/09/2026)
- Guía de configuración: sección 12 de la Documentación de Código Super App
- Runbook de operación: sección 16 de la Documentación de Código Super App
- Checklist de seguridad: sección 8 de este documento y hallazgos del informe de seguridad
- Diagrama de infraestructura: diagrama de despliegue de la sección 6

---

## Resumen del Despliegue

La Super App FNA es una aplicación móvil para iOS, Android y Huawei que se despliega en el entorno de producción de AKS mediante tres servicios de backend (fnaUXGateway, fnaNotificationManager y fnaLiveConnection), Ory Hydra y Kratos para identidad, MongoDB, PostgreSQL, Redis y Azure Blob Storage. Se publica en las tiendas desde Azure DevOps con Fastlane, con despliegue escalonado. Para un despliegue seguro y funcional se requiere confirmar el proveedor de identidad, la versión de Node, los namespaces de producción, las fechas de vencimiento de certificados y llaves de firma, y los valores de RTO y RPO con el FNA.
