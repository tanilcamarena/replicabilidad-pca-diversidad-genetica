# Replicabilidad del PCA en diversidad genética humana

## Descripción del proyecto

Este proyecto tiene como objetivo reproducir computacionalmente el análisis de componentes principales (PCA) presentado en el artículo científico de Charlon et al. (2017), titulado *Replication of the principal component analyses of the human genome diversity panel*.

Se implementa un flujo de análisis independiente en Python para procesar los datos genéticos, aplicar PCA, analizar la varianza explicada y generar resultados que permitan evaluar la replicabilidad del estudio original.

## Artículo científico de referencia

Charlon, J., et al. (2017). *Replication of the principal component analyses of the human genome diversity panel*.

El artículo original se encuentra disponible en este repositorio como:

`Charlon_2017_PCA_HGDP.pdf`

## Estructura del repositorio

- `data/`: Dataset original utilizado en el análisis.
- `PROYECTO_DI104_Replicabilidad_PCA.ipynb`: Notebook de Python con el procesamiento de datos y la implementación del PCA.
- `resultados_PCA.zip`: Archivo comprimido con los resultados generados.
- `Charlon_2017_PCA_HGDP.pdf`: Artículo científico original.
- `README.md`: Documentación del proyecto y guía de reproducción.

## Herramientas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Metodología

El flujo de análisis incluye:

1. Carga del dataset original de diversidad genética humana.
2. Limpieza y preparación de los datos.
3. Tratamiento de valores faltantes.
4. Codificación de las variables genéticas.
5. Estandarización de los datos.
6. Aplicación del análisis de componentes principales (PCA).
7. Análisis de la varianza explicada y acumulada.
8. Generación de resultados para su comparación con el artículo original.

## Reproducibilidad

El análisis se encuentra implementado en un notebook de Python. Para reproducirlo, se debe descargar el notebook y el dataset original, ejecutar las celdas en orden y verificar los resultados generados.

El objetivo es permitir que otros investigadores puedan ejecutar el mismo procedimiento y evaluar la consistencia de los resultados obtenidos.

## Proyecto académico

Doctorado en Investigación e Inteligencia Artificial  
Asignatura: Programación Avanzada para Ciencia de Datos (DI104)
