# Inspección automatizada de poros mediante OpenCV

**Autor:** William Pincha  
**Institución:** Instituto Tecnológico Quito (ITQ)  
**Carrera:** Inteligencia Artificial  
**Fecha:** 20 de diciembre de 2026

## Objetivo

Desarrollar un sistema de visión artificial para segmentar, identificar, medir y clasificar poros mediante Python y OpenCV.

## Metodología

- Segmentación mediante Otsu y umbralización adaptativa.
- Operaciones morfológicas de apertura y cierre.
- Eliminación de ruido y objetos en los bordes.
- Validación mediante referencia manual e IoU.
- Identificación de contornos y centroides.
- Comparación con Canny.
- Evaluación de robustez ante cambios de iluminación.

## Resultados finales

| Indicador | Muestra A | Muestra B |
|---|---:|---:|
| Poros válidos | 48 | 48 |
| Poros alargados | 9 | 38 |
| Porcentaje de alargados | 18,75 % | 79,17 % |
| Cobertura | 9,417875 % | 8,715 % |
| Segunda inspección | No | Sí |

El método adaptativo obtuvo un IoU de 0,946766, frente a 0,944597 del método Otsu.

## Herramientas utilizadas

Python, OpenCV, NumPy, Pandas, Matplotlib, Google Colab, Adobe Photoshop y GitHub.

## Conclusión

El método adaptativo obtuvo el mayor IoU en la validación realizada. La muestra B requiere una segunda inspección debido a que supera el límite del 40 % de poros alargados. Las decisiones se mantuvieron estables ante las variaciones de iluminación evaluadas.
