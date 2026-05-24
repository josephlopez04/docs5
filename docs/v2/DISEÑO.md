# Diseño del sistema (versión actualizada)

## Negocio: entrevistas dinámicas e impresión 3D personalizada

**Versión:** 2.7 — alineada al código en `frontend/` y `backend/`.  
**Uso:** documentación de diseño para entrega académica (flujos, diagramas, contratos API/UI). Para **prompts de IA**, usar solo `docs/v2/IA-CONTEXT.md`.

---

## 1. Introducción

El sistema cubre el **ciclo plantilla → captura → respuesta → pedido → incidencia/post-venta**, sobre la arquitectura:

| Capa | Tecnología |
|------|------------|
| Presentación | Angular (standalone, enrutamiento lazy, Angular Material) |
| API | Node.js + Express 4 |
| ORM / persistencia | Sequelize 6 |
| Base de datos | MySQL (objetivo local vía `APP_DB_*`, p. ej. base `entrevistas_3d`) o SQLite como fallback sin configuración |

El contrato de negocio para el formulario dinámico sigue siendo **`metadatos_json`** en la entidad **`Entrevista`** (en UI y documentación se usa **“plantilla”** como sinónimo de entrevista definida). Cada **`RespuestaEntrevista`** es una **captura** concreta. Los **pedidos** enlazan a una captura vía `respuesta_entrevista_id` (no al ID de plantilla). La plantilla **Logística de entrega** permite capturas posteriores vinculadas a pedidos ya registrados. Las **incidencias** enlazan a un pedido y reutilizan el mismo esquema de metadata para su cuestionario de post-venta. Las respuestas se enriquecen en servidor; los pedidos materializan el vínculo operativo post-entrevista y las incidencias formalizan el seguimiento posterior. La UI **Capturas** (`/capturas`) ofrece un listado unificado de seguimiento comercial (`GET /api/capturas/seguimiento`).

---

## 2. Casos de uso (tabla actualizada)

Los CU describen el mismo alcance que los **RF** de `ANALISIS.md` §6 (mapeo directo: CU-01…CU-04 ↔ captura RF-02…RF-08; CU-05…CU-08 ↔ RF-01, RF-09…RF-12 **solo API**; CU-09…CU-12 ↔ RF-13…RF-16; CU-13…CU-16, CU-20 ↔ RF-17…RF-20; CU-17 ↔ RF-21; CU-18 ↔ RF-22; **CU-19 ↔ RF-23**; **CU-21 ↔ RF-24**). No se duplica aquí el catálogo RF.

| ID | Caso de uso | Actor | Resultado principal |
|----|-------------|--------|---------------------|
| CU-01 | Seleccionar plantilla activa | Operador | Lista vía `GET /api/entrevistas/list`; detalle vía `GET /api/entrevistas/:id`. |
| CU-02 | Capturar entrevista | Operador | Formulario Angular dinámico; validación local + servidor. |
| CU-03 | Guardar respuestas | Operador | `POST /api/entrevistas/:id/respuestas` solo si plantilla activa. |
| CU-04 | Consultar historial por plantilla | Operador / Admin | `GET /api/entrevistas/:id/respuestas`. |
| CU-05 | Registrar plantilla | Admin | `POST /api/entrevistas/new` (**sin UI**; DEC-024). |
| CU-06 | Listar todas las plantillas | Admin | `GET /api/entrevistas/admin/list` (**sin UI**). |
| CU-07 | Editar plantilla / estatus | Admin | `GET` + `PUT /api/entrevistas/admin/:id` (**sin UI**). |
| CU-08 | Desactivar plantilla | Admin | `DELETE /api/entrevistas/admin/:id` — baja lógica (**sin UI**). |
| CU-09 | Listar pedidos | Operador / Admin | `GET /api/pedidos`. |
| CU-10 | Crear pedido desde respuesta | Operador / Admin | `POST /api/pedidos` (una respuesta → un pedido). |
| CU-11 | Editar / eliminar pedido | Operador / Admin | `PUT` / `DELETE /api/pedidos/:id`. |
| CU-12 | Obtener opciones de respuestas (UI) | Sistema | `GET /api/pedidos/respuestas-options`. |
| CU-13 | Listar incidencias | Operador / Admin | `GET /api/incidencias`. |
| CU-14 | Crear incidencia desde pedido | Operador / Admin | `POST /api/incidencias` + `GET /api/incidencias/pedidos-options`. |
| CU-15 | Asignar incidencia a usuario interno | Operador / Admin | `GET /api/incidencias/users-options`; persistencia en `asignado_user_id`. |
| CU-16 | Capturar cuestionario post-venta (solo en **alta**) | Operador / Admin | `GET /api/incidencias/metadata` + `FormularioDinamicoComponent` en `/incidencias/nueva`; ver §8. |
| CU-20 | Editar incidencia y cierre | Operador / Admin | `PUT /api/incidencias/:id`; cuestionario solo lectura en edición; resolución condicional (DEC-022). Ver §8. |
| CU-17 | Listar seguimiento unificado (capturas) | Operador / Admin | `GET /api/capturas/seguimiento`; UI `/capturas`. En filas `Captura#`, **Crear pedido** → `/capturas/nuevo?respuestaId=` (DEC-025). |
| CU-18 | Capturar logística de entrega | Operador | `POST /api/entrevistas/:id/respuestas` con plantilla «Logistica de entrega»; hidratación y reglas en `logisticaMetadataHydrate.js` / `entrevistas.controller.js`. |
| CU-19 | Supervisar negocio (panel admin) | Admin | `GET /api/admin/dashboard`; UI `/admin` — KPIs, capturas sin pedido, incidencias prioritarias, acceso rápido a crear pedido; enlace a documentación técnica. |
| CU-21 | Consultar documentación técnica (diagramas UML) | Admin | `GET /api/admin/diagramas`; UI `/admin/documentacion` — fuentes PlantUML (solo rol `admin`). |

---

## 2.1 Diagramas UML (PlantUML)

**Fuente canónica:** carpeta [`diagramas/`](diagramas/). Editar allí los `.puml`; previsualizar con la extensión PlantUML en el IDE o en la SPA (**Panel admin → Documentación técnica**). Para la entrega académica, incluir estos diagramas en el documento Markdown/PDF renderizado (exportar desde PlantUML o enlazar los `.puml` según indique el tribunal).

| Archivo | Contenido |
|---------|-----------|
| [`diagramas/clases.puml`](diagramas/clases.puml) | Modelo persistente (Sequelize) + modelo conceptual en JSON (`metadatos_json`, cuestionarios). |
| [`diagramas/casos-uso.puml`](diagramas/casos-uso.puml) | Actores, casos de uso por paquete, generalización Admin→Operador, referencias DEC. |
| [`diagramas/paquetes.puml`](diagramas/paquetes.puml) | Monorepo: `docs/`, capas `backend/src`, features Angular y dependencias HTTP. |

**Convención DEC:** en notas del diagrama de casos de uso, **DEC-xxx** remite a [`DECISIONS.md`](DECISIONS.md) (decisiones de diseño versionadas).

### 2.1.1 Renderizado visual en la SPA (RF-24 / DEC-026)

La pantalla `/admin/documentacion` **no almacena imágenes** (PNG/SVG) en el repositorio. El flujo es:

```
docs/v2/diagramas/*.puml
  → GET /api/admin/diagramas (campo source: texto .puml)
  → AdminDocumentacionComponent codifica el source (plantuml-encoder)
  → GET https://www.plantuml.com/plantuml/svg/{encoded}  (fallback PNG)
  → <img> en el navegador
```

**Qué se necesita para ver el diagrama renderizado:**

| Requisito | ¿Obligatorio? | Notas |
|-----------|---------------|--------|
| Archivos `.puml` en `docs/v2/diagramas/` | Sí | Única fuente de verdad del diagrama |
| Backend en marcha (`GET /api/admin/diagramas`) | Sí | Lee el texto del `.puml` y lo devuelve en JSON |
| Conexión a internet | Sí (para render en SPA) | El navegador pide la imagen al **servidor público** PlantUML |
| Instalar PlantUML / Java localmente | No | No aplica para la vista web |
| PNG/SVG pregenerados en el repo | No | No se versionan artefactos renderizados |
| Descargar `.puml` desde la UI | No | Opcional; la descarga es comodidad para edición offline |

**Qué no es PlantUML en este proyecto:** el paquete npm `plantuml-encoder` (frontend) solo **codifica el texto** para construir la URL; el **motor de renderizado** es el servicio remoto `plantuml.com`. No hay JAR ni binarios PlantUML en el monorepo.

**Fuente colapsable:** debajo de cada imagen, un panel expandible muestra el `source` `.puml` para trazabilidad y revisión académica.

**Notas de lectura (casos de uso):**

- La flecha de **generalización** Admin → Operador indica que el administrador hereda las capacidades operativas y añade las propias (panel y API de plantillas).
- Los casos CU-05…CU-08 aparecen agrupados como gestión de plantillas **solo API** (DEC-024).

---

## 3. Modelo de dominio persistente

### 3.1 Diagrama de clases

Ver diagrama completo en [`diagramas/clases.puml`](diagramas/clases.puml).

Resumen de relaciones persistentes:

- `Entrevista` (plantilla) **1 → 0..*** `RespuestaEntrevista` (captura).
- `RespuestaEntrevista` **1 → 0..1** `Pedido` (`respuesta_entrevista_id` **UNIQUE**, RF-TR-02).
- `Pedido` **1 → 0..*** `Incidencia`; `User` asigna/crea incidencias.
- `SeccionEntrevista` / `Pregunta` viven solo dentro de `metadatos_json` (no son tablas).

### 3.2 Notas de diseño

- **User** (credenciales y rol) sigue siendo la entidad de auth y ahora también participa en seguimiento interno mediante `asignado_user_id` / `creado_por_user_id` en `Incidencia`.
- **Nomenclatura:** `Entrevista` = plantilla; `RespuestaEntrevista` = captura; `Pedido.respuesta_entrevista_id` = FK a la captura (un pedido como máximo por captura); `Incidencia` = caso de post-venta/seguimiento ligado a un pedido.
- **SeccionEntrevista / Pregunta** siguen existiendo solo **dentro de** `metadatos_json` (no son tablas).
- **DetalleRespuesta** es la proyección lógica guardada en `respuestas_detalle_json`.
- **Pedido** implementa la asociación `hasOne`/`belongsTo` con unicidad en la FK hacia respuesta.

---

## 4. Diagrama de componentes (frontend) — Mermaid

Ilustrativo: el feature **`auth`** (`LoginPageComponent`, `authGuard`, `adminGuard`, interceptor) existe al mismo nivel que el resto; no se dibuja aquí para mantener el foco en negocio. La UI legacy de plantillas (`entrevistas-admin-*`) fue retirada (DEC-024).

```mermaid
flowchart TB
  subgraph shell["App shell"]
    TB[AppShellComponent]
    TB --> RO[RouterOutlet hijo]
  end
  subgraph featE["Feature entrevistas"]
    EP[EntrevistasPageComponent]
    FD[FormularioDinamicoComponent]
  end
  subgraph featP["Feature pedidos /capturas"]
    PL[PedidosListComponent]
    PF[PedidosFormComponent]
  end
  subgraph featI["Feature incidencias"]
    IL[IncidenciasListComponent]
    IF[IncidenciasFormComponent]
  end
  subgraph featA["Feature admin — solo rol admin"]
    AD[AdminDashboardComponent]
    DOC[AdminDocumentacionComponent]
  end
  RO --> EP
  RO --> PL
  RO --> PF
  RO --> IL
  RO --> IF
  RO --> AD
  RO --> DOC
  EP --> FD
  IF --> FD
  AD --> DOC
```

Diagrama de paquetes del monorepo (backend + frontend + docs): [`diagramas/paquetes.puml`](diagramas/paquetes.puml).

---

## 5. Diagrama de secuencia — Captura de entrevista (actualizado)

```mermaid
sequenceDiagram
  participant U as Operador
  participant UI as Angular captura
  participant API as Express /api/entrevistas
  participant DB as Sequelize

  U->>UI: Abrir /entrevistas
  UI->>API: GET /list
  API->>DB: plantillas estatus=1
  DB-->>API: lista
  API-->>UI: 200
  U->>UI: Elegir plantilla
  UI->>API: GET /:id
  API->>DB: plantilla activa
  DB-->>API: fila + metadatos_json
  API-->>UI: 200
  UI->>UI: FormGroup dinámico
  U->>UI: Enviar formulario
  UI->>API: POST /:id/respuestas
  API->>API: validar + detalle + resumen precio
  API->>DB: INSERT respuesta
  DB-->>API: ok
  API-->>UI: 201
```

---

## 6. Diagrama de secuencia — Administración de plantilla (solo API)

> **DEC-024:** La SPA ya no expone `/entrevistas/admin*`. Los endpoints siguen disponibles para integración o laboratorio; la UI de plantillas fue sustituida por el panel de supervisión (§6.1).

```mermaid
sequenceDiagram
  participant C as Cliente API
  participant API as Express
  participant DB as Sequelize

  C->>API: GET /api/entrevistas/admin/list
  API->>DB: SELECT entrevistas
  DB-->>API: todas
  API-->>C: 200
  C->>API: PUT /api/entrevistas/admin/:id
  API->>API: validateMetadata
  API->>DB: UPDATE
  API-->>C: 200
```

### 6.1 Diagrama de secuencia — Panel de supervisión (CU-19 / RF-23)

```mermaid
sequenceDiagram
  participant A as Admin
  participant UI as AdminDashboard
  participant API as Express
  participant DB as Sequelize

  A->>UI: /admin
  UI->>API: GET /api/admin/dashboard
  API->>DB: agregados KPIs, pendientes, incidencias
  DB-->>API: payload dashboard
  API-->>UI: 200
  A->>UI: Crear pedido (captura pendiente)
  UI->>UI: navigate /capturas/nuevo?respuestaId= (DEC-025)
```

---

## 7. Diagrama de secuencia — Pedido

```mermaid
sequenceDiagram
  participant U as Usuario
  participant UI as Angular pedidos
  participant API as Express /api/pedidos
  participant DB as Sequelize

  U->>UI: /pedidos/nuevo
  UI->>API: GET /respuestas-options
  API-->>UI: respuestas + titulo entrevista
  U->>UI: Guardar pedido
  UI->>API: POST /
  API->>DB: validar estado + unicidad respuesta
  DB-->>API: INSERT o error 409
  API-->>UI: 201 o error
```

---

## 8. Incidencias post-venta — diseño de pantalla y API

**Decisión:** DEC-022. **Implementación:** `frontend/src/app/features/incidencias/pages/incidencias-form/`, `backend/src/controllers/incidencias.controller.js`.

### 8.1 Objetivo

Separar el **diagnóstico y plan inicial** (momento de alta, inmutable en edición) del **cierre operativo** (seguimiento: estado, asignación, resolución al terminar el caso).

### 8.2 Campos del formulario (`IncidenciasFormComponent`)

| Campo | Entidad / JSON | Alta (`/nueva`) | Edición (`/editar/:id`) |
|-------|----------------|-----------------|-------------------------|
| Pedido | `pedido_id` | Select editable; acepta `?pedidoId=` | Solo lectura (control deshabilitado) |
| Título, tipo, estado, prioridad | columnas `Incidencia` | Editables | Editables |
| Asignado, descripción | `asignado_user_id`, `descripcion` | Editables | Editables |
| **Cuestionario post-venta** | `cuestionario_json` | **Formulario dinámico editable** (`GET /metadata` + `FormularioDinamicoComponent`) | Bloque **«Cuestionario registrado»** (solo lectura); **no** se reenvía en `PUT` |
| **Resolución** | `resolucion` | **Oculto** (aún no hay cierre) | Visible solo si `estado ∈ {resuelta, cerrada}`; si no, mensaje guía |

**Plan de atención inicial** = pregunta `accion_sugerida` dentro del cuestionario (`docs/metadata/postventa-incidencia.json`).  
**Resolución** = campo libre de la incidencia para el **resultado real** al cerrar; no debe repetir el plan.

### 8.3 Reglas de persistencia

| Operación | `cuestionario_json` | `resolucion` |
|-----------|---------------------|--------------|
| `POST /api/incidencias` | Obligatorio; validado con `validateAnswers(postventaMetadata)` | Opcional; suele ir vacío |
| `PUT /api/incidencias/:id` | **No enviar** desde la UI de edición → el backend conserva el JSON almacenado | Enviar solo si el usuario completó el campo visible; si estado ≠ resuelta/cerrada, la UI envía `undefined` y no se borra valor previo salvo cambio explícito de estado |

### 8.4 Diagrama de secuencia — Alta

```mermaid
sequenceDiagram
  participant U as Operador
  participant UI as IncidenciasForm (nueva)
  participant API as /api/incidencias
  participant DB as Sequelize

  U->>UI: /incidencias/nueva
  UI->>API: GET /metadata, /pedidos-options, /users-options
  API-->>UI: metadata + catálogos
  Note over UI: Sin campo Resolución
  U->>UI: Ticket + cuestionario completo
  UI->>API: POST / (incluye cuestionario_json)
  API->>API: validar enums + metadata
  API->>DB: INSERT
  API-->>UI: 201
```

### 8.5 Diagrama de secuencia — Edición y cierre

```mermaid
sequenceDiagram
  participant U as Operador
  participant UI as IncidenciasForm (editar)
  participant API as /api/incidencias
  participant DB as Sequelize

  U->>UI: /incidencias/editar/:id
  UI->>API: GET /:id
  API-->>UI: incidencia + cuestionario_json guardado
  Note over UI: Cuestionario en solo lectura
  U->>UI: Cambiar estado / asignado / descripción
  alt estado resuelta o cerrada
    U->>UI: Completar Resolución
  end
  UI->>API: PUT /:id (sin cuestionario_json)
  API->>DB: UPDATE campos operativos
  API-->>UI: 200
```

### 8.6 Estados de incidencia (UI)

```mermaid
stateDiagram-v2
  [*] --> abierta
  [*] --> en_proceso
  abierta --> en_proceso
  en_proceso --> resuelta: mostrar Resolución
  en_proceso --> cerrada: mostrar Resolución
  resuelta --> cerrada
  note right of resuelta
    Campo resolucion visible
    Plan inicial solo lectura
  end note
```

Valores validados en servidor: `abierta`, `en_proceso`, `resuelta`, `cerrada` (`incidencia.model.js`).

---

## 9. API REST — Resumen de rutas

**Autenticación (JWT), `AUTH_REQUIRED`, roles y modo laboratorio:** fuente normativa única en `ARCHITECTURE.md` §7 y filas DEC-014 / DEC-015 en `DECISIONS.md`. Rutas auth: `POST /api/auth/login`, `GET /api/auth/me`.

### 9.1 Entrevistas (`/api/entrevistas`)

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `/list` | Plantillas activas (captura). |
| GET | `/:id` | Detalle activo. Si la plantilla es de logística, la respuesta puede incluir `pedidos_logistica_contexto` (catálogo para UI). |
| GET | `/:id/respuestas` | Historial de respuestas. |
| POST | `/:id/respuestas` | Guardar respuesta (plantilla activa). |
| POST | `/new` | Crear plantilla. |
| GET | `/admin/list` | Todas las plantillas. |
| GET | `/admin/:id` | Detalle admin (cualquier estatus). |
| PUT | `/admin/:id` | Actualizar. |
| DELETE | `/admin/:id` | Baja lógica (`estatus=0`). |

**Orden de registro en Express:** rutas estáticas (`/list`, `/admin/...`, `/new`) antes de `/:id` para evitar colisiones.

### 9.2 Pedidos (`/api/pedidos`)

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `/respuestas-options` | Catálogo para selects. |
| GET | `/` | Listar pedidos (con includes). |
| POST | `/` | Crear. |
| GET | `/:id` | Detalle. |
| PUT | `/:id` | Actualizar. |
| DELETE | `/:id` | Eliminación física. |

---

### 9.2.1 Capturas — seguimiento (`/api/capturas`)

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `/seguimiento` | Listado unificado: filas `Pedido#` (CRUD `Pedido`), `Logistica#` (respuestas plantilla «Logistica de entrega»), `Captura#` (respuestas 3D sin pedido). Orden por actividad reciente. |

### 9.3 Incidencias (`/api/incidencias`)

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `/metadata` | Cuestionario post-venta / incidencia. |
| GET | `/pedidos-options` | Catálogo de pedidos para selects. |
| GET | `/users-options` | Catálogo de usuarios internos. |
| GET | `/` | Listar incidencias. |
| POST | `/` | Crear incidencia (`cuestionario_json` obligatorio en body). |
| GET | `/:id` | Detalle (incluye `cuestionario_json` para vista edición). |
| PUT | `/:id` | Actualizar ticket operativo; `cuestionario_json` solo si se envía explícitamente (la UI de edición **no** lo envía). |
| DELETE | `/:id` | Eliminación física. |

### 9.4 Administración (`/api/admin`)

Requiere rol `admin` (`requireAdmin` en `middleware/auth.js`).

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `/dashboard` | Resumen de supervisión: KPIs, `pedidosPorEstado`, `pendientesComercial`, `incidenciasPrioritarias`, `actividadReciente`. Implementación: `admin.controller.js`. |
| GET | `/diagramas` | Lista los diagramas UML: por cada ítem devuelve `id`, `file`, `title`, `description` y `source` (texto `.puml` leído desde `docs/v2/diagramas/`). El backend **no renderiza** imágenes; la SPA construye la URL contra el servidor público PlantUML (DEC-026). |

---

## 10. Rutas de UI (Angular)

| Ruta | Pantalla |
|------|----------|
| `/login` | Inicio de sesión (JWT); omitida o redirigida si el backend no exige auth. |
| `/entrevistas` | Captura (lista + formulario dinámico + resumen). |
| `/admin` | **Panel de administración** (solo rol `admin`): KPIs, tablas de supervisión, enlaces a crear pedido / incidencias. Enlace a documentación técnica. |
| `/admin/documentacion` | **Documentación técnica** (solo rol `admin`): diagramas UML renderizados vía servidor público PlantUML a partir de los `.puml` canónicos; fuente `.puml` en panel expandible; descarga opcional del archivo (DEC-026, RF-24). |
| `/entrevistas/admin`, `/entrevistas/admin/nueva`, `/entrevistas/admin/editar/:id` | Redirección a `/admin` (rutas legacy; UI de plantillas retirada, DEC-024). |
| `/capturas` | Listado unificado de seguimiento (pedidos + logística + capturas 3D sin pedido); columna “Respuesta” = `respuesta_entrevista_id` cuando aplica. Filas `Captura#`: botón **Crear pedido**. |
| `/capturas/nuevo` | Alta de pedido; acepta `?respuestaId=` para preseleccionar captura (DEC-025). |
| `/capturas/editar/:id` | Edición de pedido. |
| `/pedidos`, `/pedidos/nuevo`, `/pedidos/editar/:id` | Redirección permanente en router a `/capturas` (compatibilidad de enlaces antiguos). |
| `/incidencias` | Listado de incidencias / seguimiento post-venta. |
| `/incidencias/nueva` | Alta: datos del ticket + **cuestionario post-venta editable** (`FormularioDinamicoComponent`); `?pedidoId=` opcional. |
| `/incidencias/editar/:id` | Edición operativa; ver **§8 Incidencias** (cuestionario solo lectura, resolución condicional). |

Navegación global: **`AppShellComponent`** (toolbar sticky, enlaces agrupados, contenedor `.content-frame`).

> **Especificación detallada de incidencias (alta vs edición, plan vs resolución):** §8 de este documento.

---

## 11. Decisiones (referencia)

**Fuente única de decisiones (stack, dominio, seguridad, convenciones):** `docs/v2/DECISIONS.md`. Evita duplicar aquí tablas que luego divergen del código.

---

## 12. Estilos y tema

- Tema preconstruido `azure-blue` referenciado desde `frontend/angular.json` y estilos globales en `frontend/src/styles.css`.
- **CSS** en todo el proyecto (global + por componente). Utilidades globales de página: `.page-shell`, `.page-header`, `.page-card`, `.table-shell`, `.status-pill`, `.full-width`, `.radio-column`, etc. (ver `ARCHITECTURE.md` §3.3–3.4).
- El archivo histórico `entrevistas-ui.css` fue retirado al adoptar Material; hoy la capa visual se apoya en CSS global, estilos inline y contenedores Material.

---

## 13. Evolución frente a v1 (una línea)

Modularización por features, Material, capa visual CSS, CRUD admin/pedidos, flujo de incidencias post-venta, documentación de API en §9, JWT opcional (`DECISIONS.md`); el detalle histórico largo no se mantiene aquí para reducir mantenimiento.

---

## 14. Cierre

Este diseño describe **flujos, diagramas, modelo persistente y contratos** (API §9, UI §10). Requisitos etiquetados RF y exclusiones de alcance: `ANALISIS.md`. Decisiones versionadas: `DECISIONS.md`.
