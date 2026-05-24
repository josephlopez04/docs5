# Gobernanza arquitectónica (mínima)

**Versión:** 1.6  
**Objetivo:** mantener consistencia y trazabilidad sin procesos pesados (contexto académico / prototipo).

---

## 1. Fuentes de verdad

| Tema | Documento / archivo |
|------|---------------------|
| Requisitos y reglas de negocio | `docs/v2/ANALISIS.md` |
| Diseño: casos de uso, diagramas, **tabla API**, rutas UI, modelo conceptual | `docs/v2/DISEÑO.md` |
| Diagramas UML (fuente PlantUML) | `docs/v2/diagramas/*.puml` — ver `DISEÑO.md` §2.1 |
| Estructura del código, seguridad operativa, arranque | `docs/v2/ARCHITECTURE.md` |
| **Única** lista de decisiones (ADR-lite) | `docs/v2/DECISIONS.md` |
| Índice liviano: RF críticos, auth, metadata (sin duplicar catálogos completos) | `docs/v2/TRACEABILITY.md` |
| **Único** bloque copiable para prompts IA | `docs/v2/IA-CONTEXT.md` |
| Contratos JSON de formularios dinámicos (canónicos) | `docs/metadata/entrevista.json`, `docs/metadata/postventa-incidencia.json`, `docs/metadata/logistica.json` |
| Listado unificado de seguimiento (API + nomenclatura UI) | `docs/v2/DISEÑO.md` §9.2.1 y §10; `backend/src/controllers/capturas.controller.js` |
| Panel admin (supervisión, solo rol admin) | `docs/v2/DISEÑO.md` §9.4 y §10; `ANALISIS.md` RF-23; `DECISIONS.md` DEC-024, DEC-025 |
| Documentación técnica / diagramas (solo admin) | `docs/v2/diagramas/`; `DISEÑO.md` §2.1; `ANALISIS.md` RF-24; UI `/admin/documentacion` |

`docs/metadata/entrevista-3d.metadata.json` es ejemplo auxiliar del mismo esquema; si diverge, alinear al canónico o eliminarlo.

---

## 2. Reglas de cambio (livianas)

| Si cambias… | Actualiza como mínimo… |
|-------------|-------------------------|
| Alcance, actores, RF/RNF, exclusiones | `ANALISIS.md` |
| Rutas API, casos de uso, diagramas | `DISEÑO.md` (+ `diagramas/*.puml` si cambia UML) |
| Carpetas, capas, auth en runtime, **presentación global (shell, CSS utilidades)** | `ARCHITECTURE.md` |
| Stack, patrones, trade-offs, reglas de dominio versionadas | `DECISIONS.md` (una fila por decisión nueva o reemplazo) |
| Contrato `metadatos_json` / ejemplos | `docs/metadata/entrevista.json`, `docs/metadata/postventa-incidencia.json`, `docs/metadata/logistica.json` + `ANALISIS.md` §5 si cambia el contrato |
| Nuevo RF “difícil”, auth o regla transversal | `TRACEABILITY.md` (solo la fila o sección afectada) |

No se documenta cada commit trivial; sí cambios de comportamiento o contrato.

---

## 3. Checklist de cierre (listo documental + anti-drift)

Antes de dar por cerrado un cambio relevante, verificar en bloque:

1. **Fuentes de verdad** (tabla §1) reflejan el nuevo comportamiento.
2. **API o UI:** actualizado `DISEÑO.md` §9 y/o §10 si cambian rutas o contrato HTTP (incluye `/api/capturas` y rutas `/capturas` de seguimiento).
3. **Metadata o validación:** `entrevista.json`, `postventa-incidencia.json`, `logistica.json`, seed(s) y `metadata.js` según aplique; `schemaVersion` solo si el contrato JSON rompe compatibilidad con datos ya guardados.
4. **Decisión nueva o cambio de criterio técnico:** fila en `DECISIONS.md`.
5. **RF-Axx / RF-TR / artefactos metadata:** tocado `TRACEABILITY.md` si añades o cambias esas piezas.
6. **`IA-CONTEXT.md`** sigue siendo copiable tal cual (única fuente IA).

---

## 4. Qué no hace esta gobernanza

- No define comités ni aprobaciones formales.
- No sustituye tests automáticos.
- No obliga OpenAPI ni JSON Schema salvo que el curso lo exija.
