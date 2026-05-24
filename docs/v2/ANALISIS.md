# Análisis del sistema (versión actualizada)

## Negocio: impresión 3D personalizada bajo pedido

**Versión del documento:** 2.7 (alineada al código en `frontend/` y `backend/`).  
**Propósito:** entrega académica, trazabilidad de requisitos y reglas de negocio. Para **prompts de IA**, usar únicamente `docs/v2/IA-CONTEXT.md`.

---

## 1. Introducción

El sistema soporta un negocio freelance de impresión 3D (miniaturas, accesorios, soportes, piezas bajo pedido) mediante:

1. **Plantillas de entrevista dinámicas** definidas por metadata JSON (`metadatos_json`).
2. **Captura operativa** de respuestas con validación en cliente y servidor.
3. **Plantillas fijas** sembradas al arranque (entrevista 3D y logística); sin UI de administración de plantillas.
4. **Panel de administración** (rol `admin`): supervisión de capturas pendientes, pedidos, incidencias y actividad reciente.
5. **Gestión de pedidos** vinculados a una respuesta de entrevista 3D (CRUD), como paso hacia cotización y seguimiento comercial.
6. **Plantilla y captura de logística de entrega** (metadata propia, opciones de pedido existentes, flujo típico tras entrevista 3D y alta de pedido).
7. **Listado unificado de seguimiento** en UI «Capturas»: pedidos operativos, capturas de logística y capturas 3D aún sin pedido (`GET /api/capturas/seguimiento`).

La pila tecnológica (Angular + Node.js/Express 4 + Sequelize) y la persistencia dual **MySQL / SQLite** se documentan en `DISEÑO.md` §1 y en `ARCHITECTURE.md` §1–2.

---

## 2. Problema de negocio (sin cambio sustancial)

Persisten los riesgos originales: requisitos ambiguos, retrabajo, dificultad para comparar solicitudes y estimaciones débiles. El sistema reduce el problema al **formalizar la captura** y al **relacionar respuestas con pedidos** de forma explícita.

---

## 3. Alcance funcional actual

### 3.1 Incluye (implementado en código)

| Área | Descripción |
|------|-------------|
| Entrevistas | Plantillas con `titulo`, `descripcion`, `metadatos_json`, `estatus` (activa/inactiva). |
| Captura | Listado de plantillas **activas**, carga de metadata, formulario dinámico, guardado de respuestas. |
| Respuestas | Persistencia con `respuestas_json`, `respuestas_detalle_json`, `resumen_precio_json`, datos de cliente y observaciones. |
| Plantillas (runtime) | Dos plantillas activas sembradas desde `backend/src/data/*.json` (3D + logística). Reparación de metadata corrupta en arranque (`seed.js`). |
| Panel admin | `GET /api/admin/dashboard` y UI `/admin`: KPIs, pedidos por estado, capturas sin pedido, incidencias prioritarias, actividad reciente. Solo rol `admin`. |
| Documentación técnica (admin) | `GET /api/admin/diagramas` y UI `/admin/documentacion`: diagramas PlantUML de arquitectura (`docs/v2/diagramas/*.puml`). Solo rol `admin` (RF-24). |
| Admin entrevistas (API) | Endpoints `admin/*` y `POST /new` permanecen en backend **sin pantalla** en la SPA (DEC-024). |
| Pedidos | CRUD sobre entidad `Pedido` ligada a **una** `RespuestaEntrevista` (restricción de unicidad en `respuesta_entrevista_id`). En UI de seguimiento, las filas `Pedido#` referencian el **id de pedido**; `Captura#` referencia **id de respuesta** 3D sin pedido aún. |
| Seguimiento / Capturas | Vista `/capturas` que consume `GET /api/capturas/seguimiento`: combina pedidos, respuestas de plantilla «Logistica de entrega» (`Logistica#`) y respuestas 3D sin fila `Pedido` (`Captura#`). En filas `Captura#`, acción **Crear pedido** navega a `/capturas/nuevo?respuestaId=` (DEC-025). |
| Logística de entrega | Plantilla sembrada (`logisticaMetadata.json`); `opcionesFuente: "pedidos"` hidrata el select; con pedidos disponibles el servidor exige vinculación y puede omitir el bloque manual de cliente en captura. |
| Estados de pedido | Conjunto cerrado validado en servidor: `borrador`, `cotizado`, `aprobado`, `en_produccion`, `entregado`, `cancelado`. |
| Incidencias / post-venta | CRUD sobre entidad `Incidencia` ligada a un `Pedido`, con `tipo`, `estado`, `prioridad`, asignación a `User` interno y cuestionario dinámico validado en backend. |
| Autenticación (JWT) | Roles `operador` y `admin`; modo laboratorio `AUTH_REQUIRED=false` sin Bearer. Detalle en `ARCHITECTURE.md` §7. |

### 3.2 Fuera de alcance (fases posteriores)

- Motor de cotización automática completo.
- Planificación fina de producción (Gantt, capacidad, etc.).
- Pasarela de pagos, envíos, multi-tenant y **IAM empresarial** (el JWT actual es académico / prototipo).
- Portal o login propio para clientes finales.

---

## 4. Metodología y artefacto central

Se conserva el enfoque de **entrevista semiestructurada** materializada en **JSON de entrevista** como contrato entre frontend y backend. Las extensiones de negocio (`orden`, `categoria`, `impacta_precio`) siguen siendo el mecanismo preferido para evolucionar sin recompilar el formulario por cada pregunta nueva.

---

## 5. Modelo de información: metadata de entrevista

- Estructura: `secciones[]` → `preguntas[]` con `id`, `label`, `tipo`, `requerida`, `opciones` (si aplica), `orden`, `categoria`, `impacta_precio`. Raíz opcional `schemaVersion` (string) para versionar el contrato sin confundirse con preguntas. Raíz opcional `metadataKey` (p. ej. `logistica`) para extensiones documentadas.
- Tipos de control: `text`, `textarea`, `number`, `date`, `select`, `radio`, `checkbox`.
- Extensión validada en servidor: en `select`, `opcionesFuente: "pedidos"` permite lista vacía en JSON almacenado; el backend rellena `opciones` al servir la plantilla y expone `pedidos_logistica_contexto` en `GET /api/entrevistas/:id` cuando aplica (detalle en `DISEÑO.md` §9.1).

**Ejemplos canónicos:** `docs/metadata/entrevista.json`, `docs/metadata/postventa-incidencia.json` y `docs/metadata/logistica.json`.

---

## 6. Requisitos funcionales (catálogo)

Los **endpoints HTTP** y **rutas de UI** asociadas a cada capacidad están en `docs/v2/DISEÑO.md` §9 y §10 (fuente única de tablas de rutas). Aquí se conserva el catálogo RF para revisión académica.

### Entrevistas y captura

| ID | Requisito |
|----|------------|
| RF-01 | Registrar plantilla (`titulo`, `descripcion`, `metadatos_json`) |
| RF-02 | Listar plantillas activas para operador |
| RF-03 | Obtener plantilla por id (solo activa para captura) |
| RF-04 | Formulario dinámico desde metadata |
| RF-05 | Captura cliente + respuestas + observaciones |
| RF-06 | Validación de respuestas en backend |
| RF-07 | Persistencia enriquecida (`respuestas_detalle_json`, `resumen_precio_json`) |
| RF-08 | Historial de respuestas por plantilla |

### Administración de plantillas (solo API; sin UI en SPA)

| ID | Requisito |
|----|------------|
| RF-09 | Listar todas las plantillas (incl. inactivas) — API `admin/list` |
| RF-10 | Obtener plantilla por id para edición — API `admin/:id` |
| RF-11 | Actualizar plantilla y/o estatus — API `PUT admin/:id` |
| RF-12 | Baja lógica de plantilla — API `DELETE admin/:id` |

### Panel de administración (rol admin)

| ID | Requisito |
|----|------------|
| RF-23 | Panel de supervisión del negocio: resumen KPIs, pedidos por estado, capturas 3D sin pedido, incidencias abiertas prioritarias, actividad reciente (`GET /api/admin/dashboard`, UI `/admin`) |
| RF-24 | Consultar diagramas UML de arquitectura del sistema (`GET /api/admin/diagramas` devuelve texto `.puml`; UI `/admin/documentacion` renderiza vía servidor público PlantUML — DEC-026) |

### Pedidos

| ID | Requisito |
|----|------------|
| RF-13 | Listar pedidos con contexto de respuesta/entrevista |
| RF-14 | Crear pedido ligado a respuesta única |
| RF-15 | Consultar, actualizar y eliminar pedido |
| RF-16 | Listado auxiliar de respuestas para UI |

### Seguimiento unificado y logística

| ID | Requisito |
|----|------------|
| RF-21 | Listar seguimiento unificado (pedidos + capturas logística + capturas 3D sin pedido) vía `GET /api/capturas/seguimiento`. |
| RF-22 | Captura de plantilla logística con reglas de vinculación a pedido y resolución de datos de cliente (`POST /api/entrevistas/:id/respuestas`, `logisticaMetadataHydrate.js`). |

### Incidencias

| ID | Requisito |
|----|------------|
| RF-17 | Registrar incidencia ligada a un pedido existente |
| RF-18 | Asignar incidencia a un usuario interno (`admin` / `operador`) |
| RF-19 | Capturar cuestionario post-venta / incidencia con metadata JSON |
| RF-20 | Consultar y actualizar incidencias con estado, prioridad y resolución (reglas UI: §11; diseño §8 en `DISEÑO.md`) |

### Autenticación (resumen)

| ID | Requisito |
|----|------------|
| RF-A01 | Iniciar sesión y obtener JWT |
| RF-A02 | Consultar estado de sesión y si el backend exige auth |
| RF-A03 | Restringir operaciones admin frente a operador |

Índice técnico RF-Axx / RF-TR: `TRACEABILITY.md`.

### Reglas transversales

- **RF-TR-01:** No se aceptan nuevas respuestas si la plantilla está inactiva (`estatus ≠ 1`).
- **RF-TR-02:** Un solo pedido por `respuesta_entrevista_id` (integridad de negocio).
- **RF-TR-03:** En contexto pedidos, “respuesta” designa la **captura** (`RespuestaEntrevista.id`), no el ID de plantilla `Entrevista`. En el listado de seguimiento, `Pedido#` es el id de la entidad `Pedido`.
- **RF-TR-04:** Toda incidencia debe quedar ligada a un `Pedido`; desde ese vínculo se deriva la `respuesta_entrevista_id` para trazabilidad.
- **RF-TR-05:** Si la plantilla es de logística y existen pedidos en el sistema, la captura debe incluir un `pedido_registrado` válido; el servidor valida la cadena frente al catálogo actual y puede sobrescribir `cliente_*`, `observaciones` y `fecha_preferida` desde el pedido elegido.

---

## 7. Requisitos no funcionales relevantes

| RNF | Descripción | Cómo se aborda en la implementación actual |
|-----|-------------|---------------------------------------------|
| Mantenibilidad | Evolución de preguntas sin tocar el núcleo del formulario | Metadata + componentes dinámicos |
| Consistencia | Validación no solo en cliente | Validación en Express |
| Escalabilidad de UI | Separación por features y lazy loading | Rutas Angular por `loadChildren` / `loadComponent` |
| Usabilidad | Interfaz coherente | Angular Material + shell de navegación |
| Portabilidad dev | Arranque sin MySQL local | Sequelize + SQLite por defecto |

---

## 8. Actores

- **Operador:** captura entrevistas; gestiona pedidos; registra y atiende incidencias; accede a rutas de negocio acorde a su rol cuando `AUTH_REQUIRED=true`.
- **Administrador:** supervisa el negocio vía **Panel admin** (`/admin`); consulta **documentación técnica** (`/admin/documentacion`, RF-24); puede operar pedidos e incidencias como el operador. **No** dispone de UI para CRUD de plantillas (DEC-024). Rol `admin` (ver `DECISIONS.md` DEC-014).
- **Sistema backend:** validación, persistencia, reglas de estados de pedido y política JWT (`ARCHITECTURE.md` §7).
- **Sistema frontend:** render dinámico, guards, navegación modular, feedback (snackbar).

---

## 9. Historias de usuario (resumen)

- Como administrador, quiero **ver un panel de supervisión** con capturas pendientes de pedido, pedidos por estado e incidencias prioritarias.
- Como administrador, quiero **consultar los diagramas UML** del sistema (clases, casos de uso, paquetes) sin exponerlos al operador.
- Como administrador, quiero **crear un pedido desde el panel** con un clic que abra el formulario de alta con la captura preseleccionada.
- Como operador, quiero **crear un pedido** asociado a una respuesta ya capturada para dar seguimiento comercial.
- Como operador, quiero **cambiar el estado del pedido** conforme avanza el trato o la producción.
- Como operador, quiero **registrar la logística de entrega** vinculando un pedido ya creado para no duplicar datos de cliente.
- Como operador, quiero **ver en un solo listado** pedidos, logística y capturas 3D pendientes de pedido para dar seguimiento comercial.
- Como equipo interno, queremos **asignar incidencias a usuarios** para mejorar la trazabilidad y el seguimiento.

Los casos de uso etiquetados (CU-xx) y su trazado a actores están en `DISEÑO.md` §2; mapean 1:1 a los RF de esta sección.

---

## 10. Riesgos y mitigaciones (actualizados)

| Riesgo | Mitigación implementada o recomendada |
|--------|----------------------------------------|
| JSON de metadata inválido | Validación `validateMetadata` en creación/actualización admin |
| Plantilla inactiva usada en captura | Rechazo en `POST .../respuestas` si `estatus ≠ 1` |
| Doble pedido por misma respuesta | Índice único + validación `409` en API |
| Esquema de BD desincronizado en dev | `sequelize.sync()` en arranque (aceptable en prototipo; migraciones en producción) |
| Token o roles mal configurados | Documentar `AUTH_REQUIRED` y `JWT_SECRET`; no usar credenciales sembradas fuera de demo |

---

## 11. Incidencias post-venta — comportamiento UI (DEC-022)

**Especificación completa (diagramas, secuencias, API):** `DISEÑO.md` **§8**. Resumen:

| Campo | Cuándo | Contenido |
|-------|--------|-----------|
| **Cuestionario post-venta** (`cuestionario_json`) | Solo al **registrar** (`/incidencias/nueva`) | Diagnóstico, síntoma, causa probable, reimpresión/ajuste, **plan de atención inicial** (`accion_sugerida` en metadata). |
| **Edición** (`/incidencias/editar/:id`) | Seguimiento | Cuestionario **solo lectura**; `PUT` sin `cuestionario_json` (DEC-022). |
| **Resolución** (`resolucion`) | UI visible solo con estado **`resuelta`** o **`cerrada`** | Cierre: qué se hizo realmente; no repetir el plan. |
| **Descripción** | Ticket | Resumen operativo (complementa título y cuestionario). |

| RF | Regla UI incidencias |
|----|----------------------|
| RF-20-UI-01 | En alta no se muestra el campo `resolucion`. |
| RF-20-UI-02 | En edición el cuestionario no es editable. |
| RF-20-UI-03 | `resolucion` solo si `estado ∈ {resuelta, cerrada}`. |

---

## 12. Contexto para IA

**Fuente única:** copiar el contenido de `docs/v2/IA-CONTEXT.md` en los prompts. No duplicar bloques de contexto en este archivo.

---

## 13. Conclusión

El sistema combina **gobierno de plantillas**, **captura metadata-driven** y **trazabilidad hacia pedidos**, con autenticación JWT opcional en rigor. Este análisis prioriza requisitos y reglas; el diseño de interfaces y API detallada vive en `DISEÑO.md`; las decisiones versionadas, en `DECISIONS.md`.
