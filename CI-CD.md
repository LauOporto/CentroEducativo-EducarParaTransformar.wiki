# CI/CD

```
PR o push a main → GitHub Actions (CI) → checks en verde → merge → Render despliega → /health
```

## Integración continua — `.github/workflows/ci.yml`

Corre en cada Pull Request hacia `main` y en cada push a `main`, con tres jobs en paralelo:

| Job | Etapas |
|---|---|
| `backend` | install → ESLint → typecheck → tests con cobertura → build → artefacto `backend-dist-<commit>` |
| `e2e` | Postgres descartable → install → binario de Cypress (en caché) → build → `pnpm e2e` → capturas como artefacto si falla |
| `client` | install → ESLint → build de Vite → artefacto `client-dist-<commit>` |

- Permisos mínimos (`contents: read`), caché de pnpm y tope de 10 minutos por job.
- Un push nuevo a la misma rama cancela la corrida anterior.
- Los artefactos se guardan 14 días (pestaña **Actions** → la corrida → *Artifacts*).

## Tests

`pnpm test` (o `pnpm --filter backend test`) corre los tests con el runner que ya trae Node (`node:test` + `tsx`), sin dependencias extra. Los archivos son `*.test.ts` junto al código que prueban. No usan base de datos: los modelos de Prisma se reemplazan por datos en memoria.

## Despliegue continuo — Render

- Un Web Service (plan Free) configurado con `render.yaml`. Base PostgreSQL en Neon y archivos subidos en Cloudinary. Paso a paso en `DEPLOY.md`.
- `autoDeployTrigger: checksPass`: Render despliega cada commit de `main` **solo si el CI pasó**. Si el servicio se creó a mano (no como Blueprint), esto se configura en *Settings → Auto-Deploy → After CI Checks Pass*.
- Al arrancar se aplican las migraciones pendientes (`prisma migrate deploy`).
- `GET /health` devuelve `version`: el commit desplegado (de `RENDER_GIT_COMMIT`). Sirve para confirmar qué versión está publicada.
- **Rollback**: desde el panel de Render, *Events* → deploy anterior → *Rollback*.

## Pendiente

Entrega continua completa (Docker + staging + aprobación manual): ver Issue #13.
