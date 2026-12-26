# JIRA-Like

Tablero de tareas tipo JIRA para organizar el TFG (aplicación bancaria).

## Qué incluye

- **Resumen**: dice cómo va el TFG, compara lo hecho con el plan de sprints y muestra la próxima entrega y lo que hay que revisar.
- **Tablero kanban** con cinco columnas: Por hacer, En curso, Bloqueado, En revisión y Hecho. Las tareas se mueven arrastrándolas o con las flechas ← →.
- **Cronograma** de epics por sprint, con las entregas marcadas.
- **Backlog** por sprints, para cambiar el estado o el sprint de cada tarea y pasar las pendientes al siguiente.
- **Requisitos**: qué tarjeta cubre cada requisito de la especificación (`data/requisitos.json`) y cuáles no tienen ninguna.
- Cada tarjeta tiene comentarios con fecha y un botón para bloquearla y desbloquearla. Si solo está bloqueada una parte, esos criterios se pueden separar en otra tarjeta y volver a unir después. Los comentarios son privados: no se publican en GitHub.
- También tiene descripción, criterios de «Hecho cuando» que se pueden marcar, dependencias, epic, prioridad, fecha límite, puntos y etiquetas.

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
