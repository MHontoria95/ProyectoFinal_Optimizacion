# La abuela, el nieto y la fábrica de vidrio

Página web interactiva que presenta el trabajo de aula de **Optimización** (Grado en Ingeniería Informática de Servicios y Aplicaciones, Universidad de Valladolid, curso 2026-27): tres problemas de programación lineal resueltos a mano y comprobados con AMPL.

**Ver la web:** https://mhontoria.github.io/ProyectoFinal_Optimizacion/

> El símplex viaja de vértice en vértice como un tren entre estaciones. Aquí podéis subiros.

## Los tres ejercicios

| | Problema | Variables | Qué se trabaja | Resultado |
|---|---|---|---|---|
| 1 | **La abuela Mari Carmen** prepara tuppers de croquetas y lentejas para su nieto con aceite, tiempo y congelador limitados | 2 | Formulación, método gráfico, símplex | Z\* = 32 puntos de cariño en (5, 4) |
| 2 | **Nivel 2: el nieto de Mari Carmen** reparte un maratón de videojuegos de 12 horas entre jugar, descansar y hacer anuncios | 3 | Método de las dos fases, holguras, costes reducidos, precios sombra, dual | Z\* = 32 mil seguidores con J = 8, D = 4, A = 0 |
| 3 | **Wyndor Glass Company** (propuesto por la profesora) | 2 | Dual por holguras complementarias, análisis postóptimo | Z\* = 36.000 € en (2, 6) |

Sí: la abuela y el nieto empatan a 32.

## Qué se puede hacer en la web

- **Mover los coeficientes de la función objetivo** y ver cómo cambian en directo la región factible, la recta de nivel y el vértice óptimo.
- **Desplazar la recta de nivel Z = k** para ver por qué el óptimo está en un vértice.
- **Ver el camino del símplex animado**, de vértice en vértice.
- **Detectar soluciones múltiples** cuando la recta de nivel queda paralela a una restricción.
- **Recorrer las tablas del símplex paso a paso**, con la fila y la columna pivote resaltadas (botones o flechas del teclado).
- **Probar los cambios del análisis postóptimo** del ejercicio 3 (c.1, c.2 y c.3) y una calculadora para el producto nuevo del c.4.
- **Saltar entre ejercicios** con las teclas 1, 2 y 3, pensado para la defensa.

El ejercicio 2 tiene tres variables, pero como A = 12 − J − D se puede dibujar en el plano (J, D).

## Cómo está hecho

- Un único archivo `index.html`, sin dependencias ni proceso de compilación: HTML, CSS y JavaScript a mano.
- Los gráficos son SVG generados en el navegador. La función `solve` calcula los vértices cortando las rectas de las restricciones dos a dos y quedándose con los puntos factibles; `plot` los dibuja.
- Diseño adaptable a móvil y modo oscuro automático.

Para verla en local basta con descargar `index.html` y abrirlo en el navegador.

## Contenidos de la asignatura que cubre

Temas 1 a 5: formulación de problemas de PL, resolución gráfica, método símplex en forma de tabla, método de las dos fases con variables artificiales, dualidad y teorema de holguras complementarias, precios sombra, costes reducidos y análisis de sensibilidad (incluido el método dual símplex).

Todos los resultados se calcularon a mano y se comprobaron con AMPL, como pide el enunciado.

## Autores

Grupo [__]: [Nombre 1], [Nombre 2], [Nombre 3]

Entrega: 10 de diciembre de 2026 · Defensa: 15 y 16 de diciembre de 2026
