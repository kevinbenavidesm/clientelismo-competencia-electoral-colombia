# clientelismo-competencia-electoral-colombia
Análisis comparativo de la competencia electoral y la redistribución del voto al Senado en Bogotá entre 2018 y 2026, mediante Python, análisis de datos y visualización política.
# Clientelismo y Competencia Política en las Elecciones al Senado de Colombia (2018–2026): Análisis del caso de Bogotá

**Investigación aplicada | Ciencia Política | Universidad de Antioquia**

## Descripción del proyecto

Esta investigación analiza las transformaciones de la competencia política en las elecciones al Senado de Colombia durante los años 2018 y 2026, tomando como caso de estudio la ciudad de Bogotá.

El propósito es examinar si los cambios en la distribución del voto representan una transformación efectiva de las fuerzas políticas o si, por el contrario, reflejan procesos de reorganización partidaria y continuidad de estructuras de poder.

Desde una perspectiva de Ciencia Política, el estudio aborda la relación entre competencia electoral, concentración del voto, institucionalización partidaria y posibles dinámicas clientelistas.

Para ello, se emplean herramientas de análisis de datos en Python que permiten procesar, organizar, comparar y visualizar información electoral.

## Pregunta de investigación

¿Hasta qué punto el clientelismo influye en las elecciones al Senado en Bogotá y limita la competencia política efectiva entre partidos?

## Objetivo

Analizar las transformaciones de la competencia política y la distribución del voto en Bogotá entre las elecciones al Senado de 2018 y 2026, identificando patrones de continuidad, concentración y reorganización de las fuerzas partidarias.

## Fuentes de información

La investigación utiliza información electoral oficial correspondiente a dos periodos:

- **Elecciones al Senado de 2018:** información electoral en formato CSV.
- **Elecciones al Senado de 2026:** información electoral en formato Parquet.

El análisis se concentra en Bogotá y utiliza variables relacionadas con los partidos políticos, candidatos y resultados de votación.

## Metodología y procesamiento de datos

El desarrollo del proyecto comprende las siguientes etapas:

1. Carga y exploración inicial de las bases de datos electorales.
2. Identificación de la estructura, dimensiones y tipos de variables.
3. Filtrado de registros correspondientes a Bogotá.
4. Limpieza y normalización de nombres de partidos y actores políticos.
5. Agrupación de resultados electorales por partido político.
6. Cálculo de porcentajes de participación en el total de votos analizados.
7. Comparación de la distribución electoral entre 2018 y 2026.
8. Clasificación de partidos en bloques ideológicos.
9. Interpretación de los cambios en la estructura de competencia política.

Un aspecto metodológico central fue la necesidad de homologar los datos de ambos periodos a nivel de partido político, debido a las diferencias en la presentación de los resultados electorales y en la organización de las listas.

## Análisis exploratorio y visualización de datos

Se desarrollaron visualizaciones interactivas utilizando Plotly Express para facilitar la interpretación de los patrones electorales y comparar los cambios en la distribución del voto.

Entre los gráficos elaborados se encuentran:

- **Gráficos de barras horizontales:** identificación de los partidos y actores políticos con mayor concentración de votos en Bogotá durante 2018 y 2026.
- **Gráficos comparativos de porcentajes:** representación de la distribución relativa del voto entre los dos periodos.
- **Gráficos de variación electoral:** identificación de los partidos que experimentaron mayores incrementos o disminuciones en su proporción de votos.
- **Gráfico de áreas apiladas:** comparación de la redistribución del voto entre bloques ideológicos de derecha, centro-izquierda e izquierda.
- **Visualizaciones de concentración electoral:** exploración de la presencia de actores políticos dominantes y de los cambios en la configuración partidaria.

Estas representaciones permiten observar las transformaciones de la competencia electoral y comunicar visualmente los principales hallazgos de la investigación.

## Clasificación ideológica

Para el análisis comparativo se construyó una clasificación de partidos y coaliciones en tres grandes bloques:

- **Derecha:** Centro Democrático y otras organizaciones identificadas en esta categoría.
- **Centro-izquierda:** Partido Alianza Verde.
- **Izquierda:** Coalición Lista de la Decencia en 2018 y Pacto Histórico en 2026.

Esta clasificación permite examinar los cambios en la distribución del voto más allá de las denominaciones individuales de los partidos y observar la reorganización de las fuerzas políticas.

## Resultados y hallazgos principales

El análisis comparativo permite identificar transformaciones en la manera en que se organiza y presenta la competencia electoral en Bogotá.

Entre los principales hallazgos se destacan:

- En 2018 se observa una mayor visibilidad de liderazgos individuales asociados a las listas abiertas.
- En 2026 los resultados aparecen organizados de manera más directa alrededor de partidos y coaliciones.
- El Centro Democrático mantiene relevancia como referente de la derecha.
- El Pacto Histórico emerge como una estructura de articulación electoral de sectores de izquierda.
- La Alianza Verde pierde visibilidad como etiqueta partidaria dentro de la comparación realizada.
- La distribución del voto evidencia procesos de reorganización de las fuerzas políticas y cambios en la configuración de los bloques ideológicos.

## Interpretación desde la Ciencia Política

Los resultados permiten reflexionar sobre la continuidad y transformación de las estructuras de competencia política en Colombia.

La reorganización del voto no necesariamente implica una transformación de las preferencias ideológicas del electorado. También puede reflejar cambios en las coaliciones, las etiquetas partidarias y las estrategias de articulación política.

Desde los enfoques teóricos del clientelismo y la competencia democrática, particularmente los aportes de Susan Stokes y Kitschelt y Wilkinson, se examina cómo las redes de intermediación política y las estructuras partidarias pueden influir en la organización de la competencia electoral.

Es importante señalar que la concentración o redistribución del voto no demuestra por sí sola la existencia de prácticas clientelares específicas. Los resultados permiten identificar patrones compatibles con determinadas interpretaciones teóricas, pero no establecer causalidad directa.

## Herramientas y tecnologías

- Python.
- Pandas.
- Plotly Express.
- PyArrow.
- Jupyter Notebook.
- Análisis exploratorio de datos (EDA).
- Limpieza y transformación de datos.
- Agrupación y comparación de información electoral.
- Visualización interactiva de datos.
- Análisis político comparado.

## Estructura del repositorio

- `Analitica_Notebook.ipynb`: notebook principal con el procesamiento de información electoral, análisis comparativo, clasificación ideológica y visualizaciones.

## Referencias bibliográficas

Stokes, S. C. (2005). Perverse accountability: A formal model of machine politics with evidence from Argentina. *American Political Science Review, 99*(3), 315–325.

Kitschelt, H., & Wilkinson, S. I. (2007). *Patrons, clients, and policies: Patterns of democratic accountability and political competition*. Cambridge University Press.

## Autor

**Kevin Santiago Benavides Molina**

Estudiante de Ciencia Política  
Facultad de Derecho y Ciencias Políticas  
Universidad de Antioquia

**Curso:** Analítica de Datos y Machine Learning en Ciencias Políticas  
**Periodo académico:** 2026-1

---

*Proyecto académico de análisis electoral y competencia política mediante herramientas computacionales y métodos de análisis de datos.*
