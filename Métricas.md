# Métricas de productividad

`scripts/metricas.mjs` calcula las métricas sobre el historial de git, sin dependencias.

```bash
git fetch origin
pnpm metricas --desde 2026-10-07 --base scripts/linea-base.json
# opcional: --hasta 2026-10-26T23:59  --out metricas.json
```

`scripts/linea-base.json` es la medición del 06/10/2026 (ventana 11/09 → 06/10), con la que se compara.

## Definiciones

| Métrica | Cómo se calcula |
|---|---|
| PRs mergeados | Merges `Merge pull request #n` en `main` dentro de la ventana |
| Frecuencia de integración | PRs mergeados / semanas de la ventana |
| Lead Time por PR | Primer commit de la rama del PR → merge a `main` (mediana y máximo, en horas) |
| Commits por PR | Commits que trajo cada PR (mediana y máximo) |
| Días desde el último merge | Cierre de la ventana − último merge de PR |
| Trabajo sin integrar | Commits de ramas remotas, hechos dentro de la ventana, que no están en `main` (ramas, commits y antigüedad del más viejo) |

## Otras fuentes

- **Actions**: duración del pipeline y corridas fallidas.
- **Render → Events**: cantidad de despliegues (Deployment Frequency).
- **Projects → Insights**: tarjetas por columna.
