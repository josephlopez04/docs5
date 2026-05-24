# Arquitectura del proyecto

**Versión:** 1.7 (coherente con el código actual).  
**Audiencias:** revisión académica de arquitectura de software; contexto para asistentes de IA en futuras sesiones.

---

## 1. Visión general

El repositorio es un **monorepo lógico** con dos raíces de aplicación:

```
3dbusiness/
├── backend/          # API REST Node.js + Express + Sequelize
├── frontend/         # SPA Angular (standalone)
└── docs/             # Especificación, análisis, diseño, arquitectura
```

No hay empaquetado en un solo `package.json` raíz: **backend** y **frontend** se instalan y ejecutan por separado.

```mermaid
flowchart LR
  subgraph client["Cliente web"]
    NG[Angular SPA]
  end
  subgraph server["Servidor"]
    EX[Express]
    SEQ[Sequelize]
    DB[(MySQL o SQLite)]
  end
  NG -->|HTTP JSON /api| EX
  EX --> SEQ
  SEQ --> DB
```

En desarrollo, Angular suele ejecutarse con **proxy** hacia `http://localhost:3000` (`frontend/proxy.conf.json`).

---

## 2. Backend — estructura de carpetas

```
backend/
├── package.json
├── .env.example
└── src/
    ├── server.js              # Bootstrap: sync DB, seed inicial, listen
    ├── app.js                 # Express: middlewares + montaje de routers
    ├── config/
    │   └── database.js        # Instancia Sequelize (MySQL o SQLite)
    ├── models/
    │   ├── index.js           # Asociaciones y export del ORM
    │   ├── user.model.js
    │   ├── entrevista.model.js
    │   ├── respuesta-entrevista.model.js
    │   ├── pedido.model.js
    │   └── incidencia.model.js
    ├── routes/
    │   ├── auth.routes.js
    │   ├── entrevistas.routes.js
    │   ├── pedidos.routes.js
    │   ├── capturas.routes.js
    │   ├── incidencias.routes.js
    │   └── admin.routes.js
    ├── controllers/
    │   ├── auth.controller.js
    │   ├── entrevistas.controller.js
    │   ├── pedidos.controller.js
    │   ├── capturas.controller.js
    │   ├── incidencias.controller.js
    │   └── admin.controller.js
    ├── middleware/
    │   └── auth.js            # parseJwtOptional, requireAuth, requireRoles, requireAdmin
    ├── utils/
    │   ├── metadata.js                 # validateMetadata, validateAnswers, buildDerivedResponses
    │   └── logisticaMetadataHydrate.js # Hidratación y reglas plantilla «Logistica de entrega»
    └── data/
        ├── defaultInterviewMetadata.json   # Seed de plantilla inicial
        ├── logisticaMetadata.json          # Seed plantilla logística de entrega
        └── postventaMetadata.json          # Cuestionario fijo de incidencias / post-venta
```

### 2.1 Principios

- **Controladores delgados:** delegan reglas de metadata a `utils/metadata.js`.
- **Rutas explícitas:** orden declarado para evitar que `/:id` capture segmentos reservados (`list`, `new`, `admin/...`).
- **Sincronización de esquema:** `sequelize.sync()` en arranque — adecuado para **prototipo y académico**; en producción se recomiendan **migraciones** versionadas.

### 2.2 Persistencia dual

| Modo | Activación | Uso |
|------|--------------|-----|
| MySQL | Variables primarias `APP_DB_HOST`, `APP_DB_NAME`, `APP_DB_USER`, `APP_DB_PASSWORD`, `APP_DB_PORT` | Entorno local objetivo y más cercano a producción. |
| SQLite | Fallback si no hay configuración MySQL o `APP_DB_DIALECT=sqlite` | Desarrollo rápido, laboratorio o entrega sin servidor MySQL. |

---

## 3. Frontend — estructura de carpetas

```
frontend/
├── angular.json
├── proxy.conf.json
├── src/
│   ├── main.ts
│   ├── index.html
│   ├── styles.css             # Tema Material + utilidades globales mínimas
│   └── app/
│       ├── app.component.ts   # Raíz: RouterOutlet (template inline o .html)
│       ├── app.config.ts      # Router, HttpClient, animaciones async
│       ├── app.routes.ts      # Shell + hijos entrevistas / capturas / incidencias / admin
│       ├── layout/
│       │   └── app-shell.*    # Toolbar + outlet de features
│       └── features/
│           ├── auth/          # login, guards, interceptor, AuthService
│           ├── entrevistas/
│           │   ├── entrevistas.routes.ts
│           │   ├── data/
│           │   │   └── entrevistas.service.ts
│           │   ├── models/
│           │   │   └── entrevistas.models.ts
│           │   ├── components/
│           │   │   └── formulario-dinamico/
│           │   └── pages/
│           │       └── entrevistas-page/  # Captura (orquestador)
│           │           └── index.ts       # Barrel para import dinámico estable
│           ├── admin/         # Panel de supervisión + documentación técnica (solo rol admin)
│           │   ├── admin.routes.ts
│           │   ├── data/admin-dashboard.service.ts
│           │   ├── data/admin-diagramas.service.ts
│           │   └── pages/
│           │       ├── admin-dashboard/
│           │       └── admin-documentacion/
│           ├── pedidos/       # Rutas SPA montadas bajo /capturas (ver app.routes.ts)
│           │   ├── pedidos.routes.ts
│           │   ├── data/
│           │   │   ├── pedidos.service.ts
│           │   │   └── capturas-seguimiento.service.ts
│           │   ├── models/
│           │   │   └── pedido.models.ts
│           │   └── pages/
│           │       ├── pedidos-list/
│           │       └── pedidos-form/
│           └── incidencias/
│               ├── incidencias.routes.ts
│               ├── data/
│               │   └── incidencias.service.ts
│               ├── models/
│               │   └── incidencias.models.ts
│               └── pages/
│                   ├── incidencias-list/
│                   └── incidencias-form/
```

### 3.1 Patrón de feature

Cada feature agrupa:

- **`*.routes.ts`:** definición lazy de rutas del segmento.
- **`data/`:** servicios HTTP (`providedIn: 'root'`).
- **`models/`:** interfaces TypeScript alineadas al JSON del API.
- **`pages/`:** componentes enrutados (smart / contenedores).
- **`components/`:** piezas reutilizables dentro del feature (presentacionales).

### 3.2 Raíz de aplicación vs shell

| Componente | Responsabilidad |
|------------|-----------------|
| `App` | Punto de entrada del router de la SPA. |
| `AppShellComponent` | Marco visual común (Material toolbar) y `router-outlet` para hijos. |

Esto evita duplicar la barra superior en cada página de feature.

### 3.3 Angular Material y estilos

- Dependencias: `@angular/material`, `@angular/cdk`, `@angular/animations`.
- `provideAnimationsAsync()` en `app.config.ts`.
- **CSS** como lenguaje de estilos del proyecto (`styles.css` global + estilos inline o `.css` por componente). El compilador no depende ya de configuración Sass.
- Tema preconstruido Material en `angular.json` + capa visual global en `frontend/src/styles.css` (contenedor `.content-frame`, utilidades `.page-shell`, `.page-header`, `.page-card`, tablas envueltas en `.table-shell`, chips de estado `.status-pill`, etc.).
- Shell: `layout/app-shell/` con toolbar sticky y navegación agrupada (`app-shell.component.html` + `.css`).

### 3.4 Presentación por pantalla (estado actual)

- **Captura** (`entrevistas-page`): grid plantillas / detalle, selección por botones, formulario cliente + `FormularioDinamicoComponent`.
- **Panel admin** (`/admin`, `AdminDashboardComponent`): KPIs, pedidos por estado, capturas sin pedido, incidencias prioritarias, actividad reciente. Enlace **Crear pedido** usa `routerLink` + `queryParams` hacia `/capturas/nuevo` (DEC-025). Visible solo si `auth.isAdmin()`.
- **Documentación técnica** (`/admin/documentacion`, `AdminDocumentacionComponent`): `GET /api/admin/diagramas` devuelve el texto de cada `.puml`; la SPA codifica el `source` y muestra SVG/PNG desde `plantuml.com` (DEC-026, RF-24). Implementación: `admin-diagramas.service.ts`, `utils/plantuml-url.ts`.
- **Capturas / seguimiento** (`/capturas`, `pedidos-list`, `pedidos-form`): listado unificado (`CapturasSeguimientoService` → `GET /api/capturas/seguimiento`). Filas `Captura#` muestran **Crear pedido** con `?respuestaId=`. Columna **“Respuesta”** = `respuesta_entrevista_id`. Rutas `/pedidos*` redirigen a `/capturas*`.
- **Incidencias** (`incidencias-list`, `incidencias-form`): ver `DISEÑO.md` §8 — alta con cuestionario editable; edición con cuestionario en solo lectura, `PUT` sin `cuestionario_json`, resolución condicional por estado (`incidencias-form.component.ts`).
- **Login** (`login-page`): layout en dos columnas en escritorio.

### 3.5 Import dinámico estable

`entrevistas.routes.ts` usa `import('./pages/entrevistas-page')` resuelto por **`pages/entrevistas-page/index.ts`** (barrel), para mejorar resolución de módulos en herramientas TypeScript/IDE.

---

## 4. Mapa de rutas Angular (resumen)

```mermaid
flowchart TD
  L["/login"] --> LP[LoginPageComponent]
  A["/"] --> S[AppShellComponent]
  S --> E["/entrevistas"]
  S --> C["/capturas"]
  S --> I["/incidencias"]
  S --> AD["/admin"]
  E --> E0["'' → EntrevistasPageComponent"]
  AD --> AD0["'' → AdminDashboardComponent"]
  AD --> AD1["documentacion → AdminDocumentacionComponent"]
  C --> P0["'' → PedidosList (seguimiento)"]
  C --> P1["nuevo → PedidosForm"]
  C --> P2["editar/:id → PedidosForm"]
  I --> I0["'' → IncidenciasList"]
  I --> I1["nueva → IncidenciasForm"]
  I --> I2["editar/:id → IncidenciasForm"]
```

---

## 5. Mapa de endpoints (contrato API)

Ver `docs/v2/DISEÑO.md` §9 para tabla detallada. Resumen:

- **`/api/auth`:** `POST /login`, `GET /me` (estado de sesión y `authRequired`).
- **`/api/entrevistas`:** captura + `admin` + `new` + respuestas (protegidos según rol cuando `AUTH_REQUIRED=true`).
- **`/api/pedidos`:** CRUD + `respuestas-options`.
- **`/api/capturas`:** `GET /seguimiento` (listado unificado operativo).
- **`/api/incidencias`:** metadata del cuestionario, opciones de pedidos/usuarios y CRUD de incidencias.
- **`/api/admin`:** `GET /dashboard`, `GET /diagramas` (solo rol `admin`).
- **`/health`:** comprobación de servicio.

---

## 6. Flujo de datos principal

```mermaid
flowchart TD
  subgraph plantilla["Plantilla Entrevista"]
    M[metadatos_json]
  end
  subgraph captura["Captura"]
    R[respuestas_json]
    D[respuestas_detalle_json]
    S[resumen_precio_json]
  end
  subgraph pedido["Pedido"]
    O[Pedido estado precio fecha notas]
  end
  subgraph postventa["Post-venta / incidencia"]
    I[Incidencia tipo estado prioridad asignacion]
    Q[cuestionario_json]
  end
  M -->|define UI| FE[Angular FormularioDinamico]
  FE -->|POST respuestas| API
  API --> R
  API --> D
  API --> S
  R -->|opcional vía respuesta_entrevista_id| O
  O --> I
  I --> Q
```

**Semántica:** la entidad `Entrevista` actúa como **plantilla** (definición reutilizable con `metadatos_json`). Cada `RespuestaEntrevista` es una **captura concreta**; el `Pedido` referencia siempre una respuesta por `respuesta_entrevista_id` (único por pedido). Una plantilla adicional de **logística de entrega** permite nuevas capturas enlazadas a un pedido ya existente (reglas en `logisticaMetadataHydrate.js` y `entrevistas.controller.js`). La `Incidencia` cuelga del `Pedido`, deriva también su `respuesta_entrevista_id` para trazabilidad y registra asignación a un `User` interno.

---

## 7. Seguridad y límites actuales

- **Autenticación JWT** con roles `operador` y `admin` cuando `AUTH_REQUIRED=true` (ver `backend/.env.example`). La variable primaria es `APP_JWT_SECRET`; `JWT_SECRET` se mantiene como fallback de compatibilidad. Endpoints de dominio exigen `Authorization: Bearer <token>` salvo modo laboratorio.
- **`AUTH_REQUIRED=false`:** misma API y rutas documentadas; el middleware no exige JWT (útil para laboratorio y migración). La SPA detecta el modo vía `GET /api/auth/me`.
- **CORS** abierto (`cors()` por defecto) — aceptable en laboratorio; en producción restringir orígenes.
- **Validación de entrada:** JSON de metadata y respuestas en servidor; tamaño de body limitado (`2mb`).

En el entorno local actual, el backend puede ejecutarse sobre **MySQL** con `.env` local (`APP_DB_*`) y conserva SQLite como fallback. En documentación pública, describir nombres de variables y ejemplo seguro, nunca credenciales reales.

El cuestionario de incidencias/post-venta reutiliza el mismo contrato base de metadata (`secciones[]` → `preguntas[]`) y se sirve desde `backend/src/data/postventaMetadata.json`; en frontend, **alta** con `FormularioDinamicoComponent`, **edición** con bloque solo lectura (ver `DISEÑO.md` §8). La plantilla **Logistica de entrega** se siembra desde `backend/src/data/logisticaMetadata.json` con el mismo contrato.

---

## 8. Decisiones arquitectónicas

**Fuente única:** la tabla ADR-lite y el historial de decisiones están en **`docs/v2/DECISIONS.md`**. No duplicar aquí el listado de stack (Angular standalone, Material, Sequelize, etc.) para evitar drift.

Este documento describe **dónde** vive cada pieza en el código y **cómo** fluyen peticiones, datos y seguridad en runtime.

---

## 9. Uso con asistentes de IA

Para prompts, usar **`docs/v2/IA-CONTEXT.md`** (bloque copiable único). Como referencia técnica profunda, enlazar este `ARCHITECTURE.md` y `DISEÑO.md` §9–10.

---

## 10. Evolución recomendada (fuera de alcance actual)

- Endurecimiento JWT (rotación, refresh tokens, revocación).
- Migraciones Sequelize (`sequelize-cli` o umzug).
- Paginación en listados admin y pedidos.
- Tests e2e (Playwright/Cypress) sobre flujos captura → pedido.
- OpenAPI/Swagger generado desde esquemas compartidos.

---

## 11. Referencias cruzadas (`docs/v2/`)

| Documento | Contenido |
|-----------|-------------|
| `ANALISIS.md` | Requisitos, alcance, RF, riesgos |
| `DISEÑO.md` | CU, **diagramas PlantUML** §2.1, diagramas, **tabla API** §9, rutas UI §10 |
| `diagramas/*.puml` | Fuentes UML exportables (clases, casos de uso, paquetes) |
| `ARCHITECTURE.md` | Este archivo — estructura de carpetas y runtime |
| `DECISIONS.md` | Decisiones ADR-lite |
| `GOVERNANCE.md` | Reglas de cambio y checklist |
| `TRACEABILITY.md` | Índice RF-Axx / RF-TR / metadata |
| `IA-CONTEXT.md` | Prompt único para IA |
| `../metadata/entrevista.json` | Ejemplo canónico de metadata |
| `../metadata/postventa-incidencia.json` | Ejemplo canónico del cuestionario de incidencias |
| `../metadata/logistica.json` | Ejemplo canónico de entrevista de logística (retiro, envío, embalaje, fragilidad) |
