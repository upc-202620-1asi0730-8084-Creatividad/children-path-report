# **Conclusions**

## **Conclusions and recommendations.**

### **Conclusiones**

- **Consolidación de la Arquitectura DDD, Seguridad IAM y Despliegue Cloud:** La implementación integral de los 14 *Bounded Contexts* del backend en **ASP.NET Core (.NET 10)** bajo *Clean Architecture* y *Domain-Driven Design (DDD)* —abarcando `IAM`, `Trips`, `Tracking`, `Subscriptions`, `Students`, `Profiles`, `Fleet`, `Drivers`, `Dashboard`, `Companies`, `Attendance`, `Assignments`, `Analytics` y `Alerts`— permitió resolver de forma estructurada las problemáticas de trazabilidad, seguridad y gestión operativa del transporte escolar. Asimismo, la publicación del servicio empaquetado con **Docker** en **Microsoft Azure Container Apps** (`children-path-api`), conectado a **Azure Database for MySQL 8.4** (`my-children-path-basedata`) y documentado mediante **Scalar (OpenAPI v3)**, garantizó disponibilidad continua y persistencia relacional en producción.
- **Integración Full-Stack y Validación de la Propuesta de Valor:** La conexión de extremo a extremo entre la aplicación web desarrollada en **Vue 3 y Vite** (desplegada en **Firebase Hosting**), el portal institucional (publicado en **GitHub Pages**) y los servicios RESTful en Azure confirmó las hipótesis planteadas al inicio del proyecto. Las entrevistas de validación (con una valoración promedio de 9.3/10) demostraron que el monitoreo en tiempo real y las alertas de proximidad reducen significativamente la incertidumbre de los padres de familia, mientras que las empresas transportistas y conductores optimizan el control de flotas, rutas y asistencia escolar.
- **Rigurosidad en Gestión de Configuración y Trabajo Colaborativo (ABET SO5):** La aplicación disciplinada del modelo **GitFlow** (`main`, `develop`, `feature/*`, `release/*`), el versionado semántico (*SemVer*) y los *Conventional Commits* a lo largo de los cuatro sprints permitió integrar aportes paralelos sin pérdidas de código. La distribución equilibrada de responsabilidades y el liderazgo compartido evidenciaron la madurez del equipo para planificar hitos, resolver bloqueos técnicos de integración y cumplir al 100 % los objetivos de cada iteración.
- **Calidad UX/UI, Accesibilidad y Mejora Continua:** La ejecución de pruebas de validación con usuarios reales y las evaluaciones heurísticas cruzadas permitieron detectar y corregir oportunamente oportunidades de mejora en usabilidad, arquitectura de información y diseño inclusivo WCAG (enrutamiento por rol en el inicio de sesión, contraste visual, estados vacíos en tablas y visibilidad de alertas), elevando la calidad y accesibilidad de la experiencia final.

### **Recomendaciones**

- **Evolución de la Seguridad y Autenticación Avanzada (OAuth2, Refresh Tokens y 2FA):** Sobre la base del módulo `IAM` con tokens JWT y control de acceso basado en roles (RBAC) ya operativo, se recomienda incorporar rotación automática de sesiones (*Refresh Tokens*), autenticación federada mediante OAuth2/OpenID Connect (Google o Microsoft) y verificación en dos pasos (2FA) para cuentas administrativas y de empresas transportistas.
- **Desarrollo de Aplicaciones Móviles Nativas y Notificaciones Push:** Para expandir el ecosistema web actual, se recomienda implementar aplicaciones móviles nativas (Android e iOS) enfocadas en conductores y apoderados, integrando **Firebase Cloud Messaging (FCM)** para el envío de notificaciones *push* instantáneas y transmisión continua de geolocalización GPS en segundo plano.
- **Automatización Completa de Pruebas y Pipelines CI/CD:** Se aconseja complementar la infraestructura desplegada en Azure Container Apps, Firebase Hosting y GitHub Pages incorporando suites automatizadas de pruebas de integración y extremo a extremo (mediante **xUnit** en .NET y **Vitest/Playwright** en Vue 3) dentro de flujos de **GitHub Actions**, ejecutando validaciones automáticas antes de cada fusión hacia `main`.
- **Analítica Predictiva, Geocercas Dinámicas y Exportación Gerencial:** En futuras versiones del producto, se recomienda incorporar geocercas dinámicas para generar alertas automáticas ante desvíos de ruta y ampliar el módulo `Analytics` con reportes exportables en formatos **PDF** y **Excel** que respalden la toma de decisiones operativas y financieras de las empresas de transporte escolar.

---

## **Video About-the-Team**

En el video *About-the-Team*, el equipo **Creatividad** presenta una síntesis integral del proceso colaborativo desarrollado a lo largo del ciclo para concebir, diseñar, implementar y desplegar la plataforma **Children Path**. A través de capturas y grabaciones de sesiones reales de coordinación, tableros ágiles, flujo de trabajo en GitHub y demostraciones técnicas acompañadas de narración en voz en off, se expone la evolución del producto desde la investigación inicial hasta su puesta en producción en la nube. Finalmente, cada integrante comparte su testimonio ante cámara detallando las actividades lideradas, el cumplimiento de los criterios del **Student Outcome 5 de ABET** y las competencias técnicas y de trabajo en equipo consolidadas durante el proyecto.

**Captura del Video:**

![Video About-the-Team - ChildrenPath](../assets/chapter-5/about.jpg)

### Información del Video

| Atributo | Contenido |
| :--- | :--- |
| **Duración** | 00:08:56 |
| **Enlace Microsoft Stream** | [Video About-the-Team — Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315640_upc_edu_pe/IQClQkoHJIT3S64s73dxrU7dAV0t60DwLLBconzXwRJapmY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=1ahbeO) |
| **Enlace YouTube (Landing Page)** | https://upc-202620-1asi0730-8084-creatividad.github.io/children-path-website/ *(reemplazar por la URL directa de YouTube incrustada en la sección About the Team)* |
| **Secuencia de Contenido (`hh:mm:ss`)** | `00:00:05` – Proceso de trabajo del equipo (sesiones reales y narración en off)<br>`00:04:42` – Testimonio de Brandon Wilder Soto Palacios<br>`00:06:37` – Testimonio de Diana Pareja Cáceres<br>`00:07:35` – Testimonio de Luis Alonso Huaco Oliva |
