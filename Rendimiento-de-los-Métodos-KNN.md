# Análisis de Rendimiento de los Métodos KNN

En esta sección, se presentan los resultados de los tiempos de búsqueda obtenidos para los tres métodos de KNN implementados: **KNN Secuencial**, **KNN R-tree**, y **KNN High-D**. El análisis se basa en los datos recogidos al incrementar la cantidad de imágenes insertadas y se ilustra mediante gráficos generados con `Matplotlib`.

## Datos Analizados

Los tiempos de búsqueda se midieron para las siguientes cantidades de imágenes insertadas: 5555, 11110, 16665, 22220, 27775, 33330, 38885, y 44440. Los tiempos (en segundos) para cada método se detallan en la tabla a continuación:

| Imágenes Insertadas | KNN Secuencial (s) | KNN R-tree (s) | KNN High-D (s) |
|---------------------|--------------------|--------------|--------------| 
| 5555  | 0.1187 | 0.0417 | 0.0473 |
| 11110 | 0.1845 | 0.0404 | 0.0442 |
| 16665 | 0.2585 | 0.0416 | 0.0476 |
| 22220 | 0.3267 | 0.0405 | 0.0483 |
| 27775 | 0.4073 | 0.0406 | 0.0504 |
| 33330 | 0.4752 | 0.0417 | 0.0542 |
| 38885 | 0.5445 | 0.0426 | 0.0565 |
| 44440 | 0.6082 | 0.0411 | 0.0569 |

## Gráficos Individuales

Se generaron gráficos individuales para cada método de KNN. Estos muestran cómo el tiempo de búsqueda crece conforme aumenta la cantidad de imágenes insertadas.

- Gráfico de tiempos de búsqueda para KNN Secuencial
![Gráfico KNN Secuencial](https://raw.githubusercontent.com/SebaU12/DataFusion-DB/main/fotos/knn_secuencial_plot.png)
- Gráfico de tiempos de búsqueda para KNN R-tree
![Gráfico KNN R-tree](https://raw.githubusercontent.com/SebaU12/DataFusion-DB/main/fotos/knn_r-tree_plot.png)
- Gráfico de tiempos de búsqueda para KNN High-D
![Gráfico KNN R-tree](https://raw.githubusercontent.com/SebaU12/DataFusion-DB/main/fotos/knn_high_d.png)

## Gráfico Combinado

![Gráfico comparativo de los 3 KNN](https://raw.githubusercontent.com/SebaU12/DataFusion-DB/main/fotos/knn_search_times_plot.png)

## Análisis de Resultados

- **KNN Secuencial**: Presenta un crecimiento lineal en el tiempo de búsqueda conforme se incrementa el número de imágenes insertadas. Este comportamiento es esperado debido a su naturaleza de iterar secuencialmente por todos los vectores almacenados.

- **KNN R-tree**: Los tiempos de búsqueda se mantienen constantes y son los más bajos de los tres métodos. Esto refleja la eficiencia del índice R-tree en espacios de baja dimensión, donde las consultas son rápidas y escalables.

- **KNN High-D**: Aunque más eficiente que el método secuencial, presenta un ligero incremento en los tiempos de búsqueda con el aumento del número de imágenes. Esto se debe al costo computacional asociado con la gestión de alta dimensionalidad en el índice.

## Conclusión

- Para aplicaciones con conjuntos de datos pequeños o medianos, el método **KNN Secuencial** es adecuado debido a su simplicidad.

- En espacios de baja dimensión, el índice **R-tree** demuestra ser altamente eficiente y escalable.

- En contextos de alta dimensionalidad, el uso de **Faiss (KNN High-D)** es recomendable por su balance entre precisión y eficiencia.