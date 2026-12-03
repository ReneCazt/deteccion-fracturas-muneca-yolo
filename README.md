# Detección de fracturas en radiografías pediátricas de muñeca (GRAZPEDWRI-DX)

Proyecto final de Deep Learning · Castillo Rojas Carlos René · Universidad Autónoma del Estado de Morelos · diciembre de 2026

> Proyecto académico. **No es una herramienta de diagnóstico clínico.**

## Qué hace el proyecto
1. **Cuenta** las radiografías con fractura del dataset (13,550 de 20,327).
2. **Clasifica** cada radiografía como "fractura / no fractura" con una CNN (EfficientNet-B0 con transfer learning), sin usar YOLO.
3. **Localiza** las fracturas con un YOLOv8s entrenado **solo con radiografías que tienen fractura**.
4. **Combina** ambos: el clasificador filtra y el YOLO especializado dibuja las cajas, y se mide el sistema completo.
5. Compara además YOLOv8s y YOLO11n de 9 clases y una técnica de balanceo (sobremuestreo de clases raras + augmentation).

## Datos
- **Original:** GRAZPEDWRI-DX (Universidad Médica de Graz). Nagy et al., *Scientific Data*, 2022. DOI: 10.1038/s41597-022-01328-z. Descarga: https://figshare.com/articles/dataset/GRAZPEDWRI-DX/14825193 (revisa su licencia antes de redistribuir).
- **Versión usada en los experimentos:** PNG de 16 bits convertidos a JPEG de 8 bits (contraste por percentiles 1–99, calidad 95), con partición 70/15/15 por paciente (14,222 / 3,056 / 3,049 imágenes). Dataset de Kaggle: `[PON AQUÍ EL ENLACE DE TU DATASET fracturas-8bit, y hazlo público]`.

## Contenido del repositorio
```
README.md
notebooks/
  Avance1_Fracturas_GRAZPEDWRI.ipynb            exploración y calidad de los datos (primer avance)
  Kaggle_A_preparar_datos_fracturas.ipynb       descarga, partición por paciente y conversión a 8 bits
  notebook_B.ipynb                              YOLOv8s y YOLO11n de 9 clases, técnica 2 (sobremuestreo + augmentation)
  Notebook_CF.ipynb                             clasificador, YOLO especializado, sistema completo y experimentos de batch / learning rate
presentacion/
  Presentacion_Proyecto_Final.pptx
```

## Cómo reproducir
Todo se ejecutó en **Kaggle con GPU Tesla T4**, Python 3.13, PyTorch 2.11 y Ultralytics 8.4.x. Cada notebook trae sus instrucciones en la primera celda.
1. Ejecuta `Kaggle_A_preparar_datos_fracturas.ipynb` (solo CPU) y guarda su salida como Dataset de Kaggle, o usa el dataset enlazado arriba.
2. Crea un notebook nuevo en Kaggle, agrega ese dataset como entrada y activa **GPU** e **Internet**.
3. Ejecuta `notebook_B.ipynb` (YOLO de 9 clases y técnica 2) y `Notebook_CF.ipynb` (clasificador, YOLO especializado, sistema completo y experimentos). Las celdas de guardado del final explican cómo conservar los pesos para no volver a entrenar.
4. Los pesos entrenados no están en este repositorio por su tamaño: se regeneran con los notebooks.

## Resultados principales (conjunto de prueba)
| Modelo | Resultado |
|---|---|
| EfficientNet-B0 (fractura sí/no) | AUC 0.980 · AP 0.989 · sensibilidad 0.945 · especificidad 0.936 · F1 0.953 · MCC 0.877 |
| YOLOv8s, 9 clases (batch 16) | mAP@0.5 0.567 · mAP@0.5:0.95 0.345 · fractura AP@0.5 0.919 |
| YOLOv8s técnica 2 (batch 32) | mAP@0.5 0.507 · mAP@0.5:0.95 0.301 (la línea base con batch 32: 0.569 / 0.346) |
| YOLOv8s especializado (solo imágenes con fractura) | AP@0.5 0.946 · AP@0.5:0.95 0.565 |
| Sistema: clasificador + YOLO especializado | F1 por imagen 0.956 · cajas falsas de 1,637 a 570 · cajas reales de 2,352 a 2,268 |

## Limitaciones
- Una sola corrida por configuración; los resultados varían entre ejecuciones (por ejemplo, mAP@0.5 de la línea base en validación entre 0.52 y 0.59).
- La técnica 2 cambia varias cosas a la vez y no mejoró en prueba.
- `foreignbody` tiene 2 instancias en validación y 2 en prueba: no es evaluable.
- No se realizó Faster R-CNN (el avance 3 se sustituyó por la atención a las observaciones del profesor).
- No se midió el efecto de convertir las imágenes de 16 a 8 bits.
