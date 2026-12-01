# Criterios de selección

**Tipo de revisión:** revisión sistemática de literatura (PRISMA 2020, con las adaptaciones para ingeniería de software de Kitchenham y Charters, 2007).
**Registro del protocolo:** no registrado (se declara en el artículo).

## Criterios de inclusión y exclusión

| Criterio | Inclusión | Exclusión (código) |
|---|---|---|
| Tipo de documento | Artículo de revista o ponencia de congreso | Libros, tesis, literatura gris, resúmenes de charlas |
| Periodo | 2014–2026 | Fuera de rango |
| Idioma | Inglés o español | Otros idiomas |
| Tema | Migración, refactorización o descomposición de un sistema monolítico o *legacy* hacia microservicios | Microservicios sin migración (**E1**); otro dominio o tema (**E6**) |
| Evidencia | Evidencia empírica sobre una migración real: caso, estudio industrial, medición sobre un sistema migrado, entrevistas o encuestas a profesionales que migraron | Sin evidencia empírica ni resultados (**E2**); método evaluado solo con aplicaciones de referencia/*benchmarks* (**E3**) |
| Tipo de estudio | Estudio primario | Revisión o estudio secundario (**E4**) |
| Acceso | Texto completo disponible | Sin acceso al texto completo (**E5**) |

## Reglas operativas adoptadas

1. **Comparaciones controladas.** Los estudios que comparan una versión monolítica y una de microservicios construidas para el experimento, sin migrar un sistema en uso, se excluyen (E1). Afectó a 8 registros en el cribado de títulos y resúmenes.
2. **Benchmarks de descomposición.** Un algoritmo de descomposición probado solo con aplicaciones de código abierto de referencia (p. ej., JPetStore, DayTrader, AcmeAir) se excluye (E3), aunque reporte métricas.
3. **Ante la duda en títulos y resúmenes**, el registro pasa a texto completo (etiqueta *Dudoso*).
4. **Texto completo**: se exige que el estudio describa la migración de un sistema concreto (o recoja la experiencia de profesionales que migraron) y reporte al menos un resultado medido u observado, o desafíos documentados a partir de esa experiencia.

## Procedimiento de selección

1. Exportación y consolidación de registros (Scopus CSV, ScienceDirect RIS).
2. Eliminación de duplicados por DOI y título normalizado.
3. Cribado de títulos y resúmenes asistido por modelo de lenguaje (Claude) con relectura del resumen completo para todos los candidatos.
4. Lectura de texto completo de los candidatos (Incluir + Dudoso) con un motivo principal de exclusión por estudio.
5. Extracción de datos con formulario fijo y evaluación de calidad.
