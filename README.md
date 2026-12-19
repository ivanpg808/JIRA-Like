# JIRA-Like

Tablero de tareas tipo JIRA para organizar el TFG (aplicación bancaria).

## Qué incluye

- **Tablero kanban** con cuatro columnas: Por hacer, En curso, En revisión y Hecho. Las tareas se mueven arrastrándolas o con las flechas ← →.
- **Tareas** con clave (TFG-1, TFG-2…), descripción con el alcance y criterio de "hecho", tipo, prioridad, epic, sprint, fecha límite, puntos y etiquetas. Las vencidas se marcan en rojo y el borrado se puede deshacer.
- **Sprints** con progreso, puntos completados, días restantes e hitos de entrega (el próximo hito aparece arriba).
- **Backlog y sprints**: tareas agrupadas por sprint, progreso de los 16 epics del proyecto (EP-00 a EP-15) y alta de sprints nuevos con su hito.
- **Buscador y filtros** por epic y prioridad.

## Cómo usarlo

Es un único archivo `index.html`, sin dependencias ni instalación. Ábrelo en el navegador.

- Publicado como artifact de Claude, guarda los datos en su base de datos y se ven igual desde cualquier dispositivo.
- Abierto fuera de Claude (en local o con GitHub Pages), funciona en modo sin conexión: los datos se guardan en el `localStorage` de cada navegador y arranca con unas tareas de ejemplo.

## Publicar y desplegar

- En el tablero de Claude, el botón **Publicar en GitHub** envía el estado actual del tablero a este repositorio como `data/board.json`.
- Cada push a `main` lanza el workflow `.github/workflows/release.yml`, que:
  1. crea una release `v1.0.N` con un zip de la web, y
  2. despliega la web en GitHub Pages.
- La web de GitHub Pages carga `data/board.json` y muestra el tablero en **modo solo lectura**.

Para que el despliegue funcione, GitHub Pages debe estar activado en *Settings → Pages → Build and deployment → Source: GitHub Actions*.
