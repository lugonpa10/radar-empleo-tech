---
name: bitacora
description: Redacta una entrada de la bitácora pública a partir del trabajo de la rama actual. Úsala cuando se pida una entrada de bitácora o diario.
---

1. Mira el trabajo real con `git log main..HEAD` y `git diff main...HEAD`.
2. Pregunta qué fue lo más difícil o qué se aprendió, si no se ha dicho ya. No te lo inventes.
3. Crea `docs/bitacora/AAAA-MM-DD-titulo-corto.md` con este formato:

```markdown
---
titulo: Título concreto
fecha: AAAA-MM-DD
fase: 1
etiquetas: [api, tests]
---

## Qué he hecho
## Por qué así
## Qué se torció
## Qué he aprendido
```

Primera persona, entre 150 y 300 palabras, con lenguaje sencillo. Omite "Qué se torció" si no hubo nada. El texto es público: sin secretos ni datos personales.
