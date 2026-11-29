# Reconocimiento-lsp
# Reconocimiento de Lengua de Señas Peruana (LSP)

Proyecto del curso Inteligencia Artificial Aplicada – Universidad de Lima (Grupo 07).

El sistema reconoce 24 letras estáticas del abecedario dactilológico de la LSP, hechas con una mano (todas excepto J, Ñ y Z), y las muestra como texto y voz en tiempo real.

## Archivos

| prototipo_lsp.html | Prototipo web (reconocimiento en tiempo real y modo para grabar el dataset) |
| modelo_lsp.json | Modelo entrenado que usa el prototipo |
| entrenamiento_lsp.ipynb | Código de entrenamiento (Google Colab) |
| dataset_lsp_U01.csv | Dataset grabado (2400 muestras, 24 letras) |

## Cómo ejecutar el prototipo

1. Descargar los archivos `prototipo_lsp.html` y `modelo_lsp.json` (abrir cada archivo y presionar el botón de descarga).
2. Abrir `prototipo_lsp.html` en Google Chrome (con conexión a internet).
3. Permitir el acceso a la cámara.
4. En la sección "Modelo", presionar "Seleccionar archivo" y cargar `modelo_lsp.json`.
5. Hacer una letra frente a la cámara. La letra aparece en pantalla y, si se mantiene, se agrega al mensaje. Con el botón "Leer voz" se escucha el mensaje.

## Herramientas

MediaPipe Hands, TensorFlow/Keras, Google Colab, HTML5, JavaScript, Tailwind CSS y Web Speech API.
