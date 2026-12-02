# PT-004 — Ecuación del toroide circular

## Objetivo

Introducir la ecuación cartesiana de la superficie de un toro circular anular y reconocer el significado geométrico de sus parámetros.

Este documento es una referencia introductoria. No pretende desarrollar una teoría avanzada de superficies.

## 1. Ecuación

La superficie de un toro circular centrado en el origen y orientado alrededor del eje z se describe mediante:

\[
\boxed{(R-\sqrt{x^2+y^2})^2+z^2=r^2}
\]

La ecuación representa la **superficie** del toro, no el conjunto de puntos de su interior.

## 2. Significado de las variables

| Símbolo | Significado |
|---|---|
| \(x,y,z\) | Coordenadas cartesianas de un punto de la superficie. |
| \(R\) | Radio mayor: distancia del eje z al centro del tubo. |
| \(r\) | Radio menor: radio de la sección circular del tubo. |

La expresión:

\[
\sqrt{x^2+y^2}
\]

representa la distancia radial del punto al eje z.

La diferencia entre esa distancia radial y \(R\) mide el desplazamiento horizontal respecto al centro de la sección circular generadora. Junto con la coordenada \(z\), permite expresar la distancia al centro de esa sección.

La ecuación establece que esa distancia es igual al radio menor \(r\).

## 3. Condición del toro anular

Para el toro anular convencional se cumple:

\[
R>r>0
\]

Esta condición mantiene un espacio abierto en el centro del toro.

La igualdad \(R=r\) corresponde al toro de cuerno (*horn torus*). Si \(R<r\), se obtiene un toro de huso (*spindle torus*), que presenta autointersección.

Este documento se limita al caso anular.

## 4. Alcance y límites

Incluido:

- Ecuación cartesiana de la superficie.
- Identificación del radio mayor y el radio menor.
- Interpretación geométrica de las coordenadas.
- Condición necesaria para el toro anular.
- Referencia matemática identificable.

No incluido:

- Derivaciones avanzadas.
- Cálculo diferencial o integral de superficies.
- Demostraciones de área o volumen.
- Parametrización completa.
- Visualización interactiva.
- Reconstrucción del símbolo visual B04.

La ecuación describe un modelo matemático estándar. No demuestra que el símbolo gráfico B04 sea una representación geométrica exacta de ese modelo.

## 5. Referencia

Weisstein, Eric W. "Torus". Wolfram MathWorld.

https://mathworld.wolfram.com/Torus.html

La referencia utiliza \(c\) para el radio mayor y \(a\) para el radio menor. En este documento se utilizan \(R\) y \(r\), respectivamente.

---

**Identificador:** PT-004

**Estado:** Completado en el alcance introductorio acordado.

**Fecha de documentación:** 2026-12-02
