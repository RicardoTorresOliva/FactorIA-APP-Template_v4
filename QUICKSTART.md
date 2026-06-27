# FactorIA v4 — Quickstart (el procedimiento, claro)

Si en v3.1 el flujo era *"pega Prompt 0 → genera el template → clónalo → start_project → /init-project"*,
en v4 es **más simple**, porque ya **no generas el template: yo te lo entregué** (esta carpeta). Te
ahorras el paso de Prompt 0.

---

## Una sola vez — preparar el template (2 minutos)

**No hay que "instalar adaptadores".** Los punteros de todas las plataformas ya vienen pre-instalados
en la raíz (`CLAUDE.md` + `.claude/` para Claude Code, `.cursor/` para Cursor, `AGENTS.md` para el
resto). Cada herramienta lee solo el suyo e ignora los demás — funciona donde lo abras.

1. **Crea un repo Git** con el contenido de esta carpeta y súbelo a GitHub como repositorio plantilla
   (Settings → "Template repository"). Llámalo, p. ej., `FactorIA-APP-TEMPLATE`.
2. **Haz ejecutables los scripts:** `chmod +x scripts/*.sh install-adapter.sh` (el CI/hooks ya los
   llama con `bash`).
3. **(Opcional) Activa los gates:** copia `ci/factoria-gates.yml` a `.github/workflows/` *o*
   `ci/pre-commit-config.yaml` a `.pre-commit-config.yaml`.

Eso es todo. Listo para usar en Claude Code, Cursor, Antigravity o cualquier otra.

---

## Por cada proyecto nuevo

1. **Duplica la plantilla** (en GitHub: "Use this template") y dale el nombre de tu proyecto.
2. **Ábrelo en tu IDE** (Claude Code, Cursor, Antigravity…). Carga la gobernanza solo, sin que hagas nada.
3. **(Opcional pero recomendado la 1ª vez)** escribe `/bootstrap` — detecta tu plataforma y confirma
   el setup. Si no lo corres, `/init-project` lo hace por ti en su paso 0.
4. **Describe tu proyecto:** rellena `START_PROJECT.md` (o descríbelo en el chat).
5. **Planifica:** escribe `/init-project`. El agente:
   - elige el **Asset Profile** (software-app / research-report / data-product / intelligence-product…),
   - hace preguntas si algo es ambiguo,
   - **explora opciones de stack y te presenta 2-3 para que elijas** (no impone defaults),
   - descompone el trabajo en Foundation Units + Deliverable Units por milestones,
   - y te presenta el plan. **No produce nada hasta que apruebas.**
6. **Aprueba el plan.**
7. **Construye:** escribe `/start-execution`. El agente hace el pre-flight check y produce el activo,
   con review por milestone.
8. **Si se corta la sesión:** abre una conversación nueva y escribe `/session-start` — retoma donde quedó.
9. **Tras la entrega, para cambios:** escribe `/iterate` y describe el cambio.

> En v4 solo eliges una cosa nueva al inicio: **el tipo de activo (Asset Profile)**. Todo lo demás
> (reglas, seguridad/calidad, documentación, verificación, optimización de tokens) lo gestiona el
> sistema. Y el stack lo eliges tú, no el sistema.

---

## ¿Qué pasó con lo de v3.1?

| v3.1 | v4 | Por qué |
|------|----|---------|
| Pegar Prompt 0 para generar el template | **Eliminado** — te entrego el template | Menos pasos (via negativa) |
| `CLAUDE.md` único, solo Claude Code | `AGENTS.md` + punteros pre-instalados de cada plataforma | Corre en Claude Code, Cursor, Antigravity… sin instalar nada |
| `start_project_prompt` | `START_PROJECT.md` | Mismo rol, ahora con selección de perfil |
| `/init-project`, `/start-execution`, `/session-start`, `/review`, `/iterate` | **Iguales** | El flujo que ya conocías se conserva |
| Infrastructure Tasks / User Journeys | Foundation Units / Deliverable Units | Genérico para cualquier activo, no solo software |
| Stack por defecto (JWT, Docker…) | Lo exploras y eliges tú (HITL) | Antifragilidad: sin lock-in |

---

## Qué está listo y qué no (honestidad)

**Listo y usable hoy:** todo el flujo de arriba para los perfiles `software-app`, `research-report`,
`data-product` e `intelligence-product`. Puedes planificar y construir proyectos ya.

**Refinamientos pendientes (no bloquean el uso):** la capa de conocimiento OKF se genera durante
`init-project` pero aún no traigo bundles pre-hechos; y mover el ejemplo SpAIder a `examples/` es
cosmético. Si los quieres, son un milestone corto adicional.

**Mi sugerencia para que recuperes la sensación de control:** elige UN proyecto pequeño y real (idealmente
un `intelligence-product`, que valida todo v4 de una vez), y hazlo conmigo paso a paso siguiendo este
Quickstart. En una pasada vas a ver el flujo completo funcionando y se te disipa la niebla.
