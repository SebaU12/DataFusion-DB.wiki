# Informe Proyecto 2: Text Document Retrieval 
## Introducción 
El proyecto Text Document Retrieval se enfoca en el desarrollo y la comparación de dos sistemas de búsqueda de texto: un sistema basado en PostgreSQL utilizando un índice GIN con extensiones avanzadas, y un sistema basado en un índice invertido personalizado utilizando la técnica SPIMI (Single-Pass In-Memory Indexing). El objetivo principal de este proyecto es proporcionar un análisis detallado de la eficiencia, la precisión y el rendimiento de ambos enfoques al realizar búsquedas sobre grandes volúmenes de datos textuales. Este informe describe el funcionamiento interno de ambos sistemas, las implementaciones clave en el backend y el frontend, y ofrece un análisis comparativo entre los tiempos de ejecución y la precisión en las consultas.

## Backend
El backend de nuestro sistema se alimenta de dos tipos de índices diferentes:

- PostgreSQL con índice GIN: Utilizamos este índice principalmente para búsquedas rápidas de texto. Adicionalmente, empleamos las extensiones pg_trgm y unaccent para mejorar las búsquedas al soportar similitud de texto y eliminar acentos. La columna tsvector_col optimiza el texto procesado para búsquedas Full-Text Search (FTS) y, junto con la función ts_rank_cd, permite aproximar un puntaje de relevancia basado en la frecuencia de términos. Esto facilita consultas eficientes y ordenadas por relevancia

- Índice invertido basado en SPIMI (Single-Pass In-Memory Indexing): Este es el enfoque principal de nuestro sistema y está diseñado para manejar eficientemente grandes volúmenes de datos textuales. A continuación, explicamos su construcción y funcionamiento.

### Clase SpimiInvert
El índice invertido se genera en múltiples etapas para optimizar el uso de memoria y manejar grandes conjuntos de datos. Aquí se describe cómo se implementa:

### 1. Preprocesamiento del archivo CSV

El archivo se divide en chunks para procesar líneas en lotes, lo que permite manejar grandes volúmenes de datos sin cargar todo en memoria.
Cada línea se convierte en un flujo de términos mediante tokenización, eliminación de stopwords y stemming (reducción de palabras a su raíz).

### 2. Construcción de bloques en memoria
Los términos se almacenan en un diccionario donde cada entrada contiene:
Frecuencia de documento (df): número de documentos en los que aparece el término.
Lista de postings: documentos asociados con el término, junto con la frecuencia del término (tf) y otras métricas.
Cuando el diccionario alcanza un tamaño límite (controlado por MAX_MEMORY_BYTES), el bloque se guarda en un archivo binario en disco.

### 3. Fusión de bloques
Los bloques se fusionan de forma iterativa en un único índice principal utilizando una estrategia de merge sort.
Las listas de postings se combinan para calcular valores como tf-idf y normalizar las métricas de los documentos.

### 4. Cálculo de métricas finales
IDF (Inverse Document Frequency): calcula qué tan único es un término en el corpus.
TF-IDF: combina frecuencia y relevancia del término en cada documento.
Se almacena una norma de cada documento para facilitar futuras búsquedas vectoriales.

### 5. Escritura en memoria secundaria
El índice final (main_index) y las normas de los documentos se guardan en archivos binarios comprimidos utilizando pickle, para asegurar eficiencia en espacio y lectura.

El main_index es un índice de alto nivel diseñado para optimizar el acceso a los bloques de datos en memoria secundaria. Este índice organiza los bloques por su letra inicial (por ejemplo, a, b, c, etc.) y almacena una lista de todas las últimas palabras contenidas en los bloques que comienzan con esa misma letra. Además, cada una de estas palabras está asociada a la URL  del bloque correspondiente en memoria secundaria.

Este diseño permite ahorrar tiempo al evitar recorridos lineales por todos los bloques. Por ejemplo, si se busca un término en bloques que comienzan con la letra "j", el índice main_index permite saltar directamente al bloque correspondiente sin necesidad de procesar bloques que comienzan con letras previas, como a, b, etc.

### Clase Query 
La clase Query se encarga de gestionar todo el proceso para realizar consultas eficientes sobre el índice invertido. Sus principales responsabilidades incluyen:

### 1. Tokenización de términos:
Convierte la consulta en un conjunto de términos individuales. Esto incluye la normalización, eliminación de stopwords y stemming para garantizar que los términos coincidan con los del índice invertido.

### 2. Obtención de la Posting List:
Una vez que los términos están procesados, la clase busca cada uno en el índice invertido y recupera su posting list. Esto incluye los documentos donde aparece cada término, así como información relevante como frecuencia de aparición y posición.

### 3. Cálculo de similitud (ubicación del cosineScore):
Aquí se iteran las posting lists y se calcula la similitud de coseno para determinar la relevancia de cada documento respecto a la consulta. Este cálculo debería ir en el método execute, donde se combinan las posting lists y se calcula el puntaje final para cada documento.

![Screenshot 2024-12-02 at 7 57 33 PM](https://github.com/user-attachments/assets/483b4bc4-93fd-422e-8396-65b7fe6195bf)

### 4. Ejecución de la consulta (execute):
Coordina todos los pasos anteriores: tokeniza la consulta, recupera las posting lists, y ordena los documentos por su relevancia basada en el puntaje de similitud. Finalmente, devuelve los resultados ordenados.

### API
Aquí tienes una descripción de las funciones de la API:

### 1. **`/database/query`**  
Esta función se encarga de procesar una consulta textual basada en el tipo de base de datos especificado por el usuario.  
- **Flujo general:**
  1. Verifica el tipo de base de datos ingresado (`postgreSQL` o un índice invertido local).
  2. Si se usa **PostgreSQL**, conecta con la base de datos mediante la función `connect_db` y ejecuta la consulta usando `search_with_similarity`, que busca términos similares a los de la consulta.
  3. Si se utiliza el índice invertido local:
     - Reconstruye el índice desde un archivo CSV con `SPIMIInvert`.
     - Usa la clase `Query` para procesar la consulta textual, obtener las *posting lists* y calcular las similitudes.
  4. Mide el tiempo de ejecución y devuelve los resultados junto con el tiempo transcurrido.

Esta función centraliza la ejecución de consultas sobre cualquier base de datos soportada.

---

### 2. **`/docID`**  
Esta función extrae toda la información de un documento específico basado en su `docId`, accediendo al archivo CSV fuente.  
- **Flujo detallado:**
  1. Define un tamaño de bloque o *chunk* (`chunk_size = 100`) para leer el CSV en partes, lo que evita cargar todo el archivo en memoria, útil para manejar archivos grandes.
  2. Calcula:
     - **`chunk_number`:** La posición del bloque donde se encuentra el `docId`. Esto se hace dividiendo el `docId` por el tamaño del bloque.
     - **`row_within_chunk`:** La posición de la fila dentro del bloque, que se calcula con el residuo (`%`) del `docId`.
  3. Itera por los bloques del archivo CSV:
     - Cuando el bloque actual coincide con `chunk_number`, accede directamente a la fila correspondiente (`row_within_chunk`) y extrae los primeros 14 campos.
     - Utiliza `pd.notna` para reemplazar valores nulos con `None` y convierte la fila en un diccionario para devolverla como respuesta.
  4. Si el documento no se encuentra, retorna una lista vacía (`[]`).

## Frontend
Se optó por un diseño sencillo, pero amigable para el usuario, que permita ejecutar todas las funciones definidas en el backend y mostrar la funcionalidad de manera clara y efectiva. De este modo, logramos obtener el siguiente diseño.

## Experimentación y análisis

### Tiempos
![Screenshot 2024-12-03 at 4 55 19 PM](https://github.com/user-attachments/assets/12c08523-581f-4f76-88f8-989414e1e448)
![Screenshot 2024-12-03 at 4 57 39 PM](https://github.com/user-attachments/assets/005a761b-15a5-419e-a641-aeb542a108cb)

El análisis de los tiempos de ejecución entre mi índice invertido y el de PostgreSQL revela algunas diferencias clave que afectan el rendimiento. A continuación, se detallan los factores que contribuyen a las discrepancias en los tiempos:

1. **Estructura del índice invertido**: Mi índice invertido solo guarda los `docIds` de los documentos que contienen una palabra en particular. No almacena información adicional sobre los documentos. Por lo tanto, cuando el usuario realiza una consulta y requiere los primeros K resultados, debo acceder al archivo CSV para obtener la información detallada de esos documentos. Este proceso implica una búsqueda en el CSV y puede ser lento si los documentos solicitados se encuentran en posiciones distantes dentro del archivo.

2. **Almacenamiento de la información en PostgreSQL**: En contraste, PostgreSQL almacena toda la información de los documentos directamente en las tablas. Esto significa que, al realizar una consulta, el sistema puede recuperar rápidamente tanto el `docId` como toda la información asociada al documento, sin necesidad de acceder a archivos externos. Esto reduce significativamente el tiempo de consulta en comparación con el enfoque basado en CSV.

3. **Acceso al CSV**: Aunque accedo al CSV en fragmentos (chunks) para manejar el tamaño del archivo, el proceso sigue siendo lineal. Esto implica que, si los documentos solicitados están en posiciones más bajas del archivo (por ejemplo, `docId = 69,000`), el tiempo de acceso aumenta, ya que debo recorrer varias líneas antes de encontrar la información correspondiente. El tamaño del CSV (130,000 archivos) agrava este problema, ya que requiere más tiempo para leer y procesar grandes volúmenes de datos.

4. **Optimización mediante contenedores**: Una posible mejora sería almacenar la información de los `docIds` en contenedores binarios (`.dat`) utilizando `pickle`. De este modo, se podría acceder más rápidamente a la información de cada documento, ya que se mantendría una estructura de almacenamiento más eficiente en lugar de depender de un archivo CSV. Sin embargo, esta mejora no está implementada actualmente, y su implementación requeriría tiempo significativo para la creación y gestión de estos contenedores.

5. **Enfoque actual y futuras mejoras**: A pesar de las limitaciones del enfoque actual, consideramos que para los propósitos de este proyecto, el diseño implementado es suficiente. Sin embargo, el impacto del tiempo de ejecución es evidente, especialmente cuando se accede al CSV de manera lineal. Las mejoras propuestas, como el uso de contenedores `.dat`, tienen el potencial de reducir significativamente el tiempo de ejecución al permitir un acceso más rápido a los datos. Sin embargo, la implementación de estas mejoras debe ser evaluada cuidadosamente en función de los recursos y el tiempo disponible.

En resumen, las diferencias en los tiempos de ejecución se deben principalmente a la estructura del índice y la forma en que se accede a la información. PostgreSQL, al tener toda la información en tablas, ofrece tiempos de consulta más rápidos, mientras que mi índice invertido, al depender del acceso lineal al CSV, enfrenta desafíos de rendimiento. Con las mejoras señaladas, como el uso de contenedores binarios, se podría optimizar significativamente el rendimiento en el futuro.

### Precisión 
- **`Consulta: tropical fruit broom brimstone and dried herb`**  y **`K: 8`**
![Screenshot 2024-12-03 at 5 00 14 PM](https://github.com/user-attachments/assets/2dfe820d-7fc8-4996-ab34-f6750df98ce8)
![Screenshot 2024-12-03 at 5 01 26 PM](https://github.com/user-attachments/assets/2469ab76-2d76-4def-83ab-e9909017d755)

La diferencia en precisión entre mi índice invertido y el de PostgreSQL es un aspecto importante a abordar, y se debe principalmente a la forma en que cada sistema calcula la relevancia de los resultados. En primer lugar, el índice propio utiliza el **Cosine Score**, un método que mide la similitud entre los términos de la consulta y los documentos. Este enfoque no es directamente compatible con PostgreSQL, que no emplea este tipo de cálculo, lo que genera diferencias significativas en los resultados devueltos, especialmente en los primeros `K` documentos. Aunque se intentó hacer el cálculo lo más parecido posible, es difícil obtener resultados idénticos debido a las diferencias inherentes en la manera de calcular los **scores**.

Otro factor relevante es el manejo de los **términos repetidos**. En PostgreSQL, una consulta no ve la frecuencia de un término repetido en la misma forma; es decir, si un término aparece 10 veces en la consulta, su impacto en los resultados es el mismo que si apareciera una sola vez. En cambio, en mi índice invertido, la frecuencia de los términos tiene un impacto directo en el **Cosine Score**, lo que hace que la consulta devuelva documentos diferentes a los de PostgreSQL.



## Conclusión 
El análisis de los tiempos de ejecución demuestra que las diferencias entre el índice invertido y PostgreSQL se deben principalmente a la estructura de los índices y el acceso a los datos. PostgreSQL, al almacenar la información en tablas, proporciona tiempos de consulta más rápidos al evitar la necesidad de acceder a archivos externos. En cambio, el índice invertido depende de un acceso lineal al CSV, lo que ralentiza las consultas, especialmente cuando los documentos están en posiciones distantes.

A pesar de que los resultados de precisión no son totalmente compatibles, el aprendizaje adquirido a lo largo de este proyecto ha sido invaluable. La implementación del índice invertido y su optimización se basaron en lo aprendido en clase, permitiéndonos profundizar en el entendimiento de cómo los motores de búsqueda definen y calculan los **pesos** de los términos. Esto no solo ha sido un reto técnico, sino también una oportunidad de mejora continua. Como ejemplo de mejora futura, se podría investigar cómo asignar **pesos a los términos** de las consultas en PostgreSQL, lo que podría mejorar la precisión y hacerla más compatible con el índice propio.

En cuanto al rendimiento, aunque el índice invertido es funcional, se podría optimizar mediante el uso de contenedores binarios (por ejemplo, `.dat`) para almacenar los `docIds`, lo que permitiría un acceso más rápido a los datos. No obstante, esta mejora debe evaluarse en función de los recursos y el tiempo disponibles. 

### Mejoras Continuas y Limitaciones
Una mejora continua relevante sería la investigación en técnicas adicionales de optimización, como la indexación híbrida que combine estructuras de datos más avanzadas y un mejor uso de la memoria, o incluso el uso de técnicas de *sharding* para dividir los datos en partes más manejables. Además, aunque el índice invertido es útil para volúmenes pequeños a medianos, una limitación significativa es que el sistema no podría manejar de manera eficiente un conjunto de 130k contenedores de información, especialmente debido a las limitaciones de la memoria de la máquina. Esto indica que la escalabilidad del proyecto es un desafío y que para manejar volúmenes de datos mayores se necesitaría una infraestructura más robusta o un cambio en la estrategia de almacenamiento y procesamiento de datos.

