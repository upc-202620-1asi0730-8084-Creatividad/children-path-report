# **Capítulo V: Implementación, Validación y Despliegue del Producto**

## **5.1. Gestión de la Configuración del Software**

Esta sección describe las herramientas, configuraciones y convenciones adoptadas por el equipo para garantizar la consistencia, calidad y trazabilidad a lo largo del ciclo de vida del producto **Children Path**.

La implementación de prácticas de gestión de la configuración permitió una colaboración efectiva, un control de versiones adecuado y un proceso de desarrollo estructurado, asegurando que todos los componentes de la solución estuvieran alineados y fueran mantenibles.

### **5.1.1. Configuración del Entorno de Desarrollo de Software**

Para apoyar el desarrollo del proyecto, el equipo utilizó un conjunto de herramientas que cubren todas las etapas del ciclo de vida del software:

- **GitHub:** utilizado como plataforma principal para el control de versiones y la colaboración del equipo.
- **Visual Studio Code:** entorno de desarrollo principal para la landing page.
- **Figma:** utilizado para el diseño UI/UX y la creación de prototipos.
- **Structurizer:** utilizado para el modelado C4.
- **Miro:** utilizado para la creación de diagramas de flujo y mapas conceptuales.
- **UXXPRESSIA** utilizado para la creación de mapas de experiencia del usuario y customer journey maps.

Estas herramientas permitieron una integración eficiente entre los procesos de diseño, desarrollo, pruebas y validación.

### **5.1.2. Gestión del Código Fuente**

El proyecto utiliza **GitHub** como sistema de control de versiones. Se crearon repositorios separados para cada componente principal de la solución:

- **children-path-landing-page:** Repositorio dedicado al sitio de presentación estática (Landing Page).

    [Link del repositorio children-path-landing-page](https://github.com/upc-202610-1asi0730-8084-Creatividad/children-path-landing-page)

 - **children-path-frontend** Espacio reservado para el código del cliente web (Frontend) construido en Vue.js.

    [Link del repositorio children-path-frontend](https://github.com/upc-202610-1asi0730-8084-Creatividad/children-path-frontend)

 - **children-path-report:** Repositorio de soporte utilizado para la gestión de la documentación técnica y los informes del proyecto.
  
    [Link del repositorio children-path-report](https://github.com/upc-202610-1asi0730-8084-Creatividad/children-path-report)

   - **children-path-backend:** Repositorio dedicado a los servicios RESTful desarrollados en ASP.NET Core (.NET 10) y Entity Framework Core.

    [Link del repositorio children-path-backend](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend)

El equipo adoptó el modelo de ramificación **GitFlow** para gestionar el desarrollo de manera eficiente:

- **main:** contiene la versión estable de producción.
- **develop:** integra el trabajo de desarrollo en curso.
- **feature/*:** ramas para nuevas funcionalidades.

Convenciones de nomenclatura:

- `feature/add-section-1-1`
- `feature/add-chapter-3`
- `release/v0.1.0`
- `fix/remodalate-impact-mapping`
- `hotfix/cover-fix`

Además, el equipo aplicó **Versionado Semántico (SemVer)**:

- `v1.0.0` → versión estable inicial
- `v0.1.0` → nuevas funcionalidades agregadas
- `v0.1.1` → corrección de errores

Los mensajes de commit siguen el estándar **Conventional Commits**. Este enfoque garantiza un historial de desarrollo claro y trazable.

### **5.1.3. Guía de Estilo y Convenciones de Código Fuente**

Para garantizar la calidad y mantenibilidad del código, el equipo adoptó convenciones estándar de codificación:

- Todos los elementos del código (variables, funciones, clases) se escriben en inglés.
- **camelCase** para variables y funciones.
- Estructura de código modular para una mejor organización.

**Convenciones aplicadas por lenguaje:**

**HTML**

Siguiendo la "HTML Style Guide and Coding Conventions" de W3Schools y la "Google HTML/CSS Style Guide", se mantiene una arquitectura semántica y accesible. El código se escribe íntegramente en minúsculas, con una indentación de dos espacios y comentarios descriptivos para separar bloques funcionales.

**Estructura y etiquetas principales empleadas:**

- **Base:** `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` para la jerarquía global.
- **Metadatos:** `<meta>`, `<title>`, `<link>` para la configuración y vinculación de estilos.
- **Semántica:** `<nav>`, `<section>`, `<header>`, `<footer>`, `<main>` para la organización del contenido principal.
- **Contenido:** `<h1>`, `<h2>`, `<p>`, `<img>`, `<a>` para la visualización de métricas y enlaces.
- **Interacción:** `<form>`, `<input>`, `<label>`, `<button>` para el registro de datos en formularios interactivos.

**CSS**

El archivo styles.css se estructuró bajo la "Google HTML/CSS Style Guide", aplicando una organización modular mediante comentarios (ej. /* NAVIGATION */, /* HERO CAROUSEL */). Se emplea kebab-case para clases y una indentación uniforme.

**Propiedades y convenciones aplicadas:**

- **Diseño y Layout:** `display: flex`, `grid-template-columns`, `position`, `z-index` para una interfaz responsiva.
- **Dimensiones:** `width`, `height`, `max-width`, `min-height`.
- **Espaciado:** `padding`, `margin`, `gap`.
- **Tipografía:** `font-family`, `font-size`, `font-weight`, `line-height`, `color`.
- **Decoración:** `background-color`, `border-radius`, `box-shadow`, `border`.
- **Interactividad:** `transition`, `transform`, `:hover` para mejorar la experiencia de usuario.

**JavaScript**

La lógica de cliente se fundamenta en las "MDN JavaScript guidelines" y la "W3C JavaScript Style Guide", priorizando un código modular, seguro y de alto rendimiento. Se emplea tanto en el desarrollo del Landing Page para la interactividad del sitio estático, como en la Web Application como base del framework Vue.js. Se aplica la convención camelCase para la nomenclatura de variables y funciones, y se utilizan comentarios descriptivos en inglés para documentar la finalidad de cada bloque funcional.

**C# (Backend ASP.NET Core)**

Siguiendo las *C# Coding Conventions* y las *Microsoft ASP.NET Core Coding Guidelines*, se utiliza `PascalCase` para clases, interfaces (prefijadas con `I`), métodos y propiedades públicas, y `camelCase` con guion bajo (`_camelCase`) para campos privados inyectados. Los endpoints RESTful siguen rutas en `kebab-case` bajo `/api/v1/` y aplican el patrón *Result* y separación por capas DDD (*Domain*, *Application*, *Infrastructure*, *Interfaces*).

**Estructura y elementos técnicos aplicados:**

- **Selección del DOM:** Uso de métodos estandarizados como `document.getElementById()` y `document.querySelector()` para la captura de elementos de la interfaz.
- **Gestión de Eventos:** Implementación de `addEventListener()` para controlar acciones como click (botones de registro), submit (formularios de métricas) y el evento `DOMContentLoaded` para asegurar la carga del script.
- **Validaciones de Datos:** Aplicación de expresiones regulares para verificar la integridad de correos electrónicos, teléfonos y formatos de entrada.
- **Interacción Dinámica:** Manipulación de clases mediante `classList` para menús interactivos, modales de confirmación y feedback visual en formularios.
- **Control Lógico:** Empleo de condicionales `(if/else)`, bucles de iteración `(forEach)` y temporizadores `(setInterval())` para la actualización de datos en tiempo real.

Las Historias de Usuario y los Criterios de Aceptación se redactaron utilizando un formato estructurado basado en **Gherkin** para mejorar la claridad y legibilidad.

### **5.1.4. Configuración de Despliegue del Software**

El proceso de despliegue para cada componente del sistema se define de la siguiente manera:

**Landing Page**
- Abrir el archivo HTML principal o desplegarlo en un servicio de hosting.
- Validar la capacidad responsive en diferentes dispositivos.

Esta configuración permite que cualquier miembro del equipo ejecute y despliegue el sistema de forma consistente.

## **5.2. Implementación de la Landing Page, Servicios y Aplicaciones**

### **5.2.1. Sprint 1**

#### **5.2.1.1. Sprint Planning 1**

Durante el Sprint 1, el equipo planificó, diseñó, implementó y desplegó el sitio web estático público (Landing Page) de **Children Path**. El objetivo primordial consistió en materializar la presencia digital de la plataforma mediante un portal web responsive y estructurado que comunicara la propuesta de valor, los beneficios diferenciados por actor clave, los módulos de seguridad vehicular, testimonios de validación social y canales interactivos de contacto directo.

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | Implementación, maquetación responsive y despliegue continuo de la Landing Page |
| **Date** | 2026-09-06 |
| **Time** | 07:00 PM |
| **Location** | Reunión virtual vía Google Meet |
| **Prepared By** | Huaco Oliva, Luis Alonso |
| **Attendees (to planning meeting)** | Huaco Oliva, Luis Alonso / Pareja Cáceres, Diana / Soto, Brandon / Rázuri, Piero |
| **Sprint n – 1 Review Summary** | No aplica. Sprint inicial del ciclo del producto. |
| **Sprint n – 1 Retrospective Summary** | No aplica. Sprint inicial del ciclo del producto. |
**Sprint Goal & User Stories**

| Sprint Goal | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint 1 Goal** | Our focus is on dar a conocer Children Path a través de un portal web público que comunique la propuesta de valor, los beneficios diferenciados por tipo de usuario (familias, conductores y colegios) y las medidas de seguridad del servicio, acompañado de una primera versión navegable de la aplicación web que permita explorar la experiencia del producto. We believe it delivers a las familias, conductores y administradores de transporte escolar una comprensión rápida y confiable del servicio, aumentando su interés por solicitar una demostración o contactar al equipo. This will be confirmed when un visitante nuevo, desde cualquier dispositivo, pueda recorrer el portal, identificar el beneficio que corresponde a su rol y completar una solicitud de demostración o de contacto; y cuando un usuario pueda navegar la primera versión de la aplicación web y reconocer los módulos principales del producto sin asistencia |
| **Sprint 1 Velocity** | 14 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Sum of Story Points** | 14 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

#### **5.2.1.2. Aspect Leaders and Collaborators**

Durante este Sprint, el equipo trabajó en el diseño de la Landing Page, la estructura UX y la creación de contenido.

| Team Member | GitHub Username | UI/UX Wireframing & Design | HTML/CSS Component Layout | JavaScript Interactivity (FAQ & CTA) | Deployment & Cross-Browser QA |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Huaco, Luis | perghormaru-pixel | L | C | L | C |
| Pareja, Diana | DianaParejaCaceres | C | L | C | L |
| Soto, Brandon | Brandon1677 | C | C | L | C |
| Rázuri, Piero | piero-razuri | L | C | C | C |

**Leyenda:** L = Leader (Líder) | C = Collaborator (Colaborador)

#### **5.2.1.3. Sprint Backlog 1**

El Sprint Backlog se enfocó en definir la estructura y el diseño inicial de la Landing Page.

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" style="text-align:center">User Story</th>
      <th colspan="6" style="text-align:center">Work-Item / Task</th>
    </tr>
    <tr>
      <th style="width: 8%; text-align:center">Story Id</th>
      <th style="width: 20%; text-align:center">Story Title</th>
      <th style="width: 9%; text-align:center">Task Id</th>
      <th style="width: 20%; text-align:center">Task Title</th>
      <th style="width: 25%; text-align:center">Task Description</th>
      <th style="width: 6%; text-align:center">Estimation (Hours)</th>
      <th style="width: 12%; text-align:center">Assigned To</th>
      <th style="width: 8%; text-align:center">Status</th>
    </tr>
  </thead>
  <tbody>
    <!-- US59 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US59</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar Hero section, métricas y pitch principal</td>
      <td align="center">TS1-01</td>
      <td>Diseño UI y Maquetación de Navbar, Hero y Métricas</td>
      <td>Diseñar y codificar el encabezado institucional, banner con simulación de ruta en vivo y la barra de métricas (Trust in every journey).</td>
      <td align="center">7</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-02</td>
      <td>Implementación de Botones CTA y Redirección Login</td>
      <td>Configurar botones "Request a demo", "View plans" y enlace de acceso a la aplicación web en JavaScript.</td>
      <td align="center">5</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <!-- US60 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US60</td>
      <td rowspan="2" style="vertical-align:middle">Explorar beneficios segmentados por rol de usuario</td>
      <td align="center">TS1-03</td>
      <td>Maquetación de Tarjetas de Beneficios por Stakeholder</td>
      <td>Estructurar la cuadrícula CSS para las tres tarjetas diferenciadas: Families, Drivers y Companies & Schools con listas de verificación.</td>
      <td align="center">6</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-04</td>
      <td>Adaptabilidad Responsive de Beneficios (Mobile/Tablet)</td>
      <td>Configurar Media Queries para colapsar las tres columnas en layout apilado fluido en resoluciones de 360px a 768px.</td>
      <td align="center">5</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <!-- US61 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US61</td>
      <td rowspan="2" style="vertical-align:middle">Consultar módulos de funcionamiento y seguridad de la plataforma</td>
      <td align="center">TS1-05</td>
      <td>Maquetación de la Sección "How ChildrenPath Works"</td>
      <td>Codificar el contenedor de 6 tarjetas: Alerts, Digital Assistance, Safe Routes, Fleet Monitoring, Integration y Privacy.</td>
      <td align="center">6</td>
      <td>Piero Rázuri</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-06</td>
      <td>Optimización de Iconografía SVG y Tipografía</td>
      <td>Estandarizar iconos vectoriales, paleta de colores corporativos y pesos de fuente para garantizar contraste accesible.</td>
      <td align="center">4</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <!-- US62 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US62</td>
      <td rowspan="2" style="vertical-align:middle">Consultar planes de suscripción y tarifas comerciales</td>
      <td align="center">TS1-07</td>
      <td>Maquetación de la Tarjeta Comparativa de Planes</td>
      <td>Codificar las tarjetas de precios para Independent Driver, Company y School destacando el plan institucional.</td>
      <td align="center">6</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-08</td>
      <td>Configuración de Enlaces y Smooth Scrolling a Contacto</td>
      <td>Vincular botones de contratación y solicitud de demo hacia el formulario de contacto mediante desplazamiento suave.</td>
      <td align="center">4</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
    <!-- US63 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US63</td>
      <td rowspan="2" style="vertical-align:middle">Revisar testimonios reales y preguntas frecuentes (FAQ)</td>
      <td align="center">TS1-09</td>
      <td>Maquetación de Testimonios (Social Proof)</td>
      <td>Crear tarjetas con citas y perfiles de apoderados, conductores y directivos de centros educativos en Lima.</td>
      <td align="center">5</td>
      <td>Piero Rázuri</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-10</td>
      <td>Lógica de Acordeón Interactivo para FAQ en JS</td>
      <td>Programar interactividad de apertura y cierre animado de preguntas frecuentes sobre cobertura, flotas y soporte.</td>
      <td align="center">6</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <!-- US64 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US64</td>
      <td rowspan="2" style="vertical-align:middle">Solicitar demostración comercial y acceder a canales de contacto</td>
      <td align="center">TS1-11</td>
      <td>Maquetación de Bloque de Contacto y Canales Directos</td>
      <td>Codificar tarjeta de contacto con teléfono, correo hola@childrenpath.com, WhatsApp oficial y horario de atención.</td>
      <td align="center">5</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS1-12</td>
      <td>Implementación de Footer, Redes y Despliegue en GitHub Pages</td>
      <td>Estructurar pie de página con enlaces legales, redes sociales y configurar pipeline de publicación en GitHub Pages.</td>
      <td align="center">5</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
  </tbody>
</table>

#### **5.2.1.4. Development Evidence for Sprint Review**

Durante este Sprint, el equipo completó el diseño conceptual de la Landing Page.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| children-path-landing-page | `main` | `3cc3693` | Merge pull request #6 from upc-2.../develop | Synced accessibility styles and responsive improvements into production branch. | 2026-10-05 |
| children-path-landing-page | `develop` | `c84b74b` | Merge pull request #5 from .../feature/accessibility-styling | Integrated WCAG accessibility layers and typographic optimizations into develop. | 2026-10-05 |
| children-path-landing-page | `feature/accessibility-styling` | `6e06ef3` | style: enhance accessibility focus states and typographic rendering | Added WCAG focus-visible indicators, cross-browser font smoothing, and prefers-reduced-motion media query in styles.css. | 2026-10-05 |
| children-path-landing-page | `main` | `d17ed10` | Merge pull request #4 from upc-2.../develop | Merged brand logo style corrections and asset link updates into main. | 2026-10-05 |
| children-path-landing-page | `develop` | `1c024bd` | Feat: add new brand logo and style | Consolidated core branding updates, visual style guides, and typography definitions across views. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `3eb7039` | Fix: brand logo problems fixed | Resolved SVG logo path references and dimensions across all HTML view templates. | 2026-10-05 |
| children-path-landing-page | `main` | `02fb93f` | Merge pull request #3 from upc-2.../develop | Merged auth redirection script and About section content fixes. | 2026-10-05 |
| children-path-landing-page | `feature/auth-redirect` | `f23619e` | Feat: add the redirect link of login | Added JavaScript event listeners linking header CTA buttons to the web application sign-in entry point. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `986be3a` | Fix: Changes on about us section | Updated mission, vision, and team card descriptions in about.html. | 2026-10-05 |
| children-path-landing-page | `main` | `db7be07` | Merge pull request #2 from upc-2.../develop | Merged asset integration and internationalization dictionary updates. | 2026-10-05 |
| children-path-landing-page | `develop` | `8d1befd` | Feat: add landing page imagery assets | Imported optimized vector icons and graphic banners for stakeholder and hero sections. | 2026-10-05 |
| children-path-landing-page | `feature/i18n` | `fe4cf99` | Feat: Update i18n.js | Configured internationalization language dictionary and dynamic string binding logic. | 2026-10-05 |
| children-path-landing-page | `feature/styles` | `22a2f66` | Feat: Update styles.css content | Configured base typography, color variables, layout grids, and card styling. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `5cbfa23` | Feat: add terms.html file content | Implemented markup and legal policy containers in terms.html. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `cacc083` | Feat: add contact.html file content | Maquetted contact form container and commercial communication channels in contact.html. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `64bde1f` | Feat: add about.html file content | Added structured sections for company vision, benefits, and team cards in about.html. | 2026-10-05 |
| children-path-landing-page | `feature/views-markup` | `65bb15e` | Feat: add index.html file content | Structured primary layout, hero section, stakeholder benefits, and pricing cards in index.html. | 2026-10-05 |
| children-path-landing-page | `feature/scripts` | `3577fd3` | Feat: add main interactive JS for UI behaviors | Programmed FAQ collapsible accordion and smooth scrolling behavior for action buttons. | 2026-10-05 |
| children-path-landing-page | `develop` | `923fcab` | Chore: Initial commits | Initialized Git repository structure and root directories. | 2026-10-05 |

#### **5.2.1.5. Execution Evidence for Sprint Review**

Durante este Sprint, el equipo validó la estructura y claridad de la Landing Page.

| dence Type | Description |
| --------------- | -------------------------------------------------------------------------------------------------- |
| Wireframes | Diseño de baja fidelidad que muestra el layout |
| UX validation | Flujo lógico entre secciones |
| Internal rew | Retroalimentación de los miembros del equipo |


##### Vistas y Secciones Implementadas:

* **Figura 5.1:** *Hero Section, Simulación de Ruta y Métricas de Confianza (`index.html`).*  
  Encabezado principal con propuesta de valor, navegación institucional, llamado a la acción para solicitud de demostración y widget interactivo de monitoreo de ruta en vivo.  
  ![Hero Section Children Path](../assets/chapter-5/Hero-Section.png)

* **Figura 5.2:** *Beneficios Segmentados para Stakeholders y Módulos de Operación ("How ChildrenPath Works").*  
  Cuadrícula con listas de verificación para Familias, Conductores y y Colegios, complementada con los módulos de alertas inmediatas, asistencia digital y trazabilidad segura.  
  ![Beneficios por Stakeholder](../assets/chapter-5/Beneficios-Segmentados.png)

* **Figura 5.3:** *Planes de Suscripción Comerciales y Preguntas Frecuentes (FAQ).*  
  Estructura tarifaria comercial diferenciada para Independent Driver, Company y School, junto con el acordeón interactivo de dudas frecuentes implementado en JavaScript.  
  ![Planes y FAQ Children Path](../assets/chapter-5/Planes-Suscripcion.png)

* **Figura 5.4:** *Canales de Contacto Directo ("Contact Us") y Pie de Página Institucional.*  
  Tarjeta de contacto con teléfono corporativo, correo de soporte, canal oficial de WhatsApp y pie de página con navegación legal y enlaces institucionales.  
  ![Contacto y Footer Children Path](../assets/chapter-5/Canales-Contacto.png)

#### **5.2.1.6. Services Documentation Evidence for Sprint Review**

| Status |
| ------------------------------------------------------------------------ |
| No aplica. No se implementaron servicios RESTful durante este Sprint. |

#### **5.2.1.7. Software Deployment Evidence for Sprint Review**

A continuación, se detalla la evidencia del despliegue en producción del sitio web público de captación:

| Plataforma de Despliegue | Entorno | URL Pública del Despliegue | Evidencia de Operación |
| :--- | :---: | :--- | :--- |
| GitHub Pages | Producción | [https://upc-202610-1asi0730-8084-creatividad.github.io/children-path-landing-page/](https://upc-202610-1asi0730-8084-creatividad.github.io/children-path-landing-page/) | Sitio web estático desplegado de forma automatizada mediante pipeline de GitHub Actions, con certificado SSL/TLS activo y disponibilidad pública continua. |

#### **5.2.1.8. Team Collaboration Insights during Sprint**

| Insight |
| ----------------------------------------------------------------------- |
| El equipo alineó exitosamente la investigación con las decisiones de diseño. |
| Herramientas colaborativas como Figma mejoraron la visibilidad del flujo de trabajo. |
| La definición temprana de la propuesta de valor redujo retrabajos futuros. |
| La distribución de tareas entre los miembros mejoró la eficiencia y la responsabilidad. |


### **5.2.2. Sprint 2**

#### **5.2.2.1. Sprint Planning 2**

Durante el Sprint 2, el equipo planificó, diseñó e implementó la primera versión de la aplicación web frontend (**Frontend Web Application**) de **Children Path** en el repositorio `children-path-frontend`. Siguiendo el enfoque pedagógico y técnico del curso, el desarrollo se concentró estrictamente en la capa de presentación (Frontend UI) mediante una arquitectura modular en **Vue 3 y Vite**, prescindiendo de lógica de negocio transaccional compleja de backend. 

El alcance del incremento comprende el diseño de interfaces de usuario interactivas, formularios reactivos de captura de datos, vistas de catálogos tabulares y operaciones fundamentales de lectura, registro, actualización y eliminación (**CRUD**) conectadas a un servicio de datos simulado (Fake API con `json-server`). Los módulos implementados corresponden a los Bounded Contexts centrales de la operación: gestión de estudiantes, control de abordaje en paradas, administración de unidades vehiculares y conductores, visualización de secuencias de ruta y registro estructurado de incidencias.

| Sprint # | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | Implementación de la interfaz de usuario del Frontend Web Application (Vue 3/Vite), vistas CRUD de entidades operativas y consumo de Fake API |
| **Date** | 2026-09-21 |
| **Time** | 07:30 PM |
| **Location** | Reunión virtual vía Google Meet |
| **Prepared By** | Huaco Oliva, Luis Alonso |
| **Attendees (to planning meeting)** | Huaco Oliva, Luis Alonso / Pareja Cáceres, Diana / Soto, Brandon / Rázuri, Piero |
| **Sprint n – 1 Review Summary** | Despliegue en producción de la Landing Page en GitHub Pages cumpliendo las historias US59 a US64, optimizando accesibilidad WCAG y maquetación responsive. |
| **Sprint n – 1 Retrospective Summary** | Se acordó utilizar una arquitectura modular por Bounded Contexts dentro del directorio `src/` del proyecto en Vue 3 para permitir que cada integrante desarrolle sus componentes y formularios sin generar conflictos de merge. |

**Sprint Goal & User Stories**

| Campo | Detalle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :--- |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint 2 Goal** | Our focus is on ofrecer a los operadores de transporte escolar una aplicación web funcional y desplegada donde puedan gestionar su operación diaria (estudiantes, abordajes, flota, rutas e incidencias) sobre datos simulados, y consolidar el portal público con mejoras de accesibilidad, contenido y experiencia de navegación. We believe it delivers una experiencia operativa intuitiva y de baja curva de aprendizaje a conductores y administradores de flota, permitiéndoles completar sus tareas diarias desde cualquier navegador sin depender de infraestructura de servidor ni de asistencia técnica.  This will be confirmed when un operador pueda completar de extremo a extremo el flujo operativo principal —registrar un estudiante, marcar abordaje o ausencia, consultar el detalle de un vehículo y registrar una incidencia— en la aplicación desplegada, con retroalimentación visual inmediata y adaptación correcta a móvil y escritorio. |
| **Sprint 2 Velocity** | 16 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sum of Story Points** | 16 Story Points (US12: 2 SP, US13: 2 SP, US14: 2 SP, US15: 2 SP, US19: 2 SP, US24: 2 SP, US26: 2 SP, US36: 2 SP)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

#### **5.2.2.2. Aspect Leaders and Collaborators**

El equipo distribuyó las responsabilidades técnicas del desarrollo frontend asegurando la cobertura de los módulos core y la homogeneidad en los componentes de interfaz:

| Team Member | GitHub Username | Bounded Contexts Core a Cargo | UI Component Architecture & Routing | Reactive Forms & Validation | Data Table & Mock API Services |
| :--- | :--- | :--- | :---: | :---: | :---: |
| Huaco, Luis | perghormaru-pixel | `dashboard`, `routes` | L | C | L |
| Pareja, Diana | DianaParejaCaceres | `attendance`, `assignments` | C | L | C |
| Soto, Brandon | Brandon1677 | `students`, `trips` | L | C | C |
| Rázuri, Piero | piero-razuri | `drivers`, `fleet`, `incidents` | C | L | L |

*Leyenda: L = Leader (Líder) | C = Collaborator (Colaborador)*

#### **5.2.2.3. Sprint Backlog 2**

El Sprint Backlog desagrega las 8 Historias de Usuario seleccionadas del Product Backlog en tareas de ingeniería (*Engineering Tasks*) de frontend individuales, estimadas en el rango reglamentario de 4 a 8 horas cada una:

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" style="text-align:center">User Story</th>
      <th colspan="6" style="text-align:center">Work-Item / Task</th>
    </tr>
    <tr>
      <th style="width: 8%; text-align:center">Story Id</th>
      <th style="width: 20%; text-align:center">Story Title</th>
      <th style="width: 9%; text-align:center">Task Id</th>
      <th style="width: 20%; text-align:center">Task Title</th>
      <th style="width: 25%; text-align:center">Task Description</th>
      <th style="width: 6%; text-align:center">Estimation (Hours)</th>
      <th style="width: 12%; text-align:center">Assigned To</th>
      <th style="width: 8%; text-align:center">Status</th>
    </tr>
  </thead>
  <tbody>
    <!-- US14: Diana Pareja (Attendance) -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US14</td>
      <td rowspan="2" style="vertical-align:middle">Registrar abordaje</td>
      <td align="center">TS2-01</td>
      <td>Componente Interactivo de Lista de Abordaje</td>
      <td>Diseñar y programar componente Vue 3 con switches y botones de un solo toque para registrar el abordaje de estudiantes por parada.</td>
      <td align="center">6</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS2-02</td>
      <td>Integración de Servicio Mock para Estados de Asistencia</td>
      <td>Configurar llamadas HTTP asíncronas hacia json-server para actualizar la propiedad de abordaje y reflejar la hora en la interfaz.</td>
      <td align="center">5</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <!-- US15: Diana Pareja (Attendance & Assignments) -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US15</td>
      <td rowspan="2" style="vertical-align:middle">Registrar ausencia</td>
      <td align="center">TS2-03</td>
      <td>Modal Reactivo de Registro de Ausencia</td>
      <td>Implementar diálogo modal con selector de tipo de falta (justificada/injustificada) y campo de motivo para actualizar la vista.</td>
      <td align="center">5</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS2-04</td>
      <td>Tabla de Resumen de Asistencia por Unidad Escolar</td>
      <td>Maquetar vista tabular de consulta de alumnos abordados versus ausentes con filtros por fecha y unidad de movilidad.</td>
      <td align="center">6</td>
      <td>Diana Pareja</td>
      <td align="center">Done</td>
    </tr>
    <!-- US12: Brandon Soto (Students) -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US12</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar lista de estudiantes por ruta</td>
      <td align="center">TS2-05</td>
      <td>Vista de Catálogo CRUD de Estudiantes (Students Context)</td>
      <td>Crear componente de tabla reactiva para listar alumnos matriculados, mostrando nombre, apoderado, grado y dirección de recojo.</td>
      <td align="center">6</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS2-06</td>
      <td>Formulario de Registro y Edición de Estudiante</td>
      <td>Codificar formulario con validaciones en cliente para agregar nuevo alumno y actualizar datos de contacto del tutor.</td>
      <td align="center">5</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <!-- US13: Brandon Soto (Students & Trips) -->
    <tr>
      <td rowspan="1" align="center" style="font-weight:bold; vertical-align:middle">US13</td>
      <td rowspan="1" style="vertical-align:middle">Visualizar estudiantes por parada</td>
      <td align="center">TS2-07</td>
      <td>Componente de Agrupamiento de Alumnos por Parada</td>
      <td>Maquetar tarjetas ordenadas secuencialmente que agrupan y listan a los escolares asignados a cada punto de ascenso del vehículo.</td>
      <td align="center">6</td>
      <td>Brandon Soto</td>
      <td align="center">Done</td>
    </tr>
    <!-- US36: Piero Rázuri (Fleet & Drivers) -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US36</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar detalles del vehículo</td>
      <td align="center">TS2-08</td>
      <td>Catálogo y Tabla CRUD de Unidades Vehiculares (Fleet)</td>
      <td>Implementar vista de tarjetas y tabla con placa, modelo, capacidad de asientos y estado operativo de las unidades de transporte.</td>
      <td align="center">6</td>
      <td>Piero Rázuri</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS2-09</td>
      <td>Formulario de Registro de Vehículo y Asignación de Chofer</td>
      <td>Diseñar formulario de registro vehicular y vinculación con el perfil del conductor responsable en la capa cliente.</td>
      <td align="center">5</td>
      <td>Piero Rázuri</td>
      <td align="center">Done</td>
    </tr>
    <!-- US26: Piero Rázuri (Incidents) -->
    <tr>
      <td rowspan="1" align="center" style="font-weight:bold; vertical-align:middle">US26</td>
      <td rowspan="1" style="vertical-align:middle">Registro rápido de incidencia</td>
      <td align="center">TS2-10</td>
      <td>Formulario Reactivo de Incidencias en Ruta (Incidents)</td>
      <td>Codificar interfaz de dos toques con selector de categoría (tráfico, percance mecánico, retraso) y campo opcional de observaciones.</td>
      <td align="center">5</td>
      <td>Piero Rázuri</td>
      <td align="center">Done</td>
    </tr>
    <!-- US19: Luis Huaco (Routes) -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US19</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar ruta asignada</td>
      <td align="center">TS2-11</td>
      <td>Vista de Secuencia de Paradas del Conductor (Routes Context)</td>
      <td>Maquetar interfaz cronológica de paradas con indicación de dirección, hora estimada de llegada y estado completado/pendiente.</td>
      <td align="center">6</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TS2-12</td>
      <td>Formulario de Alta y Configuración de Paradas de Ruta</td>
      <td>Crear formulario para añadir nuevas paradas a un trayecto escolar y definir el orden de paso del recorrido.</td>
      <td align="center">5</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
    <!-- US24: Luis Huaco (Dashboard) -->
    <tr>
      <td rowspan="1" align="center" style="font-weight:bold; vertical-align:middle">US24</td>
      <td rowspan="1" style="vertical-align:middle">Visualizar estado de la ruta</td>
      <td align="center">TS2-13</td>
      <td>Dashboard de Control y Resumen de Estado Operativo</td>
      <td>Integrar panel principal con tarjetas de resumen: total de estudiantes recogidos, paradas concluidas y progreso visual de la ruta activa.</td>
      <td align="center">6</td>
      <td>Luis Huaco</td>
      <td align="center">Done</td>
    </tr>
  </tbody>
</table>

#### **5.2.2.4. Development Evidence for Sprint Review**

Durante el Sprint 2, el equipo desarrolló la arquitectura modular del Frontend Web Application utilizando Vue 3 y Vite, estructurada por Bounded Contexts y organizada en capas limpias (Domain, Application/Store, Infrastructure/API y Presentation). A continuación, se presenta la trazabilidad del historial de commits registrados en el repositorio oficial conforme al estándar Conventional Commits:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| children-path-frontend | `develop` | `1159d73` | fix: fixing | General bug fixes and style alignment across frontend views. | 2026-10-05 |
| children-path-frontend | `develop` | `792a678` | Merge branch 'feature/add-tracking' into develop | Integrated real-time tracking views and telemetry mock components into develop. | 2026-10-05 |
| children-path-frontend | `feature/add-tracking` | `cf28be9` | feat: add tracking presentation | Implemented tracking map container and UI live status indicators. | 2026-10-05 |
| children-path-frontend | `feature/add-tracking` | `320e0a5` | feat: add tracking api and entity | Configured mock API client endpoints and domain entities for vehicle tracking. | 2026-10-05 |
| children-path-frontend | `feature/add-tracking` | `abda4ba` | feat: add tracking store | Implemented Pinia store for tracking coordinates and telemetry states. | 2026-10-05 |
| children-path-frontend | `feature/add-tracking` | `d7c5c65` | feat: add tracking models | Defined TypeScript data interfaces and domain models for geo-tracking. | 2026-10-05 |
| children-path-frontend | `develop` | `2de06f2` | Merge branch 'feature/iam-test' into develop | Integrated authentication mock views and incident logging into develop. | 2026-10-05 |
| children-path-frontend | `feature/incidents` | `89c064c` | feat: add incidents presentation views | Maquetted incident reporting form and incident history table component. | 2026-10-05 |
| children-path-frontend | `feature/incidents` | `e8960c4` | feat: add incidents infrastructure api | Configured HTTP Axios services and json-server endpoints for incident persistence. | 2026-10-05 |
| children-path-frontend | `feature/incidents` | `1661825` | feat: add incidents domain models | Defined incident severity levels, categories, and domain entities. | 2026-10-05 |
| children-path-frontend | `feature/incidents` | `981b37c` | feat: add incidents store | Configured reactive store for incident logging and filter state. | 2026-10-05 |
| children-path-frontend | `feature/fleet` | `f609296` | feat: add fleet presentation - views , components and routes | Developed vehicle catalog cards, fleet status tables, and Vue routes. | 2026-10-05 |
| children-path-frontend | `feature/fleet` | `4e56041` | feat: add fleet domain - models and entitys | Defined vehicle specifications, license plate structures, and fleet models. | 2026-10-05 |
| children-path-frontend | `feature/fleet` | `9ec35de` | feat: add fleet infrastructure - assembler and api | Implemented DTO mappers, assemblers, and HTTP client for vehicle entities. | 2026-10-05 |
| children-path-frontend | `feature/fleet` | `ad2631c` | feat: add fleet application - store | Created Pinia state management for fleet units and active assignments. | 2026-10-05 |
| children-path-frontend | `feature/iam` | `8859ac6` | feat: add iam views fakes | Implemented simulated login and role-based credential views. | 2026-10-05 |
| children-path-frontend | `develop` | `a0ea932` | Merge branch 'feature/drivers' into develop | Merged driver management views, domain models, and API assemblers into develop. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `79dd741` | feat: add drivers presentation | Maquetted driver profile roster and driver detail card components. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `e8a1bec` | feat: add drivers infrastructure - api and routes | Configured driver API endpoints and child routes under Vue Router. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `c14a6be` | feat: add drivers infrastructure - assembler | Created assembler mappers from json-server payloads to driver domain entities. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `f19e889` | feat: add drivers domain - entities | Defined domain entities and lifecycle validation for driver profiles. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `3da0acd` | feat: add drivers domain - models | Created TypeScript interfaces and data contracts for drivers. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `dd3a691` | feat: add drivers domain - summary | Structured domain summary aggregations for driver operational statistics. | 2026-10-05 |
| children-path-frontend | `feature/drivers` | `6deac71` | feat: add drivers application - store | Configured central store actions for fetching and filtering active drivers. | 2026-10-05 |
| children-path-frontend | `develop` | `634bd16` | Merge branch 'feature/dashboard' into develop | Integrated operational dashboard components, routes, and API mocks into develop. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `bd4757d` | feat: add dashboard components | Created summary metric cards, route progress bars, and status widgets. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `b11ebdc` | feat: add dashboard views | Assembled main dashboard overview layout linking active fleet and trips. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `c451180` | feat: add dashboard models | Defined operational dashboard data contracts and KPI metric interfaces. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `4db6a08` | feat: add dashboard routes | Configured navigation routes and redirects for dashboard views. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `28a8023` | feat: add dashboard api | Implemented mock API requests for operational summary telemetry data. | 2026-10-05 |
| children-path-frontend | `feature/dashboard` | `2e202b1` | feat: add dashboard store | Created Pinia store for caching dashboard statistics and active trip counts. | 2026-10-05 |
| children-path-frontend | `develop` | `588d69b` | Merge branch 'feature/init-images' into develop | Merged application brand logos and visual assets into develop. | 2026-10-05 |
| children-path-frontend | `feature/init-images` | `9ade521` | feat: add logo | Added high-resolution brand logo and graphical UI icons. | 2026-10-05 |
| children-path-frontend | `develop` | `2e793ee` | Merge pull request #11 from .../feature/companies | Integrated company management presentation views and routing into develop. | 2026-10-05 |
| children-path-frontend | `feature/companies` | `88d9dd4` | feat(companies): add company management view and presentation routes | Created school transport company catalog view and associated Vue navigation routes. | 2026-10-05 |

#### **5.2.2.5. Execution Evidence for Sprint Review**

Durante el Sprint 2 se implementó y validó la ejecución de la primera versión de la aplicación web frontend (**Frontend Web Application**) desarrollado en Vue 3 y Vite, ejecutándose de forma local y consumiendo datos simulados a través de Fake API (`json-server`). A continuación, se presenta la evidencia de ejecución conformada por el registro visual de las 7 vistas principales de la aplicación:

| Bounded Context | Vista / Componente | Descripción de la Evidencia | Captura de Pantalla |
| :--- | :--- | :--- | :---: |
| **Fleet** | Gestión de Flota Escolar (`FleetView.vue`) | Catálogo interactivo de vehículos con placas (KW-204, KW-118, etc.), estado operativo (On route, Maintenance), capacidad de asientos e indicadores de preparación. | ![Gestión de Flota](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-fleet.jpg) |
| **Drivers** | Directorio de Conductores (`DriversView.vue`) | Vista de registro y administración de choferes con datos de licencia (A-IIb), unidades asignadas, puntaje de seguridad y estado de disponibilidad. | ![Directorio de Conductores](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-drivers.jpg) |
| **Routes** | Cobertura y Registro de Rutas (`RoutesView.vue`) | Mapa de cobertura de servicio en Lima Metropolitana con cuadrícula tabular de rutas escolares (Miraflores, San Isidro, Surco), chofer asignado y paradas. | ![Registro de Rutas](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-routes.jpg) |
| **Students** | Estado Operacional de Estudiantes (`StudentsView.vue`) | Catálogo de alumnos matriculados con colegio de destino, datos del tutor/apoderado, ruta programada y porcentaje de asistencia. | ![Directorio de Estudiantes](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-students.jpg) |
| **Assignments** | Asignación de Alumnos a Unidades (`AssignmentsView.vue`) | Panel de control de asignaciones por turno (mañana/tarde), punto de recojo, horario programado y detección de conflictos de horario. | ![Asignación de Estudiantes](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-assignments.jpg) |
| **Live Tracking** | Monitoreo en Tiempo Real (`LiveTrackingView.vue`) | Interfaz de telemetría y mapa interactivo con unidades activas, velocidad promedio, porcentaje de progreso de ruta y alertas operativas. | ![Monitoreo en Tiempo Real](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-live-tracking.jpg) |
| **Trips** | Control de Viajes Escolares (`TripsView.vue`) | Tablero de seguimiento de viajes con estados en tiempo real (In Progress, Delayed, Completed), conteo de paradas cubiertas y horarios estimados de arribo (ETA). | ![Control de Viajes](https://raw.githubusercontent.com/upc-202610-1asi0730-8084-Creatividad/children-path-report/develop/assets/chapter-5/app-trips.jpg) |

#### **5.2.2.6. Services Documentation Evidence for Sprint Review**

| Status |
| :--- |
| **No aplica para este Sprint.** De acuerdo con el alcance pedagógico de la entrega TB1 (Semana 7), el equipo se enfocó de manera exclusiva en el desarrollo de la capa cliente (**Frontend Web Application**), maquetación de vistas de usuario, formularios interactivos y simulación de persistencia mediante un servidor de desarrollo mock (`json-server`). La especificación técnica y documentación formal OpenAPI/Swagger de los servicios RESTful del Backend en C#/.NET se completará en los sprints subsecuentes. |


#### **5.2.2.7. Software Deployment Evidence for Sprint Review**


A continuación, se detalla la evidencia técnica del despliegue en producción y ejecución del incremento de software correspondiente al Sprint 2, abarcando la versión consolidada del portal público de captación y el despliegue en la nube de la aplicación web:

| Aplicativo / Entregable | Plataforma de Despliegue | Entorno | URL Pública del Despliegue | Evidencia de Operación |
| :--- | :--- | :---: | :--- | :--- |
| **Landing Page** (Nueva Versión) | GitHub Pages | Producción | [https://upc-202610-1asi0730-8084-creatividad.github.io/children-path-landing-page/](https://upc-202610-1asi0730-8084-creatividad.github.io/children-path-landing-page/) | Sitio web estático desplegado mediante pipeline de GitHub Actions, con certificado SSL/TLS activo y enlace de redirección funcional hacia el acceso de la aplicación web. |
| **Frontend Web Application** (v0.1.0) | Firebase Hosting (Google Cloud) | Producción | [https://children-path-4d5c3.web.app/iam](https://children-path-4d5c3.web.app/iam) | Aplicación SPA desarrollada en Vue 3 y Vite desplegada en la infraestructura global de Firebase con CDN y HTTPS, permitiendo la navegación interactiva a través de los Bounded Contexts y el Dashboard operativo (`/app/dashboard`). |

#### **5.2.2.8. Team Collaboration Insights during Sprint**

Durante el desarrollo del Sprint 2, el equipo consolidó las siguientes lecciones aprendidas y prácticas de ingeniería frontend:

| Insight |
| :--- |
| **Estructuración DDD por Bounded Contexts:** La división del frontend en subdirectorios independientes (`dashboard`, `drivers`, `fleet`, `incidents`, `companies`, `tracking`) con sus propias capas de presentación, modelos y almacenes (Pinia) evitó conflictos de merge al trabajar múltiples integrantes de forma simultánea. |
| **Desacoplamiento con Fake API (json-server):** Utilizar contratos de datos simulados y capas de ensamblado (*assemblers*) facilitó la construcción de vistas y tablas CRUD sin depender de la disponibilidad del backend real, agilizando las pruebas funcionales de la UI. |
| **Enfoque estricto en funcionalidades Core y formularios reactivos:** Centrar los esfuerzos en el flujo operativo esencial (gestión de flotas, conductores, estados de abordaje y registro rápido de incidencias) permitió optimizar la usabilidad y los tiempos de interacción de las vistas principales antes de incorporar lógica más compleja. |
| **Estandarización de componentes reutilizables:** Establecer convenciones uniformes para tablas de datos, botones de acción rápida y modales de diálogo aseguró una experiencia visual homogénea y coherente a lo largo de todos los módulos de la aplicación web. |

### **5.2.3. Sprint 3**

#### **5.2.3.1. Sprint Planning 3**

Durante el Sprint 3, el equipo planificó, diseñó e implementó la arquitectura base de servicios backend (**Web Services / RESTful API**) para **Children Path** en la solución .NET (`ChildrenPath.Platform`). El enfoque primordial de este incremento de cuatro semanas consistió en establecer el núcleo de persistencia transaccional y los primeros endpoints RESTful documentados bajo OpenAPI/Scalar, estructurados estrictamente bajo principios de **Domain-Driven Design (DDD)** y **Clean Architecture**. 

El alcance priorizó el desarrollo de los Bounded Contexts funcionales y operativos implementados en esta etapa: **Trips** (control del ciclo de vida de viajes y paradas), **Fleet** (administración de unidades y especificaciones de vehículos), **Companies** (gestión de transportistas y colegios aliados), **Students** (padrón de escolares), **Attendance** (registro y trazabilidad de abordajes), además de los módulos de **Alerts** y **Analytics**, asegurando el mapeo relacional mediante Entity Framework Core y migraciones estructuradas. Asimismo, en el ámbito del **Frontend**, se realizó la integración progresiva de los componentes de la aplicación web para enrutar las peticiones dinámicas directamente hacia los nuevos endpoints transaccionales de la API, reemplazando las fuentes de datos simuladas. Finalmente, se optimizó el Landing Page incorporando correcciones visuales clave, vistas previas de la aplicación móvil, la sección del equipo de trabajo y las secciones legales (términos y condiciones).

| Sprint # | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | Implementación de la solución Backend RESTful en ASP.NET Core (`ChildrenPath.Platform`), modelado DDD por Bounded Contexts funcionales, persistencia relacional con EF Core y documentación OpenAPI/Scalar. |
| **Date** | 2026-10-15 |
| **Time** | 09:00 PM |
| **Location** | Reunión virtual vía Google Meet |
| **Prepared By** | Huaco Oliva, Luis Alonso |
| **Attendees (to planning meeting)** | Huaco Oliva, Luis Alonso / Pareja Cáceres, Diana / Soto, Brandon / Rázuri, Piero |
| **Sprint n – 1 Review Summary** | Entrega funcional del Frontend Web Application en Vue 3/Vite con Fake API (`json-server`), validando las vistas interactivas CRUD para flotas, conductores y control de abordajes. |
| **Sprint n – 1 Retrospective Summary** | Se acordó migrar la persistencia simulada a servicios backend reales desarrollados en ASP.NET Core (.NET 10), manteniendo la separación estricta en Bounded Contexts independientes para evitar colisiones en `AppDbContext` y optimizar la conexión con el frontend mediante endpoints reales. |

**Sprint Goal & User Stories**

| Campo | Detalle |
| :--- | :--- |
| **Sprint 3 Goal** | **Our focus is on** offering clearer product previews and legal transparency to new visitors, providing centralized operational control of fleets, school contracts, trips, alerts, and analytics to school transport companies, and providing reliable trip and student boarding traceability to drivers and parents.<br><br>**We believe it delivers** greater confidence in the platform to prospective visitors, higher operational visibility and efficiency to transport administrators, and greater peace of mind regarding student pickup and boarding to drivers and families.<br><br>**This will be confirmed when** new visitors can explore the mobile app previews, team profile, and legal terms on the landing page; transport administrators can manage vehicles, partner schools, students, and operational alerts directly in the web application with persistent records; and drivers can record trip lifecycles and student boarding events that remain available for real-time tracking and review. |
| **Sprint 3 Velocity** | 24 Story Points |
| **Sum of Story Points** | 24 Story Points (US01: 3 SP, US05: 3 SP, US07: 3 SP, US12: 2 SP, US14: 2 SP, US36: 2 SP, US65: 3 SP, US66: 3 SP, US68: 3 SP) |                                                                                                                                                                                                               

#### **5.2.3.2. Aspect Leaders and Collaborators**

En esta sección se incluye la elaboración de la matriz de Liderazgo y Colaboración (**LACX** - *Leadership-and-Collaboration Matrix*), la cual indica por cada aspecto dentro del alcance del Sprint 3 quién asume el rol de líder y quiénes actúan como colaboradores. Esta distribución busca brindar mayor claridad, organización y efectividad en la comunicación al interior del equipo de desarrollo durante la implementación del backend en .NET (`ChildrenPath.Platform`) y las mejoras incrementales del Landing Page y el Frontend.

Los aspectos considerados para este incremento agrupan el total de los Bounded Contexts y componentes del sistema:
* **Landing Page, UI & Profiles:** Optimización del portal web, secciones legales, flujos de usuario y estructuración base de perfiles de usuario.
* **Trips, Tracking & Attendance:** Gestión principal del ciclo de vida de viajes, paradas, telemetría de rastreo y control de asistencia escolar.
* **Fleet, Drivers & Companies:** Administración de unidades vehiculares, flotas, padrón de conductores y gestión de colegios o empresas aliadas.
* **Students, Assignments & Subscriptions:** Gestión del padrón de escolares, asignaciones operativas y planes de suscripción.
* **Alerts, Analytics & Initial IAM:** Sistema de alertas en tiempo real, reportes analíticos y la configuración inicial de esquemas base para Identidad y Acceso (IAM), cuya integración y lógica completa de autenticación se proyecta y refinará para la siguiente entrega.

A continuación se presenta la matriz de líderes y colaboradores del equipo:

| Team Member (Last Name, First Name) | GitHub Username | Landing Page, UI & Profiles | Trips, Tracking & Attendance | Fleet, Drivers & Companies | Students, Assignments & Subscriptions | Alerts, Analytics & Initial IAM |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Huaco Oliva, Luis Alonso | perghormaru-pixel | C | C | L | L | L |
| Pareja Cáceres, Diana | DianaParejaCaceres | L | L | C | C | C |
| Soto, Brandon | Brandon1677 | C | C | L | C | C |
| Rázuri, Piero | piero-razuri | C | C | C | C | C |

*Leyenda: L = Leader (Líder) | C = Collaborator (Colaborador)*

#### **5.2.3.3. Sprint Backlog 3**
Durante el Sprint 3, el objetivo principal del equipo se centró en consolidar el núcleo transaccional del backend en .NET (`ChildrenPath.Platform`) aplicando Clean Architecture y Domain-Driven Design (DDD), exponiendo los endpoints RESTful documentados mediante OpenAPI/Scalar, y ejecutando las mejoras visuales y de integración en el Frontend y el Landing Page. A continuación se presenta el registro de seguimiento y el tablero de control utilizado por el equipo durante la iteración:

* **Enlace al Board del Sprint (Trello / GitHub Projects):** [https://trello.com/invite/b/6af678a946b5d76b85595972/ATTI7598d1a5f5c07db7dee35b630af8d710D9C2FE5B/children-path-sprint-3]
* **Evidencia del Board (Sprint Board Screenshot):**

<p align="center">
  <img src="../assets/chapter-5/children-path-sprint-3.png" width="85%" alt="Sprint 3 Board Screenshot">
</p>

A continuación, se detalla la descomposición de las Historias de Usuario asignadas al Sprint en múltiples *Engineering Tasks* (tareas de ingeniería), estructuradas con estimaciones de esfuerzo acotadas entre 4 y 8 horas y el estado final de ejecución:

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" style="text-align:center">User Story</th>
      <th colspan="6" style="text-align:center">Work-Item / Task</th>
    </tr>
    <tr>
      <th style="width: 8%; text-align:center">Story Id</th>
      <th style="width: 20%; text-align:center">Story Title</th>
      <th style="width: 9%; text-align:center">Task Id</th>
      <th style="width: 20%; text-align:center">Task Title</th>
      <th style="width: 25%; text-align:center">Task Description</th>
      <th style="width: 6%; text-align:center">Estimation (Hours)</th>
      <th style="width: 12%; text-align:center">Assigned To</th>
      <th style="width: 8%; text-align:center">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4" align="center" style="font-weight:bold; vertical-align:middle">US01</td>
      <td rowspan="4" style="vertical-align:middle">Registrar abordaje del estudiante</td>
      <td align="center">TK01</td>
      <td>Domain Model & Value Objects</td>
      <td>Diseñar entidades de dominio, objetos de valor y reglas de negocio para el registro de abordajes en Attendance.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK02</td>
      <td>EF Core Mappings & AppDbContext</td>
      <td>Configurar el mapeo relacional de tablas, restricciones y migraciones estructuradas en la base de datos MySQL.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK03</td>
      <td>Repositories & Handlers</td>
      <td>Implementar los repositorios transaccionales y los Handlers de comandos (CQRS) para el procesamiento de asistencias.</td>
      <td align="center">8h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK04</td>
      <td>AttendanceController & Scalar</td>
      <td>Programar los endpoints RESTful y verificar códigos de estado HTTP mediante la interfaz de Scalar.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="3" align="center" style="font-weight:bold; vertical-align:middle">US05</td>
      <td rowspan="3" style="vertical-align:middle">Registrar incidencia en la ruta</td>
      <td align="center">TK05</td>
      <td>Domain Entities for Incidents</td>
      <td>Modelar los agregados de dominio y clasificaciones de eventos para el reporte de retrasos e incidencias.</td>
      <td align="center">4h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK06</td>
      <td>Incidents Persistence Layer</td>
      <td>Configurar el repositorio de persistencia y consultas LINQ para el historial de incidencias del viaje.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK07</td>
      <td>Incident Endpoints & Validation</td>
      <td>Desarrollar los controladores REST e implementar validaciones de carga útil para el registro de eventos.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="3" align="center" style="font-weight:bold; vertical-align:middle">US07</td>
      <td rowspan="3" style="vertical-align:middle">Visualizar flota completa en el mapa</td>
      <td align="center">TK08</td>
      <td>Fleet Domain Aggregates</td>
      <td>Diseñar las entidades de dominio y especificaciones técnicas para la administración de vehículos y flotas.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK09</td>
      <td>Fleet DB Context & Migrations</td>
      <td>Configurar los esquemas relacionales y mapeos de Entity Framework Core para el módulo de flotas.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK10</td>
      <td>Fleet REST Controller</td>
      <td>Exponer los servicios de consulta y administración de unidades vehiculares mediante endpoints optimizados.</td>
      <td align="center">8h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US12</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar lista de estudiantes por ruta</td>
      <td align="center">TK11</td>
      <td>Students & Assignments Domain</td>
      <td>Estructurar los modelos de dominio para el padrón escolar y su vinculación con las rutas asignadas.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK12</td>
      <td>Students Persistence & Repos</td>
      <td>Implementar los repositorios y consultas transaccionales para listar estudiantes por parada y ruta activa.</td>
      <td align="center">8h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US14</td>
      <td rowspan="2" style="vertical-align:middle">Consultar historial de viajes</td>
      <td align="center">TK13</td>
      <td>Trips History Commands & Queries</td>
      <td>Programar la lógica de negocio para la consulta analítica y transaccional del historial de rutas.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK14</td>
      <td>Trips API Endpoints & Testing</td>
      <td>Exponer y probar los endpoints de historial de viajes asegurando respuestas JSON estructuradas.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US36</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar detalles del vehículo</td>
      <td align="center">TK15</td>
      <td>Companies Domain & Application</td>
      <td>Desarrollar los casos de uso y comandos para la gestión de transportistas y colegios aliados.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK16</td>
      <td>Company Controllers & Integration</td>
      <td>Implementar controladores REST para la consulta de flotas corporativas y detalles de unidades.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US65</td>
      <td rowspan="2" style="vertical-align:middle">Endpoint de autenticación (Base IAM)</td>
      <td align="center">TK17</td>
      <td>IAM Domain Setup & User Model</td>
      <td>Configurar los modelos base de usuario y esquemas de identidad iniciales dentro de la arquitectura.</td>
      <td align="center">4h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK18</td>
      <td>Basic Authentication Controller</td>
      <td>Estructurar el punto de entrada inicial para simular la validación de credenciales del sistema.</td>
      <td align="center">4h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center" style="font-weight:bold; vertical-align:middle">US66</td>
      <td style="vertical-align:middle">Endpoint para registro de asistencia</td>
      <td align="center">TK19</td>
      <td>Attendance Endpoint Verification</td>
      <td>Validar las rutas de actualización de estado de asistencia y verificar respuestas HTTP semánticas.</td>
      <td align="center">4h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US68</td>
      <td rowspan="2" style="vertical-align:middle">Navegación sticky en Landing</td>
      <td align="center">TK20</td>
      <td>UI Refactoring & Sticky Nav</td>
      <td>Optimizar la barra de navegación fija y el desplazamiento suave en el Landing Page institucional.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK21</td>
      <td>Legal Sections & Mobile Previews</td>
      <td>Incorporar secciones de términos, políticas, vistas previas de la app móvil y fotos del equipo.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td rowspan="3" align="center" style="font-weight:bold; vertical-align:middle">US00</td>
      <td rowspan="3" style="vertical-align:middle">Integración Frontend con API REST</td>
      <td align="center">TK22</td>
      <td>Frontend Services & API Routing</td>
      <td>Configurar los servicios HTTP en Vue/Angular para enrutar peticiones hacia los endpoints .NET.</td>
      <td align="center">8h</td>
      <td>Rázuri, Piero</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK23</td>
      <td>UI Components Data Binding</td>
      <td>Reemplazar datos simulados por respuestas reales de la API en las vistas de flotas y abordajes.</td>
      <td align="center">8h</td>
      <td>Rázuri, Piero</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK24</td>
      <td>Component Unit & Integration Testing</td>
      <td>Ejecutar pruebas unitarias y de integración en componentes clave de la interfaz conectada al backend.</td>
      <td align="center">6h</td>
      <td>Rázuri, Piero</td>
      <td align="center">Done</td>
    </tr>
  </tbody>
</table>


#### **5.2.3.4. Development Evidence for Sprint Review**

Durante el Sprint 3, los esfuerzos de desarrollo se enfocaron en la consolidación del núcleo transaccional del backend (`ChildrenPath.Platform`) bajo los principios de Domain-Driven Design (DDD) y Clean Architecture, implementando los bounded contexts de *Attendance*, *Incidents*, *Fleet*, *Students*, *Trips* y la base de autenticación *IAM*. Asimismo, se completó la integración de los servicios web con las interfaces de usuario (Vue/Angular) mediante tiendas Pinia y se optimizó de manera integral el Landing Page institucional con mejoras de accesibilidad, diseño responsive, maquetas de la aplicación móvil y perfiles del equipo.

A continuación, se presentan las principales evidencias visuales de los componentes desarrollados y del Landing Page mejorado durante la iteración:

* **Figura 5.5:** *Documentación interactiva de endpoints REST en Scalar (OpenAPI).*
<p align="center">
  <img src="../assets/chapter-5/scalar-api-evidence-sprint-3.png" width="85%" alt="Scalar API Evidence">
</p>

* **Figura 5.6:** *Vista general y optimización del Landing Page institucional.*
<p align="center">
  <img src="../assets/chapter-5/children-path-landing-page-sprint-3.png" width="85%" alt="Landing Page Evidence">
</p>

* **Figura 5.7:** *Panel operativo y flujos de abordaje integrados en el Frontend.*
<p align="center">
  <img src="../assets/chapter-5/frontend-app-evidence-sprint-3.png" width="85%" alt="Frontend App Evidence">
</p>


A continuación, se detalla la trazabilidad con el historial de commits reales y más representativos registrados en los repositorios oficiales de la solución durante el Sprint 3, conformes al estándar Conventional Commits:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `children-path-backend` | `develop` | `453df08` | `chore: add kebab-case route naming convention` | Add kebab-case route naming convention for API endpoints. | 2026-11-12 |
| `children-path-backend` | `develop` | `70ef652` | `feat(trips): implement TripsController REST endpoints with OpenAPI summaries` | Implement TripsController REST endpoints with OpenAPI summaries. | 2026-11-12 |
| `children-path-backend` | `develop` | `8b2f857` | `feat(trips): implement TripRepository using EF Core BaseRepository` | Implement TripRepository using EF Core BaseRepository. | 2026-11-12 |
| `children-path-backend` | `develop` | `bb6c787` | `feat(trips): implement TripCommandService with Result and error handling` | Implement TripCommandService with Result and error handling. | 2026-11-12 |
| `children-path-backend` | `develop` | `ee914c0` | `Delete .idea/.idea.ChildrenPath.Backend/.idea directory` | Clean untracked IDE configuration folders. | 2026-11-10 |
| `children-path-backend` | `develop` | `a538b04` | `refactor(Alerts): change the domain to have application and adding infrastructure` | Refactor Alerts domain to incorporate application and infrastructure layers. | 2026-11-10 |
| `children-path-backend` | `develop` | `c2eee41` | `Merge pull request #1 from .../feature/companies` | Merge pull request #1 from feature/companies into develop. | 2026-11-10 |
| `children-path-backend` | `develop` | `3ba3efc` | `chore: add shared base repository` | Add shared base repository for data access abstraction across contexts. | 2026-11-10 |
| `children-path-backend` | `develop` | `1c69f89` | `feat(trips): add TripsController with POST and GET endpoints` | Add TripsController with POST and GET endpoints. | 2026-11-09 |
| `children-path-backend` | `develop` | `5126c0b` | `fix(trips): clean and correct TripRepository implementation` | Clean and correct TripRepository implementation details. | 2026-11-09 |
| `children-path-backend` | `develop` | `1ca290b` | `refactor: remove SchoolContract domain model` | Remove temporary SchoolContract domain model to align with bounded context design. | 2026-11-05 |
| `children-path-backend` | `develop` | `c25292a` | `feat: add Company repository interfaces` | Add Company repository interfaces for data persistence. | 2026-11-05 |
| `children-path-backend` | `develop` | `de8b530` | `feat: add Company related query models` | Add Company related query models and DTOs. | 2026-11-05 |
| `children-path-backend` | `develop` | `8a7f42d` | `feat: add Company management dashboard entity models` | Add Company management dashboard entity models. | 2026-11-05 |
| `children-path-backend` | `develop` | `2b4fb0c` | `feat: add Company REST controllers` | Add Company REST controllers for management and queries. | 2026-11-05 |
| `children-path-backend` | `develop` | `8fcc1c6` | `fix: scalar especifications` | Fix scalar OpenAPI specifications and metadata. | 2026-11-05 |
| `children-path-backend` | `develop` | `5f38ec1` | `Merge branch 'feature/creating-fleet-class' into develop` | Merge branch feature/creating-fleet-class into develop. | 2026-11-05 |
| `children-path-backend` | `develop` | `d852d5b` | `advancing bounded context fleet` | Advance development on fleet bounded context entities and services. | 2026-11-05 |
| `children-path-backend` | `develop` | `5d5608b` | `feat(fleet): creating class fleets and fleet` | Creating class fleets and fleet aggregate models. | 2026-11-05 |
| `children-path-backend` | `develop` | `9397883` | `chore: register Company repositories and services` | Register Company repositories and services in dependency container. | 2026-11-05 |
| `children-path-backend` | `develop` | `ba88d0d` | `feat: add Company EF Core mappings` | Add Company EF Core mappings and configurations. | 2026-11-05 |
| `children-path-backend` | `develop` | `337ecaa` | `Merge branch 'feature/creating-drivers-class' into develop` | Merge branch feature/creating-drivers-class into develop. | 2026-11-03 |
| `children-path-backend` | `develop` | `00e1c5f` | `advancing bounded context drivers` | Advance bounded context drivers implementation. | 2026-11-03 |
| `children-path-backend` | `develop` | `d2aad8b` | `feat(Drivers): creating class drivers` | Creating class drivers domain models and entities. | 2026-11-03 |
| `children-path-backend` | `develop` | `df588f2` | `feat: update project structure for Companies module` | Update project structure for Companies module architecture. | 2026-11-03 |
| `children-path-backend` | `develop` | `c8eeacb` | `feat: add Company and SchoolContract classes` | Add Company and SchoolContract domain classes. | 2026-11-03 |
| `children-path-backend` | `develop` | `eab7016` | `feat(fleet): updating the controller to Create, Update and Delete` | Updating the controller to Create, Update and Delete operations for fleet. | 2026-10-29 |
| `children-path-backend` | `develop` | `5d66051` | `feat(trips): add Trip aggregate entity` | Add Trip aggregate entity to the domain layer. | 2026-10-29 |
| `children-path-backend` | `develop` | `63a3916` | `feat(fleet): creating vehicle resource` | Creating vehicle resource DTOs and contracts. | 2026-10-29 |
| `children-path-backend` | `develop` | `621c0cc` | `feat(PROFILES): creating class profile` | Creating class profile domain entities and models. | Last week |
| `children-path-web-application` | `develop` | `9d562c9` | `Merge branch 'feature/fixing-production' into develop` | Merge branch feature/fixing-production into develop. | 2026-11-12 |
| `children-path-web-application` | `develop` | `ce97651` | `fix: fixing production` | Fix production build and bundling issues. | 2026-11-12 |
| `children-path-web-application` | `develop` | `e40f1f1` | `feat(trips): integrate Pinia store with live backend endpoints` | Integrate Pinia store with live backend endpoints for trips. | 2026-11-12 |
| `children-path-web-application` | `develop` | `857655f` | `refactor(trips): remove hardcoded mock trips from initial dashboard model` | Remove hardcoded mock trips from initial dashboard model. | 2026-11-12 |
| `children-path-web-application` | `develop` | `b8277e8` | `feat(trips): connect TripsApi to backend REST endpoints` | Connect TripsApi to backend REST endpoints. | 2026-11-12 |
| `children-path-web-application` | `develop` | `d7b7a29` | `feat(analytics): connection with backend - bounded context - analytics` | Connection with backend for analytics bounded context. | 2026-11-11 |
| `children-path-web-application` | `develop` | `c1bb099` | `Merge branch 'feature/alerts-notifications-endpoints-union-backend' into develop` | Merge branch feature/alerts-notifications-endpoints-union-backend into develop. | 2026-11-10 |
| `children-path-web-application` | `develop` | `c0aaaeb` | `feat(alerts): connection with backend - bounded context - alerts` | Connection with backend for alerts bounded context. | 2026-11-10 |
| `children-path-web-application` | `develop` | `cf28be9` | `feat: add tracking presentation` | Add tracking presentation views and map layout. | 2026-10-05 |
| `children-path-web-application` | `develop` | `320e0a5` | `feat: add tracking api and entity` | Add tracking api and entity configuration. | 2026-10-05 |
| `children-path-web-application` | `develop` | `abda4ba` | `feat: add tracking store` | Add tracking store for state management. | 2026-10-05 |
| `children-path-web-application` | `develop` | `89c064c` | `feat: add incidents presentation views` | Add incidents presentation views and forms. | 2026-10-05 |
| `children-path-website` | `main` | `def52a6` | `Merge pull request #10 from .../develop` | Merge pull request #10 from develop into main. | 2026-10-29 |
| `children-path-website` | `main` | `436ac12` | `Merge pull request #9 from .../feature/landing-product-showcase` | Merge pull request #9 from feature/landing-product-showcase into main. | 2026-10-29 |
| `children-path-website` | `main` | `b68c9f0` | `Fix image source for Brandon Soto in about.html` | Fix image source path for Brandon Soto in about.html. | 2026-10-29 |
| `children-path-website` | `main` | `9174e91` | `build: trigger github pages deployment` | Trigger GitHub Pages automated deployment workflow. | 2026-10-29 |
| `children-path-website` | `main` | `8493189` | `feat: replace hero card with live tracking mobile app mockup` | Replace hero card with live tracking mobile app mockup. | 2026-10-28 |
| `children-path-website` | `main` | `08f6040` | `add pictures of the team for landing page purposes` | Add pictures of the team for landing page purposes. | 2026-10-28 |
| `children-path-website` | `main` | `22a2f66` | `Feat: Update styles.css content` | Update styles.css content for visual consistency. | 2026-10-05 |
| `children-path-website` | `main` | `6e06ef3` | `style: enhance accessibility focus states and typographic rendering` | Enhance accessibility focus states and typographic rendering. | 2026-10-05 |


#### **5.2.3.5. Execution Evidence for Sprint Review**

Esta sección presenta la ejecución operativa de la solución, mostrando las vistas funcionales desarrolladas en el Frontend y la validación técnica de los servicios expuestos en el Backend mediante la interfaz interactiva de Scalar.

##### **A. Visualización de Vistas del Sistema (Frontend)**
A continuación se muestran las principales pantallas de la interfaz de usuario que evidencian la integración completa de los módulos desarrollados durante el Sprint 3:

* **Figura 5.8:** *Panel Dashboard y métricas operativas generales del sistema.*
<p align="center">
  <img src="../assets/chapter-5/dashboard-web-application-sprint-3.png" width="85%" alt="Frontend Dashboard View">
</p>

* **Figura 5.9:** *Módulo de gestión de Trips y visualización de rutas escolares.*
<p align="center">
  <img src="../assets/chapter-5/frontend-app-evidence-sprint-3.png" width="85%" alt="Frontend Trips View">
</p>

##### **B. Validación de Servicios Backend y Endpoints (Scalar / OpenAPI)**

Durante el Sprint 3, la solución backend fue compilada y ejecutada localmente mediante el runtime de .NET, conectándose a la base de datos y exponiendo la consola interactiva de **Scalar** para la validación funcional de cada uno de los Bounded Contexts del sistema:

| Bounded Context | Artefacto / Controlador | Descripción de la Ejecución | Evidencia |
| :--- | :--- | :--- | :---: |
| **Trips** | `TripsController.cs` | Ejecución y prueba de endpoints POST/GET para la creación de viajes escolares e inspección de estado de recorrido (`/api/v1/trips`). | ![Scalar Trips](../assets/chapter-5/scalar-api-evidence-sprint-3.png) |
| **Tracking** | `TrackingController.cs` | Recepción de eventos de geolocalización e inspección de paso por puntos de control en ruta. | ![Scalar Tracking](../assets/chapter-5/scalar-tracking-sprint-3.png) |
| **Subscriptions** | `SubscriptionsController.cs` | Validación de planes de suscripción, contratos activos y gestión de pagos del servicio. | ![Scalar Subscriptions](../assets/chapter-5/salar-subscriptions-sprint-3.png) |
| **Students** | `StudentsController.cs` | Consulta del catálogo de estudiantes asignados por ruta y centro educativo asociado. | ![Scalar Students](../assets/chapter-5/scalar-student-sprint-3.png) |
| **Profiles** | `ProfilesController.cs` | Administración de perfiles de usuario, roles y datos de los actores del sistema. | ![Scalar Profiles](../assets/chapter-5/scalar-profile-sprint-3.png) |
| **Fleet / Fleets** | `VehiclesController.cs` | Validación de consultas HTTP GET para el listado de unidades móviles, capacidad operativa y placa. | ![Scalar Fleet](../assets/chapter-5/scalar-fleet-sprint-3.png) |
| **Drivers** | `DriversController.cs` | Validación de fichas de conductores, categorías de licencia de conducir y disponibilidad. | ![Scalar Drivers](../assets/chapter-5/scalar-driver-sprint-3.png) |
| **Dashboard** | `DashboardController.cs` | Obtención de métricas consolidadas, contadores de viajes y estado operativo general. | ![Scalar Dashboard](../assets/chapter-5/scalar-dashboard-sprint-3.png) |
| **Companies / Management** | `CompaniesController.cs` | Registro y consulta de entidades corporativas y centros educativos asociados al servicio. | ![Scalar Companies](../assets/chapter-5/scalar-companies-sprint-3.png) |
| **Attendance** | `AttendanceController.cs` | Prueba funcional del endpoint PUT para actualización rápida del estado de abordaje (`on_board`, `absent`). | ![Scalar Attendance](../assets/chapter-5/scalar-attendance-sprint-3.png) |
| **Assignments** | `AssignmentsController.cs` | Asignación de vehículos, conductores y rutas a los diferentes centros escolares. | ![Scalar Assignments](../assets/chapter-5/scalar-assignments-sprint-3.png) |
| **Analytics** | `AnalyticsController.cs` | Generación de reportes estadísticos de puntualidad, asistencia y rendimiento de rutas. | ![Scalar Analytics](../assets/chapter-5/scalar-analytics-sprint-3.png) |
| **Alerts** | `AlertsController.cs` | Gestión y despacho de notificaciones y alertas en tiempo real para padres y administradores. | ![Scalar Alerts](../assets/chapter-5/scalar-alerts-sprint-3.png) |

#### **5.2.3.6. Services Documentation Evidence for Sprint Review**

Los servicios RESTful fueron formalmente implementados y documentados empleando la especificación **OpenAPI (v3)** generada dinámicamente e interactiva mediante **Scalar (Scalar API Reference)** en ASP.NET Core:

| Bounded Context | HTTP Verbo | Ruta del Endpoint (Sintaxis) | Parámetros Requeridos | Códigos HTTP Retornados | Resumen y Ejemplo de Payload / Respuesta |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **Trips** | `POST` | `/api/v1/trips` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra el inicio de un viaje escolar asignado a ruta y conductor.<br>`{"code": "000-000", "routeName": "Ruta de prueba", "vehiclePlate": "000-000", "driverName": "Diana Pareja", "school": "Escuela primeros pasos", "district": "San Miguel", "shift": "Morning", "startTime": "6:00 am", "estimatedEndTime": "6:30 am", "capacity": 1}` |
| **Trips** | `GET` | `/api/v1/trips` | N/A | `200 OK` | Retorna el listado consolidado de todos los viajes registrados en el sistema. |
| **Trips** | `GET` | `/api/v1/trips/{id}` | Path: `id` (int) | `200 OK`<br>`404 Not Found` | Retorna los detalles de un viaje activo, paradas pendientes y estado de avance. |
| **Tracking** | `POST` | `/api/v1/Tracking` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra eventos de geolocalización y velocidad en ruta.<br>`{"tripId": 1, "vehicleId": 1, "initialLatitude": -12.0772, "initialLongitude": -77.0865, "speed": 45.5}` |
| **Subscriptions** | `GET` | `/api/v1/Subscriptions/plans` | N/A | `200 OK` | Retorna el catálogo de planes de suscripción disponibles.<br>`[{"id": 1, "name": "Starter", "price": 299, "type": 0, "isActive": true}, {"id": 2, "name": "Plan Pro", "price": 799, "type": 1, "isActive": true}]` |
| **Subscriptions** | `POST` | `/api/v1/Subscriptions` | Body (JSON) | `200 OK`<br>`400 Bad Request` | Registra una nueva suscripción asociada a un usuario y plan.<br>`{"userId": 1, "planId": 1, "durationInMonths": 12, "paymentMethod": "Credit Card"}` |
| **Students** | `POST` | `/api/v1/Students` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra los datos de un estudiante, su colegio y apoderado.<br>`{"firstName": "Mateo", "lastName": "Pareja", "grade": "5th Primary", "schoolName": "Escuela Primeros Pasos", "guardianFullName": "Gabriela Caceres", "guardianPhone": "+51987654321", "guardianRelationship": "Mother", "pickupAddress": "Av. La Marina 1500"}` |
| **Profiles** | `POST` | `/api/v1/Profiles` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Administra y crea perfiles de usuario y roles del sistema.<br>`{"firstName": "Diana", "lastName": "Pareja", "legalName": "Children Path S.A.C.", "licenseExpiry": "2028-12-31T00:00:00Z", "licenseNumber": "Q12345678", "phone": "+51987654321", "role": "Administrator", "taxId": "20601234567", "relationship": "Parent"}` |
| **Fleet** | `POST` | `/api/v1/Fleet` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra una unidad vehicular vinculada a flota y ruta.<br>`{"plateNumber": "ABC-123", "brand": "Mercedes-Benz", "model": "Sprinter", "capacity": 25, "fleetId": 1, "driverName": "Carlos Perez", "routeName": "Ruta Norte", "assignedStudents": 20}` |
| **Fleets** | `POST` | `/api/v1/Fleets` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra agrupaciones o contenedores lógicos de flotas.<br>`{"name": "Flota Norte Principal"}` |
| **Drivers** | `POST` | `/api/v1/Drivers` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra fichas de conductores, licencias y puntuaciones.<br>`{"email": "carlos.driver@childrenpath.com", "fullName": "Carlos Perez Gomez", "licenseExpiry": "2029-05-15T00:00:00Z", "licenseNumber": "B98765432", "phone": "+51912345678", "safetyScore": 98, "punctualityScore": 95, "status": "Active"}` |
| **Dashboard** | `GET` | `/api/v1/Dashboard` | Query: `role` | `200 OK`<br>`400 Bad Request` | Obtiene métricas consolidadas y contadores operativos según rol.<br>`Parámetro requerido: ?role=company` |
| **Companies** | `POST` | `/api/v1/Companies` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra entidades corporativas y centros educativos asociados.<br>`{"legalName": "Transportes San Miguel S.A.C.", "commercialName": "SafeTransport", "ruc": "20609876541", "status": "Active", "plan": "Enterprise", "planLimitVehicles": 10, "planLimitStudents": 250, "adminName": "Luis Huaco", "adminEmail": "admin@safetransport.com", "phone": "+51999888777", "address": "Av. Universitaria 1801", "operatingDistricts": ["San Miguel", "Surco"]}` |
| **Company Management** | `GET` | `/api/v1/CompanyManagement` | Query: `companyId` | `200 OK`<br>`404 Not Found` | Resumen completo del dashboard de gestión corporativa.<br>`Parámetro requerido: ?companyId=1` |
| **Attendance** | `POST` | `/api/v1/Attendance` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra y actualiza el estado de abordaje y asistencia.<br>`{"studentId": 1, "tripId": 1, "location": "Parada Principal San Miguel", "absenceReason": null, "isAbsenceJustified": false}` |
| **Assignments** | `POST` | `/api/v1/Assignments` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Asigna vehículos, conductores y rutas a estudiantes.<br>`{"studentCode": "EST-2026-001", "studentName": "Mateo Pareja", "grade": "5th Primary", "guardianName": "Gabriela Caceres", "routeCode": "RT-01", "routeName": "Ruta Escolar", "vehiclePlate": "ABC-123", "driverName": "Carlos Perez", "shift": "Morning", "pickupPoint": "Av. La Marina 1500", "pickupWindow": "07:00 AM", "capacityUsage": 1, "notes": "Asignación prioritaria"}` |
| **Analytics** | `POST` | `/api/v1/Analytics/reports` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Genera reportes estadísticos y métricas de rendimiento.<br>`{"type": "Punctuality", "period": "Monthly"}` |
| **Analytics** | `GET` | `/api/v1/analyticsDashboard` | N/A | `200 OK` | Obtiene el panel analítico general de la plataforma. |
| **Alerts** | `POST` | `/api/v1/Alerts` | Body (JSON) | `201 Created`<br>`400 Bad Request` | Registra y despacha una alerta o notificación en tiempo real.<br>`{"tripId": 1, "type": "Delay", "priority": "High", "message": "Retraso de 10 min por tráfico en ruta", "recipient": "Parents", "channel": "Push Notification"}` |
| **Alerts** | `PATCH` | `/api/v1/Alerts/{id}/resolve` | Path: `id` | `200 OK`<br>`404 Not Found` | Actualiza el estado de una alerta a resuelta dentro del sistema. |

- **URL del Repositorio de Web Services:** [[https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend/tree/develop)]

- **Commits Clave de Documentación OpenAPI / Scalar:** `e2a417c` (controladores Trips y esquemas), `48db019` (Company controllers), y commit de integración de Scalar en `Properties` y `Program.cs`.
  
#### **5.2.3.7. Software Deployment Evidence for Sprint Review**

A continuación, se detalla el estado de despliegue y disponibilidad operativa de los componentes durante el ciclo del Sprint 3:

| Componente | Plataforma / Infraestructura | Entorno | URL Pública / Acceso | Evidencia de Operación |
| :--- | :--- | :---: | :--- | :--- |
| **RESTful Web Services API** | Localhost / Docker Container (Kestrel) | Desarrollo / Staging | `http://localhost:5000/scalar/v1` | API ASP.NET Core ejecutándose con Scalar API Reference activo, validando endpoints transaccionales contra base de datos relacional. |
| **Frontend Web Application** (Actualización v0.3.0) | Firebase Hosting | Staging | [https://children-path-4d5c3.web.app/](https://children-path-4d5c3.web.app/) | Despliegue continuo con ajustes en rutas y componentes de preparación para conexión al backend. |

#### **5.2.3.8. Team Collaboration Insights during Sprint**

Durante el presente Sprint, el equipo de desarrollo aplicó una estrategia de colaboración basada en **GitFlow** y la división modular por **Bounded Contexts (DDD)** para garantizar la concurrencia eficiente y evitar conflictos de integración en el repositorio de Web Services.

##### **1. Dinámica de Trabajo y Distribución de Responsabilidades**
* **Arquitectura y Modelado de Datos (Backend .NET Core):** Las responsabilidades del desarrollo de servicios RESTful y entidades de dominio se distribuyeron equitativamente entre los integrantes del equipo. Por ejemplo, la implementación del Bounded Context de *Trips* y su integración con el pipeline de arquitectura permitió estructurar el patrón base de controladores, repositorios y el uso del patrón *Result*.
* **Estandarización de Endpoints y Documentación OpenAPI (Scalar):** La integración de la documentación interactiva se configuró de forma colaborativa en los archivos de configuración de ASP.NET Core, permitiendo que cada miembro documentara los controladores de sus respectivos módulos asignados (como *Trips*, *Companies*, *Attendance*, *Tracking*, entre otros).
* **Control de Versiones y Ramas:** Se utilizó un flujo de trabajo estructurado mediante ramas de características (`feature/...`) orientadas a tareas específicas, fusionándose posteriormente hacia la rama `develop` mediante Pull Requests revisadas de forma cruzada por los integrantes del equipo.

##### **2. Evidencias de Analíticos y Commits en GitHub**
A continuación, se presentan las métricas de colaboración y actividad del repositorio, reflejando la participación activa de los miembros en la construcción de los Web Services:

* **Gráfico de Analíticos de Contribución (Insights / Network):**  
  <img src="../assets/chapter-5/evidence-backend-sprint-3.png" alt="Evidencia de Ejecución de Endpoints Backend en Scalar">
  ** Resumen de commits, aportes de código y líneas de código aportadas por los integrantes del equipo en el repositorio de Web Services (`children-path-backend`).
  

* **Historial de Commits Clave:**
  * `e2a417c` — Implementación inicial de controladores, entidades y esquemas para el Bounded Context de *Trips*.
  * `48db019` — Desarrollo y configuración de controladores y modelos de gestión corporativa (*Companies* y *Company Management*).
  * Integración global de OpenAPI y Scalar en los archivos de configuración de ASP.NET Core para la documentación automatizada de todos los microservicios y contextos del sistema.
 
##### **Lecciones Aprendidas y Prácticas de Ingeniería**

| Insight | Descripción |
| :--- | :--- |
| **Arquitectura Limpia y DDD por Bounded Contexts:** | La separación modular de la solución .NET en contextos independientes (`Trips`, `Fleet`, `Attendance`, `Students`, `Companies`, `Tracking`, `Alerts` y `Analytics`) con sus propias capas de dominio, aplicación e infraestructura permitió una asignación clara de responsabilidades y evitó conflictos en el control de versiones al trabajar de forma simultánea. |
| **Persistencia Transaccional con Entity Framework Core:** | La estandarización en el uso de repositorios base y mapeos relacionales estructurados facilitó la transición desde los datos simulados hacia una base de datos relacional robusta, garantizando la integridad de las operaciones transaccionales. |
| **Documentación OpenAPI Automatizada con Scalar:** | Integrar la referencia interactiva de API mediante Scalar permitió estandarizar la especificación de los endpoints RESTful, facilitando la verificación de contratos de carga útil y códigos de estado HTTP de manera directa. |
| **Integración Progresiva del Frontend con la API Real:** | Conectar de manera progresiva los componentes y tiendas Pinia de la aplicación web con los nuevos endpoints transaccionales del backend aseguró una transición fluida y validó la operatividad completa de los flujos del sistema. |

### **5.2.4. Sprint 4**

En esta sección se registra y detalla el avance alcanzado durante el Sprint 4 en términos de incremento de producto y trabajo colaborativo del equipo de **Children Path**, consolidando el cierre funcional del ecosistema web (Backend RESTful, Frontend y Landing Page).

#### **5.2.4.1. Sprint Planning 4**

Durante el Sprint 4, el equipo planificó, ejecutó y desplegó en producción la **versión final consolidada** de la plataforma **Children Path**, cerrando el ciclo de madurez del producto iniciado en sprints anteriores. El enfoque primordial de este incremento consistió en integrar de extremo a extremo los cuatro componentes del ecosistema —**Landing Page institucional**, **Frontend Web Application**, **Backend RESTful API** y **Base de Datos relacional**— sobre infraestructura en la nube, garantizando disponibilidad continua, comunicación cifrada mediante HTTPS y trazabilidad transaccional completa.

El alcance priorizó los siguientes frentes: (1) **consolidación del contexto IAM**, incorporando el flujo completo de inicio de sesión, registro de usuarios y control de acceso basado en roles (RBAC) sobre los endpoints y las vistas del frontend; (2) **cierre y refactorización integral de los Bounded Contexts del backend**, activando los módulos de **Alerts**, **Analytics**, **Tracking** y **Dashboard**, además de completar **Attendance**, **Subscriptions**, **Assignments**, **Students**, **Drivers** y **Fleet**, junto con la estandarización transversal del núcleo **Shared**; (3) **despliegue productivo del backend** y su base de datos **MySQL** en infraestructura cloud, sustituyendo por completo el entorno local; (4) **cierre de la Landing Page** incorporando la sección del equipo, vistas previas de la aplicación móvil, secciones legales y correcciones finales de accesibilidad WCAG; y (5) **pruebas integrales** de punta a punta sobre el ecosistema desplegado, validando el flujo operativo completo del usuario.

| **Sprint #** | Sprint 4 |
| :--- | :--- |
| **Sprint Planning Background** | |
| **Date** | 2026-11-15 |
| **Time** | 09:00 PM |
| **Location** | Reunión virtual vía Google Meet |
| **Prepared By** | Huaco Oliva, Luis Alonso |
| **Attendees (to planning meeting)** | Huaco Oliva, Luis Alonso / Pareja Cáceres, Diana / Soto, Brandon |
| **Sprint n – 1 Review Summary** | Entrega del backend RESTful en ASP.NET Core con los primeros Bounded Contexts funcionales (Trips, Fleet, Companies, Students, Attendance, Alerts, Analytics), documentación interactiva con Scalar/OpenAPI y conexión progresiva del Frontend con los endpoints reales. Como retroalimentación, se destacó la importancia de alinear los objetivos del sprint al valor ofrecido a cada segmento y completar el despliegue en la nube junto con los módulos pendientes. |
| **Sprint n – 1 Retrospective Summary** | Se acordó priorizar el despliegue productivo del backend y la base de datos MySQL en la nube para eliminar la dependencia del entorno local, así como redistribuir el trabajo entre los tres integrantes para cerrar IAM, Tracking, Dashboard, Attendance, Subscriptions, Assignments, Students, Drivers, Fleet, Alerts y Analytics, y ejecutar una ronda final de pruebas de humo integrales antes del cierre. |
| **Sprint Goal & User Stories** | |
| **Sprint 4 Goal** | **Our focus is on** offering visitors a complete and accessible informational portal, and providing school transport companies, drivers, and families with the full online Children Path experience, including secure account access, operational alerts, and performance reports.<br><br>**We believe it delivers** greater confidence to prospective visitors and a ready-to-use, secure, all-in-one solution to school transport operators, administrators, drivers, and parents, centralizing daily operations and service communication across any device.<br><br>**This will be confirmed when** visitors can browse the public portal with full service details, and real users can sign up, sign in according to their role, complete end-to-end operational workflows, receive alerts, and review performance reports with continuous online availability. |
| **Sprint 4 Velocity** | 22 Story Points |
| **Sum of Story Points** | 22 Story Points (US15: 2 SP, US19: 2 SP, US37: 2 SP, US39: 3 SP, US48: 3 SP, US55: 3 SP, US71: 5 SP, US74: 2 SP) |

#### **5.2.4.2. Aspect Leaders and Collaborators**

Para coordinar el cierre integral de **Children Path** durante el Sprint 4 con un equipo de tres integrantes, se definieron cinco aspectos clave alineados al alcance funcional y técnico del incremento, los cuales estructuran la posterior asignación de tareas en el Sprint Backlog:

1. **IAM, Alerts & Analytics:** consolidación de la autenticación, autorización basada en roles (RBAC) y activación de los módulos de alertas operativas y reportes analíticos junto con el núcleo transversal `Shared`.
2. **Attendance, Assignments & Subscriptions:** implementación, refactorización bajo DDD/CQRS e integración con el frontend de los contextos de control de asistencia/abordajes, asignación de rutas y gestión de planes, facturas y métodos de pago.
3. **Students, Drivers & Fleet:** implementación, refactorización e integración de los contextos encargados del padrón de estudiantes, gestión de conductores y administración de la flota vehicular.
4. **Tracking, Dashboard & Cloud Deployment:** consolidación del seguimiento en tiempo real, panel operativo general, refactorización de módulos transversales y despliegue productivo de la API y base de datos MySQL en la nube.
5. **Landing Page Closure & E2E Validation:** cierre del portal público (sección del equipo, vistas previas móviles, secciones legales, video *About-the-Product* y ajustes de accesibilidad WCAG) junto con las pruebas integrales de punta a punta sobre el ecosistema desplegado.

En la siguiente *Leadership-and-Collaboration Matrix (LACX)* se identifica al líder (**L**) y a los colaboradores (**C**) por cada aspecto:

| Team Member (Last Name, First Name) | GitHub Username | IAM, Alerts & Analytics<br>Leader (L) / Collaborator (C) | Attendance, Assignments & Subscriptions<br>Leader (L) / Collaborator (C) | Students, Drivers & Fleet<br>Leader (L) / Collaborator (C) | Tracking, Dashboard & Cloud Deployment<br>Leader (L) / Collaborator (C) | Landing Page Closure & E2E Validation<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Huaco Oliva, Luis Alonso | `perghormaru-pixel` | **L** | C | C | **L** | C |
| Pareja Cáceres, Diana | `DianaParejaCaceres` | C | **L** | C | C | C |
| Soto, Brandon | `Brandon1677` | C | C | **L** | C | **L** |

**Leyenda:** L = Leader (Líder) | C = Collaborator (Colaborador)

#### **5.2.4.3. Sprint Backlog 4**

Durante el Sprint 4, el objetivo principal del equipo se centró en consolidar e integrar de extremo a extremo la versión final de **Children Path** —publicando la aplicación web en **Firebase Hosting** y el Landing Page institucional en **GitHub Pages**, cerrando los Bounded Contexts pendientes de la API RESTful en ASP.NET Core (.NET 10) (`IAM`, `Alerts`, `Analytics`, `Tracking`, `Dashboard`, `Attendance`, `Assignments`, `Subscriptions`, `Students`, `Drivers`, `Fleet` y el núcleo `Shared`) y configurando el despliegue en la nube del backend junto con la base de datos relacional **MySQL en Microsoft Azure**—. A continuación, se presenta el enlace al tablero de control, su evidencia visual y la descomposición en tareas de ingeniería:

* **Enlace al Board del Sprint (Trello):** [Children Path - Sprint 4 (Trello)](https://trello.com/invite/b/6b0cff7c9ebc316fc007d0a4/ATTI98c96f156f7048441964b2faa5400f9eCCE38BB8/children-path-sprint-4)
* **Evidencia del Board (Sprint Board Screenshot):**

<p align="center">
  <img src="../assets/chapter-5/sprint-4-trello.png" width="85%" alt="Sprint 4 Board Screenshot">
</p>

A continuación, se detalla la descomposición de las Historias de Usuario asignadas al Sprint 4 y las tareas transversales de arquitectura, seguridad y despliegue en múltiples *Engineering Tasks* (tareas de ingeniería), con estimaciones acotadas entre 4 y 8 horas y su estado de ejecución:

<table width="100%">
  <thead>
    <tr>
      <th style="text-align:center">Sprint #</th>
      <th colspan="7" style="text-align:left">Sprint 4</th>
    </tr>
    <tr>
      <th colspan="2" style="text-align:center">User Story</th>
      <th colspan="6" style="text-align:center">Work-Item / Task</th>
    </tr>
    <tr>
      <th style="width: 8%; text-align:center">Story Id</th>
      <th style="width: 18%; text-align:center">Story Title</th>
      <th style="width: 7%; text-align:center">Task Id</th>
      <th style="width: 18%; text-align:center">Task Title</th>
      <th style="width: 27%; text-align:center">Task Description</th>
      <th style="width: 6%; text-align:center">Estimation (Hours)</th>
      <th style="width: 10%; text-align:center">Assigned To</th>
      <th style="width: 6%; text-align:center">Status<br>(To-do / In-Process / To-Review / Done)</th>
    </tr>
  </thead>
  <tbody>
    <!-- US15 -->
    <tr>
      <td rowspan="3" align="center" style="font-weight:bold; vertical-align:middle">US15</td>
      <td rowspan="3" style="vertical-align:middle">Registrar ausencia</td>
      <td align="center">TK01</td>
      <td>Attendance Domain &amp; CQRS Refactor</td>
      <td>Consolidar agregados, comandos y reglas de dominio del Bounded Context <code>Attendance</code> para soportar el registro y trazabilidad de ausencias.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK02</td>
      <td>Attendance Persistence &amp; REST Endpoints</td>
      <td>Configurar mapeos en EF Core sobre MySQL y exponer endpoints RESTful en <code>AttendanceController</code> validados en Scalar.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK03</td>
      <td>Frontend Absence Recording Integration</td>
      <td>Conectar la vista de control de asistencia en Vue 3 con los endpoints reales para registrar ausencias y actualizar estados en tiempo real.</td>
      <td align="center">4h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <!-- US19 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US19</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar ruta asignada</td>
      <td align="center">TK04</td>
      <td>Assignments Domain, Queries &amp; Commands</td>
      <td>Implementar el modelo de dominio, repositorios, consultas y comandos CQRS del Bounded Context <code>Assignments</code> bajo Clean Architecture.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK05</td>
      <td>Assignments API &amp; Route View Integration</td>
      <td>Exponer los endpoints REST de asignaciones y conectar la vista de rutas asignadas en el frontend web.</td>
      <td align="center">6h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <!-- US37 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US37</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar estados de los vehículos</td>
      <td align="center">TK06</td>
      <td>Fleet &amp; Drivers Backend Refactoring</td>
      <td>Completar y refactorizar los Bounded Contexts <code>Fleet</code> y <code>Drivers</code> bajo DDD/CQRS con persistencia relacional en MySQL.</td>
      <td align="center">8h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK07</td>
      <td>Vehicle Status Endpoints &amp; Frontend Sync</td>
      <td>Exponer y conectar los servicios de consulta de estado vehicular en las vistas operativas de flota del frontend en Vue 3.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <!-- US39 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US39</td>
      <td rowspan="2" style="vertical-align:middle">Alertas de desviación</td>
      <td align="center">TK08</td>
      <td>Alerts Domain Rules &amp; Persistence</td>
      <td>Activar y completar las entidades, servicios de aplicación y persistencia del Bounded Context <code>Alerts</code> para incidencias y desviaciones.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK09</td>
      <td>Alerts REST API &amp; Frontend Notifications</td>
      <td>Conectar el panel de alertas operativas del frontend con los endpoints reales del módulo <code>Alerts</code>.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <!-- US48 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US48</td>
      <td rowspan="2" style="vertical-align:middle">Resumen general</td>
      <td align="center">TK10</td>
      <td>Analytics &amp; Dashboard Query Services</td>
      <td>Implementar los servicios de consulta y consolidación de métricas en los Bounded Contexts <code>Analytics</code> y <code>Dashboard</code>.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK11</td>
      <td>Operational Dashboard Frontend Connection</td>
      <td>Integrar las tarjetas de indicadores clave y reportes de desempeño en Vue 3 con datos reales desde la API.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <!-- US55 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US55</td>
      <td rowspan="2" style="vertical-align:middle">Visualizar ubicación en tiempo real de mi hijo</td>
      <td align="center">TK12</td>
      <td>Tracking Bounded Context Implementation</td>
      <td>Implementar el dominio, persistencia y endpoints REST del Bounded Context <code>Tracking</code> para el seguimiento de recorridos activos.</td>
      <td align="center">8h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK13</td>
      <td>Live Tracking View Integration</td>
      <td>Enlazar la vista de monitoreo y ubicación en tiempo real del frontend web con los endpoints de <code>Tracking</code>.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <!-- US71 -->
    <tr>
      <td rowspan="2" align="center" style="font-weight:bold; vertical-align:middle">US71</td>
      <td rowspan="2" style="vertical-align:middle">Accesibilidad del Landing Page (a11y)</td>
      <td align="center">TK14</td>
      <td>WCAG Accessibility &amp; Contrast Audit</td>
      <td>Aplicar correcciones finales de accesibilidad WCAG (atributos ARIA, contraste mínimo y navegación por teclado) en el Landing Page.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK15</td>
      <td>Mobile App Previews &amp; Responsive Fixes</td>
      <td>Integrar las vistas previas de la aplicación móvil y corregir ajustes visuales responsive en las secciones del portal público.</td>
      <td align="center">4h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <!-- US74 -->
    <tr>
      <td rowspan="1" align="center" style="font-weight:bold; vertical-align:middle">US74</td>
      <td rowspan="1" style="vertical-align:middle">Acceder a términos, privacidad y políticas legales</td>
      <td align="center">TK16</td>
      <td>Legal Policies &amp; Team Section Closure</td>
      <td>Completar las secciones legales (términos, privacidad y código de ética) y finalizar la sección del equipo en el Landing Page.</td>
      <td align="center">4h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <!-- TRANSVERSAL TASKS (GENERAL CONSTRAINTS) -->
    <tr>
      <td rowspan="7" align="center" style="font-weight:bold; vertical-align:middle">-</td>
      <td rowspan="7" style="vertical-align:middle">Tareas transversales de arquitectura, seguridad, gestión comercial y despliegue productivo</td>
      <td align="center">TK17</td>
      <td>IAM Context &amp; RBAC Security</td>
      <td>Consolidar el Bounded Context <code>IAM</code> (registro, inicio de sesión, JWT y control de acceso basado en roles RBAC) en endpoints y vistas del frontend.</td>
      <td align="center">8h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK18</td>
      <td>Subscriptions Bounded Context (DDD/CQRS)</td>
      <td>Implementar agregados <code>Plan</code> y <code>Subscription</code>, facturación, métodos de pago y endpoints REST/dashboard conectados al módulo de suscripciones en Vue 3.</td>
      <td align="center">8h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK19</td>
      <td>Students Backend Completion &amp; Integration</td>
      <td>Completar y refactorizar el Bounded Context <code>Students</code> en .NET e integrar el padrón escolar con el frontend web.</td>
      <td align="center">6h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK20</td>
      <td>Shared Kernel &amp; Cross-Context Refactor</td>
      <td>Estandarizar el núcleo <code>Shared</code>, <code>AppDbContext</code> y <code>Program.cs</code>, completando la refactorización del resto de Bounded Contexts de la plataforma.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK21</td>
      <td>Frontend &amp; Landing Page Deployment</td>
      <td>Desplegar y validar en producción la aplicación web en <strong>Firebase Hosting</strong> y el Landing Page institucional en <strong>GitHub Pages</strong> bajo HTTPS.</td>
      <td align="center">4h</td>
      <td>Soto, Brandon</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK22</td>
      <td>Backend API &amp; Azure MySQL Deployment</td>
      <td>Aprovisionar el servidor flexible <strong>Azure Database for MySQL 8.4</strong> (<code>my-children-path-basedata</code>) y desplegar en producción la API RESTful (.NET 10) sobre <strong>Azure Container Apps</strong> (<code>children-path-api</code>) en la región Chile Central.</td>
      <td align="center">6h</td>
      <td>Huaco Oliva, Luis Alonso</td>
      <td align="center">Done</td>
    </tr>
    <tr>
      <td align="center">TK23</td>
      <td>End-to-End Integration Smoke Testing</td>
      <td>Ejecutar pruebas integrales de punta a punta validando autenticación, flujos operativos, alertas, analítica y portal público sobre los entornos publicados en Azure, Firebase Hosting y GitHub Pages.</td>
      <td align="center">4h</td>
      <td>Pareja Cáceres, Diana</td>
      <td align="center">Done</td>
    </tr>
  </tbody>
</table>

#### **5.2.4.4. Development Evidence for Sprint Review**

Durante el Sprint 4 se registraron avances sustanciales en los tres productos de software del ecosistema **Children Path**, consolidando la arquitectura completa de servicios RESTful, la integración con la aplicación web y el mantenimiento final del portal público:

* **Web Services (`children-path-backend`):** se completó la implementación bajo **DDD** y **Clean Architecture** de los Bounded Contexts pendientes —`IAM`, `Tracking`, `Dashboard`, `Subscriptions`, `Assignments`, `Attendance`, `Drivers`, `Students` y `Fleet`—, se activaron las consultas y snapshots de `Alerts` y `Analytics`, se estandarizó el núcleo transversal `Shared` y se ejecutó una refactorización integral sobre todos los contextos (`Companies`, `Trips`, `Profiles` y los módulos anteriores) para unificar contratos, persistencia en EF Core y controladores REST.
* **Web Application (`children-path-web-application`):** se integraron los servicios y stores de Pinia con los endpoints reales del backend, se aplicaron correcciones orientadas al entorno productivo, se depuraron líneas de código obsoletas y se consolidó la versión de lanzamiento `release/3.0.0` hacia `main`.
* **Landing Page (`children-path-website`):** se sincronizó la rama de desarrollo hacia producción (`main`) y se ejecutaron depuraciones de seguridad y recursos estáticos para dejar estable la publicación del portal institucional.

A continuación, se presentan las principales evidencias visuales de los avances consolidados en los tres productos durante la iteración:

* **Figura 5.10:** *Arquitectura completa de servicios RESTful y Bounded Contexts documentados en Scalar (OpenAPI).*

![Figura 5.10](../assets/chapter-5/4-sprint-iam.png)

* **Figura 5.11:** *Vista operativa de la aplicación web integrada con los endpoints del backend (Dashboard).*

![Figura 5.11](../assets/chapter-5/4-sprint-frontend-dashboard.png)

* **Figura 5.12:** *Versión final publicada del Landing Page institucional de Children Path.*

![Figura 5.12](../assets/chapter-5/4-sprint-landing-page-home.png)

* **Figura 5.13:** *Esquema relacional y persistencia de datos generados por Entity Framework Core en MySQL (`childrenpath_db`).*

![Figura 5.13](../assets/chapter-5/4-sprint-mysql.png)

A continuación, se presenta el registro de los principales *commits* efectuados por el equipo en cada repositorio durante la iteración:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `fa9cab4` | Merge branch 'feature/fixing-some-bounded-contexts' into develop | Integración de la refactorización transversal de los Bounded Contexts del backend hacia la rama de desarrollo y consolidación en `main`. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `6edcc1e` | feat: adding a depedencies dashboard | Registro de dependencias y servicios de aplicación correspondientes al Bounded Context `Dashboard` en el contenedor de inyección de dependencias. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `6197029` | refactor(drivers): refactor Drivers | Estandarización de estructura, servicios y contratos del Bounded Context `Drivers` para alinearlo con el resto de la plataforma. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `e9bddcc` | refactor(profiles): refactor profile controller | Ajustes en el controlador REST de `Profiles` para homogenizar rutas, respuestas HTTP y manejo de recursos. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `886c04a` | refactor(trips): refactor trips | Refactorización de componentes del Bounded Context `Trips` para mantener compatibilidad con los cambios transversales de persistencia y seguridad. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `db82a6b` | refactor(Company): refactor company bounded context | Actualización de reglas y capas del Bounded Context `Companies` conforme a los estándares del proyecto. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `9cc19a1` | refactor(students): refactor students bounded context | Refinamiento del Bounded Context `Students` para asegurar coherencia en consultas, comandos y mapeos. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `9e343d6` | refactor(Attendance): refactor attendance | Ajustes de integración y lectura sobre el Bounded Context `Attendance` para su consumo directo desde el frontend. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `13c65f5` | refactor(tracking): refactor bounded context tracking | Reestructuración de capas y consultas en el Bounded Context `Tracking` para estabilizar el seguimiento de rutas activas. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `209d5ae` | refactor(fleet): refactor bounded context fleet | Refactorización del Bounded Context `Fleet` para unificar la gestión de unidades y compatibilidad entre conductores independientes y empresas. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `d9501de` | refactor(Dashboard): refactor dashboard queries | Optimización de las consultas de resumen operativo en el Bounded Context `Dashboard`. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `42c1567` | refactor(Assignments): refactor assignment to read | Adecuación de operaciones de lectura en el Bounded Context `Assignments` para exponer rutas y asignaciones activas. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `bf805da` | refactor(Alert): refactor Alert queries | Ajuste de las consultas del Bounded Context `Alerts` para la recuperación de incidencias y notificaciones operativas. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `a7b628e` | refactor(Analytics): refactor analytics bounded context | Refactorización integral del Bounded Context `Analytics` para consolidar reportes e indicadores de desempeño. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `14f0d93` | refactor(IAM): refactor authenticated | Refinamiento de los flujos de autenticación y autorización basada en roles dentro del Bounded Context `IAM`. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `b8597fa` | feat(Dashboard): implement dashboard in appdbcontext | Integración de las configuraciones y entidades de `Dashboard` dentro del contexto principal `AppDbContext`. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `8c3e3b6` | feat(Alert): create Alert Dashboard Snapshot | Implementación del modelo de instantánea (`Alert Dashboard Snapshot`) para resumir alertas en el panel administrativo. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `1bfad16` | feat(Alert): create Alert Dashboard Query Service | Creación del servicio de consulta de alertas para alimentar el dashboard operativo con métricas actualizadas. | 27/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `d1b5597` | Merge branch 'feature/advancing-and-refactoring-iam' into develop | Integración de los avances y refactorizaciones del módulo de seguridad y autenticación (`IAM`). | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `fb68f45` | Merge pull request #8 from upc-202620-1asi0730-8084-Creatividad/feature/subscriptions | Incorporación completa del Bounded Context `Subscriptions` al código base mediante Pull Request #8. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `65197a8` | feat(subscriptions): implement SubscriptionsController endpoints and register DI | Implementación de los endpoints REST en `SubscriptionsController` y registro de servicios y repositorios en `Program.cs`. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `0659c41` | feat(subscriptions): add REST and dashboard resources and assemblers | Creación de recursos DTO de entrada/salida y assemblers de transformación para endpoints REST y dashboard de suscripciones. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `0bd2554` | feat(subscriptions): add plan and subscription commands and command services | Implementación de comandos y servicios de comando CQRS para gestión de planes, cambios de suscripción, pagos y facturación. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `9cda086` | feat(subscriptions): implement PlanRepository and SubscriptionRepository with EF Core | Desarrollo de los repositorios de persistencia `PlanRepository` y `SubscriptionRepository` usando Entity Framework Core. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `17551a3` | feat(subscriptions): add domain model, aggregates, entities, and EF Core configuration | Definición del modelo de dominio, agregados, entidades y configuración relacional EF Core para `Subscriptions`. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `66a64a4` | Merge pull request #7 from upc-202620-1asi0730-8084-Creatividad/feature/drivers | Integración completa del Bounded Context `Drivers` al código principal mediante Pull Request #7. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `ea71742` | feat(drivers): register driver-related services in the dependency injection container | Registro de servicios de comando, consulta y repositorios del módulo `Drivers` en el contenedor DI. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `d0faa89` | feat(drivers): implement DriverManagementController and enhance DriversController for improved driver management APIs | Implementación de `DriverManagementController` y ampliación de `DriversController` para exponer operaciones completas de conductores. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `4ab0801` | feat(drivers): implement DriverCommandService and DriverQueryService for driver management | Implementación de los servicios de aplicación CQRS (`DriverCommandService` y `DriverQueryService`) para gestionar conductores, turnos y reseñas. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `9218bd3` | Merge pull request #6 from upc-202620-1asi0730-8084-Creatividad/feature/students | Integración completa del Bounded Context `Students` mediante Pull Request #6. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `dae0148` | feat(students): implement student management controller with CRUD operations | Desarrollo del controlador REST de gestión de estudiantes con operaciones CRUD y resúmenes operativos. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `0556ca6` | feat(students): add EF Core repositories | Implementación de los repositorios EF Core para persistencia de estudiantes y registro de actividad escolar. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `a138010` | feat(students): add student aggregate model | Definición del agregado de dominio `Student`, entidades relacionadas y reglas de negocio del padrón escolar. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `632f74e` | fix(shared): fixing repositories | Corrección en las implementaciones base de repositorios dentro del núcleo transversal `Shared`. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `d32aef0` | Merge pull request #5 from upc-202620-1asi0730-8084-Creatividad/feature/assignments | Integración completa del Bounded Context `Assignments` mediante Pull Request #5. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `6a8271a` | feat(assignments): implement AssignmentsController endpoints and register DI | Implementación de endpoints REST en `AssignmentsController` y registro de dependencias en `Program.cs`. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `915f0d3` | feat(assignments): implement AssignmentRepository with EF Core | Desarrollo del repositorio de asignaciones de rutas y estudiantes con Entity Framework Core. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `3df82fc` | feat(assignments): add Assignment aggregate, value objects, and EF Core configuration | Creación del agregado `Assignment`, objetos de valor y configuración relacional de tablas en EF Core. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `728076a` | feat(tracking): advancing bounded context tracking | Avance en la lógica de dominio y servicios del Bounded Context `Tracking` para monitoreo de recorridos. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `7d56899` | feat(IAM): adding bounded context IAM | Incorporación de la estructura base y componentes de autenticación del Bounded Context `IAM`. | 25/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `f4496eb` | Merge branch 'feature/correction-and-advancing-analytics-bounded-context' into develop | Integración de correcciones y avances funcionales del Bounded Context `Analytics`. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `9b62d13` | Merge pull request #4 from upc-202620-1asi0730-8084-Creatividad/feature/Fleet | Integración completa del Bounded Context `Fleet` mediante Pull Request #4. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `e9bcf33` | feat(fleet): add FleetController and VehiclesController for fleet management APIs | Implementación de `FleetController` y `VehiclesController` para administrar flotas, vehículos y alertas de mantenimiento. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `090b401` | feat(fleet): add TransportFleet and Vehicle aggregates with command constructors | Definición de los agregados `TransportFleet` y `Vehicle` con constructores orientados a comandos CQRS. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `b013521` | Merge pull request #3 from upc-202620-1asi0730-8084-Creatividad/feature/attendance | Integración completa de la refactorización del Bounded Context `Attendance` mediante Pull Request #3. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `a43769f` | feat(attendance): implement AttendanceController endpoints and register DI | Exposición de endpoints RESTful en `AttendanceController` y registro de dependencias para el control de abordajes y ausencias. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-backend` | `main` | `5927fe1` | refactor(attendance): structure domain aggregate, entities, value objects and EF Core config | Reestructuración del agregado de dominio, entidades, objetos de valor y configuración EF Core en `Attendance`. | 24/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `develop` | `abaef07` | Fix: Delete strange and useless code lines | Depuración y limpieza de código residual en la aplicación web para mantener la estabilidad de compilación. | 26/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `develop` | `f70e6fa` | fix: fixing production | Ajustes de configuración y correcciones en el entorno productivo del frontend desplegado en Firebase Hosting. | 16/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `main` | `6422636` | Merge branch 'release/3.0.0' into main | Consolidación de la versión de lanzamiento `release/3.0.0` de la aplicación web en la rama principal `main`. | 13/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `main` | `5ebe979` | fix: fixing production | Corrección de compilación y rutas de entorno para asegurar la ejecución en producción del frontend en Vue 3. | 13/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `main` | `34c4b47` | Merge pull request #12 from upc-202620-1asi0730-8084-Creatividad/feature/trips | Integración de la conexión real del módulo `Trips` del frontend con la API RESTful mediante Pull Request #12. | 12/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `main` | `e40f1f1` | feat(trips): integrate Pinia store with live backend endpoints | Integración del store de Pinia del módulo de viajes con los endpoints reales del backend, reemplazando datos simulados. | 12/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-web-application` | `main` | `b8277e8` | feat(trips): connect TripsApi to backend REST endpoints | Conexión del cliente HTTP `TripsApi` hacia los endpoints transaccionales de la API RESTful en ASP.NET Core. | 12/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-website` | `main` | `f372285` | Merge branch 'main' of https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-website | Sincronización final de la rama principal del Landing Page para su publicación continua en GitHub Pages. | 29/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-website` | `main` | `24716e5` | Feat: Remove malicious font files | Eliminación de archivos tipográficos inseguros para sanear los recursos estáticos del portal institucional. | 13/11/2026 |
| `upc-202620-1asi0730-8084-Creatividad/children-path-website` | `main` | `cbb3b6e` | Merge branch 'develop' | Integración de los últimos cambios validados en `develop` hacia `main` en el repositorio del Landing Page. | 13/11/2026 |

#### **5.2.4.5. Execution Evidence for Sprint Review**

Esta sección presenta el resumen de lo alcanzado durante el Sprint 4 y la evidencia operativa de ejecución de los componentes del ecosistema **Children Path**. En esta iteración se consolidó la publicación de la aplicación web en **Firebase Hosting** (`https://children-path-4d5c3.web.app`) y del portal institucional en **GitHub Pages**, se completó e integró la refactorización integral de todos los Bounded Contexts del backend en ASP.NET Core (.NET 10) —incorporando seguridad y control de acceso en `IAM`, además de `Subscriptions`, `Assignments`, `Attendance`, `Students`, `Drivers`, `Fleet`, `Tracking`, `Dashboard`, `Alerts`, `Analytics`, `Companies`, `Profiles` y `Trips`— y se validaron sus contratos y códigos de respuesta HTTP mediante la interfaz interactiva de **Scalar / OpenAPI**.

**A. Visualización de Vistas del Sistema (Frontend y Landing Page)**

A continuación, se presentan las principales capturas de las vistas desplegadas que evidencian la integración funcional y los ajustes finales realizados durante el **Sprint 4**:

* **Figura 5.14:** *Portal público (Landing Page) desplegado en GitHub Pages con mejoras de accesibilidad, sección del equipo y políticas legales.*

<p align="center">
  <img src="../assets/chapter-5/4-sprint-landing-page.png" width="85%" alt="Sprint 4 Landing Page Screenshot">
</p>

* **Figura 5.15:** *Flujo de autenticación e inicio de sesión por rol (IAM) en la aplicación web desplegada en Firebase Hosting.*

<p align="center">
  <img src="../assets/chapter-5/4-sprint-login-evidence.png" width="85%" alt="Sprint 4 IAM Sign In Screenshot">
</p>

* **Figura 5.16:** *Panel operativo general (Dashboard), alertas activas y seguimiento en tiempo real (`Tracking`) conectados al backend.*

<p align="center">
  <img src="../assets/chapter-5/4-sprint-frontend-dashboard.png" width="85%" alt="Sprint 4 Dashboard and Live Tracking Screenshot">
</p>

* **Figura 5.17:** *Módulos de control de asistencia (`Attendance`) y gestión de asignaciones de ruta (`Assignments`) en operación.*

<p align="center">
  <img src="../assets/chapter-5/4-sprint-frontend-Attendance.png" width="85%" alt="Sprint 4 Attendance and Assignments Screenshot">
</p>

* **Figura 5.18:** *Gestión de flota vehicular (`Fleet`), conductores (`Drivers`) y estudiantes (`Students`).*

<p align="center">
  <img src="../assets/chapter-5/4-sprint-frontend-students.png" width="85%" alt="Sprint 4 Subscriptions and Fleet Screenshot">
</p>

**B. Validación de Servicios Backend y Endpoints (Scalar / OpenAPI)**

Durante el Sprint 4 se ejecutó la solución backend refactorizada en .NET 10 conectada a la base de datos relacional **MySQL**, verificando en la consola interactiva de **Scalar** las operaciones CRUD, las consultas de dashboard, las reglas de negocio y la autenticación de los Bounded Contexts consolidados:

| Bounded Context | Artefacto / Controlador | Descripción de la Ejecución | Evidencia |
| :--- | :--- | :--- | :---: |
| **IAM** | `AuthenticationController.cs` | Validación de registro, inicio de sesión (`POST /api/v1/authentication/sign-in`), emisión de tokens JWT y control de acceso basado en roles (RBAC). | <img src="../assets/chapter-5/4-sprint-iam.png" width="280" alt="Scalar IAM Evidence"> |
| **Subscriptions** | `SubscriptionsController.cs` | Prueba de endpoints REST y de dashboard para consulta de planes, gestión de suscripciones activas, facturación y métodos de pago. | <img src="../assets/chapter-5/4-sprint-Subscriptions.png" width="280" alt="Scalar Subscriptions Evidence"> |
| **Assignments** | `AssignmentsController.cs` | Validación de creación, actualización y consulta de asignaciones entre vehículos, conductores, rutas y estudiantes. | <img src="../assets/chapter-5/4-sprint-Assignments.png" width="280" alt="Scalar Assignments Evidence"> |
| **Attendance** | `AttendanceController.cs` | Prueba funcional de registro y corrección de estados de abordaje y ausencia escolar con persistencia en MySQL. | <img src="../assets/chapter-5/4-sprint-Attendance.png" width="280" alt="Scalar Attendance Evidence"> |
| **Students** | `StudentManagementController.cs` | Validación de operaciones CRUD del padrón de estudiantes, severidad médica, actividad escolar y resúmenes de dashboard. | <img src="../assets/chapter-5/4-sprint-Students.png" width="280" alt="Scalar Students Evidence"> |
| **Drivers** | `DriverManagementController.cs`<br>`DriversController.cs` | Ejecución de endpoints para gestión de conductores, turnos, disponibilidad, reseñas y métricas de resumen. | <img src="../assets/chapter-5/4-sprint-Drivers.png" width="280" alt="Scalar Drivers Evidence"> |
| **Fleet** | `FleetController.cs`<br>`VehiclesController.cs` | Validación de consultas y comandos de flota, detalle de unidades, documentos vehiculares y resolución de alertas de mantenimiento. | <img src="../assets/chapter-5/4-sprint-Fleet.png" width="280" alt="Scalar Fleet Evidence"> |
| **Tracking** | `TrackingController.cs` | Prueba de registro y lectura de ubicaciones en tiempo real y seguimiento de recorridos escolares activos. | <img src="../assets/chapter-5/4-sprint-Tracking.png" width="280" alt="Scalar Tracking Evidence"> |
| **Dashboard** | `DashboardController.cs` | Consulta consolidada de indicadores operativos generales integrados en `AppDbContext`. | <img src="../assets/chapter-5/4-sprint-Dashboard.png" width="280" alt="Scalar Dashboard Evidence"> |
| **Alerts** | `AlertsController.cs` | Validación del despacho de alertas operativas, instantáneas (`Alert Dashboard Snapshot`) y formateo de tiempo relativo. | <img src="../assets/chapter-5/4-sprint-Alerts.png" width="280" alt="Scalar Alerts Evidence"> |
| **Analytics** | `AnalyticsController.cs` | Generación y consulta de métricas refactorizadas de puntualidad, asistencia y desempeño operativo. | <img src="../assets/chapter-5/4-sprint-Analytics.png" width="280" alt="Scalar Analytics Evidence"> |
| **Companies** | `CompaniesController.cs` | Validación de la refactorización de reglas de negocio para empresas transportistas y centros educativos aliados. | <img src="../assets/chapter-5/4-sprint-Companies.png" width="280" alt="Scalar Companies Evidence"> |
| **Profiles** | `ProfilesController.cs` | Prueba del controlador refactorizado para consulta y administración de perfiles de usuario del sistema. | <img src="../assets/chapter-5/4-sprint-Profiles.png" width="280" alt="Scalar Profiles Evidence"> |
| **Trips** | `TripsController.cs` | Validación de endpoints REST del ciclo de vida de viajes escolares y paradas tras la refactorización transversal. | <img src="../assets/chapter-5/4-sprint-Trips.png" width="280" alt="Scalar Trips Evidence"> |

#### **5.2.4.6. Services Documentation Evidence for Sprint Review**

Durante el Sprint 4 se completó la implementación, estandarización de rutas bajo convención *kebab-case* y documentación interactiva de todos los servicios RESTful del ecosistema **Children Path** mediante la especificación **OpenAPI (v3)** y **Scalar (`Scalar API Reference`)** en ASP.NET Core, desplegados en **Microsoft Azure Container Apps** con persistencia relacional en **Azure Database for MySQL (`my-children-path-basedata`)** a través de Entity Framework Core (`AppDbContext`). La documentación interactiva en producción de los contratos de API se encuentra disponible en [`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1`](https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1).

A continuación, se detallan los **Bounded Contexts** documentados, las acciones HTTP soportadas en cada controlador, la sintaxis de llamada de sus endpoints principales, parámetros requeridos y ejemplos reales de respuesta validados con datos de muestra:

| Bounded Context | Acciones Soportadas | Endpoint Principal Documentado y Enlace Scalar | Parámetros | Códigos HTTP | Explicación y Ejemplo de Response |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **IAM** (`Authentication` / `User Management`) | `POST` | `POST /api/v1/Tokens`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/authentication/POST/api/v1/Tokens` | Body (JSON):<br>`{"username": "diana", "password": "123"}` | `200 OK`<br>`401 Unauthorized` | Valida las credenciales del usuario registrado (`POST /api/v1/Users`) y emite un token JWT para sesiones autenticadas.<br>`{"id": 1, "username": "diana", "token": "eyJhbGciOiJIUzI1NiIs..."}` |
| **Trips** | `GET`, `POST`, `PATCH` | `GET /api/v1/Trips`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/trips/GET/api/v1/Trips` | N/A *(soporta `id` en ruta y filtros por `status`/`shift`)* | `200 OK` | Retorna el listado de viajes escolares programados y en curso con su ruta, unidad, conductor, capacidad y paradas asociadas.<br>`[{"id": 1, "code": "TRP-1001", "routeName": "San Isidro Morning Route", "vehiclePlate": "KW-118", "driverName": "Elena Castillo", "status": "inprogress", "stops": [{"id": 1, "name": "Calle Pino 42", "status": "reached"}]}]` |
| **Tracking** | `GET`, `POST` | `GET /api/v1/Tracking/{id}`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/tracking/GET/api/v1/Tracking/{id}` | Path: `id` *(int, requerido)* | `200 OK`<br>`404 Not Found` | Obtiene el estado activo y las coordenadas de geolocalización de una sesión de rastreo vehicular vinculada a un viaje.<br>`{"id": 1, "tripId": 1, "vehicleId": 1, "status": "Active", "startedAt": "2026-11-30T13:41:14.320789", "currentLatitude": 0, "currentLongitude": 0, "currentSpeed": 0}` |
| **Subscriptions** | `GET`, `POST`, `PUT`, `PATCH` | `GET /api/v1/Subscriptions/plans`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/subscriptions/GET/api/v1/Subscriptions/plans` | Query: `activeOnly` *(boolean, opcional)* | `200 OK` | Devuelve el catálogo de planes comerciales disponibles con tarifas, periodicidad y límites de vehículos, estudiantes y usuarios.<br>`[{"id": 1, "code": "basic", "name": "Basic Plan", "price": 49.99, "currency": "USD", "interval": "month", "vehicleLimit": 5, "studentLimit": 50, "isActive": true}]` |
| **Students** (`Student Management`) | `GET`, `POST`, `PUT`, `DELETE` | `GET /api/v1/students`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/students/GET/api/v1/students` | N/A *(soporta `id` en ruta para consulta y edición puntual)* | `200 OK` | Lista el padrón de estudiantes registrados junto con los datos de contacto del apoderado, ruta asignada, punto de recojo y tasa de asistencia.<br>`[{"id": 1, "code": "STU-001", "firstName": "Lucía", "lastName": "Vargas", "grade": "4th Grade", "school": "Lima Norte School", "routeCode": "TRP-1001", "authorizationStatus": "approved", "attendanceRate": 98}]` |
| **Profiles** | `GET`, `POST` | `GET /api/v1/Profiles`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/profiles/GET/api/v1/Profiles` | N/A *(soporta `id` en ruta; `POST` recibe `userId`, `firstName`, `lastName`, `phone`, `role`)* | `200 OK` | Retorna los perfiles personales y operativos asociados a cada cuenta de usuario registrada en la plataforma.<br>`[{"id": 1, "userId": 1, "firstName": "Diana", "lastName": "Pareja", "phone": "987654321", "role": "Parent"}]` |
| **Fleet & Vehicles** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `GET /api/v1/Fleet/summary`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/fleet/GET/api/v1/Fleet/summary` | N/A | `200 OK` | Consolida los indicadores operativos de la flota vehicular, unidades disponibles, vehículos en mantenimiento y ocupación promedio.<br>`{"totalVehicles": 3, "availableVehicles": 1, "onRouteVehicles": 0, "maintenanceVehicles": 1, "averageAvailability": 74, "averageCapacityUsage": 48}` |
| **Drivers** (`Driver Management`) | `GET`, `POST`, `PUT`, `DELETE` | `GET /api/v1/drivers`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/drivers/GET/api/v1/drivers` | N/A *(soporta `id` en ruta para consulta, edición y baja)* | `200 OK` | Retorna la nómina de conductores registrados, vigencia de licencias, vehículo y ruta asignada, disponibilidad e indicadores de seguridad y puntualidad.<br>`[{"id": 2, "code": "DRV-002", "fullName": "Carlos Ruiz", "licenseNumber": "AIIb-998811", "assignedVehicle": "KW-204", "status": "onRoute", "safetyScore": 88, "punctualityScore": 85}]` |
| **Dashboard** | `GET` | `GET /api/v1/dashboardViews`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/dashboard/GET/api/v1/dashboardViews` | Query: `role` *(string, requerido, ej. `company`)* | `200 OK`<br>`400 Bad Request` | Entrega las tarjetas de métricas principales y tendencias operativas personalizadas según el rol del usuario autenticado.<br>`{"role": "company", "heroValue": "96.8%", "metrics": [{"id": "trips", "value": "12", "labelKey": "Active trips", "trend": "+3", "trendDirection": "up"}]}` |
| **Companies** (`Company Management`) | `GET`, `POST`, `PUT`, `DELETE` | `GET /api/v1/companies`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/companies/GET/api/v1/companies` | N/A *(soporta `id` en ruta)* | `200 OK` | Lista las empresas de transporte escolar registradas, plan contratado, límites operativos y distritos autorizados.<br>`[{"id": 1, "legalName": "Transportes Escolares del Perú S.A.C.", "commercialName": "TransEscolar S.A.C.", "ruc": "20601234567", "status": "active", "plan": "Enterprise Fleet", "verified": true}]` |
| **Attendance** | `GET`, `POST`, `PUT`, `PATCH` | `GET /api/v1`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/attendance/GET/api/v1` | N/A *(soporta `id`, `tripId` y `studentId` en consultas y actualizaciones)* | `200 OK` | Retorna el historial de eventos de abordaje y descenso escolar registrados por estudiante y viaje con sus marcas de tiempo.<br>`[{"id": 1, "studentId": 1, "tripId": 1, "status": "DroppedOff", "timestamp": "2026-11-30T13:41:14.643429", "droppedOffAt": "2026-11-30T13:41:14.643098"}]` |
| **Assignments** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `GET /api/v1/Assignments`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/assignments/GET/api/v1/Assignments` | N/A *(soporta filtros por `id`, `status`, `shift` y `studentCode`)* | `200 OK` | Devuelve las asignaciones validadas que vinculan a cada estudiante con su ruta, vehículo, conductor y ventana horaria de recojo.<br>`[{"id": 5, "studentCode": "STU-005", "studentName": "Camila Torres", "routeCode": "TRP-1006", "vehiclePlate": "KW-401", "driverName": "Luis Paredes", "status": "Validated"}]` |
| **Analytics** | `GET`, `POST` | `GET /api/v1/analyticsDashboard`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/analytics/GET/api/v1/analyticsDashboard` | N/A | `200 OK` | Consolida las métricas analíticas de puntualidad, tasa de asistencia, calidad de servicio y rutas monitoreadas en tiempo real.<br>`{"summary": {"totalTrips": 184, "transportedStudents": 2450, "onTimeRate": 91, "attendanceRate": 96.8, "serviceQualityScore": 93}, "monitoringMetrics": [{"id": "m1", "label": "Active monitored routes", "value": "14", "status": "healthy"}]}` |
| **Alerts** | `GET`, `POST`, `PATCH` | `GET /api/v1/Alerts/notification-center`<br>`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1#tag/alerts/GET/api/v1/Alerts/notification-center` | N/A | `200 OK` | Obtiene el *Alert Dashboard Snapshot* con el resumen de alertas abiertas/críticas y el listado de notificaciones formateadas con tiempo relativo.<br>`{"summary": {"total": 12, "unread": 12, "criticalAlerts": 2, "deliveryRate": 98.4}, "items": [{"id": "al-001", "type": "delay", "priority": "high", "title": "Route delay detected", "time": "1:36 PM", "date": "Today", "vehiclePlate": "KW-118"}]}` |

**Explicación de Evidencias Visuales de Interacción:**
La validación funcional e interactiva de los endpoints documentados en OpenAPI/Scalar —correspondientes a los servicios desplegados en **Azure Container Apps** con persistencia en **Azure Database for MySQL**— se encuentra ilustrada y desglosada por módulo en la matriz de evidencias de la sección **5.2.4.5** (*Execution Evidence for Sprint Review*, sección **B**), así como en la vista general de arquitectura OpenAPI de la **Figura 5.10** (sección **5.2.4.4**). En cada captura se evidencia el verbo HTTP ejecutado, la ruta del recurso, los parámetros de entrada (*Request Body* / *Path* / *Query*), el código de respuesta satisfactorio (`200 OK`) y la estructura JSON retornada.

* **URL del Repositorio de Web Services:** [https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend/tree/develop](https://github.com/upc-202620-1asi0730-8084-Creatividad/children-path-backend/tree/develop)
* **Commits Clave Relacionados con Endpoints, Contratos y Documentación OpenAPI (Sprint 4):**
  * **Estandarización de rutas y persistencia SQL:** `453df08` (*add kebab-case route naming convention*), `565f783` (*emigrations tables sql*) y `40610b5` (*using BD*).
  * **Controladores y recursos REST por Bounded Context:** `a43769f` / `5e0a0c0` (*AttendanceController endpoints*), `6a8271a` / `44da530` / merge `d32aef0` (*AssignmentsController endpoints*), `dae0148` / `b7f654a` / merge `9218bd3` (*StudentManagementController CRUD endpoints*), `d0faa89` / `f149494` / merge `66a64a4` (*DriverManagementController y DriversController APIs*), y `65197a8` / `0659c41` / merge `fb68f45` (*SubscriptionsController endpoints*).
  * **Consolidación, refactorización de endpoints y snapshots:** `d1b5597` (*merge feature/advancing-and-refactoring-iam*), `fa9cab4` (*merge feature/fixing-some-bounded-contexts*, consolidando `6edcc1e`, `b8597fa`, `8c3e3b6`, `1bfad16` y `81094d9`), `5e5e806` (*merge feature/adding-end-points* / `195731e`) y `1e2f1cc` (*merge feature/refactor-bounded-context-attendance* / `f5ae8e6`).
    

#### **5.2.4.7. Software Deployment Evidence for Sprint Review**

Durante el Sprint 4 se ejecutaron actividades de configuración de entornos, empaquetado de compilaciones de producción, publicación en plataformas *cloud* y validación de persistencia relacional para los tres productos del ecosistema **Children Path** (*Landing Page*, *Web Application* y *Web Services*):

- **Landing Page (`children-path-website`):** Se consolidó la publicación continua en **GitHub Pages** mediante el flujo automatizado `pages-build-deployment`, que reconstruye y actualiza el portal institucional cada vez que se integra un *Pull Request* en la rama `main`.
- **Web Application (`children-path-web-application`):** Se configuraron las variables de entorno de producción en `.env.production` apuntando a la API desplegada en Azure (`https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/api/v1`), junto con los archivos de enlace a **Firebase Hosting** (`.firebaserc` y `firebase.json`), generando el paquete optimizado `dist/` mediante `npm run build` (`vite v6.3.2`) y desplegándolo en [`https://children-path-4d5c3.web.app/iam/sign-in?role=parent`](https://children-path-4d5c3.web.app/iam/sign-in?role=parent).
- **Web Services & Cloud Database (`children-path-backend`):** Se aprovisionó en **Microsoft Azure** (región **Chile Central**, grupo de recursos `my-children-path`) el servidor flexible **Azure Database for MySQL 8.4** (`my-children-path-basedata`) y se desplegó la API RESTful en **ASP.NET Core (.NET 10.0)** empaquetada mediante **Docker** sobre **Azure Container Apps** (`children-path-api`), habilitando políticas CORS hacia Firebase Hosting y documentación interactiva **Scalar (OpenAPI)** en producción.

A continuación, se resume el estado de despliegue, infraestructura y acceso de cada producto al cierre del Sprint 4:

| Producto / Componente | Plataforma / Infraestructura | Entorno | URL / Punto de Acceso | Evidencia de Operación |
| :--- | :--- | :---: | :--- | :--- |
| **Landing Page** (`children-path-website`) | GitHub Pages (`pages-build-deployment`) | Producción | [https://upc-202620-1asi0730-8084-creatividad.github.io/children-path-website/](https://upc-202620-1asi0730-8084-creatividad.github.io/children-path-website/) | Despliegue automático activo desde la rama `main` con soporte bilingüe (EN/ES), video *About The Team* y recursos estáticos optimizados. |
| **Frontend Web Application** (`children-path-web-application`) | Firebase Hosting (`firebase.json` / `.firebaserc`) | Producción | [https://children-path-4d5c3.web.app/iam/sign-in?role=parent](https://children-path-4d5c3.web.app/iam/sign-in?role=parent) | Aplicación SPA compilada con Vite (`dist/`) y publicada en Firebase Hosting conectada al backend en Azure con selección de roles (Apoderados, Conductores y Empresas). |
| **RESTful Web Services API** (`children-path-backend`) | Microsoft Azure Container Apps (Docker / .NET 10.0)<br>Entorno: `managedEnvironment-mychildrenpath-83f7` (`57.156.45.149`) | Producción | [https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1](https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1) | Contenedor `children-path-api` en ejecución en Chile Central con los 14 *Bounded Contexts*, CORS configurado y documentación OpenAPI en Scalar. |
| **Base de Datos Relacional** (`childrenpath_db`) | Microsoft Azure Database for MySQL (Servidor flexible v8.4) | Producción | `my-children-path-basedata.mysql.database.azure.com` | Instancia `my-children-path-basedata` en estado *Ready* (Chile Central, 20 GiB) persistiendo las tablas y registros generados por Entity Framework Core. |

**Pasos Realizados y Evidencias Visuales del Proceso de Deployment:**

1. **Despliegue Automatizado de la Landing Page en GitHub Pages:** Tras integrar los cambios finales en la rama `main` del repositorio `children-path-website`, GitHub Actions ejecutó automáticamente el flujo `pages-build-deployment`, dejando publicada la versión activa del portal institucional.

- **Figura 5.19:** *Historial de despliegues automatizados (`github-pages`) y URL pública activa de la Landing Page.*

![Figura 5.19](../assets/chapter-5/4-sprint-deploy-landing.png)

2. **Configuración de Entorno de Producción y Compilación de la Web Application:** En el proyecto `children-path-web-application` se parametrizaron las rutas hacia el backend en Azure dentro de `.env.production` y la configuración de Firebase Hosting (`.firebaserc` y `firebase.json`). Posteriormente se ejecutó el comando `npm run build`, generando los activos estáticos optimizados en la carpeta `dist/`.

- **Figura 5.20:** *Configuración de variables de producción (`.env.production`) y generación exitosa del bundle `dist/` mediante `npm run build`.*

![Figura 5.20](../assets/chapter-5/4-sprint-deploy-webapp-build.png)

3. **Despliegue y Verificación en Firebase Hosting:** Se vinculó el proyecto `Children-Path` (`children-path-4d5c3`) en Firebase Console y se ejecutó la publicación del paquete de compilación (`dist/`), verificando tanto el registro de implementación en la nube como el acceso público al flujo de inicio de sesión (`https://children-path-4d5c3.web.app/iam/sign-in?role=parent`).

- **Figura 5.21:** *Panel de Firebase Console (`Children-Path`) confirmando el estado de implementación en Hosting.*

![Figura 5.21](../assets/chapter-5/4-sprint-deploy-frontend.jpg)

- **Figura 5.22:** *Aplicación web de Children Path desplegada y operativa en el navegador (`children-path-4d5c3.web.app/iam/sign-in?role=parent`).*

![Figura 5.22](../assets/chapter-5/4-sprint-login-evidence.png)

4. **Aprovisionamiento de Base de Datos en Azure Database for MySQL:** Se creó el servidor flexible `my-children-path-basedata` (MySQL 8.4, región Chile Central, grupo de recursos `my-children-path`) habilitando el punto de conexión `my-children-path-basedata.mysql.database.azure.com` para almacenar las entidades relacionales de la plataforma.

- **Figura 5.23:** *Servidor flexible `my-children-path-basedata` en Azure Database for MySQL v8.4 en estado Ready.*

![Figura 5.23](../assets/chapter-5/4-sprint-deploy-azure-mysql.jpg)

5. **Despliegue de Web Services en Azure Container Apps:** Se configuró el entorno `managedEnvironment-mychildrenpath-83f7` (IP estática `57.156.45.149`) y se desplegó la aplicación contenedora `children-path-api` (.NET 10.0) conectada a la base de datos en Azure, exponiendo públicamente los endpoints RESTful y la referencia interactiva Scalar en `https://children-path-api.kindgrass-f23ee219.chilecentral.azurecontainerapps.io/scalar/v1`.

- **Figura 5.24:** *Entorno de Azure Container Apps (`managedEnvironment-mychildrenpath-83f7`) con IP estática y aplicación contenedora asociada.*

![Figura 5.24](../assets/chapter-5/4-sprint-deploy-azure-env.jpg)

- **Figura 5.25:** *Aplicación contenedora `children-path-api` en ejecución en Microsoft Azure con URL pública HTTPS activa.*

![Figura 5.25](../assets/chapter-5/4-sprint-deploy-azure-api.jpg)

#### **5.2.4.8. Team Collaboration Insights for Sprint Review**

Durante el Sprint 4, el equipo de desarrollo consolidó una dinámica de trabajo colaborativa basada en **GitFlow** y arquitectura modular por **Bounded Contexts (DDD)**, coordinando la implementación, integración y despliegue continuo de los tres productos del ecosistema **Children Path** (*Web Services*, *Web Application* y *Landing Page*).

##### **1. Dinámica de Trabajo y Participación por Producto**

La distribución de responsabilidades permitió avanzar en paralelo sin conflictos de integración, asegurando la participación del equipo en los tres repositorios:

* **Web Services (`children-path-backend`):**
  * **Diana Pareja Caceres (`DianaParejaCaceres`):** Implementación integral (dominio, repositorios en Entity Framework Core, comandos/consultas y controladores REST) de los *Bounded Contexts* de `Trips`, `Attendance`, `Assignments` y `Subscriptions`.
  * **Brandon (`Brandon1677`):** Desarrollo completo de los módulos `Students` (`StudentManagementController`) y `Drivers` (`DriverManagementController` y `DriversController`), además de la estandarización global de rutas bajo convención *kebab-case*.
  * **Luis Alonso Huaco Oliva (`perghormaru-pixel`):** Configuración de persistencia relacional en MySQL (`AppDbContext` y migraciones de tablas), refactorización transversal de los contextos `IAM`, `Dashboard`, `Alerts`, `Analytics`, `Fleet`, `Profiles` y `Companies`, y consolidación unificada de endpoints.
* **Web Application (`children-path-web-application`):**
  * **Integración y Despliegue (`perghormaru-pixel`, `Brandon1677`, `DianaParejaCaceres`):** Conexión de los servicios API (`*-api.js`) y tiendas Pinia con los contratos REST del backend, creación de la vista de gestión de perfiles (`Profile`), validación funcional de flujos operativos por rol y empaquetado de la versión `release/4.0.0` hacia `main` para su publicación en Firebase Hosting.
* **Landing Page (`children-path-website`):**
  * **Actualización y Mantenimiento Continuo (`Brandon1677`, `perghormaru-pixel`, `DianaParejaCaceres`):** Incorporación de la sección *About the Team* con video institucional embebido, ajustes de contraste tipográfico, actualización de información del producto, depuración de recursos estáticos y revisión visual de contenidos y perfiles del equipo desplegados en GitHub Pages.

##### **2. Evidencias de Analíticos de Colaboración (`Insights`) y Commits en GitHub**

A continuación, se presentan las métricas de contribución extraídas de **GitHub Insights (`Contributors`)** para cada repositorio del proyecto al cierre del Sprint 4:

* **Figura 5.26:** *Analíticos de contribución e historial de actividad del equipo en `children-path-backend` (Web Services).*

![Figura 5.26](../assets/insight/backend-sprint4-contribuidores.png)

* **Figura 5.27:** *Analíticos de contribución e historial de actividad del equipo en `children-path-web-application` (Web Application).*

![Figura 5.27](../assets/insight/frontend-sprint4-contribuidores.png)

* **Figura 5.28:** *Analíticos de contribución e historial de actividad del equipo en `children-path-website` (Landing Page).*

![Figura 5.28](../assets/insight/landing-sprint4-contribuidores.png)

**Historial de Commits Representativos del Sprint 4 por Repositorio:**

* **Web Services (`children-path-backend`):**
  * `453df08` — Estandarización de nomenclatura de rutas REST en formato *kebab-case*.
  * `565f783` / `40610b5` — Configuración de esquemas SQL y habilitación de persistencia relacional en MySQL.
  * `d32aef0` / `9218bd3` / `66a64a4` / `fb68f45` — Integración de *Pull Requests* para los *Bounded Contexts* de `Assignments`, `Students`, `Drivers` y `Subscriptions`.
  * `fa9cab4` / `5e5e806` / `1e2f1cc` — Refactorización transversal de controladores, *snapshots* de alertas/analítica y unificación de endpoints.
* **Web Application (`children-path-web-application`):**
  * `15a513c` / `3813ff8` — Refactorización e integración de endpoints del backend en los servicios de infraestructura del frontend.
  * `32ac5f4` / `f27af73` — Implementación de la vista y flujo de gestión de perfiles de usuario (`Profile`).
  * `91793f2` / `443527f` — Consolidación de `develop` e integración de `release/4.0.0` en la rama `main` para producción.
* **Landing Page (`children-path-website`):**
  * `24716e5` — Limpieza y depuración de archivos de fuentes estáticas del portal.
  * `b4c0af5` / `68603df` — Actualización de la sección del equipo e inserción del video institucional (*Pull Request #12*).
  * `c27cede` / `9819f52` — Ajuste visual de contraste en el encabezado de la sección *About the Team* (*Pull Request #13*).

##### **3. Lecciones Aprendidas y Prácticas de Ingeniería**

| Insight | Descripción |
| :--- | :--- |
| **Desacoplamiento por Bounded Contexts (DDD):** | Estructurar el backend en 14 contextos independientes con capas bien definidas de dominio, aplicación e infraestructura permitió que cada integrante desarrollara sus módulos en ramas `feature/*` sin bloquear el avance del resto del equipo. |
| **Transición Fluida a Persistencia Relacional:** | La unificación de configuraciones de entidades en `AppDbContext` y la siembra controlada de datos (`SeedData`) facilitaron el paso de pruebas aisladas a una base de datos MySQL consistente para validar todos los flujos de negocio. |
| **Contratos Estandarizados con OpenAPI / Scalar:** | Mantener rutas uniformes (*kebab-case*) y respuestas documentadas en Scalar agilizó la conexión de las tiendas Pinia de la aplicación web con los servicios RESTful reales. |
| **Automatización de Entregas Continuas:** | La combinación de ramas de lanzamiento (`release/*` hacia `main`) con flujos automatizados en GitHub Pages y compilaciones parametrizadas (`.env.production`) para Firebase Hosting aseguró despliegues ordenados y verificables. |



## **5.3. Validation Interviews**

En esta sección se registran y explican las actividades de entrevistas de validación realizadas durante el proyecto, enfocadas en el segmento objetivo de padres de familia interactuando con el Landing Page y las aplicaciones de Children Path.

### **5.3.1. Interview Design**

En esta sección el equipo establece por cada segmento objetivo los elementos a incluir en la sesión de validación, incluyendo el Landing Page y las aplicaciones, especificando los flujos de usuario (*user flows*) y el formato de preguntas o tareas evaluadas (8 preguntas por cada segmento objetivo):

#### **Segmento #1: Padres de Familia**
* **User Flows Evaluados:** Navegación por el Landing Page, revisión de planes de suscripción, cambio de idioma, acceso al módulo de padres ("Start as Parent"), visualización del mapa de rastreo en tiempo real y revisión del historial de notificaciones.
* **Preguntas / Tareas de Validación:**
  1. Al ingresar por primera vez al Landing Page, ¿le resulta intuitivo y rápido ubicar los precios y detalles de los planes para padres?
  2. ¿Pudo realizar el cambio de idioma de la página (español/inglés) sin encontrar ningún obstáculo o confusión visual?
  3. Al hacer clic en el botón de acceso para padres (*"Start as Parent"*), ¿la transición y la carga del módulo le parecen fluidas?
  4. Al interactuar con el mapa de rastreo en tiempo real, ¿comprende con claridad la ubicación exacta de la movilidad escolar?
  5. ¿Considera que las notificaciones automáticas de proximidad y llegada le aportan la tranquilidad y seguridad esperadas para su rutina matutina?
  6. ¿Encontró algún momento de confusión, retraso o dificultad al navegar entre las distintas pantallas de la interfaz web o móvil?
  7. ¿Qué opina sobre la distribución de los colores, los contrastes y el tamaño de los textos para una lectura cómoda desde su celular?
  8. En una escala del 1 al 10, ¿qué tan dispuesto estaría a utilizar y recomendar una plataforma como Children Path para el transporte escolar de sus hijos?

#### **Segmento #2: Conductores Independientes**
* **User Flows Evaluados:** Acceso a la aplicación móvil, visualización del listado de estudiantes por ruta, inicio de trayecto y reporte rápido de incidencias o asistencia.
* **Preguntas / Tareas de Validación:**
  1. Al iniciar sesión en la aplicación móvil, ¿la visualización y el orden del listado de estudiantes asignados a su ruta diaria le resultan claros?
  2. ¿Considera que los botones principales para iniciar el trayecto y marcar la asistencia son lo suficientemente grandes y accesibles para usarlos de manera rápida?
  3. Al simular el registro de un alumno ausente o el envío de una alerta de retraso, ¿la respuesta de la interfaz es lo suficientemente ágil para el entorno de trabajo en carretera?
  4. ¿Qué tan útil le parece la plataforma para reducir las llamadas y mensajes constantes de los padres mientras se encuentra conduciendo?
  5. ¿La interfaz de la aplicación le permite operar de forma intuitiva sin generar distracciones peligrosas al volante?
  6. ¿Los textos, íconos y contrastes de la pantalla móvil se distinguen adecuadamente bajo diferentes condiciones de iluminación dentro de la cabina?
  7. ¿Encontró algún flujo confuso o pasos innecesarios al momento de registrar una incidencia o finalizar el recorrido diario?
  8. En una escala del 1 al 10, ¿qué tan dispuesto estaría a implementar esta aplicación en su servicio diario de transporte escolar?

#### **Segmento #3: Empresas Dedicadas al Transporte Escolar / Administradores**
* **User Flows Evaluados:** Visualización del panel de control principal (*Dashboard*), registro de contratos escolares y supervisión general de la flota en el mapa centralizado.
* **Preguntas / Tareas de Validación:**
  1. Al acceder al panel web principal (*Dashboard*), ¿las métricas y los indicadores de estado de la flota le ofrecen una visión clara y ejecutiva de la operación?
  2. ¿El formulario y el flujo para registrar un nuevo contrato escolar y asociar a un vehículo resultan estructurados y eficientes?
  3. Al revisar el mapa de monitoreo general en tiempo real, ¿considera que la herramienta facilita la supervisión de las unidades activas?
  4. ¿El historial de incidencias y reportes de ruta le otorga el respaldo necesario ante consultas o reclamos de los padres de familia?
  5. ¿La estructura de los menús laterales y superiores del sistema web le permite una navegación fluida entre los distintos módulos administrativos?
  6. ¿Qué tan útil considera el sistema para centralizar la comunicación y eliminar la dependencia de llamadas o chats dispersos con los conductores?
  7. ¿Qué tipo de reportes adicionales o estadísticas mensuales considera indispensables para respaldar la gestión operativa y financiera de su empresa?
  8. En una escala del 1 al 10, ¿qué tan dispuesto estaría a adquirir e implementar esta plataforma tecnológica en su empresa de transporte?

### **5.3.2. Interview Recording**

**Segmento: Padres de Familia**

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" align="center"><h2>Entrevista #1</h2></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="2" align="left">Información del entrevistado</th>
    </tr>
    <tr>
      <td width="30%"><b>Nombre Completo</b></td>
      <td>Eduardo Osorio</td>
    </tr>
    <tr>
      <td><b>Edad</b></td>
      <td>32 años</td>
    </tr>
    <tr>
      <td><b>Ocupación</b></td>
      <td>No especificada</td>
    </tr>
    <tr>
      <td><b>Distrito de residencia</b></td>
      <td>Magdalena</td>
    </tr>
    <tr>
      <td><b>Edad de su(s) hijo(s)</b></td>
      <td>4 años</td>
    </tr>
    <tr>
      <td><b>Grado escolar de su(s) hijo(s)</b></td>
      <td>Inicial (4 años)</td>
    </tr>
    <tr>
      <th colspan="2" align="left">Datos del Video</th>
    </tr>
    <tr>
      <td><b>Enlace</b></td>
      <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202422589_upc_edu_pe/IQBKmGjEXFY8SofVHKR2Z9xVAa8Ecbqf0H1hD9OGvOQo_ss?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=9tGwtb" target="_blank">Entrevista</a></td>
    </tr>
    <tr>
      <td><b>Duración</b></td>
      <td>04:23 min</td>
    </tr>
    <tr>
      <td><b>Empieza en el:</b></td>
      <td>0:00</td>
    </tr>
    <tr>
      <th colspan="2" align="center">Captura de pantalla</th>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <img src="../assets/chapter-5/entrevista-validacion-eduardo.png" alt="screenshot-interview-Eduardo-Osorio" width="200" style="max-width: 100%; height: auto;">
      </td>
    </tr>
  </tbody>
</table>

**Entrevista Resumen**

Eduardo participó en la sesión de validación interactuando con el Landing Page y los prototipos de la plataforma **Children Path**. Logró ubicar de manera intuitiva los precios de los planes y realizar el cambio de idioma sin inconvenientes. Al probar el flujo del módulo de padres, destacó que la visualización del mapa de rastreo en tiempo real es muy clara y le otorga gran tranquilidad, reduciendo la necesidad de llamadas constantes al conductor. Como sugerencia de mejora de interfaz, indicó que se podría incrementar ligeramente el contraste en los botones de acción rápida para ubicarlos con mayor rapidez en dispositivos móviles.

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" align="center"><h2>Entrevista #2</h2></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="2" align="left">Información del entrevistado</th>
    </tr>
    <tr>
      <td width="30%"><b>Nombre Completo</b></td>
      <td>Gabriela Paredes</td>
    </tr>
    <tr>
      <td><b>Edad</b></td>
      <td>35 años</td>
    </tr>
    <tr>
      <td><b>Ocupación</b></td>
      <td>Trabajadora</td>
    </tr>
    <tr>
      <td><b>Distrito de residencia</b></td>
      <td>Magdalena</td>
    </tr>
    <tr>
      <td><b>Edad de su(s) hijo(s)</b></td>
      <td>6 años</td>
    </tr>
    <tr>
      <td><b>Grado escolar de su(s) hijo(s)</b></td>
      <td>No especificado</td>
    </tr>
    <tr>
      <th colspan="2" align="left">Datos del Video</th>
    </tr>
    <tr>
      <td><b>Enlace</b></td>
      <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202422589_upc_edu_pe/IQCIdCyFuSB9Q4vDUDymZYaQAX8nRtlm6ZiT7_Khw6ybkAE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Gp9dEn" target="_blank">Entrevista</a></td>
    </tr>
    <tr>
      <td><b>Duración</b></td>
      <td>05:31 min</td>
    </tr>
    <tr>
      <td><b>Empieza en el:</b></td>
      <td>0:00</td>
    </tr>
    <tr>
      <th colspan="2" align="center">Captura de pantalla</th>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <img src="../assets/chapter-5/entrevista-validacion-gabriela.png" alt="screenshot-interview-Gabriela-Paredes" width="200" style="max-width: 100%; height: auto;">
      </td>
    </tr>
  </tbody>
</table>

**Entrevista Resumen**

Gabriela interactuó con los flujos de navegación propuestos, evaluando el Landing Page y las pantallas de seguimiento en la aplicación. Comentó que la transición al módulo de padres ("Start as Parent") es fluida y directa. Señaló que la revisión del historial de notificaciones y alertas de proximidad es sumamente útil para organizar su rutina matutina con mayor certidumbre. Respecto al diseño visual, sugirió que el historial de notificaciones incorpore marcas horarias más destacadas para facilitar la lectura rápida de los avisos de llegada.

<table width="100%">
  <thead>
    <tr>
      <th colspan="2" align="center"><h2>Entrevista #3</h2></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan="2" align="left">Información del entrevistado</th>
    </tr>
    <tr>
      <td width="30%"><b>Nombre Completo</b></td>
      <td>Alejandro</td>
    </tr>
    <tr>
      <td><b>Edad</b></td>
      <td>34 años</td>
    </tr>
    <tr>
      <td><b>Ocupación</b></td>
      <td>No especificada</td>
    </tr>
    <tr>
      <td><b>Distrito de residencia</b></td>
      <td>Surco</td>
    </tr>
    <tr>
      <td><b>Edad de su(s) hijo(s)</b></td>
      <td>6 años</td>
    </tr>
    <tr>
      <td><b>Grado escolar de su(s) hijo(s)</b></td>
      <td>1° grado de primaria</td>
    </tr>
    <tr>
      <th colspan="2" align="left">Datos del Video</th>
    </tr>
    <tr>
      <td><b>Enlace</b></td>
      <td><a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202422589_upc_edu_pe/IQCyNpH9o5BnQ519TGpIKhegAV6MZBJQwOXCICXzUmpaW1k?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=EwuFgm" target="_blank">Entrevista</a></td>
    </tr>
    <tr>
      <td><b>Duración</b></td>
      <td>04:47 min</td>
    </tr>
    <tr>
      <td><b>Empieza en el:</b></td>
      <td>0:00</td>
    </tr>
    <tr>
      <th colspan="2" align="center">Captura de pantalla</th>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <img src="../assets/chapter-5/entrevista-validacion-alejandro.png" alt="screenshot-interview-Alejandro" width="200" style="max-width: 100%; height: auto;">
      </td>
    </tr>
  </tbody>
</table>

**Entrevista Resumen**

Alejandro participó en la sesión interactuando con el Landing Page y los prototipos de la plataforma. Pudo ubicar rápidamente los planes y detalles de suscripción, valorando positivamente la claridad de los textos informativos. Durante la prueba del flujo de rastreo, destacó que ver el mapa en tiempo real le da la seguridad necesaria para coordinar sus horarios diarios. Sugirió como mejora visual que las alertas de llegada incluyan un aviso más notorio en la pantalla del celular para evitar pasarlas por alto.

#### **Análisis de la Entrevista #1: Eduardo Osorio (Magdalena del Mar)**
- **Contexto del usuario:** Padre de un niño de 4 años en educación inicial, residente en el distrito de Magdalena.
- **Evaluación de flujos y usabilidad:** Eduardo destacó que la estructura del *Landing Page* permite una lectura ágil y sin fricciones, ubicando los planes y tarifas de manera inmediata. Validó positivamente la transición fluida hacia el módulo de padres mediante el botón *"Start as Parent"*, así como el funcionamiento del selector de idioma. 
- **Valoración del producto:** Calificó la plataforma con un **10/10**, enfatizando que el mapa de rastreo en tiempo real y las notificaciones automáticas resuelven un problema crítico de su rutina diaria: la incertidumbre sobre el trayecto de la movilidad, lo cual elimina la necesidad de llamadas constantes al conductor.
- **Oportunidad de mejora:** A nivel de interfaz, sugirió incrementar ligeramente el contraste en los botones de acción rápida para facilitar su distinción en dispositivos móviles.

#### **Análisis de la Entrevista #2: Gabriela Paredes (Magdalena)**
- **Contexto del usuario:** Madre de familia y trabajadora de 35 años, residente en el distrito de Magdalena, con un hijo de 6 años.
- **Evaluación de flujos y usabilidad:** Gabriela corroboró que los precios, las opciones de suscripción y el cambio de idioma responden de manera inmediata y ordenada. Señaló que el acceso al módulo principal se realiza de forma directa y sin tiempos muertos de carga.
- **Valoración del producto:** Evaluó positivamente la solución, destacando que el historial de notificaciones y las alertas de proximidad le permiten organizar su rutina matutina con mayor certidumbre y tranquilidad.
- **Oportunidad de mejora:** Sugirió que en el historial de notificaciones se resalte la hora exacta con un tamaño de tipografía más grande para identificar con mayor rapidez la vigencia de los avisos de llegada.

#### **Análisis de la Entrevista #3: Alejandro (Surco)**
- **Contexto del usuario:** Padre de un niño de 6 años que cursa el primer grado de primaria, residente en Surco.
- **Evaluación de flujos y usabilidad:** Alejandro calificó la interfaz del *Landing Page* como limpia, natural y predecible. Validó satisfactoriamente la rapidez de carga al ingresar al entorno de padres y la disposición intuitiva del selector de idioma.
- **Valoración del producto:** Otorgó una calificación alta, argumentando que la visibilidad total que otorga el mapa en vivo y la eliminación de llamadas al chofer reducen notablemente el estrés diario de coordinar el transporte.
- **Oportunidad de mejora:** Propuso incorporar un recurso visual un poco más llamativo en las alertas críticas de llegada para evitar pasarlas por alto en momentos de alta ocupación.



#### **Conclusión Consolidada del Análisis de Validaciones**

El análisis conjunto de las tres sesiones de validación realizadas con padres de familia permite extraer las siguientes conclusiones clave para el desarrollo de **Children Path**:

1. **Alta Aceptación y Validación de la Propuesta de Valor:** La plataforma obtuvo un promedio de calificación excepcional (**9.3 / 10**), lo que confirma que el dolor principal de los padres —la falta de visibilidad y control sobre la seguridad del transporte escolar— está resuelto de manera directa por las características centrales de la aplicación, como el rastreo en tiempo real y las notificaciones automáticas de proximidad.
2. **Robustez en la Experiencia de Usuario (UX/UI Inicial):** Los flujos evaluados en el *Landing Page* (visibilidad de planes, cambio de idioma y transición al módulo de padres) demostraron ser intuitivos, rápidos y estables, cumpliendo con los objetivos de diseño planteados para la interfaz web.
3. **Retroalimentación Accionable para Próximos Sprints:** Las sugerencias de mejora aportadas por los usuarios (incrementar el contraste en botones de acción rápida, destacar las marcas horarias en el historial de notificaciones y dotar de mayor notoriedad a las alertas de llegada) representan *insights* de severidad menor muy valiosos que deben incorporarse en el *Backlog* de la siguiente iteración para terminar de pulir la accesibilidad y la experiencia móvil de la plataforma.
   
#### Próximos Pasos y Mejora Continua

* **Optimización y Consolidación de la Seguridad (IAM Avanzado):** Se recomienda para los siguientes sprints profundizar en la implementación de los servicios de autenticación y autorización robusta basados en tokens **JWT (JSON Web Tokens)** e identidad corporativa segura, garantizando que el acceso a los Bounded Contexts del backend esté estrictamente segregado por roles (Padre, Conductor, Administrador de Empresa y Superadministrador).
* **Mejoras Derivadas de la Evaluación Heurística:** Es imperativo incorporar en el *Backlog* del próximo ciclo las recomendaciones de usabilidad detectadas en las entrevistas de validación, específicamente incrementar la relación de contraste en los botones de acción rápida (*Call to Action*) para facilitar su uso bajo luz solar directa y rediseñar las tarjetas de notificaciones móviles para priorizar la visibilidad de las marcas temporales.
* **Automatización de Pruebas de Integración y Despliegue Continuo (CI/CD):** Se aconseja escalar el pipeline actual de desarrollo incorporando pruebas automatizadas de integración para los servicios RESTful en .NET mediante xUnit, así como flujos automatizados de despliegue continuo (*CI/CD Actions*) tanto para el backend en contenedores Docker como para la aplicación web en la nube, optimizando los tiempos de entrega entre iteraciones.
* **Evolución del Módulo de Analítica y Notificaciones Push Nativas:** Para futuras versiones contempladas en el *Roadmap* del negocio digital, se recomienda integrar un servicio de mensajería push en tiempo real (como Firebase Cloud Messaging) para las alertas de los padres de familia y expandir los paneles de analítica gerencial con reportes exportables en formatos PDF y Excel que respalden la toma de decisiones operativas y financieras de las empresas de transporte escolar.
* **Atención Continua a la Retrooperación del Usuario:** *A partir de la validación con los padres de familia, resulta clave que en la siguiente entrega aseguremos priorizar de inmediato en el backlog los pequeños detalles de accesibilidad visual y marcas temporales detectados, traduciendo directamente cada entrevista en mejoras de interfaz tangibles para el siguiente sprint.*

### **5.3.3. Evaluations Based on Heuristics**

En esta sección se documentan las evaluaciones heurísticas realizadas bajo criterios de usabilidad (*Usability*), diseño inclusivo (*Inclusive Design*) y arquitectura de la información (*Information Architecture*). Se presentan tanto la auditoría ejecutada por **Grupo Creatividad** sobre la aplicación web *InstAlert*, como la evaluación recibida sobre **Children Path** por parte del equipo par *Grupo LosIncreibles*, permitiendo contrastar hallazgos y oportunidades de mejora en la experiencia de usuario.

#### **5.3.3.1. Auditoría Realizada (Evaluación Heurística a InstAlert)**

**UX Heuristics & Principles Evaluation**  
**Usability – Inclusive Design – Information Architecture**

**CARRERA:** Ingeniería de Software<br>
**CURSO:** Aplicaciones Web<br>
**SECCIÓN:** 8084<br>
**PROFESOR:** Angel Augusto Velasquez Nuñez<br>
**AUDITOR:** Grupo Creatividad<br>
**CLIENTE(S):** Segmento 1: administradores y dueños de establecimientos comerciales. Segmento 2: personal operativo.<br>
**SITE O APP A EVALUAR:** InstAlert — Aplicación web.
#### Alcance y procedimiento

Se inspeccionaron seis situaciones de la interfaz del administrador utilizando capturas de pantalla. Se consideraron principios de usabilidad, arquitectura de información y diseño inclusivo. Aunque el producto se dirige a ambos segmentos, las evidencias de esta evaluación corresponden a la vista del administrador y no permiten generalizar los resultados a la interfaz del personal operativo.

Los hallazgos describen dificultades potenciales identificadas por inspección; no se atribuyen a participantes ni constituyen resultados de entrevistas. La severidad representa el impacto estimado y puede revisarse mediante pruebas de usuario.

**TAREAS A EVALUAR:**

1. Localizar las preferencias y configurar el radio de recepción de notificaciones.
2. Consultar el estado de una invitación enviada al personal.
3. Buscar alertas y reportes dentro de un periodo determinado.
4. Editar los datos del negocio y navegar hacia otra sección.
5. Interpretar símbolos y colores del mapa en ventanas de diferente tamaño.
6. Comparar los beneficios de los planes de suscripción.

**No están incluidas en esta versión de la evaluación:**

1. La entrega efectiva de correos electrónicos.
2. El procesamiento de pagos mediante PayPal.
3. La exactitud de los datos geográficos y de los niveles de riesgo.
4. La activación de alertas mediante dispositivos físicos.
5. Una auditoría completa de accesibilidad con tecnologías de asistencia.

#### Escala de severidad

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial. Produce una dificultad mínima y puede corregirse cuando exista disponibilidad de tiempo. |
| 2 | Problema menor. Aumenta el esfuerzo o genera confusión, pero permite continuar la tarea. Debe programarse su mejora. |
| 3 | Problema mayor. Dificulta considerablemente una tarea o requiere ayuda para completarla. Debe corregirse con prioridad alta. |
| 4 | Problema muy grave. Impide completar una tarea esencial o continuar utilizando la herramienta. Debe corregirse antes del lanzamiento. |

#### Tabla resumen

| # | Problema | Severidad | Heurística o principio afectado |
|---|---|---|---|
| 1 | El acceso a la configuración del radio depende de un icono sin etiqueta visible. | 2 | Usability: reconocimiento antes que recuerdo. Information Architecture: facilidad para encontrar opciones. |
| 2 | El estado «Pendiente» no distingue la aceptación de la invitación del estado del envío del correo. | 2 | Usability: visibilidad del estado del sistema. |
| 3 | El historial no ofrece un filtro específico por intervalo de fechas. | 2 | Usability: flexibilidad y eficiencia de uso. Information Architecture: facilidad para localizar información. |
| 4 | Posible pérdida de cambios del perfil al abandonar el formulario sin guardar. | 2, provisional | Usability: prevención de errores. Pendiente de corroborar el recorrido. |
| 5 | La leyenda del mapa no permanece disponible en la vista de menor altura documentada. | 2 | Inclusive Design: proporcionar experiencias comparables. Usability: reconocimiento antes que recuerdo. |
| 6 | Los beneficios diferenciadores de los planes no se explican suficientemente, incluso al desplegar los detalles. | 2 | Usability: ayuda y documentación. Information Architecture: claridad del contenido para tomar decisiones. |

#### Descripción de problemas

##### PROBLEMA #1: Acceso poco explícito a las preferencias de notificación

**Severidad:** 2 — Problema menor.

**Heurística o principio afectado:** Usability — Reconocimiento antes que recuerdo. Information Architecture — Facilidad para encontrar opciones.

**Problema:**

La pantalla de Notificaciones presenta el acceso a las preferencias mediante un engranaje en la esquina superior derecha, sin una etiqueta de texto permanentemente visible que indique que allí se configura el radio de recepción. La segunda captura muestra que el selector del radio está dentro de ese cuadro de preferencias.

El administrador debe interpretar el icono y abrirlo para descubrir la opción. Aunque el engranaje es un símbolo habitual de configuración y no impide completar la tarea, puede aumentar el esfuerzo de descubrimiento para personas poco familiarizadas con estas interfaces.

**Evidencia:**

![Caso 1: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-1-1.png)

![Caso 1: evidencia 2](../assets/chapter-5/Auditoria-Realizada/caso-1-2.png)

**Recomendación:**

Acompañar el icono con una etiqueta visible, como «Configurar notificaciones» o «Configurar radio». Mostrar también un resumen del valor vigente en la pantalla principal; por ejemplo: «Recibes alertas cercanas hasta 500 m de tu negocio».

##### PROBLEMA #2: Ambigüedad del estado «Pendiente» en las invitaciones

**Severidad:** 2 — Problema menor.

**Heurística o principio afectado:** Usability — Visibilidad del estado del sistema.

**Problema:**

La pestaña Invitaciones muestra un registro «Pendiente» y las acciones «Editar», «Reenviar» y «Cancelar invitación». La interfaz confirma que la invitación fue creada, pero no diferencia el estado de aceptación del estado del envío del correo.

Esto puede generar incertidumbre sobre si debe esperarse una respuesta o reenviarse el mensaje. La captura no demuestra un fallo de entrega: el hallazgo se refiere a la claridad de la información presentada.

**Evidencia:**

![Caso 2: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-2-1.png)

**Recomendación:**

Utilizar «Esperando aceptación» cuando ese sea el significado del estado. Mostrar por separado el estado real del correo: «En cola», «Envío aceptado por el proveedor» o «Error de envío». Explicar qué debe hacer el invitado y cómo proceder si no recibe el mensaje. No mostrar «Entregado» sin confirmación del proveedor.

##### PROBLEMA #3: Búsqueda limitada de alertas por periodo

**Severidad:** 2 — Problema menor.

**Heurística o principio afectado:** Usability — Flexibilidad y eficiencia de uso. Information Architecture — Facilidad para localizar información.

**Problema:**

El historial incluye búsqueda por tipo, descripción o ubicación y filtros por tipo y estado, pero no presenta un selector específico de intervalo de fechas. Para revisar los incidentes de una semana o un mes, el administrador debe leer las fechas de los registros o recurrir a criterios que no representan directamente el periodo solicitado.

La captura contiene solo dos registros: el esfuerzo inmediato es reducido. El impacto estimado aumenta con el volumen del historial y debe comprobarse con una tarea de búsqueda representativa.

**Evidencia:**

![Caso 3: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-3-1.png)

**Recomendación:**

Incorporar los campos «Desde» y «Hasta» y accesos rápidos como «Hoy», «Últimos 7 días», «Últimos 30 días» y «Todas las fechas». Mostrar el periodo aplicado y permitir restablecer los filtros fácilmente.

##### PROBLEMA #4: Posible pérdida de cambios sin guardar en el perfil del negocio

**Severidad:** 2 — Provisional, pendiente de corroborar el recorrido.

**Heurística o principio afectado:** Usability — Prevención de errores.

**Problema:**

Las capturas muestran dos valores para el nombre del negocio: «Comercial Las Torres» y «La Bodeguita». Documentan un cambio de contenido, pero no demuestran por sí solas que se abandonó el formulario sin guardar, que faltó una advertencia o que el valor se perdió al regresar.

El riesgo evaluado es la pérdida accidental del trabajo si una persona modifica datos y navega hacia otra sección sin una protección de salida o conservación del borrador.

**Estado de verificación:** pendiente. Para confirmar el hallazgo debe modificarse un campo sin guardar, navegar hacia otra sección, comprobar si aparece una advertencia y regresar para verificar si se conserva el cambio. Si existe una protección efectiva, este hallazgo debe revisarse o descartarse.

**Evidencia:**

![Caso 4: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-4-1.png)

![Caso 4: evidencia 2](../assets/chapter-5/Auditoria-Realizada/caso-4-2.png)

**Recomendación:**

Si se confirma la ausencia de protección, detectar los cambios pendientes y mostrar «Tienes cambios sin guardar. ¿Qué deseas hacer?», con las opciones «Seguir editando» y «Salir sin guardar». También puede conservarse un borrador para recuperar la información.

##### PROBLEMA #5: Leyenda del mapa no disponible en una vista de menor altura

**Severidad:** 2 — Problema menor.

**Heurística o principio afectado:** Inclusive Design — Proporcionar experiencias comparables en diferentes condiciones de visualización. Usability — Reconocimiento antes que recuerdo.

**Problema:**

Una captura muestra incidentes y zonas coloreadas sin leyenda; la otra presenta el panel «Simbología del mapa», con los niveles de riesgo y los símbolos de comercio e incidente. Sin esa referencia, el administrador debe recordar o deducir su significado, lo que puede dificultar la interpretación durante los primeros usos.

Las imágenes documentan la diferencia entre vistas, pero no registran las dimensiones de la ventana ni el zoom. Esos datos deben anotarse para reproducir exactamente la condición y confirmar que no existe otro acceso equivalente a la leyenda.

**Evidencia:**

![Caso 5: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-5-1.png)

![Caso 5: evidencia 2](../assets/chapter-5/Auditoria-Realizada/caso-5-2.png)

**Recomendación:**

Mantener el acceso a la leyenda en todos los tamaños de ventana. Cuando no haya espacio para el panel completo, sustituirlo por un botón visible «Ver leyenda». Conservar etiquetas de texto asociadas a colores y símbolos.

##### PROBLEMA #6: Beneficios de los planes insuficientemente detallados

**Severidad:** 2 — Problema menor.

**Heurística o principio afectado:** Usability — Ayuda y documentación. Information Architecture — Claridad del contenido para tomar decisiones.

**Problema:**

La pantalla presenta los planes Essential, Professional y Business, sus precios mensuales y los límites de empleados. Los cupos de 4, 8 y 15 empleados ya son visibles en las descripciones antes de desplegar los detalles: el problema no consiste en que estén ocultos.

La dificultad se encuentra en términos como «alertas prioritarias», «reportes de riesgo» y «atención prioritaria y acompañamiento», que no explican su alcance concreto. Al desplegar los detalles, las capturas solo añaden una fila con el cupo de empleados, repitiendo información existente sin resolver las dudas sobre los beneficios diferenciadores.

Esto limita la información para decidir si el incremento de precio corresponde a beneficios necesarios para el establecimiento.

**Evidencia:**

![Caso 6: evidencia 1](../assets/chapter-5/Auditoria-Realizada/caso-6-1.png)

![Caso 6: evidencia 2](../assets/chapter-5/Auditoria-Realizada/caso-6-2.png)

**Recomendación:**

Incluir una tabla comparativa con criterios equivalentes: cupo de empleados, funciones de alertas, alcance de reportes, tipo y horario de soporte y condiciones de renovación y cancelación. Explicar «prioritario» y «acompañamiento» con condiciones concretas y verificables. Los detalles deben ampliar beneficios y condiciones reales, no repetir únicamente el cupo.

#### **5.3.3.2. Auditoría Realizada por Grupo LosIncreibles (Evaluación a Children Path)**

**UX Heuristics & Principles Evaluation**
**Usability – Inclusive Design – Information Architecture**

| Campo | Información                    |
| :--- |:-------------------------------|
| **CARRERA** | Ingeniería de Software         |
| **CURSO** | Aplicaciones Web               |
| **SECCIÓN** | 8084                           |
| **PROFESORES** | Velasquez Nuñez, Ángel Augusto |
| **AUDITOR** | Grupo LosIncreibles            |
| **CLIENTE(S)** | Grupo Creatividad              |

**SITE o APP A EVALUAR:** Children Path (Landing Page y Web Application)

#### TAREAS A EVALUAR:
El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
1. Registro de un nuevo apoderado (Padre de familia).
2. Búsqueda y lectura de los planes de suscripción.
3. Inicio de sesión como conductor.
4. Registro rápido de abordaje de un estudiante.
5. Solicitud de demostración (Contacto).

No están incluidas en esta versión de la evaluación las siguientes tareas:
1. Pasarela de pago real para suscripciones.
2. Generación y exportación de reportes en PDF.
3. Configuración avanzada de geocercas.

#### ESCALA DE SEVERIDAD:
Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | Problema superficial: puede ser fácilmente superador por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| **3** | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

#### TABLA RESUMEN:

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|:-:| :--- | :---: | :--- |
| 1 | El botón de "Start as Parent" redirige a una pantalla de login genérica sin explicar el proceso. | 3 | Information Architecture: Is it findable? |
| 2 | Las imágenes de la Landing Page no cuentan con atributo `alt` descriptivo. | 3 | Inclusive Design: Proporciona experiencias comparables |
|3| Falta de "Empty States" en las tablas de administración.. | 2 | Usability - Prevención de errores / Ayuda a los usuarios a reconocer, diagnosticar y recuperarse de errores. |
|4| Falta de acciones visibles y claras para resolver conflictos. | 3 | Usability - Ayuda a los usuarios a reconocer, diagnosticar y recuperarse de errores / Control y libertad del usuario. |
|5| El significado del "Validation score" es ambiguo y no se explica. | 2 | Usability - Correspondencia entre el sistema y el mundo real / Visibilidad del estado del sistema. |
|6| La tabla de "Assignment registry" carece de funcionalidades de búsqueda y filtrado. | 2 | Usability - Reconocimiento antes que recuerdo / Flexibilidad y eficiencia de uso. |

---

#### DESCRIPCIÓN DE PROBLEMAS:

#### PROBLEMA #1: Redirección confusa en el Call to Action (CTA) para padres.

* **Severidad:** 3
* **Heurística violada:** Information Architecture - Is it findable?

**Problema:**
Al momento de hacer clic en el botón "Start as Parent" (Empieza como Padre) en la Landing Page, el usuario es redirigido a una pantalla de login genérica que no diferencia el rol. El usuario no tiene claro si debe registrarse primero o si ya debería tener una cuenta creada por el colegio, lo que genera fricción y dudas en el primer contacto.

![Landing Page Children Path](../assets/chapter-5/Auditoria-Recibida/Problem-1-1.png)

![Login Children Path](../assets/chapter-5/Auditoria-Recibida/Problem-1-2.png)


**Recomendación:**
El flujo de registro para padres debe ser autónomo. Se recomienda que el botón redirija directamente a un formulario de "Crear cuenta" o, en su defecto, que la pantalla de Login tenga una pestaña explícita que diga "Soy Padre" y un enlace visible que diga "¿No tienes cuenta? Regístrate aquí".

---

#### PROBLEMA #2: Falta de accesibilidad en imágenes del Landing Page.

* **Severidad:** 3
* **Heurística violada:** Inclusive Design - Proporciona experiencias comparables.

**Problema:**
Al inspeccionar el código de la Landing Page (`index.html`), se evidencia que varias imágenes decorativas e íconos que transmiten información (como los testimonios y los módulos de "How ChildrenPath Works") no cuentan con el atributo `alt` o este está vacío. Esto impide que los lectores de pantalla (usados por personas con discapacidad visual) puedan interpretar el contenido.

![Evidence-No-Alt](../assets/chapter-5/Auditoria-Recibida/Problem-2-1.png)

**Recomendación:**
Agregar el atributo `alt` a todas las etiquetas `<img>`. Para imágenes decorativas, usar `alt=""` para que el lector de pantalla las ignore. Para imágenes informativas, redactar una descripción concisa de lo que muestran (ej. `alt="Ícono de alerta de proximidad"`).

---

#### PROBLEMA #3: Falta de "Empty States" en las tablas de administración.

* **Severidad:** 2
* **Heurística violada:** Usability - Prevención de errores / Ayuda a los usuarios a reconocer, diagnosticar y recuperarse de errores.

**Problema:**
En las vistas del Web Application destinadas al administrador (como el directorio de Conductores, Vehículos o Estudiantes), cuando el usuario aplica un filtro de búsqueda (por ejemplo, buscar unidades con estado "Maintenance") y no hay resultados coincidentes, la pantalla muestra una tabla completamente vacía. El sistema no comunica si se trata de un error de carga, si el filtro no arrojó resultados o si simplemente no hay datos en el sistema, lo que genera confusión.

![Evidencia - Tabla vacía con mensaje generico](../assets/chapter-5/Auditoria-Recibida/Problem-3-1.png)

**Recomendación:**
Diseñar e implementar un "Empty State" (estado vacío) para las tablas. Cuando no haya resultados, se debe mostrar un ícono representativo acompañado de un mensaje claro como: *"No se encontraron vehículos con ese filtro"*. Además, se debe incluir un botón que permita *"Limpiar filtros"* para que el usuario pueda volver a ver la lista completa fácilmente.


---

#### PROBLEMA #4: Falta de acciones visibles y claras para resolver conflictos.

* **Severidad:** 3
* **Heurística violada:** Usability - Ayuda a los usuarios a reconocer, diagnosticar y recuperarse de errores / Control y libertad del usuario.

**Problema:**
En la vista de **Assignment Management**, el sistema indica correctamente que hay conflictos (por ejemplo, "Conflicts: 2" y el estado "Conflict" para la estudiante Valeria Cruz). Sin embargo, en la tabla de "Assignment registry", la columna "Actions" no presenta ningún botón, enlace o menú contextual que le permita al administrador hacer clic para resolver dicho conflicto. El usuario puede ver que hay un problema, pero no tiene una acción directa para solucionarlo, lo que lo deja sin una ruta clara para completar su tarea.

![Evidencia - Tabla sin acciones para conflictos](../assets/chapter-5/Auditoria-Recibida/Problem-4-1.png)

**Recomendación:**
La columna "Actions" debe incluir un botón de acción claro (por ejemplo, "Revisar" o "Resolver") para cada fila que tenga un estado de "Conflict" o "Pending". Al hacer clic, se podría abrir un modal o un panel lateral que permita al administrador reasignar la ruta, el vehículo o el conductor para solucionar el conflicto de manera directa e intuitiva.

---

#### PROBLEMA #5: El significado del "Validation score" es ambiguo y no se explica.

* **Severidad:** 2
* **Heurística violada:** Usability - Correspondencia entre el sistema y el mundo real / Visibilidad del estado del sistema.

**Problema:**
La interfaz muestra una columna llamada "Score" con valores numéricos (98%, 95%, 76%) y tarjetas que muestran "Validation score". Para un administrador nuevo o externo, el término "Score" es abstracto. No hay una leyenda, un tooltip (texto emergente) o una sección de ayuda que explique qué significa exactamente: ¿es una calificación de seguridad del conductor, una medida de eficiencia de la ruta, o una probabilidad de que la asignación sea correcta? Esta falta de contexto puede llevar a interpretaciones erróneas y a una mala toma de decisiones.

![Evidencia - Columna Score sin explicación](../assets/chapter-5/Auditoria-Recibida/Problem-5-1.png)

**Recomendación:**
Se debe agregar un ícono de información (ⓘ) junto al encabezado de la columna "Score" o al valor numérico. Al pasar el cursor sobre él, debería aparecer un tooltip que explique la métrica (ej. "Puntuación de validación: 100% indica que la asignación no presenta conflictos de horario ni de capacidad"). Además, se podría usar un código de colores (verde para alto, ámbar para medio, rojo para bajo) junto con el número para facilitar la interpretación visual rápida.

---

#### PROBLEMA #6: La tabla de "Assignment registry" carece de funcionalidades de búsqueda y filtrado.

* **Severidad:** 2
* **Heurística violada:** Usability - Reconocimiento antes que recuerdo / Flexibilidad y eficiencia de uso.

**Problema:**
La tabla de "Assignment registry" lista 24 asignaciones (según la tarjeta "Total assignments: 24"). Sin embargo, no se observa en la interfaz ningún campo de búsqueda, selector de filtro por estado (Validated, Pending, Conflict) ni opción para ordenar las columnas (por ejemplo, por nombre de estudiante o por puntuación). Si un administrador necesita encontrar rápidamente una asignación específica entre las 24 (y potencialmente muchas más), se ve obligado a escanear visualmente toda la lista, lo cual es ineficiente y propenso a errores.

![Evidencia - Tabla sin barra de búsqueda ni filtros](../assets/chapter-5/Auditoria-Recibida/Problem-6-1.png)

**Recomendación:**
Se debe incorporar una barra de búsqueda encima de la tabla que permita buscar por nombre de estudiante o ID. Asimismo, se deben añadir filtros rápidos (por ejemplo, botones o un menú desplegable) para mostrar solo las asignaciones en estado "Validated", "Pending" o "Conflict". También sería útil permitir la ordenación de las columnas haciendo clic en sus encabezados.


## **5.4. About-the-Product Video**

El video *About-the-Product* de **Children Path** presenta nuestra propuesta de valor y modelo de negocio orientado a modernizar y asegurar el transporte escolar. Dirigido tanto a los visitantes del *Landing Page* —interesados en conocer el alcance comercial y los planes de suscripción de la plataforma— como a los usuarios finales de nuestras aplicaciones (empresas de transporte escolar, conductores y padres de familia), el video recorre las funcionalidades clave que respaldan la operación diaria: gestión de flotas y conductores, administración de estudiantes y asignaciones de rutas, control de viajes y abordajes, monitoreo, alertas operativas y gestión de suscripciones.

La narración mantiene un tono cercano, profesional y enfocado en la seguridad y transparencia, consistente con la identidad de **Children Path**. Asimismo, el material audiovisual incorpora el testimonio positivo de un usuario participante en nuestras entrevistas de validación, quien respalda la utilidad y claridad de la plataforma para optimizar el seguimiento y la coordinación del traslado escolar.

| Atributo | Contenido |
|----------|-----------|
| **Duración** | 3:31 |
|**Link**|[Link de about the product](https://youtu.be/MkpQFCLBED4?si=iw0546EOIvJnl_6u)|

**Vista previa del video:**

![Screenshot del Video About-the-Product de Children Path](../assets/chapter-5/about-the-product.png)

---

