# Filtración por Lotes: Modelado, Compresibilidad y Optimización

Continuando con el análisis de separación sólido-líquido, cuando operamos filtros por lotes necesitamos adaptar los modelos matemáticos a las condiciones reales de planta: desde el arranque suave para no tapar el medio filtrante, hasta el comportamiento de tortas biológicas que se aplastan con la presión.

---

##  1. Tortas Incompresibles a Caída de Presión Constante ($\Delta P = \text{cte}$)

Partiendo de la ecuación linealizada general de filtración:

$$\frac{A t}{V} = \left( \frac{\mu \alpha \rho_o}{2 \Delta P} \right) \frac{V}{A} + \frac{\mu R_m}{\Delta P}$$

Al graficar $\frac{A t}{V}$ contra $\frac{V}{A}$ obtenemos una línea recta ($y = mx + b$), donde:
* **Pendiente ($m$):** $\frac{\mu \alpha \rho_o}{2 \Delta P}$ (permite determinar la resistencia específica de la torta, $\alpha$).
* **Ordenada al origen ($b$):** $\frac{\mu R_m}{\Delta P}$ (permite calcular la resistencia del medio filtrante, $R_m$).

### Casos Especiales de Operación

1. **Resistencia del medio despreciable ($R_m \approx 0$):**
   Si la caída de presión en la tela o soporte es insignificante frente a la torta acumulada, la ordenada al origen desaparece:

$$\frac{A t}{V} = \left( \frac{\mu \alpha \rho_o}{2 \Delta P} \right) \frac{V}{A}$$

2. **Arranque a flujo constante para evitar taponamiento:**
   Si iniciamos con flujos muy altos, los sólidos finos se incrustan dentro de los poros del medio filtrante y lo tapan. Para formar una torta inicial uniforme, se arranca el equipo incrementando gradualmente la presión (a flujo constante) hasta llegar a un punto de transición ($t = t_s$, $V = V_s$) donde se fija la presión máxima de operación. A partir de ese punto, la ecuación toma la forma:

$$\frac{(t - t_s) A}{(V - V_s)} = \frac{\mu \alpha \rho_o}{2 \Delta P} \frac{(V + V_s)}{A} + \frac{\mu R_m}{\Delta P}$$

```text
Perfil de Presión en Ciclo Combinado
  ΔP │          ┌──────────────┐ (Caída de P constante)
     │         /│              │
     │        / │              │
     │       /  │              │ (Descarga)
     └──────┴───┴──────────────┴────────────► tiempo
           0    ts
        (Flujo cte)
```

---

##  2. Filtración por Lotes en Paralelo (Filtros Prensa)

En los equipos industriales de **marcos y placas** (filtros prensa), cada marco hueco cuenta con **dos caras filtrantes**. La suspensión se alimenta simultáneamente a todos los marcos, haciendo que cada superficie trabaje en paralelo. Gracias a esta configuración simétrica, los parámetros obtenidos en un filtro pequeño de laboratorio se pueden escalar directamente multiplicando el área efectiva por el número total de caras filtrantes.

---

##  3. Tortas Compresibles a $\Delta P$ Constante

La mayoría de los sólidos biológicos (células, micelios, precipitados proteicos) forman **tortas compresibles**: al aumentar la presión, la torta se aplasta, pierde porosidad y su resistencia específica ($\alpha$) se dispara.

Esta dependencia se modela mediante una ley de potencias:

$$
\alpha = \alpha' \Delta P^s
$$

Donde:
* $\alpha'$ = Constante empírica asociada al tamaño y forma de las partículas.
* $s$ = **Índice de compresibilidad** (adimensional). Va de $0$ (torta totalmente incompresible) hasta $0.8$ (torta altamente compresible).

### Determinación Experimental y Ecuación de Diseño
Para hallar $\alpha'$ y $s$, se corren pruebas a distintos niveles de presión constante y se grafica $\log(\alpha)$ contra $\log(\Delta P)$:
* La **pendiente** de la recta es directamente el índice $s$.
* La **ordenada al origen** corresponde a $\log(\alpha')$.

Al incorporar la compresibilidad en la ecuación general de filtración a $\Delta P$ constante, obtenemos:

$$
\frac{A t}{V} = \left( \frac{\mu \alpha' \rho_o}{2 \Delta P^{1 - s}} \right) \frac{V}{A} + \frac{\mu R_m}{\Delta P}
$$

---

##  4. Filtración por Lotes a Flujo Constante ($Q = \text{cte}$)

Cuando se utilizan bombas de desplazamiento positivo que mantienen un caudal fijo ($Q$), la caída de presión ($\Delta P$) debe aumentar continuamente en el tiempo para vencer el crecimiento de la torta.

La relación fundamental entre el caudal y la caída de presión instantánea $\Delta P(t)$ es:

$$
Q = \frac{A \Delta P(t)}{\mu \left( R_m + \frac{\alpha C_s Q t}{A} \right)}
$$

Despejando la caída de presión en función del tiempo:

$$
\Delta P(t) = \frac{\mu \alpha C_s Q^2 t}{A^2} + \frac{\mu Q R_m}{A}
$$

Si la resistencia del medio filtrante es despreciable ($R_m \approx 0$), la ecuación se simplifica a:

$$
\Delta P(t) = \frac{\mu \alpha C_s Q^2 t}{A^2}
$$

*(Donde $C_s$ representa la concentración de sólidos secos por unidad de volumen de filtrado, equivalente a $\rho_o$).*

---

##  5. Optimización del Ciclo de Filtración por Lotes

Operar un filtro por lotes implica resolver un compromiso económico y operativo entre el tiempo de filtrado y los tiempos muertos de mantenimiento:

| Duración del Ciclo de Filtración | Impacto en Tiempos Muertos (Descarga y Limpieza) | Impacto en Velocidad de Filtración |
| :--- | :--- | :--- |
| **Ciclos muy cortos** | Se incrementa drásticamente el tiempo total invertido en abrir, descargar la torta y lavar el equipo. | La velocidad promedio de filtración es alta porque la torta casi no crece. |
| **Ciclos muy largos** | Se minimizan las paradas por limpieza y descarga. | La velocidad promedio de filtración cae demasiado debido al gran espesor de la torta acumulada. |

El objetivo de diseño es encontrar el **tiempo óptimo de filtración** que maximice el volumen neto de caldo procesado por hora total de operación (incluyendo filtración, lavado, descarga y rearmado).[cite: 33]
