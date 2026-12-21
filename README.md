
<div align="center">
   <img src="assets/Logo/logo-full.svg" alt="Methodia Logo" width="500">
  <p><strong>Plataforma para Protocolos Científicos Ejecutables, Validación Dimensional y Reproducibilidad</strong></p>

  ![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) ![TanStack Query 5](https://img.shields.io/badge/TanStack_Query-5-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![NestJS 11](https://img.shields.io/badge/NestJS-11-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL_18-Drizzle_ORM-316192?style=flat-square&logo=postgresql&logoColor=white) ![Valkey + BullMQ](https://img.shields.io/badge/Valkey-BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white) ![Python 3.12](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-Sci_Worker-009688?style=flat-square&logo=fastapi&logoColor=white)

  <p><em>Conecta el diseño del método con la captura en laboratorio: validación de unidades físicas, trabajo offline y resultados sellados con SHA-256.</em></p>

  <p><sub><strong>Estado:</strong> En desarrollo · <strong>Código:</strong> Repositorio privado · <strong>Tech Lead:</strong> Esteban Calo Rodríguez · <strong>Validación Científica:</strong> <a href="https://jcalo.es">Dra. Jessica Calo Rodríguez</a></sub></p>
</div>

---

## Flujo Operativo

<div align="center">

```mermaid
flowchart LR
    A["1. Definición<br/>(Web)"] --> B["2. Preparación y<br/>Validación Física"]
    B --> C["3. Captura en<br/>Laboratorio (Offline)"]
    C --> D["4. Sellado<br/>SHA-256"]
    D --> E["5. Análisis y<br/>Exportación"]

    classDef office stroke:#4f46e5,stroke-width:2px,fill:none
    classDef compute stroke:#0d9488,stroke-width:2px,fill:none
    classDef field stroke:#0284c7,stroke-width:2px,fill:none
    classDef seal stroke:#16a34a,stroke-width:2px,fill:none

    class A office
    class B,E compute
    class C field
    class D seal
```

</div>

---

## Capacidades por Módulo

| Módulo | Alcance | Resultado |
| :--- | :--- | :--- |
| **Gestión y Espacios** | Organización del trabajo, acceso por roles y control de versiones | Entorno colaborativo con trazabilidad |
| **Validación Dimensional** | Unidades físicas tipadas y cálculo parametrizado en entorno aislado | Detección temprana de incoherencias |
| **Ejecución Offline (PWA)** | Captura guiada en laboratorio con almacenamiento local | Continuidad operativa sin conexión |
| **Integridad de Datos** | Registro auditado y sellado criptográfico al cierre de cada ejecución | Datos verificables con `SHA-256` |
| **Análisis y Salida Editorial** | Diagnóstico estadístico guiado y gráficos vectoriales | Exportación reproducible |

---

## Arquitectura del Sistema

> El código fuente, los contratos internos y la documentación de diseño residen en un repositorio privado. El siguiente diagrama resume la separación de responsabilidades y el flujo de datos.

<div align="center">

```mermaid
flowchart TD
    subgraph Cliente ["Cliente Web / PWA"]
        WEB["React 19 + TypeScript<br/>(Vite 6 + Tailwind CSS 4)"]
        LOCAL["IndexedDB (Dexie)<br/>Trabajo offline"]
        WEB <--> LOCAL
    end

    subgraph Backend ["Core API & Procesamiento"]
        API["API REST (NestJS 11 + Zod)"]
        SHARED["Paquete compartido<br/>Tipos y esquemas"]
        QUEUE["Cola Asíncrona (Valkey + BullMQ)"]
    end

    subgraph Cientifico ["Cómputo Científico Aislado"]
        WORKER["Worker Python 3.12+ (FastAPI)<br/>Pint · NumPy · SciPy · Matplotlib"]
    end

    subgraph Datos ["Persistencia y Almacenamiento"]
        DB["PostgreSQL 18 + Drizzle ORM"]
        S3["Almacenamiento S3<br/>Artefactos y figuras"]
    end

    WEB -->|HTTPS / JSON| API
    SHARED -.-> WEB
    SHARED -.-> API
    API --> DB
    API --> QUEUE
    API --> S3
    API -->|HTTP interno| WORKER

    classDef field stroke:#0284c7,stroke-width:2px,fill:none
    classDef office stroke:#4f46e5,stroke-width:2px,fill:none
    classDef backend stroke:#0d9488,stroke-width:2px,fill:none
    classDef data stroke:#d97706,stroke-width:2px,fill:none

    class LOCAL field
    class WEB office
    class API,SHARED,QUEUE,WORKER backend
    class DB,S3 data
```

</div>

---

## Decisiones Técnicas

* **Monorepo tipado (`pnpm workspaces`):** Contratos y esquemas compartidos con `TypeScript` estricto y `Zod` entre cliente y servidor.
* **Motor científico aislado:** El cálculo numérico, el álgebra de unidades (`Pint`) y la estadística (`NumPy`, `SciPy`, `Matplotlib`) se ejecutan en un servicio `Python 3.12+` con `FastAPI` y `Pydantic v2`, desacoplado de la API Node.js.
* **Evaluación matemática segura:** Las expresiones parametrizables se validan mediante análisis sintáctico restringido y control dimensional, sin ejecución de código arbitrario.
* **Operativa Offline-First:** La interfaz PWA persiste el trabajo en `IndexedDB` (`Dexie`) para sostener la captura en laboratorio sin conectividad.
* **Integridad y procesamiento asíncrono:** Sellado criptográfico `SHA-256`, tareas pesadas desacopladas mediante `Valkey` + `BullMQ` y almacenamiento de artefactos compatible con `S3`.
* **Seguridad de credenciales:** Hashing de contraseñas con `Argon2` y configuración sensible aislada mediante variables de entorno.

---

## Alcance

* **Repositorio escaparate:** Este documento resume el enfoque de producto y la arquitectura técnica como referencia de portafolio y currículum.
* **Calidad y verificación:** Tipado estricto y pruebas automatizadas en TypeScript (`node:test`) y Python (`pytest`, `mypy` strict, `ruff`), con entorno de servicios reproducible vía Docker Compose.

---

## Validación Científica

* **Dra. Jessica Calo Rodríguez** — *Doctora en Biología · Investigadora posdoctoral*  
  Acuicultura · Fisiología de peces · Biología nutricional  
  Responsable de la validación científica de los flujos operativos y protocolos de la plataforma.

  [![Web](https://img.shields.io/badge/Web-jcalo.es-0d9488?style=flat-square)](https://jcalo.es) [![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8469--4999-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-8469-4999) [![Scopus](https://img.shields.io/badge/Scopus-57221766276-E9711C?style=flat-square&logo=scopus&logoColor=white)](https://www.scopus.com/authid/detail.uri?authorId=57221766276) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Jessica_Calo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jessica-calo-064aab177)
