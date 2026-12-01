# Bases de datos

| Base | Plataforma | Acceso | Fecha | Identificados | Tras filtros | Formato |
|---|---|---|---|---|---|---|
| Scopus | Elsevier | Biblioteca virtual UPT | 2026-11-27 | 401 | 352 | CSV |
| ScienceDirect | Elsevier | Biblioteca virtual UPT | 2026-11-28 | 34 | 31 | RIS |
| **Total** | | | | **435** | **383** | |

**Duplicados entre bases:** 18 (registros de ScienceDirect ya presentes en Scopus, por DOI o título normalizado; uno de ellos repetido dentro de ScienceDirect). Detalle en `03-seleccion/matriz-seleccion-cribado-TA.xlsx`, hoja *Duplicados_eliminados*.

**Registros únicos para cribado:** 365 (352 Scopus + 13 ScienceDirect).

## Justificación

- Scopus es la base multidisciplinaria con mayor cobertura de congresos de ingeniería de software disponible en la UPT.
- ScienceDirect aporta las revistas de Elsevier (*Journal of Systems and Software*, *Information and Software Technology*); casi todo su contenido ya está indexado en Scopus, por lo que solo sumó 13 registros nuevos.
- Web of Science, IEEE Xplore y ACM Digital Library no pudieron consultarse (ver `ecuaciones-busqueda.md`). Se declara como limitación.

## Recuperación de textos completos (01/12/2026)

Para la etapa de elegibilidad, los textos completos se recuperaron por DOI mediante OpenAlex, Semantic Scholar y arXiv (versiones de acceso abierto, preprints de autor y repositorios institucionales). El detalle por estudio está en `03-seleccion/matriz-seleccion-texto-completo.xlsx`.
