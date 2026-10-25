# Convenciones de trabajo

## Flujo de una tarea

1. **Issue**: toda tarea nace como Issue, con criterios de aceptación y etiqueta (`enhancement`, `bug`, `documentation`).
2. **Tablero**: el Issue entra al proyecto *Educar para Transformar – Kanban FLCODE* en **Todo**.
3. **Rama**: se crea desde `main` con prefijo según el tipo: `feature/…`, `fix/…`, `chore/…`, `docs/…`. La tarjeta pasa a **In Progress**.
4. **Pull Request** hacia `main`, completando la plantilla y con `Closes #n`. La tarjeta pasa a **Review**.
5. **CI en verde** (checks `backend` y `client`): sin eso GitHub no deja mergear.
6. **Merge**: el Issue se cierra solo, la tarjeta pasa a **Done** y Render despliega.

## Commits

Formato convencional, en español y en imperativo:

```
feat(backend): agregar endpoint de reportes por docente
fix(client): corregir filtro de cursos en Mis Cursos
docs(deploy): agregar variables de Cloudinary
```

Tipos: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `ci`.

## Pull Requests chicos

- Un PR cubre una pieza acotada de un Issue: **máximo 8 commits**.
- Integrar a `main` **al menos 2 veces por semana**.
- Ninguna rama con más de **5 días** sin integrar.

## Límite de trabajo en curso (WIP)

Máximo **2 tarjetas por persona** en *In Progress* (6 para el equipo; el tablero avisa si se supera).

## Protección de `main`

`main` no acepta pushes directos de nadie (tampoco del dueño del repo): todo entra por Pull Request con los checks `backend` y `client` en verde.
