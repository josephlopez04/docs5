# Decisiones arquitectónicas (registro ligero)

**Fuente única:** toda decisión de stack, dominio, seguridad o convención que deba recordarse entre sesiones se registra **solo aquí**. No duplicar tablas equivalentes en `ARCHITECTURE.md` ni en `DISEÑO.md` §10.

**Formato:** una tabla; cada fila es una decisión **ADR-lite** (sin plantillas largas).  
**Convención:** `DEC-XXX` incremental; si una decisión queda obsoleta, marcar estado *reemplazada* y enlazar la nueva fila si existe.

---

| ID | Fecha | Decisión | Motivo | Impacto | Estado |
|----|--------|----------|--------|---------|--------|
| DEC-001 | — | Monorepo lógico: `frontend/` y `backend/` con dependencias separadas | Simplicidad académica y arranque independiente | Dos `package.json`; proxy Angular → API en dev | vigente |
| DEC-002 | — | Angular standalone + rutas lazy por feature (`entrevistas`, `pedidos` montado bajo ruta SPA `/capturas`) | Menor bundle inicial y límites claros | Componentes standalone; `loadChildren` / rutas por feature | vigente |
| DEC-003 | — | UI con Angular Material + tema predefinido | Coherencia visual y menos CSS global duplicado | Dependencias Material/CDK/animations | vigente |
| DEC-004 | — | API REST JSON con Express; ORM Sequelize | Alineación con stack docente habitual; portable SQLite/MySQL | Rutas en `routes/`; modelos Sequelize | vigente |
| DEC-005 | — | Persistencia dual: MySQL como entorno local objetivo vía `.env`, SQLite como fallback sin configuración | Proyecto ejecutable en entorno real sin perder portabilidad académica | Variables primarias `APP_DB_*`; si faltan, fallback a SQLite | vigente |
| DEC-006 | — | `sequelize.sync()` en arranque | Adecuado para prototipo; sin migraciones versionadas aún | Esquema sigue al código; no usar como patrón producción sin migraciones | vigente |
| DEC-007 | — | Reglas de metadata y respuestas centralizadas en `backend/src/utils/metadata.js` | Controladores delgados; validación única | Cambios de contrato implican código + docs metadata | vigente |
| DEC-008 | — | Plantillas con baja lógica (`estatus = 0`) | Preservar historial de respuestas | DELETE admin no borra fila física de entrevista | vigente |
| DEC-009 | — | Como máximo **un** pedido por `respuesta_entrevista_id` (FK única) | Regla de negocio explícita | API puede responder 409 ante duplicado | vigente |
| DEC-010 | — | Captura solo si plantilla activa (`estatus === 1`) | Evitar respuestas contra plantillas retiradas | `POST .../respuestas` valida estatus | vigente |
| DEC-011 | — | Estados de pedido cerrados en servidor | Informes y validación predecibles | Lista fija: borrador, cotizado, aprobado, en_produccion, entregado, cancelado | vigente |
| DEC-012 | — | Sin autenticación ni autorización en esta versión | Alcance académico inicial | Reemplazada por DEC-014 / DEC-015 | reemplazada |
| DEC-014 | — | Autenticación JWT (Bearer) y roles `operador` / `admin` | Separación admin vs captura/pedidos | Backend: `middleware/auth.js`, `POST /api/auth/login`, `GET /api/auth/me`; semilla `admin`/`operador` | vigente |
| DEC-015 | — | Modo laboratorio `AUTH_REQUIRED=false` mantiene contratos y rutas sin token | Compatibilidad con demos y guías previas | Sin JWT: middleware no exige usuario; Angular `authGuard` permite paso | vigente |
| DEC-013 | — | Contrato canónico de ejemplo en `docs/metadata/entrevista.json` | Una sola fuente para ejemplos y `schemaVersion` | `entrevista-3d.metadata.json` como auxiliar alineado o redundante | vigente |
| DEC-016 | — | Documentación: `IA-CONTEXT.md` como único bloque copiable para IA; `DECISIONS.md` como única tabla ADR-lite; `TRACEABILITY.md` solo índice crítico (auth, RF-TR, metadata) | Evitar tablas RF/API duplicadas entre archivos | `GOVERNANCE.md` §1; catálogo RF en `ANALISIS.md` §6; API en `DISEÑO.md` §9 | vigente |
| DEC-017 | — | Variables de entorno namespaced `APP_*` como fuente primaria; compatibilidad temporal con `DB_*` y `BDD_*` | Evitar colisiones con otros backends locales y simplificar despliegue | `APP_DB_*`, `APP_JWT_SECRET`; `database.js` y auth hacen fallback a nombres legacy | vigente |
| DEC-018 | 2026-05 | Presentación: CSS global + utilidades de página + shell Material; captura en una sola página sin subcomponentes lista/resumen separados | Coherencia visual y menos archivos huérfanos | `styles.css`, `app-shell`, `entrevistas-page`; ver `ARCHITECTURE.md` §3.3–3.4 | vigente |
| DEC-020 | 2026-05 | Seguimiento comercial en UI bajo `/capturas` (misma feature `pedidos/`); API dedicada `GET /api/capturas/seguimiento` para filas Pedido#/Logistica#/Captura#; enlaces legacy `/pedidos*` redirigen | Unificar vista operativa sin duplicar CRUD de pedidos | `app.routes.ts`, `capturas.routes.js`, `capturas.controller.js`, `capturas-seguimiento.service.ts` | vigente |
| DEC-021 | 2026-05 | `AUTH_REQUIRED=true` por defecto en `.env` / `.env.example`; modo sin login solo con `false` explícito | Entrega académica con JWT y roles visibles desde el arranque | `backend/.env.example`, `auth.guard.ts`, README | vigente |
| DEC-022 | 2026-05 | Incidencias: cuestionario post-venta solo en alta; en edición solo lectura y `PUT` sin `cuestionario_json`; **resolución** en UI solo con estado `resuelta` o `cerrada` | Separar plan inicial (cuestionario) de cierre (resolución); evitar sobrescribir diagnóstico | `incidencias-form.component.*` | vigente |
| DEC-023 | 2026-05 | Base MySQL local independiente `3dbusiness` (`APP_DB_NAME` / `BDD_NAME`); script `create-mysql-db.js` | No reutilizar BD de otros proyectos; SQLite fallback en `data/3dbusiness.sqlite` | `database.js`, `backend/scripts/create-mysql-db.js` | vigente |
| DEC-024 | 2026-05 | Rol `admin`: **Panel de supervisión** en `/admin` sustituye la UI de administración de plantillas (`/entrevistas/admin*`); plantillas fijas por seed | Supervisión de negocio vs. mantenimiento de formularios; API `admin/*` de entrevistas sin pantalla | `features/admin/`, `admin.controller.js`; rutas legacy redirigen a `/admin` | vigente |
| DEC-025 | 2026-05 | Navegación «Crear pedido» desde captura pendiente: `routerLink` `['/capturas/nuevo']` + `queryParams: { respuestaId }` (no URL con query en un solo string) | Angular no interpreta bien `?` en `routerLink` string; evita caer solo en listado `/capturas` | `admin-dashboard`, `pedidos-list` | vigente |
| DEC-026 | 2026-05 | RF-24: renderizado visual UML en SPA vía servidor público `plantuml.com`; backend solo sirve texto `.puml`; sin PNG/SVG en repo ni PlantUML/Java local | Separar fuente canónica (`.puml`) de artefacto visual; `plantuml-encoder` solo codifica URL | `AdminDocumentacionComponent`, `plantuml-url.ts`, `DISEÑO.md` §2.1.1 | vigente |

**Cómo añadir una decisión:** nueva fila con `DEC-0NN`, fecha actual, decisión en una frase, motivo corto, impacto en una línea, estado `vigente`.
