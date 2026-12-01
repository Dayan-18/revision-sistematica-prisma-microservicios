# Resultados empíricos y desafíos de la migración de arquitecturas monolíticas a microservicios: una revisión sistemática con PRISMA 2020

Cristhian Mamani Cori, Iker Sierra Ruiz, Usher Halanocca Rojas, [Nombre del cuarto integrante]  

Escuela Profesional de Ingeniería de Sistemas, Universidad Privada de Tacna, Tacna, Perú  


## Resumen

**Antecedentes.** Muchas organizaciones migran sistemas monolíticos a microservicios para mejorar la mantenibilidad y la escalabilidad, pero la evidencia sobre lo que ocurre al migrar sistemas reales está dispersa en estudios de naturaleza muy distinta.

**Objetivo.** Sintetizar la evidencia empírica sobre los resultados y los desafíos de la migración de arquitecturas monolíticas a microservicios.

**Métodos.** Revisión sistemática reportada según PRISMA 2020. Se buscó en Scopus (27/11/2026) y ScienceDirect (28/11/2026) documentos publicados entre 2014 y 2026 en inglés o español. Se incluyeron estudios primarios con evidencia de la migración de un sistema real o de la experiencia de profesionales que migraron. La calidad se evaluó con cinco criterios adaptados de Dybå y Dingsøyr (2008). Dada la heterogeneidad de diseños y métricas, la síntesis fue narrativa y temática, sin metaanálisis.

**Resultados.** De 435 registros identificados se cribaron 365 y se buscaron 62 textos completos, de los cuales 41 no pudieron recuperarse. Se incluyeron 19 estudios: 10 de la industria, 8 del ámbito académico y 1 del sector público; 11 obtuvieron calidad alta. Diez estudios midieron resultados de forma cuantitativa. Cuatro de los seis estudios que midieron rendimiento reportaron mejoras frente al monolito bajo carga y uno, estabilidad en una prueba de concepto; en cambio, un caso con medición detallada encontró latencias entre 201 % y 6.977 % mayores por la comunicación remota. También se reportaron menos deuda técnica (de 267 a 48 días de esfuerzo estimado), menor acoplamiento a costa de más código duplicado y despliegues más rápidos. Los desafíos más frecuentes fueron el esfuerzo y la duplicación de código, la descomposición del sistema y la gestión de los datos.

**Conclusiones.** Los beneficios de migrar no son automáticos: dependen de la carga, del uso de escalado horizontal y de cómo se resuelvan los datos y la comunicación entre servicios. La certeza de la evidencia es baja, porque predominan estudios de caso únicos con métricas heterogéneas y dos tercios de los textos completos no se pudieron recuperar.

**Registro y financiamiento.** Protocolo no registrado. Sin financiamiento.

**Palabras clave:** microservicios; arquitectura monolítica; migración de software; sistemas legados; revisión sistemática; PRISMA 2020.


## Abstract

**Background.** Many organizations migrate monolithic systems to microservices to improve maintainability and scalability, yet evidence on what happens when real systems are migrated is scattered across heterogeneous studies. **Objective.** To synthesize empirical evidence on the outcomes and challenges of migrating monolithic architectures to microservices. **Methods.** Systematic review reported according to PRISMA 2020. Scopus (27 Nov 2026) and ScienceDirect (28 Nov 2026) were searched for documents published in 2014–2026 in English or Spanish. Primary studies reporting the migration of a real system, or the experience of practitioners who migrated, were included. Quality was appraised with five criteria adapted from Dybå and Dingsøyr (2008), and results were synthesized narratively. **Results.** Of 435 records, 365 were screened and 62 full texts were sought; 41 could not be retrieved. Nineteen studies were included (10 industrial, 8 academic, 1 public sector); 11 were of high quality. Four of the six studies that measured performance reported gains over the monolith under load and one reported stability in a proof of concept, whereas one detailed case found latencies 201%–6,977% higher due to remote communication. Studies also reported lower technical debt, lower coupling at the cost of more duplicated code, and faster deployments. The most frequent challenges were effort and code duplication, system decomposition, and data management. **Conclusions.** Benefits are not automatic: they depend on load, horizontal scaling, and how data and inter-service communication are handled. Certainty is low because single case studies with heterogeneous metrics predominate and two thirds of the full texts could not be retrieved.

**Keywords:** microservices; monolithic architecture; software migration; legacy systems; systematic review; PRISMA 2020.


## 1. Introducción

La arquitectura de microservicios organiza una aplicación como un conjunto de servicios pequeños que se ejecutan en procesos propios, se despliegan de forma independiente y se comunican mediante mecanismos ligeros (Dragoni et al., 2017). Con frecuencia las organizaciones no adoptan este estilo desde cero, sino migrando sistemas monolíticos que ya están en producción. En estudios con profesionales, los motivos más citados para migrar son la mantenibilidad, la escalabilidad y la posibilidad de desplegar partes del sistema por separado (Fritzsch et al., 2019; Nogueira et al., 2024).

Migrar es costoso y arriesgado. Implica reestructurar el código, los datos y, a menudo, los equipos, y sus resultados no están garantizados. Auer et al. (2021) encontraron que muchos profesionales no midieron su sistema antes de migrar y solo descubrieron después qué información les faltaba. Por eso la decisión de migrar debería apoyarse en evidencia sobre lo que ocurre en sistemas reales y no solo en la popularidad del estilo.

Existen varias revisiones secundarias sobre el tema. Unas se centran en la descomposición del monolito y la identificación de microservicios (Abgaz et al., 2023; Oumoussa y Saidi, 2024). Otras catalogan técnicas, estrategias, desafíos y antipatrones de migración (Hassan et al., 2024; Muraca y Pollo-Cattaneo, 2023; Ponce et al., 2019; Saloran y Albarda, 2025; Vacacela Betancourt et al., 2026; Velepucha y Flores, 2021), y otra revisa la migración de sistemas legados a la nube desde la perspectiva arquitectónica (Hasan et al., 2023). En conjunto sintetizan propuestas y desafíos descritos en la literatura. Entre las revisiones identificadas en este trabajo no se encontró ninguna centrada en los resultados medidos u observados después de migrar sistemas reales.

Esta revisión busca cubrir ese vacío. Su objetivo es sintetizar la evidencia empírica sobre los resultados y los desafíos de la migración de arquitecturas monolíticas a microservicios, siguiendo PRISMA 2020 (Page et al., 2021). Se plantean cuatro preguntas de investigación:

- **RQ1.** ¿En qué tipos de sistemas y contextos (dominio, industria, sector público o academia) se reportan migraciones de monolitos a microservicios?
- **RQ2.** ¿Qué atributos de calidad se midieron y con qué métricas?
- **RQ3.** ¿Qué resultados empíricos se reportan al comparar el sistema antes y después de la migración?
- **RQ4.** ¿Qué desafíos y lecciones aprendidas documentan los estudios?


## 2. Métodos


### 2.1 Diseño y protocolo

Se realizó una revisión sistemática de la literatura siguiendo la guía de reporte PRISMA 2020 (Page et al., 2021) y las recomendaciones para ingeniería de software de Kitchenham y Charters (2007). El protocolo (pregunta, criterios, fuentes y procedimiento) se definió antes de la búsqueda definitiva, pero no se registró en un repositorio público. Está disponible en el repositorio del proyecto junto con las enmiendas descritas en la sección de declaraciones. La pregunta se formuló con el marco PICo: sistemas de software monolíticos o legados (P), su migración a microservicios (I) en contextos reales (Co), y los resultados y desafíos reportados.


### 2.2 Criterios de elegibilidad

**Tabla 1. Criterios de inclusión y exclusión**

| Criterio | Inclusión | Exclusión (código) |
|---|---|---|
| Tipo de documento | Artículo de revista o ponencia de congreso | Libros, tesis, literatura gris |
| Periodo e idioma | 2014–2026; inglés o español | Fuera de rango u otro idioma |
| Tema | Migración, refactorización o descomposición de un sistema monolítico o legado hacia microservicios | Microservicios sin migración (E1); otro dominio (E6) |
| Evidencia | Migración de un sistema real, o experiencia de profesionales que migraron, con resultados o desafíos documentados | Sin evidencia empírica (E2); método evaluado solo con aplicaciones de referencia (E3) |
| Tipo de estudio | Estudio primario | Revisión o estudio secundario (E4) |
| Acceso | Texto completo disponible | Texto completo no recuperado (E5) |

Durante el cribado se adoptaron dos reglas operativas. Primero, las comparaciones controladas entre una versión monolítica y otra de microservicios construidas para el experimento, sin migrar un sistema en uso, se excluyeron con el código E1; la regla afectó a ocho registros. Segundo, los algoritmos de descomposición evaluados solo con aplicaciones de código abierto de referencia se excluyeron con el código E3, porque no informan sobre una migración real y ya están cubiertos por revisiones previas.


### 2.3 Fuentes de información y estrategia de búsqueda

La biblioteca de la universidad no ofrece Web of Science, y durante la búsqueda IEEE Xplore (error 418) y ACM Digital Library bloquearon el acceso desde la red de los autores. Por ello se usaron Scopus (consulta del 27/11/2026) y ScienceDirect (consulta del 28/11/2026). En Scopus se ejecutó la siguiente ecuación, tal como se ingresó:

```text
TITLE-ABS-KEY ( ( monolith* OR legacy system* ) AND ( microservice* OR micro-service* ) AND ( migrat* OR decompos* OR refactor* OR re-architect* OR moderniz* ) AND ( empirical OR "case study" OR evaluat* OR performance OR maintainab* OR "lessons learned" OR challenge* ) ) AND PUBYEAR > 2013 AND PUBYEAR < 2027
```

La ecuación devolvió 401 documentos. Después se aplicaron, en este orden, los filtros de tipo de documento (artículo y ponencia), idioma (inglés y español) y área temática (Computer Science y Engineering), que dejaron 352 registros. En ScienceDirect se buscó en título, resumen y palabras clave:

```text
("monolith" OR "monolithic" OR "legacy system") AND ("microservice" OR "microservices") AND ("migration" OR "decomposition" OR "refactoring" OR "modernization")
```

Con el periodo 2014–2026 se obtuvieron 34 registros, y 31 tras limitar a artículos de investigación. El bloque de términos de evidencia empírica no se incluyó porque ScienceDirect limita el número de operadores por campo; ese filtro se aplicó en el cribado.


### 2.4 Proceso de selección y uso de inteligencia artificial

Los registros se exportaron en CSV (Scopus) y RIS (ScienceDirect) y se consolidaron en una matriz de selección. Los duplicados se eliminaron por DOI y título normalizado. El cribado de títulos y resúmenes fue asistido por un modelo de lenguaje (Claude, Anthropic), que propuso para cada registro una decisión (incluir, dudoso o excluir) y un motivo. El modelo leyó primero una versión condensada de cada resumen y después releyó con el resumen completo los 100 candidatos y una muestra aleatoria de 20 registros. En esa muestra, la coincidencia entre ambas lecturas fue de 85 % (17 de 20) en tres categorías y de 95 % (19 de 20) en la decisión de pasar o no a texto completo. Estas cifras miden la consistencia del propio modelo, no un acuerdo entre revisores. Una auditoría preliminar adicional, hecha con otra herramienta, se adjudicó contra los resúmenes y no cambió el flujo. Los registros marcados como incluir o dudoso pasaron a texto completo. No hubo doble revisión humana independiente, lo que se declara como limitación.


### 2.5 Recuperación de textos completos y elegibilidad

El 01/12/2026 se buscaron los 62 textos completos por DOI y por título en OpenAlex, Semantic Scholar, arXiv, los repositorios institucionales enlazados y las versiones de acceso abierto de los editores. Cuando la versión del editor no estaba disponible se usó el manuscrito aceptado o el preprint del mismo trabajo (10 de los 19 estudios incluidos). Los informes que no se pudieron obtener se registraron como no recuperados. La lectura de texto completo fue asistida por el mismo tipo de modelo, con un motivo principal de exclusión por informe. Todas las decisiones y sus justificaciones están en la matriz de selección de texto completo.


### 2.6 Extracción de datos

Se usó un formulario fijo con estos campos: referencia y año; contexto (industria, sector público o academia); dominio y tipo de sistema; diseño del estudio; estado y estrategia de la migración; tecnologías; atributos de calidad estudiados; métricas; resultados antes y después; desafíos y lecciones; y limitaciones. Cada valor se tomó del texto completo; cuando el estudio no informaba un dato, se registró como no descrito. No se contactó a los autores de los estudios.


### 2.7 Evaluación de la calidad

Como los estudios incluidos son sobre todo estudios de caso y encuestas, no se aplicaron instrumentos de riesgo de sesgo diseñados para ensayos clínicos. Se usaron cinco criterios adaptados de la lista de Dybå y Dingsøyr (2008) para estudios empíricos de ingeniería de software: C1, objetivos claros; C2, sistema y contexto descritos; C3, método de recolección adecuado; C4, resultados respaldados por datos; y C5, amenazas a la validez discutidas. Cada criterio se puntuó con 1 (sí), 0,5 (parcial) o 0 (no). La calidad se clasificó como alta (4 a 5), media (2,5 a 3,5) o baja (0 a 2). La evaluación no se usó para excluir estudios, sino para ponderar la interpretación.


### 2.8 Síntesis y certeza de la evidencia

La heterogeneidad de diseños, sistemas y métricas impidió un metaanálisis. Los estudios se agruparon por pregunta de investigación y se sintetizaron de forma narrativa y temática, con tablas. Los resultados cuantitativos se reportan como en el estudio original; cuando el estudio daba valores antes y después, se calculó el cambio porcentual y se indica que el cálculo es propio. Los desafíos se codificaron en categorías temáticas a partir de lo que cada estudio reportó. El sesgo por resultados no disponibles se valoró comparando los informes recuperados con los no recuperados. La certeza de cada resultado se juzgó de forma estructurada, con criterios inspirados en GRADE: diseño, calidad, consistencia, carácter directo y precisión.


## 3. Resultados


### 3.1 Selección de estudios

Se identificaron 435 registros: 401 en Scopus y 34 en ScienceDirect (Figura 1). Los filtros de las bases eliminaron 52 y se descartaron 18 duplicados, todos de ScienceDirect ya presentes en Scopus. Se cribaron 365 registros únicos y se excluyeron 303. El motivo más frecuente fue proponer un método evaluado solo con aplicaciones de referencia (E3, 156 registros; 51,5 % de los excluidos), seguido de no tratar una migración (E1, 66), estar fuera de alcance (E6, 34), ser estudios secundarios (E4, 32) y no aportar evidencia empírica (E2, 15).

![Figura 1. Diagrama de flujo PRISMA 2020 del proceso de selección.](../07-prisma/diagrama-prisma.png)

**Figura 1. Diagrama de flujo PRISMA 2020 del proceso de selección.**

Pasaron a texto completo 62 informes. No se recuperaron 41 (66,1 %): 23 de IEEE, 6 de ACM, 3 de Springer, 2 de Wiley, 1 de Elsevier y 6 de otras editoriales. De ellos, 33 eran ponencias, 20 se publicaron entre 2024 y 2026, y 24 habían sido clasificados como incluir en el cribado. Se evaluaron 21 textos completos y se excluyeron 2 con el código E2. Habib et al. (2024) desarrollaron criterios de preparación para migrar con expertos y los aplicaron a una migración aún no ejecutada. Krause et al. (2020) propusieron una descomposición de un sistema industrial que todavía no se había migrado. Se incluyeron 19 estudios.


### 3.2 Características de los estudios incluidos

Los 19 estudios se publicaron entre 2016 y 2026; nueve de ellos, entre 2024 y 2026. Diez son ponencias de congreso y nueve, artículos de revista. Quince son estudios de un solo sistema y cuatro recogen la experiencia de varios profesionales o sistemas mediante encuestas o entrevistas (Tabla 2).

**Tabla 2. Características de los estudios incluidos (n = 19)**

| Estudio | Contexto | Dominio y sistema | Diseño | Estado de la migración | Calidad (0–5) |
|---|---|---|---|---|---|
| Auer et al. (2021) | Industria | Varios (encuesta). Sistemas de 52 profesionales con experiencia en microservicios | Encuesta por entrevistas (n = 52) y teoría fundamentada | Migraciones realizadas (autoinforme) | Alta (5) |
| Lin et al. (2026) | Academia/investigación | Ciencia ambiental. Modelo científico de dispersión de contaminantes por bioturbación (pequeño) | Caso único con experimento de carga antes/después | Completa (prueba de concepto) | Alta (4,5) |
| Yu et al. (2026) | Industria | Salud (historia clínica electrónica). HCE de hospitales terciarios; .NET 4.0 y Oracle (>20 TB) | Caso único: evaluación estratégica de 3 meses, entrevistas y prueba de concepto | Parcial (prueba de concepto y hoja de ruta) | Alta (4,5) |
| Eldenk y Çetin (2025) | Industria | Salud (clínicas y HCE). Plataforma web de Carbon Health | Caso único con análisis de 107 informes de incidentes (2020–2025) | En curso (la mayoría de funciones sigue en el monolito) | Alta (5) |
| Bernsteiner et al. (2025) | Academia/investigación | Comercio electrónico. Tienda web (componentes seleccionados) | Caso único con prueba de carga antes/después | Parcial (prototipo) | Media (3,5) |
| Seiger y Malburg (2025) | Academia/investigación | Manufactura (Industria 4.0). Sistema de control de una fábrica inteligente de aprendizaje (3.778 LoC) | Caso único con análisis de código antes/después | Completa | Alta (4,5) |
| Seo et al. (2024) | Industria | No especificado (sistema empresarial). Sistema de aplicación on-premise | Caso único con métricas de operación | Completa | Media (2,5) |
| Nogueira et al. (2024) | Industria | Varios (encuesta). Sistemas de 53 profesionales (77,4 % de Brasil) | Encuesta de métodos mixtos (n = 53) | Migraciones realizadas (autoinforme) | Alta (5) |
| Aggarwal y Singh (2024) | Academia/investigación | No especificado. Proyectos en tiempo real (10 aplicaciones) | Experimento antes/después | Completa (proyectos de prueba) | Baja (1,5) |
| Faustino et al. (2024) | Academia/investigación | Humanidades digitales. LdoD Archive en producción (25.862 LoC Java) | Caso único con medición de esfuerzo y rendimiento por etapa | Completa | Alta (5) |
| Fritzsch et al. (2023) | Industria | Sistemas ciberfísicos (manufactura, salud, movilidad, energía). 7 sistemas de Siemens AG | Estudio de caso con entrevistas (9 profesionales; se excluye la revisión rápida) | En curso o realizadas | Alta (5) |
| Huang et al. (2023) | Academia/investigación | IoT (intercomunicador residencial). Intercomunicador inteligente embebido | Caso único con prueba de estrés antes/después | Completa | Alta (4) |
| da Silva et al. (2022) | Sector público | Administración tributaria. Sistema tributario de una secretaría de hacienda estatal (Brasil) | Caso único con métricas antes/después | Completa para el sistema principal | Alta (4,5) |
| Mazzara et al. (2021) | Industria | Banca. FX Core de Danske Bank (sistema crítico de divisas) | Caso único descriptivo (entrevistas e inspección de código) | Completa | Media (3,0) |
| Stranner et al. (2020) | Industria | Automotriz (ERP). ERP de gran tamaño de la industria automotriz | Caso único con entrevistas a expertos | En curso | Media (3,0) |
| Fritzsch et al. (2019) | Industria | Varios (14 sistemas). 14 sistemas de 10 empresas en Alemania | Estudio cualitativo multicaso con 16 entrevistas | 3 de 14 terminadas | Alta (5) |
| da Silva et al. (2019) | Academia/investigación | Comercio electrónico / marketing. ePromo (cupones, PHP) y eShop (tienda, PHP/MySQL) | Estudio piloto y caso (informe de experiencia) | Completa (dos sistemas) | Baja (2,0) |
| Zirkelbach et al. (2018) | Academia/investigación | Herramientas de software (visualización). ExplorViz, software de investigación de código abierto (Java/GWT) | Informe de experiencia | En curso | Baja (2,0) |
| Balalaie et al. (2016) | Industria | Plataformas móviles (MBaaS). Backtory, servicio móvil on-premise | Informe de experiencia | En curso | Media (3,0) |

*Nota.* Calidad según los cinco criterios de la sección 2.7. HCE: historia clínica electrónica.


### 3.3 Calidad de los estudios

Once estudios obtuvieron calidad alta, cinco media y tres baja. La debilidad más común fue no discutir las amenazas a la validez: siete estudios no lo hicieron y cuatro lo hicieron solo en parte. Los estudios de calidad baja (Aggarwal y Singh, 2024; da Silva et al., 2019; Zirkelbach et al., 2018) describen poco el sistema o el método y no aportan mediciones sistemáticas. Entre los cinco de calidad media hay tres estudios sin métricas cuantitativas (Balalaie et al., 2016; Mazzara et al., 2021; Stranner et al., 2020). El detalle por criterio está en la matriz de extracción.


### 3.4 Sistemas y contextos de migración (RQ1)

Diez estudios provienen de la industria, ocho del ámbito académico o de investigación y uno del sector público. Los dominios son variados: salud (Eldenk y Çetin, 2025; Yu et al., 2026), banca (Mazzara et al., 2021), administración tributaria (da Silva et al., 2022), manufactura y sistemas ciberfísicos (Fritzsch et al., 2023; Seiger y Malburg, 2025), automotriz (Stranner et al., 2020), comercio electrónico (Bernsteiner et al., 2025; da Silva et al., 2019), plataformas móviles (Balalaie et al., 2016), IoT (Huang et al., 2023), ciencia ambiental (Lin et al., 2026), humanidades digitales (Faustino et al., 2024) y herramientas de software de investigación (Zirkelbach et al., 2018). Dos estudios no especifican el dominio y tres encuestas cubren varios.

El tamaño de los sistemas va desde un sistema de control de una fábrica de aprendizaje con 3.778 líneas de código (Seiger y Malburg, 2025) hasta una historia clínica electrónica con más de 20 TB de datos (Yu et al., 2026) o un ERP automotriz con un repositorio único muy grande (Stranner et al., 2020). De los 15 estudios de un solo sistema, nueve describen una migración terminada, dos una migración parcial o una prueba de concepto y cuatro una migración en curso. Nueve siguieron una estrategia incremental o por fases, cuatro reimplementaron o refactorizaron todo el sistema, uno migró solo algunos componentes y uno no describe la estrategia. En los estudios con varios sistemas, la reescritura predominó entre las 14 migraciones analizadas por Fritzsch et al. (2019), mientras que el 50,9 % de los encuestados por Nogueira et al. (2024) migró de forma gradual. Solo 3 de esas 14 migraciones estaban terminadas.


### 3.5 Atributos de calidad y métricas (RQ2)

Diez estudios midieron resultados de forma cuantitativa. Cuatro recogieron percepciones de profesionales y cinco describieron resultados solo de forma cualitativa (Tabla 3). El atributo más medido fue el rendimiento, en seis estudios. Le siguieron el uso de recursos y el costo, la estabilidad y la fiabilidad, y la mantenibilidad mediante métricas de código, esta última en solo dos estudios. Ningún par de estudios usó la misma métrica en condiciones comparables: cambian la carga, la infraestructura, el número de réplicas y la funcionalidad medida. Esto confirma desde otra perspectiva lo que observaron Auer et al. (2021): rara vez se mide el sistema de forma sistemática antes y después de migrar.

**Tabla 3. Atributos medidos cuantitativamente y estudios que los miden**

| Atributo | Métricas usadas | Estudios |
|---|---|---|
| Rendimiento (tiempo de respuesta, latencia, throughput) | Tiempo de respuesta, latencia por funcionalidad, throughput | Lin et al., 2026; Yu et al., 2026; Bernsteiner et al., 2025; Aggarwal y Singh, 2024; Faustino et al., 2024; Huang et al., 2023 |
| Uso de recursos y costo | Uso de CPU, utilización, gasto operativo, costo de la deuda técnica | Lin et al., 2026; Bernsteiner et al., 2025; Seo et al., 2024; da Silva et al., 2022 |
| Estabilidad y fiabilidad (tasa de éxito, incidentes, integridad) | Tasa de éxito de transacciones, nº y severidad de incidentes, integridad transaccional | Yu et al., 2026; Eldenk y Çetin, 2025; Huang et al., 2023 |
| Mantenibilidad y estructura del código (acoplamiento, deuda técnica, LoC) | Dependencia media entre componentes (ACD), LoC, duplicación, esfuerzo de deuda técnica | Seiger y Malburg, 2025; da Silva et al., 2022 |
| Esfuerzo de migración (entidades y métodos modificados) | % de entidades del dominio y de métodos modificados | Faustino et al., 2024 |
| Entrega y despliegue (tiempo de build/deploy, lead time) | Tiempo de construcción y despliegue, lead time | Aggarwal y Singh, 2024; Seo et al., 2024 |
| Capacidad de servicio (usuarios y solicitudes atendidas) | Usuarios y solicitudes atendidas | da Silva et al., 2022 |

*Nota.* Estudios sin medición cuantitativa: percepciones (Auer et al., 2021; Fritzsch et al., 2019, 2023; Nogueira et al., 2024) y descripciones cualitativas (Balalaie et al., 2016; da Silva et al., 2019; Mazzara et al., 2021; Stranner et al., 2020; Zirkelbach et al., 2018).


### 3.6 Resultados antes y después de migrar (RQ3)

La Tabla 4 resume los resultados cuantitativos. Se agrupan a continuación por atributo.

**Tabla 4. Resultados cuantitativos reportados por los estudios incluidos**

| Estudio | Comparación | Resultado reportado |
|---|---|---|
| Lin et al. (2026) | Monolito vs. microservicios, local y nube | Microservicios mejores con carga media y alta, y más aún con autoescalado; monolito algo mejor con carga baja |
| Yu et al. (2026) | Prueba de concepto de la nueva arquitectura | 100 % de integridad en 1.012 casos de prueba clínicos; throughput estable con alta concurrencia |
| Eldenk y Çetin (2025) | Incidentes 2020–2025 durante la descomposición | 107 incidentes (65 de severidad alta); pico de casi todas las categorías en 2022, el año de mayor descomposición |
| Bernsteiner et al. (2025) | Monolito vs. componentes migrados | Mejor tiempo de respuesta y menor saturación de CPU; monolito al 100 % de CPU |
| Seiger y Malburg (2025) | Código antes vs. después | ACD de 3,71 a 1,55 (−58 %*); código total +44 %; duplicación +20 % |
| Seo et al. (2024) | Antes vs. después de CI/CD y optimización | Lead time −20 %; utilización de 70 % a 90 % con optimización por IA |
| Aggarwal y Singh (2024) | 10 monolitos vs. 10 microservicios | Construcción y despliegue: ~7 s vs. ~260 s; latencia estable hasta 3.000 solicitudes/s |
| Faustino et al. (2024) | Monolito, monolito modular y microservicios | Latencia 201 %–6.977 % mayor en microservicios; >50 % de entidades y 83 %–100 % de métodos modificados |
| Huang et al. (2023) | Prueba de estrés, 50–200 activaciones | 100 % de éxito en microservicios vs. 42 %–10,5 % en el monolito; Istio +7 % de tiempo de respuesta |
| da Silva et al. (2022) | Deuda técnica y uso, antes vs. después | Esfuerzo de deuda de 267 a 48 días (−82 %*); +116 % usuarios y +496 % solicitudes |

*Nota.* * Cambio porcentual calculado por los autores de esta revisión a partir de los valores del estudio.

**Rendimiento.** Cuatro de los seis estudios que midieron rendimiento compararon con el monolito y reportaron resultados favorables a los microservicios bajo carga. Bernsteiner et al. (2025) observaron mejor tiempo de respuesta y menor saturación de CPU. Aggarwal y Singh (2024) encontraron que la latencia de los microservicios se mantuvo estable hasta 3.000 solicitudes por segundo, mientras la del monolito empeoró. Huang et al. (2023) obtuvieron 100 % de éxito frente a 10,5 %–42 % del monolito, que atendía un usuario a la vez. Yu et al. (2026), sin comparar con el monolito, reportaron throughput estable con alta concurrencia en su prueba de concepto. Los matices son importantes. En Lin et al. (2026) el monolito fue algo mejor con carga baja y la ventaja de los microservicios creció al activar el autoescalado. En Huang et al. (2023) la malla de servicios añadió 7 % de tiempo de respuesta. Faustino et al. (2024), el estudio con la medición más detallada por funcionalidad, encontraron latencias entre 201 % y 6.977 % mayores tras migrar. La causa fue la comunicación remota entre servicios de un modelo de dominio muy conectado: la serialización y deserialización llegó a representar el 82 % de la latencia de una funcionalidad.

**Fiabilidad y estabilidad.** Huang et al. (2023) reportaron mayor estabilidad, y Seiger y Malburg (2025), mejor tolerancia a fallos y recuperabilidad: un error en una estación de producción ya no obliga a reiniciar todo el sistema. Yu et al. (2026) mantuvieron la integridad transaccional en la prueba de concepto. En cambio, Eldenk y Çetin (2025), con 107 incidentes en cinco años, mostraron que casi todas las categorías de incidentes tuvieron su pico en 2022, el año de mayor actividad de descomposición. Tras iniciarla bajaron los incidentes de base de datos y subieron los de refactorización y de sobre-recuperación de datos.

**Mantenibilidad.** Los dos estudios con métricas de código reportaron mejoras estructurales. Seiger y Malburg (2025) redujeron la dependencia media entre componentes de 3,71 a 1,55, pero el código total creció 44 % y el duplicado 20 %, porque cada servicio replicó una clase base. da Silva et al. (2022) redujeron el esfuerzo estimado de deuda técnica de 267 a 48 días, con 58 % menos correcciones pendientes. Stranner et al. (2020), Mazzara et al. (2021) y Zirkelbach et al. (2018) reportaron mejoras de mantenibilidad percibidas, sin medirlas.

**Entrega y despliegue.** Aggarwal y Singh (2024) midieron unos 7 s para construir y desplegar 10 microservicios en contenedores, frente a unos 260 s para 10 aplicaciones monolíticas. Seo et al. (2024) reportaron 20 % menos de lead time tras adoptar CI/CD durante la migración. Stranner et al. (2020) describieron ciclos de desarrollo más rápidos en los servicios nuevos, frente a compilaciones de 45 a 60 minutos en el monolito.

**Costo, recursos y capacidad.** Lin et al. (2026) y Bernsteiner et al. (2025) observaron un uso más eficiente de los recursos al escalar solo los servicios necesarios. Seo et al. (2024) advirtieron que la arquitectura de microservicios puede elevar el costo con uso continuo de recursos; la optimización posterior con IA redujo los gastos operativos. da Silva et al. (2022) reportaron que el sistema migrado atendió 116 % más usuarios y 496 % más solicitudes.

**Esfuerzo de migración.** Solo Faustino et al. (2024) cuantificaron el esfuerzo: se modificó más de la mitad de las entidades del dominio y entre el 83 % y el 100 % de los métodos, buena parte ya en el paso intermedio a monolito modular. Yu et al. (2026) concluyeron que una migración de una sola vez era impracticable por las dependencias entre los objetos de la base de datos.


### 3.7 Desafíos y lecciones aprendidas (RQ4)

Los desafíos reportados se agruparon en ocho categorías (Tabla 5). Las más frecuentes fueron el esfuerzo y la duplicación de código (7 estudios), la descomposición del sistema (6) y la gestión de los datos (6).

**Tabla 5. Categorías de desafíos y estudios que las reportan**

| Categoría | Nº | Estudios |
|---|---|---|
| Esfuerzo, costo y duplicación de código | 7 | Bernsteiner et al., 2025; Faustino et al., 2024; Seiger y Malburg, 2025; Stranner et al., 2020; da Silva et al., 2019; Nogueira et al., 2024; Seo et al., 2024 |
| Descomposición: encontrar el corte de servicios y desenredar dependencias | 6 | Fritzsch et al., 2019; Fritzsch et al., 2023; da Silva et al., 2019; Stranner et al., 2020; Lin et al., 2026; Faustino et al., 2024 |
| Datos: lógica en la BD, BD compartida, consistencia y migración de datos | 6 | Yu et al., 2026; Eldenk y Çetin, 2025; Nogueira et al., 2024; Faustino et al., 2024; Stranner et al., 2020; da Silva et al., 2022 |
| Habilidades, experiencia y contratación | 4 | Fritzsch et al., 2019; Balalaie et al., 2016; Lin et al., 2026; Stranner et al., 2020 |
| Organización, equipos y cultura | 4 | Fritzsch et al., 2019; Fritzsch et al., 2023; da Silva et al., 2022; Auer et al., 2021 |
| Operación: pruebas, monitorización, despliegue y contratos entre servicios | 4 | Nogueira et al., 2024; Balalaie et al., 2016; Mazzara et al., 2021; Eldenk y Çetin, 2025 |
| Sobrecarga de rendimiento por comunicación remota | 3 | Faustino et al., 2024; Huang et al., 2023; Lin et al., 2026 |
| Falta de medición antes de migrar | 1 | Auer et al., 2021 |

**Esfuerzo, costo y duplicación.** La migración exigió más trabajo del previsto y generó código replicado entre servicios (Faustino et al., 2024; Seiger y Malburg, 2025). Además, mientras dura la migración, hay que mantener dos implementaciones en paralelo (Stranner et al., 2020). El 30 % de los encuestados por Nogueira et al. (2024) lidió con código duplicado.

**Descomposición.** Encontrar el corte correcto de los servicios fue uno de los dos desafíos técnicos más citados por Fritzsch et al. (2019), con ocho casos, junto con la falta de experiencia. En los sistemas ciberfísicos de Siemens, el desafío más mencionado fue reducir el acoplamiento y las dependencias ocultas antes de descomponer (Fritzsch et al., 2023). En los casos individuales se repiten la dificultad de identificar funcionalidades dispersas (da Silva et al., 2019), de comprender un sistema grande para trazar fronteras (Stranner et al., 2020) y de elegir la granularidad (Lin et al., 2026).

**Datos.** La lógica de negocio embebida en la base de datos fue el principal cuello de botella en Yu et al. (2026). Migrar a bases no relacionales tomó unos dos meses para la tabla mayor y produjo fallos por consistencia eventual en un código escrito con supuestos de consistencia fuerte (Eldenk y Çetin, 2025). Las cadenas de eventos aumentaron las inconsistencias en Faustino et al. (2024). Entre los encuestados por Nogueira et al. (2024), el 42 % usó consistencia eventual controlada por la aplicación y el 30 % transacciones atómicas, y la gestión de la base de datos siguió siendo un problema abierto.

**Personas y organización.** La falta de experiencia y la dificultad para contratar desarrolladores capacitados aparecen en la industria (Balalaie et al., 2016; Fritzsch et al., 2019) y en la ciencia, donde los investigadores tuvieron que aprender un estilo nuevo (Lin et al., 2026). En sistemas grandes, coordinar muchos equipos y cambiar la mentalidad pesó tanto como los problemas técnicos (Fritzsch et al., 2019). Seis de los nueve profesionales entrevistados en Siemens reportaron una reorganización de equipos durante la migración (Fritzsch et al., 2023).

**Operación.** Probar y monitorizar un sistema distribuido es más complejo (Nogueira et al., 2024). Balalaie et al. (2016) señalaron que desplegar el entorno de desarrollo se volvió difícil y que un pequeño cambio en el contrato de un servicio podía romper el sistema. En Eldenk y Çetin (2025) aparecieron incidentes por cambios incompatibles entre servicios y en los pipelines de despliegue.

Cinco lecciones se repiten en varios estudios:

- **Modularizar antes de distribuir.** Modularizar el monolito resolvió problemas que la descomposición no resolvía (Eldenk y Çetin, 2025) y concentró buena parte del esfuerzo (Faustino et al., 2024).
- **Migrar por pasos.** Las fachadas sobre contextos delimitados (Stranner et al., 2020) y las fases con prueba de concepto temprana (Yu et al., 2026) permitieron migrar sin interrumpir la operación.
- **Medir antes de migrar.** Sin una línea base no se puede saber si la migración logró lo esperado (Auer et al., 2021).
- **Establecer estándares comunes.** Contratos, plantillas y procesos compartidos evitaron el caos entre servicios (Balalaie et al., 2016; da Silva et al., 2022).
- **Planificar los datos desde el inicio.** La consistencia y la migración de datos fueron fuentes recurrentes de fallos (Eldenk y Çetin, 2025; Yu et al., 2026).


### 3.8 Certeza de la evidencia y sesgo de reporte

La certeza es baja para los resultados de rendimiento: los estudios son de un solo sistema, con configuraciones no comparables y resultados en direcciones opuestas según la carga y el diseño. Es baja o muy baja para mantenibilidad, entrega y costo, que se basan en uno o dos estudios con métricas. Es moderada para los desafíos, porque se repiten en encuestas, entrevistas y casos de distintos países y dominios. Existe riesgo de sesgo de reporte: los informes de experiencia tienden a publicar migraciones exitosas, y los 41 informes no recuperados, en su mayoría ponencias recientes de IEEE, podrían contener resultados distintos.


## 4. Discusión


### 4.1 Hallazgos principales

La evidencia muestra que migrar a microservicios puede mejorar la estabilidad bajo carga, la escalabilidad y la velocidad de despliegue, pero que estos beneficios no son automáticos. Dependen de que exista carga suficiente y escalado horizontal (Lin et al., 2026; Huang et al., 2023). Si las interacciones entre servicios son finas y el modelo de dominio está muy conectado, el costo de la comunicación remota puede multiplicar la latencia (Faustino et al., 2024). La mejora estructural del código convive con más código total y más duplicación (Seiger y Malburg, 2025). El periodo de transición también tiene un costo de fiabilidad: los incidentes alcanzaron su pico cuando la descomposición fue más intensa (Eldenk y Çetin, 2025).

El segundo hallazgo es la escasez de mediciones. Solo diez de los 19 estudios midieron algo, cada uno con su propia métrica, y solo dos midieron la mantenibilidad, que es el motivo de migración más citado por los profesionales (Fritzsch et al., 2019; Nogueira et al., 2024). En la práctica, la decisión de migrar se toma con poca información cuantitativa, como ya habían señalado Auer et al. (2021).


### 4.2 Comparación con revisiones previas

Las revisiones previas se concentran en técnicas de descomposición (Abgaz et al., 2023; Oumoussa y Saidi, 2024) o en catálogos de estrategias y desafíos tomados de la literatura (Hassan et al., 2024; Ponce et al., 2019; Velepucha y Flores, 2021). Esta revisión confirma, con evidencia de migraciones reales, que la descomposición sigue siendo un desafío central. Añade que la gestión de los datos y el esfuerzo, con la duplicación que conlleva, aparecen con la misma frecuencia. El propio cribado muestra un desbalance en la investigación: 156 de los 303 registros excluidos (51,5 %) proponían métodos de descomposición evaluados solo con aplicaciones de referencia, frente a 19 estudios que reportan migraciones reales con texto completo disponible.


### 4.3 Implicaciones para la práctica

- Medir el sistema antes de migrar (rendimiento, incidentes, esfuerzo de cambio, costo) para tener una línea base.
- Considerar el monolito modular como paso previo o como alternativa, y migrar por fases con fachadas o pruebas de concepto.
- Diseñar interacciones de grano grueso entre servicios y evaluar el costo de la comunicación antes de dividir un modelo de dominio muy conectado.
- Planificar la estrategia de datos y de consistencia desde el inicio.
- Invertir en capacitación, estándares compartidos (contratos, plantillas) y organización de equipos, no solo en tecnología.


### 4.4 Implicaciones para la investigación

Hacen falta estudios con mediciones antes y después sobre sistemas reales, con métricas estandarizadas y comparables, y seguimientos a largo plazo como el de Eldenk y Çetin (2025). El costo total de propiedad y el efecto en la productividad de los equipos casi no se han medido. También sería útil un estándar mínimo de reporte para casos de migración: tamaño del sistema, estrategia, infraestructura, carga y métricas.


### 4.5 Limitaciones

**Limitaciones de la evidencia.** Predominan los estudios de un solo sistema y los autoinformes; varios casos son pequeños o académicos; cuatro migraciones seguían en curso, y la mayoría no discute las amenazas a la validez.

**Limitaciones del proceso.** Primero, solo se usaron dos bases de datos: no se pudo consultar Web of Science, IEEE Xplore ni ACM Digital Library, donde se publican muchas ponencias de ingeniería de software. Segundo, y es la limitación más importante, no se recuperó el 66,1 % de los textos completos buscados (41 de 62), sobre todo ponencias recientes de IEEE y ACM sin versión de acceso abierto. Por ello la muestra sobrerrepresenta estudios con acceso abierto o preprint, y las conclusiones podrían cambiar al incorporarlos. Tercero, el cribado inicial se basó en títulos y resúmenes, que en ingeniería de software no siempre bastan para juzgar la relevancia de un estudio (Brereton et al., 2007). Cuarto, el cribado, la lectura de texto completo y la extracción fueron asistidos por un modelo de lenguaje, sin doble revisión humana independiente; la consistencia medida es la del propio modelo. Quinto, en 10 estudios se leyó el manuscrito aceptado o el preprint, que puede diferir de la versión publicada. Sexto, se excluyeron la literatura gris y los idiomas distintos del inglés y el español. Séptimo, la regla de excluir comparaciones controladas restringe el alcance a migraciones de sistemas reales. Por último, en la ecuación de Scopus algunos términos compuestos se ingresaron sin comillas, y el DOI de un estudio registrado en Scopus era incorrecto (Lin et al., 2026); se usó el DOI correcto.


## 5. Conclusiones

Esta revisión sintetizó 19 estudios empíricos sobre la migración de sistemas monolíticos a microservicios. Las migraciones se reportan en dominios muy variados: salud, banca, administración pública, manufactura, comercio electrónico y software científico. Diez estudios provienen de la industria, ocho de la academia y uno del sector público (RQ1). Solo diez estudios midieron resultados, sobre todo de rendimiento, con métricas que no permiten comparar entre estudios (RQ2). Los resultados son favorables en estabilidad bajo carga, escalabilidad, despliegue y deuda técnica, pero no son automáticos: la comunicación remota puede empeorar mucho la latencia, el código crece y se duplica, y el periodo de transición concentra incidentes (RQ3). Los desafíos más frecuentes son el esfuerzo y la duplicación, la descomposición y la gestión de los datos, seguidos de la falta de experiencia, la organización de los equipos y la operación del sistema distribuido. Las lecciones comunes son modularizar primero, migrar por pasos y medir antes de migrar (RQ4). La certeza de la evidencia es baja para los resultados cuantitativos y moderada para los desafíos. Una actualización que incorpore los textos no recuperados y las bases no consultadas permitiría confirmar estas conclusiones.


## Declaraciones

**Registro y protocolo.** La revisión no se registró. El protocolo, las ecuaciones de búsqueda, las matrices de selección y de extracción, y la lista de verificación PRISMA 2020 están disponibles en el repositorio del proyecto. Enmiendas al protocolo: (1) la regla de excluir comparaciones controladas se adoptó durante el cribado; (2) por falta de acceso, las bases se redujeron a Scopus y ScienceDirect; (3) se admitieron manuscritos aceptados y preprints cuando la versión del editor no estaba disponible.

**Financiamiento.** Este trabajo no recibió financiamiento.

**Conflicto de intereses.** Los autores declaran no tener conflictos de interés.

**Uso de inteligencia artificial.** Se usó un modelo de lenguaje (Claude, Anthropic) para asistir en el cribado de títulos y resúmenes, la recuperación de textos completos, la evaluación de elegibilidad, la extracción de datos, la verificación de referencias y la redacción del manuscrito. Se emplearon además habilidades del repositorio KalarisLabs/research-agent-skills (systematic-review-prisma y citation-verification). Todas las decisiones y los datos extraídos están trazados en los materiales suplementarios para su verificación, y los autores asumen la responsabilidad del contenido.

**Disponibilidad de datos.** Los registros de búsqueda, las matrices de selección y extracción, la evaluación de calidad y el diagrama PRISMA se publican como material suplementario en el repositorio del proyecto.


## Referencias

Abgaz, Y., McCarren, A., Elger, P., Solan, D., Lapuz, N., Bivol, M., Jackson, G., Yilmaz, M., Buckley, J., y Clarke, P. (2023). Decomposition of monolith applications into microservices architectures: A systematic review. *IEEE Transactions on Software Engineering, 49*(8), 4213–4242. https://doi.org/10.1109/TSE.2023.3287297

Aggarwal, A., y Singh, V. (2024). Migration aspects from monolith to distributed systems using software code build and deployment time and latency perspective. *TELKOMNIKA (Telecommunication Computing Electronics and Control), 22*(4), 854. https://doi.org/10.12928/TELKOMNIKA.v22i4.25655

Auer, F., Lenarduzzi, V., Felderer, M., y Taibi, D. (2021). From monolithic systems to microservices: An assessment framework. *Information and Software Technology, 137*, 106600. https://doi.org/10.1016/j.infsof.2021.106600

Balalaie, A., Heydarnoori, A., y Jamshidi, P. (2016). Migrating to Cloud-Native architectures Using Microservices: An experience report. En *Communications in Computer and Information Science* (pp. 201–215). Springer International Publishing. https://doi.org/10.1007/978-3-319-33313-7_15

Bernsteiner, R., Blasisker, M., Kohlegger, M., Ploder, C., y Schlögl, S. (2025). Performance comparison between a monolithic and a microservice application. En *Twelfth Workshop on Software Quality Analysis, Monitoring, Improvement, and Applications (SQAMIA 2025)* (CEUR Workshop Proceedings, Vol. 4077). https://ceur-ws.org/Vol-4077/paper2.pdf

Brereton, P., Kitchenham, B. A., Budgen, D., Turner, M., y Khalil, M. (2007). Lessons from applying the systematic literature review process within the software engineering domain. *Journal of Systems and Software, 80*(4), 571–583. https://doi.org/10.1016/j.jss.2006.07.009

Dragoni, N., Giallorenzo, S., Lafuente, A. L., Mazzara, M., Montesi, F., Mustafin, R., y Safina, L. (2017). Microservices: Yesterday, today, and tomorrow. En *Present and Ulterior Software Engineering* (pp. 195–216). Springer International Publishing. https://doi.org/10.1007/978-3-319-67425-4_12

Dybå, T., y Dingsøyr, T. (2008). Empirical studies of agile software development: A systematic review. *Information and Software Technology, 50*(9–10), 833–859. https://doi.org/10.1016/j.infsof.2008.01.006

Eldenk, D., y Çetin, H. A. (2025). Incidents during microservice decomposition: A case study. En *Proceedings of the 29th International Conference on Evaluation and Assessment in Software Engineering* (pp. 805–808). ACM. https://doi.org/10.1145/3756681.3757005

Faustino, D., Gonçalves, N., Portela, M., y Rito Silva, A. (2024). Stepwise migration of a monolith to a microservice architecture: Performance and migration effort evaluation. *Performance Evaluation, 164*, 102411. https://doi.org/10.1016/j.peva.2024.102411

Fritzsch, J., Bogner, J., Wagner, S., y Zimmermann, A. (2019). Microservices migration in industry: Intentions, strategies, and challenges. En *2019 IEEE International Conference on Software Maintenance and Evolution (ICSME)* (pp. 481–490). IEEE. https://doi.org/10.1109/ICSME.2019.00081

Fritzsch, J., Bogner, J., Haug, M., Franco da Silva, A. C., Rubner, C., Saft, M., Sauer, H., y Wagner, S. (2023). Adopting microservices and DevOps in the cyber‐physical systems domain: A rapid review and case study. *Software: Practice and Experience, 53*(3), 790–810. https://doi.org/10.1002/spe.3169

Habib, P. I., Murdha, A. S., Agus, H., y Suhardi. (2024). Architecture migration from monolithic to microservices: Developing readiness criteria. *IEEE Access, 12*, 194630–194645. https://doi.org/10.1109/ACCESS.2024.3504848

Hasan, M. H., Osman, M. H., Admodisastro, N. I., y Muhammad, M. S. (2023). Legacy systems to cloud migration: A review from the architectural perspective. *Journal of Systems and Software, 202*, 111702. https://doi.org/10.1016/j.jss.2023.111702

Hassan, H., Abdel-Fattah, M. A., y Mohamed, W. (2024). Migrating from monolithic to microservice architectures: A systematic literature review. *International Journal of Advanced Computer Science and Applications, 15*(10). https://doi.org/10.14569/IJACSA.2024.0151013

Huang, H.-Y., Fanjiang, Y.-Y., Hung, C.-H., Tsai, H.-Y., y Lin, B.-H. (2023). Evaluation of a smart intercom microservice system based on the cloud of things. *Electronics, 12*(11), 2406. https://doi.org/10.3390/electronics12112406

Kitchenham, B., y Charters, S. (2007). *Guidelines for performing systematic literature reviews in software engineering* (Informe técnico EBSE-2007-01). Keele University y Durham University.

Krause, A., Zirkelbach, C., Hasselbring, W., Lenga, S., y Kroger, D. (2020). Microservice decomposition via static and dynamic analysis of the monolith. En *2020 IEEE International Conference on Software Architecture Companion (ICSA-C)* (pp. 9–16). IEEE. https://doi.org/10.1109/ICSA-C50368.2020.00011

Lin, Q., Harrison, S., Samreen, F., Elhabbash, A., y Blair, G. S. (2026). Microservices architecture in environmental modelling: Potential and feasibility. En *Advances in Transdisciplinary Engineering*. IOS Press. https://doi.org/10.3233/ATDE260462

Mazzara, M., Dragoni, N., Bucchiarone, A., Giaretta, A., Larsen, S. T., y Dustdar, S. (2021). Microservices: Migration of a mission critical system. *IEEE Transactions on Services Computing, 14*(5), 1464–1477. https://doi.org/10.1109/TSC.2018.2889087

Muraca, F., y Pollo-Cattaneo, M. F. (2023). Migration from monolithic applications to microservices: A systematic literature mapping on approaches, challenges, and anti-patterns. En *Workshops at the 6th International Conference on Applied Informatics 2023* (CEUR Workshop Proceedings, Vol. 3520, pp. 185–201). https://ceur-ws.org/Vol-3520/

Nogueira, V. L., Felizardo, F. S., Amaral, A. M. M. M., Assunção, W. K. G., y Colanzi, T. E. (2024). Insights on microservice architecture through the eyes of industry practitioners. En *2024 IEEE International Conference on Software Maintenance and Evolution (ICSME)* (pp. 765–777). IEEE. https://doi.org/10.1109/ICSME58944.2024.00080

Oumoussa, I., y Saidi, R. (2024). Evolution of microservices identification in monolith decomposition: A systematic review. *IEEE Access, 12*, 23389–23405. https://doi.org/10.1109/ACCESS.2024.3365079

Page, M. J., McKenzie, J. E., Bossuyt, P. M., Boutron, I., Hoffmann, T. C., Mulrow, C. D., Shamseer, L., Tetzlaff, J. M., Akl, E. A., Brennan, S. E., Chou, R., Glanville, J., Grimshaw, J. M., Hróbjartsson, A., Lalu, M. M., Li, T., Loder, E. W., Mayo-Wilson, E., McDonald, S., ... Moher, D. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ*, n71. https://doi.org/10.1136/bmj.n71

Ponce, F., Marquez, G., y Astudillo, H. (2019). Migrating from monolithic architecture to microservices: A rapid review. En *2019 38th International Conference of the Chilean Computer Science Society (SCCC)* (pp. 1–7). IEEE. https://doi.org/10.1109/SCCC49216.2019.8966423

Saloran, B. M., y Albarda. (2025). Challenges and mitigation strategies in migrating from monolithic systems to microservices: A systematic literature review. En *2025 15th International Conference on Information & Communication Technology and System (ICTS)* (pp. 1–6). IEEE. https://doi.org/10.1109/ICTS67612.2025.11369715

Seiger, R., y Malburg, L. (2025). Revision of a Smart factory software architecture from Monolith to Microservices. En *Lecture Notes in Business Information Processing* (pp. 203–220). Springer Nature Switzerland. https://doi.org/10.1007/978-3-031-79059-1_13

Seo, C., Yoo, D., y Lee, Y. (2024). Empowering sustainable industrial and service systems through AI-enhanced cloud resource optimization. *Sustainability, 16*(12), 5095. https://doi.org/10.3390/su16125095

da Silva, H. H. O. S., Carneiro, G. de F., y Monteiro, M. P. (2019). Towards a roadmap for the migration of legacy software systems to a microservice based architecture. En *Proceedings of the 9th International Conference on Cloud Computing and Services Science* (pp. 37–47). SCITEPRESS - Science and Technology Publications. https://doi.org/10.5220/0007618400370047

da Silva, C. E., Justino, Y. de L., y Adachi, E. (2022). SPReaD: Service-oriented process for reengineering and DevOps. *Service Oriented Computing and Applications, 16*(1), 1–16. https://doi.org/10.1007/s11761-021-00329-x

Stranner, H., Strobl, S., Bernhart, M., y Grechenig, T. (2020). Microservice decompositon: A case study of a large industrial software migration in the automotive industry. En *Proceedings of the 15th International Conference on Evaluation of Novel Approaches to Software Engineering* (pp. 498–505). SCITEPRESS - Science and Technology Publications. https://doi.org/10.5220/0009564604980505

Vacacela Betancourt, J., Once Campoverde, M., Ortega Molina, J., Erazo Garzón, L., y Cedillo Orellana, P. (2026). Migration strategies from monolithic applications to Cloud-Native applications: A systematic review. *Revista Politécnica, 57*(1), 123–138. https://doi.org/10.33333/rp.vol57n1.10

Velepucha, V., y Flores, P. (2021). Monoliths to microservices - migration problems and challenges: A SMS. En *2021 Second International Conference on Information Systems and Software Technologies (ICI2ST)* (pp. 135–142). IEEE. https://doi.org/10.1109/ICI2ST51859.2021.00027

Yu, H., Lee, K., Lee, S., y Kim, Y. (2026). Transferable migration framework derived from a large-scale tertiary hospital EHR system. *Healthcare Informatics Research, 32*(2), 145–155. https://doi.org/10.4258/hir.2026.32.2.145

Zirkelbach, C., Krause, A., y Hasselbring, W. (2018). On the modernization of ExplorViz towards a microservice architecture. En *SE 2018 Workshop Proceedings* (CEUR Workshop Proceedings, Vol. 2066, pp. 39–42). https://ceur-ws.org/Vol-2066/emls2018paper01.pdf
