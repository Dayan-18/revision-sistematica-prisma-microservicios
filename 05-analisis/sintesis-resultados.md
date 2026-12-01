# Síntesis de resultados

Síntesis narrativa y temática de los 19 estudios incluidos, organizada por pregunta de investigación. Es la misma sección de Resultados del artículo; las tablas también están en `tablas/` en formato CSV.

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


