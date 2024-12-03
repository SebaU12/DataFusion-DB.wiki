# Análisis del Histograma de Distancias Euclidianas

## Descripción del Histograma

El histograma presentado en la figura muestra la distribución de 5000 distancias Euclidianas calculadas de manera aleatoria entre pares de imágenes en el espacio de características. La mayoría de las distancias se encuentran concentradas en un rango cercano a 1.0, con una distribución que parece aproximarse a una forma normal, ligeramente sesgada hacia la derecha.

![Histograma de distancias Euclidianas](https://raw.githubusercontent.com/SebaU12/DataFusion-DB/main/fotos/histograma_distancias.png)

## Interpretación

El análisis del histograma revela que:

- El rango de distancias varía entre aproximadamente 0.4 y 1.4.
- Existe un pico pronunciado en el intervalo de 1.0 a 1.1, lo que indica que este es el rango de distancias más frecuente.
- La dispersión de los datos es moderada, ya que hay una disminución gradual en la frecuencia de distancias a medida que nos alejamos del rango central.

## Selección del Mejor Radio

Para determinar el mejor radio que optimiza la búsqueda por rango, se eligió un valor que cubre el 90% de las distancias acumuladas. Este análisis sugiere que el mejor radio es *r = 1.15*, ya que incluye la mayoría de las distancias mientras minimiza la inclusión de elementos menos relevantes.
