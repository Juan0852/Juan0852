<div align="center">
  <img src="assets/header.svg" width="100%" alt="Juan José Montero · Desarrollador de software · Backend y Mobile · Barcelona">
</div>

## Sobre mí

Soy desarrollador de software, técnico superior en **Desarrollo de Aplicaciones Multiplataforma (DAM)**, con foco en **backend sobre la JVM**. Diseño e implemento APIs REST con **Spring Boot** sobre una arquitectura por capas (*controller → service → repository*), con DTOs y mappers que desacoplan el contrato HTTP del modelo de persistencia, seguridad *stateless* con **Spring Security y JWT**, y persistencia relacional con **JPA/Hibernate** sobre **MySQL** y **PostgreSQL**.

Me apasiona la **automatización**: si un proceso se repite, lo convierto en código. Integro asistentes y agentes de IA en mi flujo de trabajo para acelerar el desarrollo y el diagnóstico de errores.

- **Arquitectura.** MVC por capas en backend y MVVM con flujo de datos unidireccional en Android. Fundamentos de **Domain-Driven Design** (modelado del dominio y separación entre dominio e infraestructura) y de **arquitecturas de microservicios**.
- **Datos.** Modelado relacional y SQL sobre MySQL y PostgreSQL, con ORM tanto en Java (JPA/Hibernate) como en Node.js (Prisma).
- **Cloud.** Me estoy formando en **AWS** con el curso *AWS Solutions Architect* (en curso): servicios base de cómputo y almacenamiento como **EC2, S3 y Lambda**.
- **Móvil.** Apps Android nativas con **Kotlin y Jetpack Compose**, consumo de APIs con Retrofit y corrutinas.
- **Soporte IT.** Antes de dedicarme al desarrollo trabajé en soporte técnico bilingüe (ES/EN) para una gran empresa tecnológica: diagnóstico, *troubleshooting* y gestión de incidencias con usuarios finales.

## Stack tecnológico

| Área | Tecnologías |
|:--|:--|
| **Lenguajes** | <img src="https://skillicons.dev/icons?i=java,kotlin,ts,js,html,css" height="36" alt="Java, Kotlin, TypeScript, JavaScript, HTML, CSS"><br>Java · Kotlin · TypeScript · JavaScript · SQL · HTML · CSS |
| **Backend** | <img src="https://skillicons.dev/icons?i=spring,hibernate,nodejs,express" height="36" alt="Spring, Hibernate, Node.js, Express"><br>Spring Boot · Spring Web MVC · Spring Security · Spring Data JPA · Hibernate · JWT · Bean Validation · API REST · Node.js · Express |
| **Bases de datos** | <img src="https://skillicons.dev/icons?i=mysql,postgres" height="36" alt="MySQL, PostgreSQL"><br>MySQL · PostgreSQL · modelado relacional |
| **Móvil** | <img src="https://skillicons.dev/icons?i=androidstudio,kotlin" height="36" alt="Android Studio, Kotlin"><br>Android · Jetpack Compose · Material 3 · Retrofit · corrutinas y Flow |
| **Cloud** *(en formación)* | <img src="https://skillicons.dev/icons?i=aws" height="36" alt="AWS"><br>AWS: EC2 · S3 · Lambda |
| **Arquitectura** | MVC · MVVM · arquitectura por capas · DDD *(fundamentos)* · microservicios *(fundamentos)* |
| **Herramientas** | <img src="https://skillicons.dev/icons?i=git,github,postman,maven,gradle,vscode" height="36" alt="Git, GitHub, Postman, Maven, Gradle, VS Code"><br>Git · GitHub · Postman · Maven · Gradle · Android Studio · VS Code |

## Proyectos destacados

### MentorMind · plataforma social para aprender programación

Proyecto final de DAM, formado por una API REST y una app Android nativa que la consume.

**[Backend · Java 21 y Spring Boot 4](https://github.com/Juan0852/Mentor-Mind-Backend)**

- API REST de **52 endpoints** documentados, con arquitectura por capas, DTOs de entrada y salida, y mappers.
- Seguridad *stateless* con Spring Security: filtro JWT por petición (`OncePerRequestFilter`), contraseñas con BCrypt y autorización por rol.
- **12 entidades JPA** sobre MySQL, consultas JPQL, paginación con `Pageable`, borrado lógico y auditoría de fechas desde una entidad base.
- Gestión global de errores con `@RestControllerAdvice` y excepciones de dominio propias.

**[App Android · Kotlin y Jetpack Compose](https://github.com/Juan0852/Mentor-Mind)**

- MVVM con flujo de datos unidireccional: estado inmutable expuesto por `StateFlow` y eventos de un solo uso.
- Capas `data / domain / ui` con repositorios como contrato y mappers entre DTO, dominio e interfaz.
- Retrofit y OkHttp con interceptor de token *Bearer*, sesión en DataStore y errores de red tipados con un `AppResult` sellado.
- Unas 17.000 líneas de Kotlin y diez pantallas.

<!-- VÍDEO DE MENTORMIND: cuando esté grabado, sustituye esta línea por el enlace o el archivo del vídeo -->

### [TaskFlow](https://github.com/Juan0852/taskflow-project) · gestor de tareas con estética de IDE

- Backend en **Node.js y Express 5** con **Prisma** sobre **PostgreSQL**, validación con Zod y documentación OpenAPI.
- Autenticación por sesión con cookie `httpOnly` y contraseñas cifradas con Argon2.
- Frontend en JavaScript modular (ES Modules) con Vite y Tailwind CSS: vista de lista, kanban, papelera y terminal de comandos integrada.

<!-- VÍDEO DE TASKFLOW: cuando esté grabado, sustituye esta línea por el enlace o el archivo del vídeo -->

### En desarrollo

- **[ExamInA](https://github.com/Juan0852/ExamInA)**: plataforma para preparar la Selectividad. Monorepo en TypeScript con API modular, Prisma sobre PostgreSQL y proveedores desacoplados por interfaz (corrección con IA, OCR y almacenamiento en S3). En fase inicial.

## Trayectoria

| Periodo | Etapa |
|:--|:--|
| **2026** | Desarrollador de software en prácticas |
| **2024 – 2026** | CFGS en Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **2021 – 2022** | Agente de soporte técnico bilingüe (ES/EN) para una gran empresa tecnológica |
| **En curso** | AWS Solutions Architect |

**Idiomas:** español (nativo) e inglés (B1–B2).

<!-- CONTACTO: cuando tengas el enlace de LinkedIn, descomenta este bloque y sustituye TU-USUARIO
## Contacto

<a href="https://www.linkedin.com/in/TU-USUARIO"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
-->

<div align="center">
  <img src="assets/footer.svg" width="100%" alt="while (true) { aprender(); construir(); automatizar(); }">
</div>
