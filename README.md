# Programación Lineal para la Optimización de Costos de Producción

Presentación interactiva y código práctico en Python sobre el modelado, la resolución y el análisis de sensibilidad de problemas de **programación lineal (PL)** aplicados a la minimización de costos en procesos de manufactura.

Este material está diseñado para estudiantes y profesionales de **Ciencias de la Computación** e **Ingeniería**, conectando la intuición geométrica y la eficiencia algorítmica con la toma de decisiones operativas.

 [Presentacion](https://santiagoglezch7.github.io/Optimization1_Semester2026/)
---

## Tabla de contenido

1. [Descripción general](#descripción-general)
2. [Objetivos de aprendizaje](#objetivos-de-aprendizaje)
3. [Estructura del repositorio](#estructura-del-repositorio)
4. [Caso práctico de producción](#caso-práctico-de-producción)
5. [Requisitos e instalación](#requisitos-e-instalación)
6. [Ejecución del modelo en Python](#ejecución-del-modelo-en-python)
7. [Visualización de la presentación en GitHub Pages](#visualización-de-la-presentación-en-github-pages)
8. [Contribución y apoyo](#contribución-y-apoyo)
9. [Licencia](#licencia)

---

## Descripción general

En entornos industriales de gran escala, los modelos de planificación de producción superan con facilidad el millón de variables y restricciones. Mientras que la búsqueda exhaustiva por fuerza bruta resulta computacionalmente inviable, la estructura convexa de la programación lineal permite hallar el óptimo global en cuestión de segundos.

Este proyecto incluye:
* **Una presentación web interactiva** (`index.html`) lista para desplegarse en GitHub Pages, con navegación por teclado y notas para el presentador.
* **Un modelo práctico en Python** que resuelve un problema de minimización de costos e interpreta el plan óptimo, las holguras (`slack`) y los valores duales o precios sombra.

---

## Objetivos de aprendizaje

Al revisar la presentación y ejecutar el código, podrás:
* Traducir un problema real de producción con recursos limitados a un modelo matemático lineal.
* Comprender por qué la convexidad del espacio factible garantiza que cualquier óptimo local sea también global.
* Interpretar métricas clave más allá del costo mínimo: restricciones activas, holguras y precios sombra.
* Detectar y corregir errores habituales de modelado, como sistemas infactibles, soluciones no acotadas o inconsistencias de unidades.

---

## Estructura del repositorio

```text
.
├── index.html              # Presentación web interactiva (HTML + CSS + JS)
├── corrida-python.png      # Captura de pantalla de la ejecución del modelo
├── optimizacion/
│   └── problema_001.py     # Script en Python para resolver el caso de producción
└── README.md               # Documentación principal del proyecto
