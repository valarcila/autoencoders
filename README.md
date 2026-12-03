# Variational autoencoders

Implementación y entrenamiento de autoencoders variacionales utilizando python, tensorflow y keras.

## Fashion-MNIST

1. Construcción del encoder y decoder mediante capas convolucionales.
2. Entrenamiento del modelo durante 30 épocas.
3. Generación de imágenes y visualización del espacio latente de 2 dimensiones.

## CIFAR-10

Se adapta el modelo anterior a un dataset más complejo:

1. Uso de imágenes RGB de 32x32 píxeles.
2. Ampliación del espacio latente a 32 dimensiones.
3. Entrenamiento durante 50 épocas.
4. Comparación de imágenes originales y reconstruidas.
5. Visualización del espacio latente mediante PCA.

## Resultados

Se analiza la evolución de la pérdida y cómo afecta la complejidad del dataset y el tamaño del espacio latente a la calidad de las reconstrucciones.

## Autoras

1. Beatriz Cejas-Fuentes ([@beatriz3cfv](https://github.com/beatriz3cfv))
2. Valeria Arcila ([@valarcila](https://github.com/valarcila))
