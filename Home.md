# Wiki para el Proyecto de Indice Multidimensional:

## Introducción

Este proyecto implementa la búsqueda de K vecinos más cercanos (*K-Nearest Neighbors, KNN*) en imágenes utilizando tres métodos de indexación diferentes:

1. **Indexación Secuencial** (KNN Sequential).
2. **Índice R-Tree** (KNN R-Tree).
3. **Indexación de Alta Dimensión con Faiss** (KNN High-D).

Cada método emplea el modelo preentrenado **Inception V3** para extraer vectores de características de las imágenes y herramientas especializadas para realizar búsquedas eficientes dependiendo del contexto.

## Algoritmos y Librerías Utilizados

### 1. KNN Sequential

**Descripción**: Realiza búsquedas secuenciales iterando sobre todas las características almacenadas. Es simple, pero no escalable para grandes conjuntos de datos.

**Librerías**:
- `torch` y `timm`: Para el uso del modelo preentrenado **Inception V3**.
- `PIL`: Para cargar y procesar imágenes.
- `numpy`: Para cálculos matemáticos como normalización y distancias.
- `pandas`: Para almacenar y gestionar los vectores de características.

**Flujo General**:
1. Se extraen características de las imágenes.
2. Las características se normalizan con L2.
3. Las búsquedas KNN y de rango calculan la distancia euclidiana entre vectores.

### 2. KNN R-Tree

**Descripción**: Utiliza un índice R-Tree para almacenar vectores de características reducidos dimensionalmente, permitiendo búsquedas más eficientes en espacios de baja dimensión.

**Librerías**:
- `torch` y `timm`: Para la extracción de características.
- `PIL`: Para cargar imágenes.
- `scikit-learn (PCA)`: Para reducir la dimensionalidad de los vectores.
- `rtree`: Para crear y gestionar índices R-Tree.
- `joblib`: Para guardar y cargar modelos PCA.
- `pickle`: Para persistir datos de imágenes.

**Flujo General**:
1. Se extraen vectores de características.
2. Se reduce la dimensionalidad con PCA (a 2 dimensiones).
3. Los vectores reducidos se almacenan en un índice R-Tree.
4. Se realizan búsquedas de las imágenes más cercanas mediante las coordenadas del índice.

### 3. KNN High-D

**Descripción**: Aprovecha la biblioteca **Faiss** de Facebook para realizar búsquedas eficientes en espacios de alta dimensión (2048 dimensiones en este caso).

**Librerías**:
- `torch` y `timm`: Para la extracción de características.
- `PIL`: Para cargar imágenes.
- `faiss`: Para indexar y buscar eficientemente en alta dimensión.
- `pickle`: Para persistir datos de imágenes.
- `numpy`: Para gestionar vectores de características.

**Flujo General**:
1. Se extraen vectores de características.
2. Los vectores se almacenan en un índice *Faiss FlatL2*.
3. Las búsquedas de vecinos devuelven los vectores más cercanos.

## Estructura del Proyecto

### `KnnSequential`

Clase para indexación secuencial.
- `insert_image`: Inserta imágenes procesadas al índice.
- `knn_search`: Busca los K vecinos más cercanos.
- `range_search`: Busca imágenes dentro de un rango específico.
- `save_data`: Guarda el índice como un archivo CSV.

### `KnnRtreeIndex`

Clase para indexación con R-Tree.
- `insert_image`: Inserta imágenes con vectores dimensionalmente reducidos.
- `reduce_dimensions_with_pca`: Reduce dimensionalidad con PCA.
- `search_similar_images`: Encuentra imágenes similares usando el índice R-Tree.
- `save_image_data`: Guarda los datos de imágenes en un archivo binario.

### `KnnHighD`

Clase para indexación en alta dimensión.
- `insert_image`: Inserta imágenes al índice de alta dimensión.
- `search_similar_images`: Busca los K vecinos más cercanos usando Faiss.
- `save_image_data`: Persiste datos de imágenes.

## Configuración Inicial

### Requisitos
- Python 3.8+
- Librerías requeridas: `torch`, `timm`, `PIL`, `numpy`, `pandas`, `scikit-learn`, `rtree`, `faiss`, `joblib`, `pickle`.

### Ejecución
1. Asegúrate de tener las imágenes de prueba en una carpeta llamada `test_images`.
2. Coloca el modelo PCA preentrenado en `pca_models/pca_model_2c.pkl` (para R-Tree).
3. Ejecuta los scripts desde el archivo principal (`main`).

## Comparación de Métodos

| Método | Ventajas | Desventajas |
|--------|----------|-------------|
| Secuencial | Fácil de implementar y sin configuraciones previas. | Escalabilidad limitada en grandes datasets. |
| R-Tree | Más eficiente para búsquedas en baja dimensión. | Requiere reducción de dimensionalidad. |
| Alta Dimensión | Ideal para vectores en alta dimensión. | Mayor complejidad y uso de memoria. |
