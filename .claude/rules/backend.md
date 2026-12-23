---
paths:
  - "backend/**/*.{cs,csproj}"
---

# Backend

- Organiza por funcionalidad (`Features/Technologies/`), no por tipo de archivo.
- Los endpoints devuelven DTO, nunca entidades de EF Core.
- Los errores salen como ProblemDetails con el código HTTP correcto.
- Consultas de lectura con `AsNoTracking` y proyección a DTO. Todo acceso a datos es asíncrono y recibe `CancellationToken`.
- Todo cambio del modelo lleva su migración. No edites una migración ya fusionada.
- El health check no consulta la base de datos: la despertaría y gastaría el cupo gratuito.
- Prueba los endpoints con `WebApplicationFactory` y SQL Server real, no con el proveedor en memoria.
