# Visión de la Wiki DevOps FNA y Arquitectura como Código

La Wiki DevOps es una capa de conocimiento institucional que expone el conocimiento de arquitectura y de sistemas, construida con base en el Sistema Documental de Arquitectura (SDA)[^1].

La Wiki DevOps se convierte en la vista navegable del SDA y del repositorio de arquitectura.

## Requisitos

* Plantilla Catálogos SDA (ya las tenemos)
* Plantilla Matrices SDA (ya las tenemos)
* Modelos ArchiMate (ya las tenemos)
* Azure Repos
* Azure DevOps
* Gobierno de Arquitectura (definición inicial, alinear con VP)

## Relación Wiki DevOps FNA con el SDA

La Wiki DevOps FNA complementa al SDA en tanto que provee un librería institucional que concentra el conocimiento arquitectónico de los proyectos TI del FNA y permite:

* Consultar arquitectura de los sistemas del FNA de forma sencilla.
* Mantener trazabilidad entre demanda, arquitectura, soluciones y operación.
* Integrar Archi, Azure Repos, Azure DevOps y el SDA (repositorio de arquitectura).
* Centralizar y servir como repositorio de conocimiento para arquitectura de soluciones, ingeniería, proveedores y arquitectura empresarial.

# Estructura Propuesta de la Wiki FNA

En concordancia con el SDA general, estos son los contenidos postulados para la Wiki FNA.

Esta propuesta se alinea con la estrategia de gobierno propuesta para Archi + Azure Repos y la gestión de arquitectura como código (AaC).

## Gobierno de Arquitectura

### Roles y Responsabilidades

Arquitecto Empresarial
Arquitecto de Negocio
Arquitecto de Soluciones
Líder Técnico
Gestión de Demanda
Fábricas de Software

Alineado con el modelo de gobierno definido para arquitectura e ingeniería.

## Arquitectura de Negocio

Procesos
Servicios
Actores
Value Streams

## Arquitectura de Aplicaciones

### Catálogo de Sistemas

Cada sistema tendrá una página propia dentro en la Wiki. La información proviene de la plantilla de sistemas.

Página por cada sistema:

Ejemplo:

Propietario
Descripción
Estado
Tipo despliegue
Integraciones
APIs
Repositorios
Diagramas

La información puede alimentarse desde el catálogo de sistemas definido por el SDA.

## Arquitectura de Datos

### Catálogo de Datos

Para cada entidad de información consumida o producida:

Definición
Dueño del dato
Sensibilidad
Sistema origen
Sistemas consumidores
5.2 Gobierno de Datos
Políticas
Clasificación
Calidad
Linaje

### Flujos de Datos

Representación visual derivada de:

matriz_flujos_datos

## Arquitectura Tecnológica

### Catálogo Tecnológico

Plataformas
Bases de datos
Middleware
Cloud
Redes

### Estándares Tecnológicos

Basado en la SIB:

- Approved, Proposed, Provisional, Phasing-Out, Retired.

## Arquitectura de Integración

### Mapa de Integraciones

Generado desde:

matriz_integraciones

### Catálogo de API

Por cada API:

- Descripción
- Consumidores
- Productores
- Contrato OpenAPI
- Versiones
- Estado

La iniciativa de API Manager y la estrategia de apificación encajan directamente en esta sección.

## Arquitectura de Soluciones

### Soluciones por iniciativa

Cada iniciativa tendría:

- Contexto
- Problema
- Alcance
- Arquitectura objetivo
- Diagramas
- ADR
- Repositorios

### Soluciones estratégicas

Ejemplos:

- API Manager
- Azure DevOps ALM - CI/CD
- Modernización ESB
- Sistema Documental Arq.

### Architecture Decision Records (ADR)

Registro de decisiones relevantes de cada transición.

Estructura
ADR-0001

Título

Uso de Azure Repos como repositorio oficial de arquitectura

Estado

Aprobado

Contexto

...

Decisión

...

Consecuencias

...

La estrategia Archi + Azure Repos y ADR ya está contemplada en la documentación de Azure.

## Transiciones Arquitectónicas

Basado en:

- Baseline
- Transition
- Target

Para cada iniciativa:

- Estado actual (as is)
- T1
- T2...
- Estado objetivo (to be)
- Riesgos
- PUnto de control / Criterios de transición (gates)

## Brechas y Roadmap

Basado en:

matriz_brechas_soluciones_gobierno

Por dominio

- Negocio
- Datos
- Aplicaciones
- Tecnología
- Gobierno

## Conocimiento Operacional

Documentación operativa como:

- Manuales
- Guías
- Procedimientos

## Proveedores y Compliance

Entregables SDA

- Catálogo de Datos
- Catálogo de Sistemas
- Catálogo de Tecnología
- Catálogo de Requerimientos
- Matrices SDA
- Checklist de conformidad
- Vistas de arquitectura
- Seguridad
- Integración
- Datos
- Gobierno

## Recomendación Tecnológica

La implementación elegida es:

```
Azure DevOps Wiki
│
├── Gobierno
├── Arquitectura Empresarial
├── Aplicaciones
├── Datos
├── Tecnología
├── Integraciones
├── Soluciones
├── ADR
├── Roadmap
├── Patrones
└── Operación
```

Complementado con:

* Archi para modelado.
* Azure Repos para versionamiento.
* Azure Wiki para conocimiento.
* Azure Boards para trazabilidad.
* Pull Requests para aprobación documental.

Esta propuesta se alinea con la estrategia de gobierno propuesta para Archi + Azure Repos y la gestión de arquitectura como código (AaC).

[^1]: Implementar el Sistema Documental de Arquitectura (SDA) desde un conjunto de plantillas CSV tal que genere una Wiki FNA orientada a arquitectura de solución e ingeniería, y que actúe como capa de conocimiento, navegación y gobierno. El SDA es el fundamento del repositorio de arquitectura FNA y está constituido por catálogos, matrices, modelos Archimate, gobierno, trazabilidad.
Adicionalmente, la documentación del SDA es articula con Azure Wikis como mecanismo colaborativo de documentación y búsqueda inicial de información y elementos de trabajo.
