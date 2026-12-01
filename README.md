# Resultados empíricos y desafíos de la migración de arquitecturas monolíticas a microservicios: una revisión sistemática con PRISMA 2020

Revisión sistemática de literatura reportada según PRISMA 2020. Equipo PETI, Escuela Profesional de Ingeniería de Sistemas, Universidad Privada de Tacna (2026).

## Pregunta de investigación

En sistemas de software migrados de arquitectura monolítica a microservicios, ¿qué resultados empíricos se han reportado y qué desafíos se documentan en contextos reales de migración?

- **RQ1.** Tipos de sistemas y contextos donde se reportan migraciones.
- **RQ2.** Atributos de calidad medidos y métricas usadas.
- **RQ3.** Resultados antes y después de migrar.
- **RQ4.** Desafíos y lecciones aprendidas.

## Resultado en cifras

| Etapa | n |
|---|---|
| Registros identificados (Scopus 401 + ScienceDirect 34) | 435 |
| Registros cribados tras filtros y duplicados | 365 |
| Textos completos buscados | 62 |
| Textos completos no recuperados | 41 |
| Textos completos evaluados | 21 |
| **Estudios incluidos** | **19** |

![Diagrama PRISMA](07-prisma/diagrama-prisma.png)

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `01-protocolo/` | Pregunta de investigación (PICo), objetivos y criterios de selección |
| `02-busqueda/` | Ecuaciones de búsqueda, bases de datos, tabla de estrategia y registros exportados |
| `03-seleccion/` | Matriz de cribado de títulos y resúmenes (365), matriz de texto completo (62), motivos de exclusión, duplicados y lista de textos no recuperados |
| `04-extraccion/` | Matriz de extracción y evaluación de calidad de los 19 estudios; notas de lectura de texto completo |
| `05-analisis/` | Síntesis de resultados y tablas en CSV |
| `06-manuscrito/` | Borrador inicial (`articulo-borrador.docx`) y artículo final en DOCX, PDF y Markdown |
| `07-prisma/` | Diagrama de flujo (PNG y Mermaid), conteos validados (`prisma-counts.json`) y checklist PRISMA 2020 |
| `08-referencias/` | `referencias.bib` y el informe de verificación de citas |
| `09-auditoria/` | Informe de auditoría PRISMA y observaciones abiertas |

## Herramientas

- **Claude** (Anthropic): agente director y asistente en todas las etapas. El uso de IA se declara en el artículo.
- **KalarisLabs/research-agent-skills:**
  - `systematic-review-prisma`: validación aritmética del diagrama PRISMA (`prisma_flow.py`) y tabla de estrategia de búsqueda.
  - `citation-verification`: verificación de las 35 referencias contra Crossref, OpenAlex y arXiv.
- **Bases de datos:** Scopus y ScienceDirect (acceso institucional UPT).
- **Recuperación de textos completos:** OpenAlex, Semantic Scholar y arXiv.

## Reproducir el diagrama y la verificación de citas

```bash
npx skills add KalarisLabs/research-agent-skills --agent claude-code
python <skills>/systematic-review-prisma/scripts/prisma_flow.py 07-prisma/prisma-counts.json
python <skills>/citation-verification/scripts/verify_citations.py 08-referencias/referencias.bib
```

## Limitaciones principales

- Solo se usaron dos bases de datos: la UPT no tiene Web of Science, y IEEE Xplore y ACM Digital Library bloquearon el acceso.
- No se recuperó el 66 % de los textos completos buscados.
- El cribado y la extracción fueron asistidos por IA, sin doble revisión humana independiente.

Más detalle en la sección 4.5 del artículo y en `09-auditoria/informe-revision.md`.
