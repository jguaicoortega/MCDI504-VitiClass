\# VitiClass – Clasificación de vinos mediante Machine Learning



\## Información académica



\- Institución: Universidad Andrés Bello (UNAB).

\- Programa: Magíster en Ciencia de Datos e Inteligencia Artificial.

\- Asignatura: MCDI504 – Machine Learning I.

\- Actividad: Evaluación Sumativa 1.

\- Fase 1: Definición del problema y enfoque de aprendizaje.



\## Descripción del proyecto



VitiClass es un proyecto académico orientado a la clasificación de vinos a partir de sus características fisicoquímicas mediante técnicas de aprendizaje automático supervisado.



En esta primera fase se desarrolla la caracterización del conjunto de datos, la evaluación de su calidad, el análisis estadístico exploratorio y la transformación de las variables, considerando la metodología KDD.



\## Conjunto de datos



Se utiliza el dataset Wine, disponible en Scikit-learn.



\- Observaciones: 178.

\- Variables predictoras: 13.

\- Variable objetivo: target.

\- Número de clases: 3.

\- Tipo de aprendizaje: supervisado.

\- Tipo de problema: clasificación multiclase.



Fuente oficial:

https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load\_wine.html



\## Metodología



\- Selección y caracterización de los datos.

\- Verificación de valores faltantes y duplicados.

\- Análisis de la distribución de clases.

\- Estadística descriptiva.

\- Diagramas de caja.

\- Identificación de valores atípicos mediante IQR.

\- Correlaciones de Pearson.

\- Normalización mediante MinMaxScaler.

\- Análisis de significancia estadística.

\- Corrección de Bonferroni.

\- Exportación y documentación de resultados.



\## Principales resultados



| Indicador | Resultado |

|---|---:|

| Observaciones | 178 |

| Variables predictoras | 13 |

| Valores faltantes | 0 |

| Registros duplicados | 0 |

| Valores atípicos | 21 |

| Observaciones con valores atípicos | 17 |

| Pares de variables evaluados | 78 |

| Correlaciones significativas | 61 |

| Correlaciones significativas con Bonferroni | 45 |

| Variables normalizadas | 13 |



Se conservaron todas las observaciones y variables predictoras originales. En esta fase no se realizó el entrenamiento de modelos.



\## Estructura del repositorio



\- `data/`: conjunto de datos original en formato CSV.

\- `docs/`: documentación e informe académico.

\- `figures/`: visualizaciones generadas durante el análisis.

\- `notebooks/`: notebook de la Fase 1.

\- `outputs/`: resultados estadísticos exportados.

\- `requirements.txt`: dependencias del proyecto.

\- `README.md`: descripción y documentación general.



\## Entorno de ejecución



El proyecto fue desarrollado utilizando Python 3.13.0 y JupyterLab.



Las versiones de las librerías utilizadas se encuentran registradas en el archivo requirements.txt.



\## Instrucciones de ejecución



1\. Descargar o clonar el repositorio.

2\. Crear un entorno virtual de Python.

3\. Instalar las dependencias mediante:



&#x20;  `python -m pip install -r requirements.txt`



4\. Instalar JupyterLab:



&#x20;  `python -m pip install jupyterlab`



5\. Iniciar JupyterLab desde la carpeta principal del proyecto:



&#x20;  `jupyter lab`



6\. Abrir `notebooks/F1\\\\\\\_Definicion.ipynb`.

7\. Ejecutar todas las celdas de forma secuencial.



Los resultados y las visualizaciones se exportarán automáticamente a las carpetas correspondientes.



\## Estado del proyecto



Fase 1: análisis exploratorio y definición del enfoque de aprendizaje.



El entrenamiento y la evaluación de modelos se abordarán en las siguientes fases de la asignatura.



\## Propósito



Proyecto desarrollado con fines académicos en el contexto del Magíster en Ciencia de Datos e Inteligencia Artificial de la Universidad Andrés Bello.

