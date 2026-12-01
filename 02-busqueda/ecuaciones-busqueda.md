# Ecuaciones de búsqueda

## Scopus — 27/11/2026

Campo: `TITLE-ABS-KEY`. Ecuación ejecutada tal como fue ingresada:

```text
TITLE-ABS-KEY ( ( monolith* OR legacy system* ) AND ( microservice* OR micro-service* ) AND ( migrat* OR decompos* OR refactor* OR re-architect* OR moderniz* ) AND ( empirical OR "case study" OR evaluat* OR performance OR maintainab* OR "lessons learned" OR challenge* ) ) AND PUBYEAR > 2013 AND PUBYEAR < 2027
```

Resultado inicial: **401** documentos. Filtros aplicados después, en este orden, desde el panel de la base:

| Paso | Registros | Excluidos |
|---|---|---|
| Búsqueda inicial (2014–2026) | 401 | — |
| Tipo de documento: *Article* y *Conference paper* | 360 | 41 |
| Idioma: inglés y español | 357 | 3 |
| Área: *Computer Science* y *Engineering* | 352 | 5 |

Exportación: CSV con información de cita, bibliográfica, resumen y palabras clave (352 registros).

> Nota de reproducibilidad: en la ecuación ingresada, `legacy system*` y `micro-service*` quedaron sin comillas. Sin comillas, Scopus no las trata como frase exacta sino como palabras que deben aparecer en el mismo campo, lo que amplía algo la recuperación; el cribado manual absorbe ese ruido. Se reporta la ecuación tal como se ejecutó.

## ScienceDirect — 28/11/2026

Campo: *Title, abstract or author-specified keywords*.

```text
("monolith" OR "monolithic" OR "legacy system") AND ("microservice" OR "microservices") AND ("migration" OR "decomposition" OR "refactoring" OR "modernization")
```

Límites: años 2014–2026. Sin filtro de tipo: **34** registros (31 *Research articles* + 2 *Review articles* + 1 de otro tipo). Con filtro *Research articles*: **31** registros, exportados en RIS con resúmenes.

El cuarto bloque de la ecuación de Scopus (términos de evidencia empírica) no se incluyó porque ScienceDirect admite un máximo de 8 operadores booleanos por campo; ese filtro se aplicó en el cribado manual.

## Bases intentadas sin éxito

| Base | Fecha | Resultado |
|---|---|---|
| Web of Science | 28/11/2026 | La UPT no tiene suscripción; la pestaña *Documents* estaba bloqueada con cuenta personal |
| IEEE Xplore | 28/11/2026 | Error 418 (bloqueo del servidor a la conexión) |
| ACM Digital Library | 28/11/2026 | Acceso bloqueado |
