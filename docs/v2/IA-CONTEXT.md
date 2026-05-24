# Contexto para sesiones de IA (copiar / pegar)

Texto mínimo para arrancar una sesión sin reexplicar el repo. Ajustar solo si cambió el alcance o el stack.

---

```text
Repo: monorepo lógico con frontend/ (Angular standalone + Material, lazy por feature) y backend/ (Node + Express + Sequelize). Sin package.json único en raíz.

Dominio: impresión 3D bajo pedido. Flujo: plantilla de entrevista (metadata JSON) → captura de respuestas → pedido opcional vinculado a una respuesta 3D → captura opcional de logística vinculada a un pedido existente → incidencia/post-venta opcional ligada a un pedido. Listado unificado de seguimiento en UI `/capturas` (`GET /api/capturas/seguimiento`).

Fuentes de verdad documentales:
- docs/v2/ANALISIS.md — requisitos y reglas de negocio
- docs/v2/DISEÑO.md — casos de uso, API, rutas UI, modelo conceptual
- docs/v2/diagramas/*.puml — diagramas UML (clases, casos de uso, paquetes); fuente canónica; ver DISEÑO.md §2.1
- docs/v2/ARCHITECTURE.md — estructura de carpetas y flujo técnico
- docs/v2/GOVERNANCE.md — reglas de cambio y checklist
- docs/v2/DECISIONS.md — decisiones (ADR-lite)
- docs/v2/TRACEABILITY.md — índice liviano (auth, RF-TR, artefactos metadata); catálogo RF en ANALISIS §6
- docs/metadata/entrevista.json — contrato canónico de ejemplo para metadatos_json (incluye schemaVersion)
- docs/metadata/postventa-incidencia.json — cuestionario canónico de incidencias / post-venta
- docs/metadata/logistica.json — cuestionario canónico de logística (retiro, envío, embalaje, fragilidad)

Entidades persistentes: User (username, role), Entrevista (metadatos_json, estatus 0/1), RespuestaEntrevista (respuestas_json, respuestas_detalle_json, resumen_precio_json), Pedido (respuesta_entrevista_id único → 0..1 pedido por respuesta), Incidencia (pedido_id, respuesta_entrevista_id derivada, tipo, estado, prioridad, asignación interna y cuestionario_json).

API principal: /api/auth (login, me); /api/entrevistas (list, :id, respuestas; admin/* y new sin UI); /api/pedidos (CRUD, respuestas-options); /api/capturas (GET /seguimiento); /api/incidencias (metadata, pedidos-options, users-options, CRUD); /api/admin (GET /dashboard, GET /diagramas — solo admin); /health.

Reglas críticas: (1) POST respuestas solo si plantilla activa estatus===1. (2) Un solo pedido por respuesta. (3) Estados de pedido cerrados en servidor. (4) Toda incidencia cuelga de un pedido y hereda su respuesta para trazabilidad. (5) Plantilla logística: si hay pedidos en el sistema, la captura debe referenciar un pedido válido; el servidor valida y puede hidratar datos de cliente (RF-TR-05, `logisticaMetadataHydrate.js`).

Config local recomendada: MySQL vía `APP_DB_*` con base `entrevistas_3d`; SQLite queda como fallback si no hay configuración. Compatibilidad temporal con `DB_*` y `BDD_*`.

Auth: JWT con roles `operador` y `admin` cuando `AUTH_REQUIRED=true` en backend (`APP_JWT_SECRET` obligatorio; `JWT_SECRET` fallback legacy). Con `AUTH_REQUIRED=false` la API acepta las mismas rutas sin Bearer (laboratorio). Usuarios sembrados: `admin`/`admin123`, `operador`/`operador123` (cambiar en producción).

Incidencias (DEC-022, `DISEÑO.md` §8): alta `/incidencias/nueva` — cuestionario editable en POST, sin resolución; edición `/incidencias/editar/:id` — cuestionario solo lectura, PUT sin cuestionario_json; resolucion solo si estado resuelta o cerrada. Plan inicial = accion_sugerida; resolucion = cierre.

Limitaciones explícitas: CORS abierto en prototipo; sequelize.sync en arranque (no migraciones versionadas aún).

Presentación: CSS global + shell sticky; captura en `EntrevistasPageComponent`; seguimiento en `/capturas` (`pedidos-list`, `pedidos-form`); incidencias con `FormularioDinamicoComponent` en alta. Rol admin: **Panel admin** en `/admin` (KPIs y supervisión; sin UI de plantillas, DEC-024); **Documentación técnica** en `/admin/documentacion` (RF-24): API devuelve texto `.puml`; SPA renderiza vía servidor público `plantuml.com` (DEC-026; requiere internet). Crear pedido desde captura pendiente: `/capturas/nuevo?respuestaId=` vía `queryParams` (DEC-025). Rutas `/pedidos*` y `/entrevistas/admin*` redirigen según `app.routes.ts`.

Al cambiar comportamiento: seguir el checklist en `GOVERNANCE.md` §3 (incluye actualizar `TRACEABILITY.md` solo si afecta auth, RF-TR o contrato metadata).
```

---

## Referencias rápidas para el asistente

| Pregunta del usuario | Ir primero a |
|----------------------|----------------|
| ¿Qué endpoints hay? | `DISEÑO.md` §9 |
| ¿Dónde está X en el código? | `ARCHITECTURE.md` §2–3 |
| ¿Qué RF cubre esto? | `ANALISIS.md` §6; críticos en `TRACEABILITY.md` |
| ¿Por qué está así? | `DECISIONS.md` |
| ¿Formato del JSON de entrevista? | `docs/metadata/entrevista.json` + `ANALISIS.md` §5 |
| ¿Diagramas UML? | `docs/v2/diagramas/*.puml` + `DISEÑO.md` §2.1 |
