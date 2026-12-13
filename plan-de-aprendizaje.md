# Mi plan de aprendizaje · 8 semanas

## Diagnóstico
- **Lo que ya sé hacer (con evidencia):**
  - Desarrollar un frontend completo **mobile-first en React + TypeScript + Redux Toolkit** con foco en accesibilidad, manejo de errores HTTP y flujos de negocio reales (login por rol, catálogo público con badges de stock, ABM de productos con validación UI, carrito con límite de stock y manejo de `409`, gestión de estados de pedidos con historial y panel de ventas con filtros de fecha). Evidencia: commits `3727f81`, `d242061`, `9da12f9`, `87ca97a`, `4a5110b`, `be07c58` y `f1f736e` (PRs #33, #36, #37, #38, #42, #43 y #44) en el repositorio grupal [FlorNV/feria-andina-integrador](https://github.com/FlorNV/feria-andina-integrador).
  - Construir endpoints REST en **Node.js + Express + TypeScript** con login simple, control de acceso por rol y ownership (`403`) y primeros tests de API, además de aplicar debugging guiado y refactorización segura sobre código existente. Evidencia: commits `628060d`, `bc91c93`, `a2e06a` y `035c68f` (PRs #34, #35 y #45) en [FlorNV/feria-andina-integrador](https://github.com/FlorNV/feria-andina-integrador).
  - Trabajar en equipo con Git/GitHub (revisión e integración de Pull Requests, Conventional Commits), documentar el uso y el impacto de la IA y aplicar comunicación técnica, storytelling y metodologías ágiles (Módulos 1 a 10). Evidencia: commit `e0d325b` (PR #46) y revisiones/merges de PRs #30, #31, #39, #40 y #41 en [FlorNV/feria-andina-integrador](https://github.com/FlorNV/feria-andina-integrador).
- **Lo que me falta para Full Stack Junior:**
  - En el proyecto integrador desarrollé gran parte del frontend y el módulo de autenticación/productos del backend, mientras que la configuración de CI/CD y los endpoints de pedidos/ventas con su batería de pruebas los llevaron otros compañeros.
  - Para consolidar mi perfil **Full Stack Junior**, me falta ganar autonomía en: **(1)** diseñar y escribir **tests de integración con Supertest + Vitest** cubriendo flujos completos de negocio y casos borde reales (`400`, `401/403`, `404`, `409`), y **(2)** configurar de punta a punta **pipelines de CI/CD y automatizaciones con GitHub Actions** (caché, cobertura, auditoría de dependencias, despliegue encadenado con `needs` y chequeos en PR). También quiero profundizar en **TypeScript avanzado** y **automatizaciones adicionales**, que quedan priorizados en la lista de espera para respetar el límite de objetivos simultáneos.

## Objetivos
1. **En 4 semanas (Semanas 1 a 4),** escribir una suite de **tests de integración con Supertest y Vitest** para la API REST de una tienda online (endpoints de catálogo/productos, carrito y pedidos con control de stock y roles), cubriendo al menos **3 casos borde por endpoint** (`400`, `401/403`, `404`, `409`) y alcanzando **>= 80 % de cobertura** en rutas y servicios. **Evidencia:** repositorio público del e-commerce con todos los tests en verde, reporte de cobertura y un archivo `docs/testing-supertest.md` resumiendo qué casos borde y errores detectó la suite.
2. **En 8 semanas (Semanas 5 a 8),** implementar un **pipeline completo de CI/CD y automatización con GitHub Actions** en el mismo e-commerce: workflow de CI en cada PR (caché de `npm`, `lint`, `typecheck`, tests de integración con umbral de cobertura y `npm audit`), workflow de CD encadenado con `needs` en `main` hacia un entorno de despliegue protegido, y al menos una automatización reutilizable para validar o describir PRs. **Evidencia:** archivos `.github/workflows/ci.yml` y `.github/workflows/cd.yml` ejecutándose en verde en la pestaña *Actions*, al menos 2 PRs de prueba (uno con falla intencional para demostrar que el pipeline bloquea el merge) y documentación actualizada en el `README.md`.

## Recursos (verificados)
| Recurso | Link | Lo propuso | Verificado |
|---|---|---|---|
| Supertest · Repositorio y documentación oficial | https://github.com/forwardemail/supertest | IA | Sí (HTTP 200, repositorio oficial vigente) |
| Vitest · Guía oficial (Getting Started) | https://vitest.dev/guide/ | IA | Sí (HTTP 200, documentación oficial vigente) |
| Vitest · Cobertura de código (`--coverage`) | https://vitest.dev/guide/coverage | IA | Sí (HTTP 200, documentación oficial vigente) |
| Express · Manejo de errores (Error Handling) | https://expressjs.com/en/guide/error-handling/ | IA | Sí (HTTP 200, documentación oficial vigente) |
| GitHub Actions · Crear y probar en Node.js | https://docs.github.com/es/actions/tutorials/build-and-test-code/nodejs | IA | Sí (HTTP 200, guía oficial en español) |
| GitHub Actions · Sintaxis de flujos de trabajo | https://docs.github.com/es/actions/reference/workflows-and-actions/workflow-syntax | IA | Sí (HTTP 200, referencia oficial en español) |
| GitHub Actions · Administrar entornos para la implementación | https://docs.github.com/es/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments | IA | Sí (HTTP 200, guía oficial en español) |

- **Descartados al verificar:**
  - `https://supertest.js.org/`: apareció como posible web de documentación, pero al abrirlo devuelve una redirección genérica (`302 supertest - JS.ORG`) sin documentación oficial. Se reemplazó por el repositorio oficial actual (`https://github.com/forwardemail/supertest`).
  - `https://github.com/visionmedia/supertest` y `https://github.com/ladjs/supertest`: URLs de organizaciones anteriores que hoy redirigen a `forwardemail/supertest`. Se descartaron para dejar la URL canónica vigente.
  - `https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-nodejs`: ruta vieja de GitHub Docs reorganizada por la plataforma; se reemplazó por la URL canónica actual en español (`/es/actions/tutorials/build-and-test-code/nodejs`).
  - `https://www.npmjs.com/package/supertest`: al validarlo devolvió restricción de acceso automatizado (`403`) y además duplica el README del repositorio oficial; se priorizó el repositorio directo en GitHub.

## Proyecto de práctica
**Tienda online (e-commerce) Full Stack** en TypeScript (React + Node.js/Express + Vitest + Supertest), con catálogo de productos, carrito, creación de pedidos con descuento atómico de stock y gestión de estados (`recibido → preparado → entregado`), tomando como referencia la arquitectura que ya conozco de *Feria Andina*.

- **Semanas 1–2:** levantar la API base del e-commerce y escribir tests de integración con Supertest para productos y validaciones de entrada (`200`, `201`, `400`, `404`), aplicando *practicar recordando* (escribir primero los casos borde sin mirar la guía y luego contrastar con la documentación oficial).
- **Semanas 3–4:** agregar tests de integración para pedidos, control de stock (`409`) y control de acceso por rol (`401`/`403`), medir cobertura con `@vitest/coverage-v8` (>= 80 %) y redactar `docs/testing-supertest.md`.
- **Semanas 5–6:** construir el workflow de CI en GitHub Actions con permisos mínimos (`permissions: contents: read`), caché de `npm`, `lint`, `typecheck`, tests con cobertura y `npm audit`; comprobar que el pipeline realmente frena errores rompiendo un test a propósito en un PR.
- **Semanas 7–8:** sumar el job/workflow de CD encadenado con `needs` en `main` con entorno protegido, agregar una automatización para PRs y documentar todo el flujo en el `README.md`.

## Hábitos
- **Bloques:** martes y jueves de 19:00 a 20:30 (dos bloques fijos de 1 h 30 min por semana = 3 horas semanales, agendados en el calendario como reunión fija; primeros 15 min para repasar documentación oficial y practicar recordando, y 1 h 15 min de práctica en código).
- **Límite de objetivos abiertos (WIP personal):** máximo **1 objetivo en progreso a la vez** y **2 objetivos en total** en estas 8 semanas. No arranco el Objetivo 2 (CI/CD) hasta cerrar con evidencia el Objetivo 1 (Supertest), ni tomo temas de la lista de espera antes de completar ambos.
- **Revisión:** cada **domingo a las 20:00** (20 minutos), miro: (1) qué tests o workflows nuevos quedaron en verde en el repo, (2) si cumplí los dos bloques de la semana y (3) qué me trabó, aplicando el ciclo de aprendizaje (*qué pasó con hechos → qué aprendo → qué ajusto la próxima semana*).
- **Si me atraso:** no abandono el plan ni intento recuperar todo en una maratón de domingo. Reduzco el alcance de esa semana a un entregable mínimo verificable (por ejemplo, 1 endpoint con sus 3 casos borde en lugar de 3 endpoints), reprogramo lo pendiente para el bloque del martes siguiente y, si acumulo más de 1 semana de atraso, muevo una mejora no crítica a la *Lista de espera* sin sacrificar la evidencia final del objetivo.

## Lista de espera
- **TypeScript avanzado** (genéricos complejos, utility types, discriminated unions y tipos compartidos entre front y back): es clave para el rol Full Stack, pero abrir 3 objetivos en 8 semanas con 3 horas semanales rompería mi límite de WIP y pondría en riesgo terminar con evidencia concreta. Queda como prioridad #1 del siguiente ciclo.
- **Automatizaciones avanzadas del ciclo de desarrollo** (hooks pre-commit con Husky/lint-staged, generación automática de `CHANGELOG.md` desde Conventional Commits y skills personalizadas de IA): espera a que domine primero el pipeline base de CI/CD en GitHub Actions.
- **Docker y PostgreSQL con `docker compose`**: espera a la siguiente etapa del e-commerce, cuando migre la persistencia a base de datos relacional en contenedores.
