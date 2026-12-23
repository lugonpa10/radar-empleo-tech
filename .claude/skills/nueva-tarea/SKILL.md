---
name: nueva-tarea
description: Empieza a trabajar en un issue de GitHub - lo lee, crea la rama y propone un plan breve.
argument-hint: "[número de issue]"
disable-model-invocation: true
---

Prepara el trabajo del issue $ARGUMENTS.

1. Léelo con `gh issue view`. Si no hay número, muestra los abiertos y pregunta cuál.
2. Comprueba que el árbol de Git está limpio. Si no lo está, para y pregunta.
3. Actualiza `main` con `git pull --ff-only` y crea la rama `tipo/numero-descripcion`.
4. Si faltan criterios de aceptación, propónlos antes de seguir.
5. Propón un plan corto: archivos, pasos, tests y cómo se comprobará.
6. Si el issue tiene la etiqueta `manual`, no escribas la solución. Entrega una guía con objetivo, pistas y un ejemplo distinto.

No escribas código hasta que se apruebe el plan. Una vez aprobado, publícalo como comentario en el issue.
