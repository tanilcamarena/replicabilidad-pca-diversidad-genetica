# Replicabilidad aplicada del análisis de componentes principales (PCA) en la investigación científica

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar la replicabilidad computacional del análisis de componentes principales (PCA), tomando como referencia el artículo:

**Charlon, T. et al. (2017).** *Replication of the principal component analyses of the human genome diversity panel.*

El estudio original reproduce análisis de componentes principales realizados sobre datos de diversidad genética humana, utilizando poblaciones de Europa y Medio Oriente y Norte de África.

En este proyecto se desarrolla un análisis exploratorio en Python para aplicar PCA a un conjunto de datos genéticos y comparar los resultados obtenidos con los publicados en el artículo de referencia.

## 2. Objetivos

- Comprender y aplicar el método de análisis de componentes principales.
- Preparar y transformar datos genéticos para su análisis.
- Ejecutar PCA utilizando Python.
- Comparar los resultados obtenidos con los reportados en el artículo científico.
- Identificar diferencias metodológicas y limitaciones que afectan la replicabilidad.

## 3. Estructura del repositorio

El repositorio contiene los siguientes archivos y carpetas:

- `Charlon_2017_PCA_HGDP.pdf`: artículo científico de referencia.
- `data/`: conjunto de datos utilizado para el análisis.
- `Proyecto_DI104_Replicabilidad_PCA.ipynb`: notebook con el procedimiento y el código desarrollado en Python.
- `Proyecto_DI104_Replicabilidad_PCA.pdf`: documento final del proyecto.
- `resultados_PCA.png`: visualización de los resultados del análisis.
- `resultados_PCA.csv`: tabla con los resultados numéricos.
- `resultados_PCA.zip`: archivo comprimido de resultados.

## 4. Herramientas y tecnologías

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Git y GitHub

## 5. Procedimiento metodológico

El análisis se desarrolló mediante las siguientes etapas:

1. Carga y exploración del conjunto de datos genéticos.
2. Identificación de muestras e información de población y región.
3. Organización de los datos mediante la identificación de pares de filas correspondientes a cada muestra.
4. Construcción de una matriz de genotipos a partir de los alelos observados.
5. Identificación de SNP con dos alelos observados.
6. Imputación de valores faltantes mediante la media de cada SNP.
7. Estandarización de los datos.
8. Aplicación de PCA global y análisis separados para Europa y Middle East.
9. Generación de gráficas y tablas para documentar los resultados.

## 6. Resultados

El análisis produjo los siguientes resultados:

| Región | Número de muestras | PC1 (%) | PC2 (%) |
|---|---:|---:|---:|
| Global | 957 | 5.58 | 5.31 |
| Europa | 149 | 2.96 | 2.79 |
| Middle East | 158 | 3.01 | 2.47 |

Los resultados muestran que los dos primeros componentes principales explican diferentes proporciones de la variabilidad genética dependiendo del conjunto de muestras analizado.

Las visualizaciones se encuentran en el archivo `resultados_PCA.png` y los valores numéricos en `resultados_PCA.csv`.

## 7. Comparación con el artículo original

El artículo de Charlon et al. (2017) reporta los siguientes porcentajes de varianza explicada:

| Región | PC1 artículo (%) | PC2 artículo (%) |
|---|---:|---:|
| Europa | 2.1 | 1.6 |
| Middle East & North Africa | 3.1 | 2.2 |

En el análisis realizado se obtuvieron los siguientes porcentajes:

- Europa: PC1 = 2.96% y PC2 = 2.79%.
- Middle East: PC1 = 3.01% y PC2 = 2.47%.

Las diferencias pueden relacionarse con el conjunto de datos utilizado, el número de SNP disponibles, el procesamiento de los genotipos y los procedimientos de imputación y estandarización.

Por lo tanto, los resultados permiten realizar una comparación metodológica, pero no constituyen una reproducción numérica exacta del artículo original.

## 8. Limitaciones

El análisis presenta las siguientes limitaciones:

- El archivo utilizado contiene 2,810 SNP, mientras que el estudio original trabaja con un conjunto de datos genéticos considerablemente mayor.
- El análisis regional de Middle East no incorpora el conjunto completo de poblaciones de North Africa.
- La imputación de valores faltantes se realizó mediante la media de cada SNP, lo cual puede producir resultados diferentes a los del procedimiento original.
- El procesamiento y la selección de variables no reproducen íntegramente todos los filtros de calidad y procedimientos del artículo.
- El análisis se realizó utilizando Python y Scikit-learn, mientras que el trabajo original utiliza herramientas y procedimientos implementados en R.

Estas limitaciones deben considerarse al interpretar las diferencias entre ambos resultados.

## 9. Cómo ejecutar el proyecto

El análisis puede reproducirse utilizando Google Colab:

1. Descargar o clonar este repositorio.
2. Abrir el archivo `Proyecto_DI104_Replicabilidad_PCA.ipynb` en Google Colab.
3. Cargar el archivo de datos disponible en la carpeta `data/`.
4. Ejecutar las celdas del notebook en orden.
5. Consultar las tablas y gráficas generadas.

### Dependencias

Las principales bibliotecas utilizadas son:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler
from sklearn.impute import SimpleImputer
```

## 10. Conclusiones

El proyecto permitió aplicar el análisis de componentes principales a datos de diversidad genética y desarrollar un procedimiento computacional para explorar la estructura de los datos mediante la reducción de dimensionalidad.

La comparación con el artículo de Charlon et al. (2017) permitió identificar que la replicabilidad de un análisis científico depende no solamente de disponer del código, sino también de contar con los mismos datos, criterios de selección, transformaciones y procedimientos metodológicos.

Aunque los resultados obtenidos presentan diferencias respecto al artículo original, el ejercicio permitió identificar y documentar las principales fuentes de variación, así como comprender la importancia de la transparencia y la reproducibilidad en la investigación científica.

**El resultado de este trabajo constituye una replicabilidad computacional parcial y exploratoria, no una reproducción exacta del estudio original.**

## 11. Referencias

Charlon, T. et al. (2017). *Replication of the principal component analyses of the human genome diversity panel.*

Repositorio del estudio original:  
https://github.com/ThomasChln/reproducible-hgdp

## 12. Documentos finales

- [Consultar el PDF final del proyecto](Proyecto_DI104_Replicabilidad_PCA.pdf)
- [Consultar la publicación en Academia.edu](https://www.academia.edu/185293495/Reproducibilidad_computacional_del_an%C3%A1lisis_de_componentes_principales_aplicado_a_la_diversidad_gen%C3%A9tica_humana_Art%C3%ADculo_cient%C3%ADfico_de_referencia)
