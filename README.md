<div align="center">
  <h1>Universidad Peruana de Ciencias Aplicadas</h1>
  <img src="assets/cover/upc-logo.png" alt="UPC Logo" width="150"/>

<h3>Ingeniería de Software</h3>
<h4>1ASI0730 - Aplicaciones Web</h4>
<h4>NRC: 8084</h4>
<br>

<h3>Informe del Trabajo Final (TB2)</h3>
<h4>Startup: Creatividad</h4>
<h4>Producto: Children Path</h4>
<br>

<h3>Relación de Integrantes</h3>
  <table>
    <tr>
      <th>Código</th>
      <th>Apellidos y Nombres</th>
    </tr>
    <tr>
      <td>U202417743</td>
      <td>Huaco Oliva, Luis Alonso</td>
    </tr>
    <tr>
      <td>U202422589</td>
      <td>Pareja Caceres, Diana</td>
    </tr>
    <tr>
      <td>U202213484</td>
      <td>Razuri Ucañan, Piero Alejandro</td>
    </tr>
    <tr>
      <td>U202315640</td>
      <td>Soto Palacios, Brandon Wilder</td>
    </tr>
  </table>

  <br>
  <h4>Profesor: Velasquez Nuñez, Ángel Augusto</h4>
  <h4>Noviembre 2026</h4>
</div>

---

## Project Report Collaboration Insights

**Repositorio del Reporte:** [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-report](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-report)

El desarrollo de este informe se ha gestionado utilizando la metodología **Docs-as-Code**, aplicando **GitFlow** y **Conventional Commits** a lo largo de las cuatro entregas del ciclo:

- **AV1:** Creación de la estructura del repositorio y redacción de los Capítulos I y II (Startup Profile, Lean UX, entrevistas y análisis de dominio).
- **TB1:** Desarrollo completo de los Capítulos III, IV y V (Sprints 1 y 2), incluyendo historias de usuario, arquitectura DDD, diagramas de base de datos y despliegue inicial de la Landing Page y Frontend.
- **AV2:** Implementación del Backend RESTful en ASP.NET Core (.NET 10) bajo Clean Architecture y DDD (Sprint 3), documentación interactiva OpenAPI/Scalar, entrevistas de validación con padres de familia y evaluación heurística UX.
- **TB2:** Consolidación integral de los 14 *Bounded Contexts* (Sprint 4), despliegue en producción en **Microsoft Azure** (Azure Container Apps con Docker y Azure Database for MySQL), sincronización con **Firebase Hosting** y **GitHub Pages**, auditoría heurística cruzada, métricas históricas de colaboración y conclusiones finales.

---

## Tabla de Contenidos

- [**Carátula**](/docs/00-cover.md)
- [**Registro de Versiones del Informe**](/docs/01-logs.md#report-version-log)
- [**Project Report Collaboration Insights**](#project-report-collaboration-insights)
- [**Contenido**](#tabla-de-contenidos)
- [**Student Outcome**](/docs/04-outcome.md#student-outcome)
- [**Capítulo I: Introducción**](/docs/05-chapter-1.md#chapter-i-introduction)
  - [1.1. Startup Profile](/docs/05-chapter-1.md#11-startup-profile)
    - [1.1.1. Descripción de la Startup](/docs/05-chapter-1.md#111-startup-description)
    - [1.1.2. Perfiles de integrantes del equipo](/docs/05-chapter-1.md#112-team-member-profiles)
  - [1.2. Solution Profile](/docs/05-chapter-1.md#12-solution-profile)
    - [1.2.1 Antecedentes y problemática](/docs/05-chapter-1.md#121-background-and-problem-statement)
    - [1.2.2 Lean UX Process](/docs/05-chapter-1.md#122-lean-ux-process)
  - [1.3. Segmentos objetivo](/docs/05-chapter-1.md#13-target-segments)
- [**Capítulo II: Requirements Elicitation & Analysis**](/docs/06-chapter-2.md#chapter-ii-requirements-elicitation--analysis)
  - [2.1. Competidores](/docs/06-chapter-2.md#21-competitors)
  - [2.2. Entrevistas](/docs/06-chapter-2.md#22-interviews)
  - [2.3. Needfinding](/docs/06-chapter-2.md#23-needfinding)
  - [2.4. Big Picture Event Storming](/docs/06-chapter-2.md#24-big-picture-event-storming)
  - [2.5. Ubiquitous Language](/docs/06-chapter-2.md#25-ubiquitous-language)
- [**Capítulo III: Requirements Specification**](/docs/07-chapter-3.md#chapter-iii-requirements-specification)
  - [3.1. User Stories](/docs/07-chapter-3.md#31-user-stories)
  - [3.2. Impact Mapping](/docs/07-chapter-3.md#32-impact-mapping)
  - [3.3. Product Backlog](/docs/07-chapter-3.md#33-product-backlog)
- [**Capítulo IV: Product Design**](/docs/08-chapter-4.md#chapter-iv-product-design)
  - [4.1. Style Guidelines](/docs/08-chapter-4.md#41-style-guidelines)
  - [4.2. Information Architecture](/docs/08-chapter-4.md#42-information-architecture)
  - [4.3. Landing Page UI Design](/docs/08-chapter-4.md#43-landing-page-ui-design)
  - [4.4. Web Applications UX/UI Design](/docs/08-chapter-4.md#44-web-applications-uxui-design)
  - [4.5. Web Applications Prototyping](/docs/08-chapter-4.md#45-web-applications-prototyping)
  - [4.6. Domain-Driven Software Architecture](/docs/08-chapter-4.md#46-domain-driven-software-architecture)
  - [4.7. Object-Oriented Design Software](/docs/08-chapter-4.md#47-object-oriented-design-software)
  - [4.8. Database Design](/docs/08-chapter-4.md#48-database-design)
- [**Capítulo V: Product Implementation, Validation & Deployment**](/docs/09-chapter-5.md#capítulo-v-implementación-validación-y-despliegue-del-producto)
  - [5.1. Configuration Management Software](/docs/09-chapter-5.md#51-gestión-de-la-configuración-del-software)
  - [5.2. Landing Page, Services & Applications Implementation](/docs/09-chapter-5.md#52-implementación-de-la-landing-page-servicios-y-aplicaciones)
    - [5.2.1. Sprint 1](/docs/09-chapter-5.md#521-sprint-1)
    - [5.2.2. Sprint 2](/docs/09-chapter-5.md#522-sprint-2)
    - [5.2.3. Sprint 3](/docs/09-chapter-5.md#523-sprint-3)
    - [5.2.4. Sprint 4](/docs/09-chapter-5.md#524-sprint-4)
  - [5.3. Validation Interviews](/docs/09-chapter-5.md#53-validation-interviews)
  - [5.4. About-the-Product Video](/docs/09-chapter-5.md#54-about-the-product-video)
- [**Conclusiones**](/docs/10-conclusions.md#conclusions)
  - [Conclusiones y recomendaciones](/docs/10-conclusions.md#conclusions-and-recommendations)
  - [Video About-the-Team](/docs/10-conclusions.md#video-about-the-team)
- [**Bibliografía**](/docs/11-bibliography.md#bibliography)
- [**Anexos**](/docs/12-annexes.md#annexes)

---

## Despliegues y Enlaces del Proyecto

| Producto / Recurso | Plataforma / Infraestructura | Enlace |
| :--- | :--- | :--- |
| **Landing Page** (`children-path-website`) | GitHub Pages | [https://upc-202620-1asi0730-8084-creatividad.github.io/children-path-website/](https://upc-202620-1asi0730-8084-creatividad.github.io/children-path-website/) |
| **Frontend Web Application** (`children-path-web-application`) | Firebase Hosting | [https://children-path-4d5c3.web.app/iam/sign-in?role=parent](https://children-path-4d5c3.web.app/iam/sign-in?role=parent) |
| **Backend RESTful API & Scalar Docs** (`children-path-backend`) | Microsoft Azure Container Apps (Docker / .NET 10) | [https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1](https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1) |
| **Base de Datos Relacional** (`my-children-path-basedata`) | Microsoft Azure Database for MySQL (v8.4) | `my-children-path-basedata.mysql.database.azure.com` |
| **Video About-the-Product** | YouTube | [https://www.youtube.com/watch?v=j_AJ4PF_nkI](https://www.youtube.com/watch?v=j_AJ4PF_nkI) |
| **Video About-the-Team** | Microsoft Stream | [Ver Video About-the-Team en Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315640_upc_edu_pe/IQClQkoHJIT3S64s73dxrU7dAV0t60DwLLBconzXwRJapmY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=1ahbeO) |

---

## Repositorios de la Organización (`Creatividad`)

| Repositorio | Descripción | Enlace |
| :--- | :--- | :--- |
| **children-path-report** | Documentación técnica e informe final (Docs-as-Code). | [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-report](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-report) |
| **children-path-website** | Portal público institucional (Landing Page bilingüe EN/ES). | [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-website](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-website) |
| **children-path-web-application** | Aplicación web SPA desarrollada en Vue 3, Vite y Pinia. | [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-web-application](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-web-application) |
| **children-path-backend** | Servicios RESTful en ASP.NET Core (.NET 10), EF Core, DDD y OpenAPI/Scalar. | [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend) |
