# Detector de Frutas

Este proyecto es una app beta para la detección de frutas usando redes neuronales en Python.

## Estructura del proyecto

- **dataset/**: Imágenes para entrenamiento, validación y prueba, organizadas por clase de fruta.
- **models/**: Guarda los modelos entrenados (ejemplo: modelo_frutas.h5).
- **notebooks/**: Notebooks para exploración de datos y entrenamiento del modelo.
- **scripts/**: Scripts para preprocesamiento, entrenamiento, evaluación y predicción.
- **app/**: Código de la app web (Flask/FastAPI), archivos estáticos y plantillas HTML.
- **results/**: Gráficos de métricas y ejemplos de predicciones.
- **requirements.txt**: Dependencias básicas del proyecto.

## Cómo ejecutar

1. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Prepara el dataset en la carpeta correspondiente.
3. Ejecuta los scripts para entrenar y evaluar el modelo.
4. Inicia la app web:
   ```bash
   python app/main.py
   ```

## Notas
- Personaliza las carpetas de frutas según tu dataset.
- Los notebooks incluyen ejemplos para cargar imágenes y entrenar una CNN.
