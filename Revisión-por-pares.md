# Revisión por pares

Todo cambio entra a `main` por Pull Request. Antes de pedir revisión, el CI tiene que estar en verde: el revisor no gasta tiempo en lo que ya verifican ESLint, los tests y Cypress.

## Antes de pedir revisión (autor)

- PR chico: una pieza de un Issue, máximo 8 commits y, si se puede, menos de 400 líneas.
- Completar la plantilla: qué cambia, cómo probarlo (usuario del seed, pantalla, resultado esperado) y `Closes #n`.
- Un solo tema por PR: no mezclar una funcionalidad con refactors o formato de otros archivos.
- Commits convencionales (`feat`, `fix`, `test`, `docs`, …) con un tipo por commit.

## Al revisar (revisor)

1. Leer el Issue y sus criterios de aceptación.
2. Recorrer el diff por archivo con la checklist del revisor de la plantilla.
3. Probar el caso principal con los pasos de "Cómo probarlo".
4. Comentar en la línea concreta y distinguir **bloqueante** de **sugerencia**.
5. Aprobar, o pedir cambios con lo que falta para aprobar.

Tiempo de respuesta esperado: menos de 24 h. Si el PR es demasiado grande para revisarlo en 30 minutos, se pide dividirlo.

## Herramientas que ayudan

- ESLint + Prettier en el editor y en el pre-commit: el estilo ya no se discute en la revisión.
- CI obligatorio (`backend`, `client`, `e2e`) en la protección de `main`.
- Codacy / SonarCloud: comentan problemas de calidad en el propio PR.
