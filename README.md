# Clasificador de noticias – PLN

Proyecto desarrollado para la asignatura de Procesamiento del Lenguaje Natural (PLN), cuyo objetivo es diseñar un *pipeline* completo de clasificación de noticias a partir de un corpus de 400 artículos.

## Metodología

### 1. Preprocesamiento
Se evaluaron distintas estrategias de preprocesamiento del texto y se seleccionó aquella que obtuvo mejores resultados en las métricas de evaluación. El modelo se evaluó con una partición del 85 % de los datos para entrenamiento y del 15 % para test.

### 2. Vectorización
Sobre el texto preprocesado se compararon dos técnicas de representación vectorial, **Bag of Words (BoW)** y **TF-IDF**, ambas combinadas con unigramas y bigramas.

### 3. Modelado
Una vez fijada la mejor combinación de preprocesamiento y vectorización, se entrenaron y compararon cinco algoritmos de *machine learning*. El objetivo era identificar el modelo que mejor se ajustaba a los datos de entrenamiento y que ofrecía un mayor rendimiento en el conjunto de prueba.

Para la evaluación se empleó **validación cruzada (cross-validation)**, lo que permitió analizar la robustez de los resultados y su variabilidad frente a distintas particiones de los datos.

### 4. Evaluación y puesta en producción
 Tras validar su rendimiento, se desplegó en un entorno de producción y se aplicó a un conjunto de datos de mayor tamaño con noticias de temática diversa.


