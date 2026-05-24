# Trazabilidad (índice liviano)

**Propósito:** anclar **solo** lo que más drift suele generar (auth, reglas transversales, contrato metadata), sin duplicar el catálogo RF ni las tablas de API.

**Catálogo completo de requisitos:** `ANALISIS.md` §6.  
**Rutas HTTP y UI:** `DISEÑO.md` §9 y §10.  
**Ubicación en código:** `ARCHITECTURE.md` §2–5.

---

## Autenticación y sesión

| ID | Qué traza | Backend | Frontend |
|----|------------|-----------|----------|
| RF-A01 | Login JWT | `POST /api/auth/login` | `/login`, `AuthService` |
| RF-A02 | Modo auth / sesión | `GET /api/auth/me` | `APP_INITIALIZER`, `AuthService` |
| RF-A03 | Roles operador / admin | `middleware/auth.js` | `authGuard`, `adminGuard` |

**Detalle normativo:** `ARCHITECTURE.md` §7 y `DECISIONS.md` (DEC-014, DEC-015).

---

## Reglas transversales de negocio

| ID | Regla | Implementación (pista) |
|----|--------|-------------------------|
| RF-TR-01 | Captura solo con plantilla activa (`estatus === 1`) | `POST /api/entrevistas/:id/respuestas` |
| RF-TR-02 | Una respuesta → como máximo un pedido | FK única `respuesta_entrevista_id`, API `409` |
| RF-TR-03 | En pedidos, “respuesta” = captura (`respuesta_entrevista_id`), no plantilla | Listados UI + `GET /api/pedidos` includes |
| RF-TR-04 | Toda incidencia debe quedar ligada a un `Pedido` (trazabilidad vía `respuesta_entrevista_id`) | `incidencias.controller.js` `POST` |
| RF-TR-05 | Captura de plantilla logística: si hay pedidos registrados, debe elegirse uno válido en `pedido_registrado`; nombre/contacto/observaciones (y fecha preferida si aplica) se resuelven desde ese pedido en servidor | `entrevistas.controller.js`, `logisticaMetadataHydrate.js` |
| RF-TR-06 | «Crear pedido» desde panel admin o seguimiento (`Captura#`) abre formulario de alta con captura preseleccionada | `routerLink` + `queryParams` → `/capturas/nuevo?respuestaId=` (DEC-025) |

---

## Panel admin (DEC-024)

| ID | Qué traza | Backend | Frontend |
|----|------------|-----------|----------|
| RF-23 | Dashboard de supervisión | `GET /api/admin/dashboard` | `/admin`, `AdminDashboardService`, `adminGuard` |
| RF-24 | Diagramas UML (documentación técnica) | `GET /api/admin/diagramas` (texto `.puml`) | `/admin/documentacion`, `AdminDiagramasService`, `plantuml-url.ts`, render vía `plantuml.com` (DEC-026) |

---

## Incidencias — UI (DEC-022)

**Especificación completa:** `DISEÑO.md` §8.

| ID | Regla | Alta | Edición |
|----|--------|------|---------|
| RF-20-UI-01 | Campo `resolucion` | Oculto | Visible solo si `estado` = `resuelta` \| `cerrada` |
| RF-20-UI-02 | Cuestionario post-venta | `FormularioDinamicoComponent` editable; va en `POST` | Bloque solo lectura; **no** en body del `PUT` |
| RF-20-UI-03 | Plan vs resolución | `accion_sugerida` en cuestionario | `resolucion` en cierre del caso |

| Archivo | Rol |
|---------|-----|
| `incidencias-form.component.ts` | `mostrarResolucion()`, `esNueva`, `lineasCuestionario()`, payload `PUT` sin cuestionario |
| `incidencias.controller.js` | `PUT` actualiza `cuestionario_json` solo si viene en body |
| `postventa-incidencia.json` | Contrato del cuestionario (incl. `accion_sugerida`) |

---

## Contrato metadata (artefactos)

| Artefacto | Rol |
|-----------|-----|
| `docs/metadata/entrevista.json` | Ejemplo canónico + `schemaVersion` |
| `backend/src/data/defaultInterviewMetadata.json` | Seed de plantilla inicial |
| `docs/metadata/postventa-incidencia.json` | Cuestionario canónico de incidencias / post-venta |
| `backend/src/data/postventaMetadata.json` | Metadata servida por `/api/incidencias/metadata` |
| `docs/metadata/logistica.json` | Entrevista canónica de logística (retiro, envío, embalaje, fragilidad) |
| `backend/src/data/logisticaMetadata.json` | Seed de plantilla «Logistica de entrega» |
| `backend/src/utils/logisticaMetadataHydrate.js` | Hidrata opciones de pedido y `pedidos_logistica_contexto` en `GET /api/entrevistas/:id`; reglas en `POST .../respuestas` para logística |
| `backend/src/controllers/capturas.controller.js` | `GET /api/capturas/seguimiento` (listado unificado) |
| `backend/src/controllers/admin.controller.js` | `GET /api/admin/dashboard`, `GET /api/admin/diagramas` |
| `frontend/src/app/features/admin/` | Panel de supervisión y documentación técnica (solo admin) |
| `frontend/src/app/features/admin/pages/admin-documentacion/` | UI RF-24: pestañas, `<img>` SVG/PNG, fuente `.puml` colapsable |
| `frontend/src/app/features/admin/utils/plantuml-url.ts` | Codifica `source` → URL servidor público PlantUML |
| `docs/v2/diagramas/*.puml` | Fuentes UML canónicas (clases, casos de uso, paquetes) |
| `backend/src/utils/metadata.js` | `validateMetadata`, `validateAnswers`, derivados |

Cambio de contrato JSON: actualizar seed si aplica, `entrevista.json`, `postventa-incidencia.json`, `logistica.json`, `ANALISIS.md` §5 y una fila en `DECISIONS.md` si implica decisión de compatibilidad.
