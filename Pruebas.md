# Pruebas

| Tipo | Herramienta | Comando | Dónde corre |
|---|---|---|---|
| Estática: linter | ESLint (flat config) | `pnpm lint` | Editor, pre-commit y CI |
| Estática: formato | Prettier | se aplica solo al commitear | Editor y pre-commit |
| Unitarias | `node:test` + `tsx` | `pnpm test` / `pnpm --filter backend test:coverage` | Local y CI |
| E2E (QA) | Cypress | `pnpm build && pnpm e2e` | Local y CI (job `e2e`) |

## E2E con Cypress

`pnpm e2e` (scripts/e2e.mjs):

1. Prepara la base `educar_e2e` (migraciones + seed). Nunca usa la base de desarrollo. En el CI usa un Postgres descartable.
2. Levanta la app compilada en `http://localhost:4100`.
3. Corre Cypress y apaga el servidor.

`pnpm e2e --open` abre la interfaz de Cypress; `pnpm e2e --spec cypress/e2e/rf18-deportes.cy.js` corre una sola prueba.

La primera vez hay que bajar el binario: `pnpm --filter client exec cypress install`.

### Casos

- `rf18-deportes.cy.js` — **CP-RF18-01**: un alumno con 2 deportes no puede sumar un tercero; después de dar de baja uno, sí.
- `regresion-permisos-servicios.cy.js` — regresión del fix `5fca3d9`: el alumno gestiona sus propios deportes y no los de otro alumno.

### Buenas prácticas

- Seleccionar elementos con `data-cy="…"`, no con clases de estilo.
- Cada prueba restaura su estado por API (`cy.restaurarDeportesSeed()`): no dependen del orden.
- Usuarios del seed (contraseña `123456`), nunca datos reales.
- Todo bug corregido suma una prueba de regresión que falla si el bug vuelve.
