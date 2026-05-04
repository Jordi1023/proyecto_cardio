# **Pipeline de Análisis — Heart Disease Dataset**

Análisis exploratorio del dataset cardiovascular de la UCI.

El pipeline carga, limpia y analiza 303 registros clínicos

para explorar patrones asociados a enfermedades cardíacas.



# **Autor**

Jordi Tapahuasco

Instituto de Analítica y Negocios — Lima, Perú

Curso 1: Git \& GitHub para Data Science



# **Instalación**



pip install ucimlrepo pandas matplotlib seaborn



# **Ejecución**



Abrir y ejecutar el notebook main.ipynb en orden.

Los datos se descargan automáticamente en la primera celda.



# **Estructura del proyecto**



&#x20;   data/           Datos generados por el notebook (ignorados por Git)

&#x20;   outputs/        Figuras y resúmenes generados (ignorados por Git)

&#x20;   main.ipynb      Notebook principal del pipeline

&#x20;   README.md       Descripción del proyecto

&#x20;   .gitignore      Archivos excluidos del control de versiones

# **Historial de la Fase 1**



b3b9a56 (HEAD -> main) feat: analisis exploratorio con tres visualizaciones

38304dc feat: limpieza de valores invalidos y duplicados

8c64426 feat: inspeccion inicial del dataset

5564744 feat: cargar dataset cardiovascular desde UCI

7dcaf5d chore: agregar notebook principal del pipeline

1705986 chore: inicializar estructura del proyecto



## Resultado clave

El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.



\## Decisiones del historial



En la Fase 2 se usó `git reset HEAD~1` para deshacer un commit
cuyo mensaje no era descriptivo ("cambios"). Los archivos
modificados se conservaron y se volvieron a commitear con
un mensaje que explica claramente qué cambió y por qué.

Esta práctica es útil antes de hacer push al remoto, cuando
aún es posible reescribir el historial local sin afectar
a otros colaboradores.

- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto

* 8361e00 (HEAD -> main) merge: integrar visualizaciones y estadisticas en main
*   3a533cc Merge branch 'feature/estadisticas'
|\
| * d0f7c50 (feature/estadisticas) docs: registrar cambio en README rama estadisticas
* | fdda426 (feature/visualizaciones) docs: registrar cambio en README rama visualizaciones
|/
* c18d473 docs: documentar correccion de historial en README
* b166179 docs: agregar resultado clave del EDA en README
* d10fd7c docs: registrar historial de fase 1 en README
* b3b9a56 feat: analisis exploratorio con tres visualizaciones
* 38304dc feat: limpieza de valores invalidos y duplicados
* 8c64426 feat: inspeccion inicial del dataset
* 5564744 feat: cargar dataset cardiovascular desde UCI
* 7dcaf5d chore: agregar notebook principal del pipeline
* 1705986 chore: inicializar estructura del proyecto
