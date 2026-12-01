# Informe de auditoría PRISMA 2020

Fecha: 01/12/2026. Alcance: artículo final (`06-manuscrito/articulo-final.docx`), matrices, diagrama PRISMA y referencias.

## 1. Lista de comprobación PRISMA 2020

Los 27 ítems (42 subítems) están mapeados en `07-prisma/checklist-prisma.xlsx`, con la sección del artículo donde se reporta cada uno.

- **Reportados:** 38 subítems.
- **Reportados de forma parcial:** 2 (13e y 20c). La heterogeneidad se explora solo de forma cualitativa porque no hubo metaanálisis.
- **No aplican:** 2 (13f y 20d), porque no hubo análisis de sensibilidad.

## 2. Consistencia de los números

El script `prisma_flow.py` de la skill `systematic-review-prisma` (KalarisLabs/research-agent-skills) validó la aritmética del diagrama a partir de `07-prisma/prisma-counts.json` y no encontró errores. Cada base de datos tiene registrados la consulta exacta, la fecha y el número de resultados.

| Paso | n | Comprobación |
|---|---|---|
| Identificados | 435 | 401 (Scopus) + 34 (ScienceDirect) |
| Eliminados antes del cribado | 70 | 52 por filtros de las bases + 18 duplicados |
| Cribados | 365 | 435 − 70 |
| Excluidos en el cribado | 303 | 156 + 66 + 34 + 32 + 15 |
| Buscados a texto completo | 62 | 365 − 303 |
| No recuperados | 41 | Lista en `03-seleccion/textos-no-recuperados.csv` |
| Evaluados a texto completo | 21 | 62 − 41 |
| Excluidos a texto completo | 2 | E2 (Habib et al., 2024; Krause et al., 2020) |
| Incluidos | 19 | 21 − 2 |

## 3. Verificación de referencias

La skill `citation-verification` revisó las 35 referencias contra Crossref, OpenAlex y arXiv. El informe está en `08-referencias/verificacion-citas.json`.

- **Verificadas:** 33.
- **Kitchenham y Charters (2007):** es un informe técnico (literatura gris, EBSE-2007-01) y no está indexado en esas bases. Se mantiene como referencia metodológica estándar.
- **da Silva et al. (2019):** Crossref registra al primer autor como "S. da Silva, Hugo". Se usó la forma que aparece en el propio artículo ("Hugo H. O. S. da Silva"); el DOI, el título y el año coinciden.

Correcciones hechas durante la verificación:

- **Lin et al. (2026):** el DOI del registro de Scopus (10.3233/ATDE0462) no existe. El correcto, confirmado en OpenAlex y Crossref, es 10.3233/ATDE260462.
- **Vacacela Betancourt et al. (2026):** el apellido completo del primer autor es "Vacacela Betancourt". El avance lo citaba solo como "Vacacela".
- **Mazzara et al. (2021):** la versión publicada en IEEE TSC tiene seis autores. Se leyó el preprint de arXiv, que tiene cuatro; se cita la versión publicada.

## 4. Correspondencia entre citas y referencias

Todas las citas del texto tienen una entrada en la lista de referencias, y todas las referencias se citan en el texto. La lista contiene los 19 estudios incluidos, los 2 excluidos a texto completo (ítem 16b) y 14 referencias de contexto y método.

## 5. Coherencia entre pregunta, métodos y resultados

- RQ1 se responde en 3.4, RQ2 en 3.5 (Tabla 3), RQ3 en 3.6 (Tabla 4) y RQ4 en 3.7 (Tabla 5). Las conclusiones retoman las cuatro preguntas.
- Las conclusiones no van más allá de la certeza declarada: baja para los resultados cuantitativos y moderada para los desafíos.
- Ninguna cifra del texto carece de fuente: cada número proviene de un estudio incluido (ver `04-extraccion/notas-lectura-texto-completo.md`) o del conteo de la matriz.

## 6. Observaciones abiertas, para que el equipo las resuelva

1. **Textos no recuperados (41 de 62).** Es la principal amenaza a la validez. Si el equipo consigue alguno de los PDF de `03-seleccion/textos-no-recuperados.csv` (por ejemplo, pidiéndolos a los autores en ResearchGate), se puede evaluar y añadir a la revisión. En ese caso hay que actualizar el conteo PRISMA y la síntesis.
2. **Revisión humana.** El cribado, la elegibilidad y la extracción los hizo un modelo de lenguaje y no hubo doble revisión humana independiente. Así se declara en el artículo. Si el equipo verifica una muestra (por ejemplo, la hoja *Muestra_calibracion* y 3 a 5 estudios de la matriz de extracción), puede añadirlo a la sección 2.4 con el porcentaje de acuerdo real. No debe afirmarse una verificación que no se haya hecho.
3. **Autoría.** Falta completar el nombre del cuarto integrante en la portada.
4. **Registros originales.** En `02-busqueda/registros-originales/` hay que copiar los CSV y RIS exportados originalmente de Scopus y ScienceDirect. Los que están ahora se regeneraron desde la matriz.
5. **Declaraciones.** Hay que confirmar que las de financiamiento y conflicto de intereses son correctas para el equipo.
