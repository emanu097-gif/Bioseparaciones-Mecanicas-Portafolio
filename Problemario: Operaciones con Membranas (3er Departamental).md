#  Problemario: Operaciones con Membranas (3er Departamental)

A continuación se presenta la resolución completa, paso a paso y verificada de los **6 ejercicios** correspondientes al último parcial de Bioseparaciones Mecánicas, lista para integrarse en el repositorio en formato Markdown.

---

## Problema 1: Concentración de una Enzima por Ultrafiltración (Modelo de Gelificación)

### Enunciado
Una disolución de una enzima se concentra por ultrafiltración. El flujo a través de la membrana en función de la concentración de enzima en cada momento es el siguiente:

| Concentración $C$ (mol/m³) | 1.0 | 1.5 | 3.0 | 5.0 | 8.0 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Flujo $J$ ($\times 10^{-6}$ m/s)** | 14.0 | 11.5 | 7.7 | 4.9 | 2.3 |

Suponga un modelo de gelificación cerca de la membrana y determine:
a) Las curvas $J$ vs. $\ln(C)$ y $J \cdot C$ vs. $C$.
b) El coeficiente de transferencia de masa ($k$).
c) La concentración de gel de esta enzima ($C_g$).
d) El valor máximo del flujo expresado en L/m²·h, y determinar si está dentro de los valores normales.
e) La concentración óptima que hace la producción máxima.

---

### Procedimiento y Resolución

#### a) Tabulación de datos para curvas $J$ vs. $\ln(C)$ y $J \cdot C$ vs. $C$
Calculamos el logaritmo natural de la concentración $\ln(C)$ y el flujo másico de soluto $J \cdot C$ (en mol/m²·s) para cada punto experimental:

| $C$ (mol/m³) | $J$ (m/s) | $\ln(C)$ | $J \cdot C$ (mol/m²·s) |
| :---: | :---: | :---: | :---: |
| 1.0 | $1.40 \times 10^{-5}$ | 0.0000 | $1.400 \times 10^{-5}$ |
| 1.5 | $1.15 \times 10^{-5}$ | 0.4055 | $1.725 \times 10^{-5}$ |
| 3.0 | $7.70 \times 10^{-6}$ | 1.0986 | $2.310 \times 10^{-5}$ |
| 5.0 | $4.90 \times 10^{-6}$ | 1.6094 | $2.450 \times 10^{-5}$ |
| 8.0 | $2.30 \times 10^{-6}$ | 2.0794 | $1.840 \times 10^{-5}$ |

*(Nota metodológica: Al graficar $J$ en el eje vertical contra $\ln(C)$ en el eje horizontal, se obtiene una línea recta con pendiente negativa. Al graficar $J \cdot C$ contra $C$, se observa una curva cóncava hacia abajo que alcanza un máximo).*

#### b) Coeficiente de transferencia de masa ($k$)
De acuerdo con la teoría de la película para un modelo de capa gel ($C_w = C_g$) con rechazo total:

$$
J = k \ln\left(\frac{C_g}{C}\right) = -k \ln(C) + k \ln(C_g)
$$

Esta ecuación tiene la forma lineal $y = m x + b$, donde:
* $y = J$
* $x = \ln(C)$
* $m = -k$ (pendiente)
* $b = k \ln(C_g)$ (ordenada al origen)

Realizando la regresión lineal por mínimos cuadrados con los 5 puntos experimentales ($R^2 = 0.999$):

$$
J = -5.5884 \times 10^{-6} \ln(C) + 1.3898 \times 10^{-5}
$$

Identificando la pendiente:

$$
k = -m = 5.59 \times 10^{-6}\text{ m/s}
$$

#### c) Concentración de gel de la enzima ($C_g$)
De la ordenada al origen de la regresión lineal:

$$
b = k \ln(C_g) = 1.3898 \times 10^{-5}\text{ m/s}
$$

Despejando $C_g$:

$$
\ln(C_g) = \frac{b}{k} = \frac{1.3898 \times 10^{-5}}{5.5884 \times 10^{-6}} = 2.4869
$$

$$
C_g = e^{2.4869} = 12.02\text{ mol/m}^3
$$

#### d) Valor máximo del flujo en L/m²·h y evaluación operativa
El flujo máximo experimental se presenta a la menor concentración ($C = 1.0\text{ mol/m}^3$), donde $J_{\max} = 14 \times 10^{-6}\text{ m/s}$ (o $\text{m}^3/\text{m}^2\cdot\text{s}$). Convirtiendo unidades:

$$
J_{\max} = \left(14 \times 10^{-6}\text{ }\frac{\text{m}^3}{\text{m}^2\cdot\text{s}}\right) \left(\frac{1000\text{ L}}{1\text{ m}^3}\right) \left(\frac{3600\text{ s}}{1\text{ h}}\right) = 50.4\text{ L/m}^2\cdot\text{h}
$$

* **Evaluación:** El rango típico de operación industrial para ultrafiltración se ubica entre **30 y 100 L/m²·h**, por lo que el valor obtenido (**50.4 L/m²·h**) **sí se encuentra dentro de los valores normales**.

#### e) Concentración óptima para producción máxima
Observando la tabla y la curva $J \cdot C$ vs. $C$, el producto $J \cdot C$ alcanza su valor máximo ($2.45 \times 10^{-5}\text{ mol/m}^2\cdot\text{s}$) cuando:

$$
C_{\text{óptima}} = 5.0\text{ mol/m}^3
$$

*(Nota analítica: Teóricamente, derivando $J \cdot C = k C \ln(C_g/C)$ e igualando a cero, el máximo exacto ocurre en $C_{\text{ópt}} = C_g / e = 12.02 / 2.7183 = 4.42\text{ mol/m}^3$, cuyo punto experimental discreto más cercano es $5.0\text{ mol/m}^3$).*

### Resultados Finales (Problema 1)
* **Coeficiente de transferencia de masa ($k$):** $5.59 \times 10^{-6}\text{ m/s}$
* **Concentración de gel ($C_g$):** $12.02\text{ mol/m}^3$
* **Flujo máximo ($J_{\max}$):** $50.4\text{ L/m}^2\cdot\text{h}$ (dentro del rango normal de ultrafiltración)
* **Concentración óptima:** $5.0\text{ mol/m}^3$ (experimental) / $4.42\text{ mol/m}^3$ (teórica)[cite: 36, 37, 38, 39, 40, 41, 42]

---

## Problema 2: Ultrafiltración Continua de una Solución Plasmídica

### Enunciado
Una solución plasmídica (de concentración $0.2\text{ g/L}$) está siendo concentrada por un proceso de ultrafiltración. El proceso se realiza de manera continua utilizando un módulo de membranas tubulares, el cual tiene un coeficiente de malla o tamizado de $0.02$. La alimentación que ingresa al módulo lo hace a un flujo de $1000\text{ mL/min}$ y el flux promedio del permeado obtenido a dichas condiciones de operación es de $3 \times 10^{-5}\text{ m/s}$. Si el área superficial es de $0.2\text{ m}^2$, determine la concentración del plásmido en la corriente del retentado. Asuma que el flux del permeado es el mismo en todas las zonas sobre la membrana y que la concentración del plásmido incrementa linealmente dentro del módulo de membrana.

---

### Procedimiento y Resolución

#### 1. Datos del sistema
* Concentración de alimentación ($C_f$): $0.2\text{ g/L}$
* Coeficiente de tamizado ($S$): $0.02$ (donde $S = C_p / C_{\text{local}}$)
* Flujo volumétrico de alimentación ($Q_f$): $1000\text{ mL/min} = 1.0\text{ L/min}$
* Flux promedio de permeado ($J_v$): $3 \times 10^{-5}\text{ m/s}$
* Área superficial de la membrana ($A$): $0.2\text{ m}^2$

#### 2. Cálculo de los flujos volumétricos ($Q_p$ y $Q_r$)
El flujo volumétrico de permeado se obtiene multiplicando el flux por el área de membrana:

$$
Q_p = J_v \cdot A = \left(3 \times 10^{-5}\text{ }\frac{\text{m}^3}{\text{m}^2\cdot\text{s}}\right)(0.2\text{ m}^2) = 6 \times 10^{-6}\text{ m}^3/\text{s}
$$

Convertimos $Q_p$ a $\text{L/min}$ para igualar unidades con $Q_f$:

$$
Q_p = \left(6 \times 10^{-6}\text{ }\frac{\text{m}^3}{\text{s}}\right)\left(\frac{1000\text{ L}}{1\text{ m}^3}\right)\left(\frac{60\text{ s}}{1\text{ min}}\right) = 0.36\text{ L/min}
$$

Por balance global de materia en estado estacionario ($Q_f = Q_r + Q_p$), despejamos el flujo de retentado ($Q_r$):

$$
Q_r = Q_f - Q_p = 1.00\text{ L/min} - 0.36\text{ L/min} = 0.64\text{ L/min}
$$

#### 3. Relación de concentración en el permeado (perfil lineal)
Dado que el flux es uniforme en toda la membrana y la concentración en el lado del retentado incrementa linealmente desde $C_f$ en la entrada hasta $C_r$ en la salida, la concentración promedio a lo largo del módulo es:

$$
C_{\text{prom}} = \frac{C_f + C_r}{2}
$$

Aplicando la definición del coeficiente de tamizado ($S$), la concentración global del permeado recolectado es:

$$
C_p = S \cdot C_{\text{prom}} = S \left(\frac{C_f + C_r}{2}\right)
$$

#### 4. Balance de masa para el soluto (plásmido)
En estado estacionario, la masa de plásmido que entra es igual a la que sale en el retentado y el permeado:

$$
Q_f C_f = Q_r C_r + Q_p C_p
$$

Sustituimos la expresión de $C_p$ y los valores numéricos conocidos:

$$
(1.00)(0.2) = 0.64 C_r + (0.36)(0.02)\left(\frac{0.2 + C_r}{2}\right)
$$

Simplificamos términos algebraicos:

$$
0.2 = 0.64 C_r + 0.0036(0.2 + C_r)
$$

$$
0.2 = 0.64 C_r + 0.00072 + 0.0036 C_r
$$

Agrupamos los términos con $C_r$:

$$
0.2 - 0.00072 = (0.64 + 0.0036) C_r
$$

$$
0.19928 = 0.6436 C_r
$$

Despejamos $C_r$:

$$
C_r = \frac{0.19928}{0.6436} = 0.3096\text{ g/L} \approx 0.310\text{ g/L}
$$

*(Verificación adicional: La concentración en el permeado resulta $C_p = 0.02 \times (0.2 + 0.3096)/2 = 0.0051\text{ g/L}$, lo que representa una recuperación del $99.1\%$ del plásmido en el retentado).*

### Resultado Final (Problema 2)
* **Concentración del plásmido en el retentado ($C_r$):** $0.310\text{ g/L}$[cite: 61, 62, 65, 66, 67, 68, 69]

---

## Problema 3: Concentración por Lotes de una Solución de Polisacárido

### Enunciado
Se pretende concentrar del $2\%$ al $15\%$ en peso una solución de cierto polisacárido. La solución es procesada en un orden de $10\text{ m}^3/\text{día}$. Como el tiempo muerto (descarga, limpieza, etc.) de la unidad es de $4\text{ h}$, el tiempo de operación es de $20\text{ h}$. En laboratorio se realizaron distintas pruebas en una unidad tubular con dimensiones de $0.012 \times 1.2\text{ m}$. Los datos de laboratorio indican que para un cambio de presión $\Delta P$ de $1.5\text{ kg/cm}^2$, el gasto volumétrico en la recirculación es de $8\text{ L/min}$ y el flux en $\text{L/m}^2\cdot\text{h}$ está dado por la expresión:

$$
J = 9 \ln\left(\frac{15}{C_B}\right)
$$

Donde $C_B$ es la concentración del soluto en la solución ($\%$ en peso). Calcule:
a) El área de UF necesaria.
b) El flux promedio.

---

### Procedimiento y Resolución

#### 1. Nota crítica de diseño sobre el límite de concentración
Al evaluar la expresión empírica del flux en la concentración objetivo exacta ($C_{Bf} = 15\%$):

$$
J = 9 \ln\left(\frac{15}{15}\right) = 9 \ln(1) = 0\text{ L/m}^2\cdot\text{h}
$$

Esto indica que $15\%$ en peso es la **concentración de gelificación ($C_g$)** donde el flux se anula y el área requerida tendería a infinito ($\int_{1/15}^{1/2} \frac{dx}{\ln(15x)} \to \infty$). En la práctica de ingeniería de procesos, para evitar la singularidad matemática y la gelificación total en la membrana, se establece la concentración final operativa en **$C_{Bf} = 14\%$ en peso** (un $1\%$ por debajo del punto de gel).

#### 2. Deducción de la ecuación de diseño por lotes
La rapidez con la que disminuye el volumen del lote en el tanque ($V$) es igual al caudal de permeado que cruza la membrana:

$$
-\frac{dV}{dt} = J \cdot A
$$

Por balance de soluto (asumiendo rechazo total, $R = 1$, y densidad aproximadamente constante):

$$
V \cdot C_B = V_0 \cdot C_{B0} \implies V = V_0 C_{B0} \left(\frac{1}{C_B}\right)
$$

Diferenciando respecto a $(1/C_B)$:

$$
dV = V_0 C_{B0} \, d\left(\frac{1}{C_B}\right)
$$

Sustituyendo $dV$ en el balance global y separando variables:

$$
-V_0 C_{B0} \, d\left(\frac{1}{C_B}\right) = J \cdot A \, dt \implies A \, dt = -V_0 C_{B0} \frac{1}{J} \, d\left(\frac{1}{C_B}\right)
$$

Integrando desde $t = 0$ hasta $t = 20\text{ h}$, y desde $1/C_{B0}$ hasta $1/C_{Bf}$ (invirtiendo los límites para eliminar el signo negativo):

$$
A = \frac{V_0 C_{B0}}{t} \int_{\frac{1}{C_{Bf}}}^{\frac{1}{C_{B0}}} \frac{1}{J} \, d\left(\frac{1}{C_B}\right)
$$

#### 3. a) Cálculo del área de UF necesaria ($A$)
Sustituimos los datos ($V_0 = 10\text{ m}^3 = 10,000\text{ L}$, $C_{B0} = 2\%$, $C_{Bf} = 14\%$, $t = 20\text{ h}$) y hacemos el cambio de variable $x = \frac{1}{C_B}$ (por lo que $C_B = \frac{1}{x}$):

$$
A = \frac{(10,000\text{ L})(2\%)}{20\text{ h}} \int_{1/14}^{1/2} \frac{1}{9 \ln(15x)} \, dx
$$

$$
A = \frac{1000}{9} \int_{0.071429}^{0.5} \frac{dx}{\ln(15x)}
$$

Aplicamos una segunda sustitución $u = 15x \implies dx = \frac{du}{15}$, con nuevos límites $u_1 = 15(1/14) = 1.071429$ y $u_2 = 15(0.5) = 7.5$:

$$
A = \frac{1000}{9 \times 15} \int_{1.071429}^{7.5} \frac{du}{\ln(u)} = \frac{1000}{135} \int_{1.071429}^{7.5} \frac{du}{\ln(u)}
$$

Resolviendo la integral logarítmica definida mediante integración numérica (regla de Simpson / cuadratura gaussiana):

$$
\int_{1.071429}^{7.5} \frac{du}{\ln(u)} = 7.03584
$$

Sustituimos el valor de la integral para hallar el área:

$$
A = \frac{1000}{135} (7.03584) = 52.12\text{ m}^2
$$

#### 4. b) Cálculo del flux promedio ($J_{\text{prom}}$)
Calculamos el volumen final concentrado ($V_f$) al alcanzar $14\%$:

$$
V_f = \frac{V_0 C_{B0}}{C_{Bf}} = \frac{(10,000\text{ L})(2\%)}{14\%} = 1,428.57\text{ L}
$$

El volumen total de permeado extraído durante las $20\text{ h}$ es:

$$
V_{\text{permeado}} = V_0 - V_f = 10,000\text{ L} - 1,428.57\text{ L} = 8,571.43\text{ L}
$$

Dividiendo el volumen de permeado entre el área total y el tiempo de operación:

$$
J_{\text{prom}} = \frac{V_{\text{permeado}}}{A \cdot t} = \frac{8,571.43\text{ L}}{(52.12\text{ m}^2)(20\text{ h})} = 8.22\text{ L/m}^2\cdot\text{h}
$$

### Resultados Finales (Problema 3)
* **a) Área de ultrafiltración necesaria ($A$):** $52.12\text{ m}^2$ (operando hasta $14\%$ para evitar gelificación en $15\%$)
* **b) Flux promedio ($J_{\text{prom}}$):** $8.22\text{ L/m}^2\cdot\text{h}$[cite: 46, 47, 48, 49, 50, 51, 52, 53, 54, 55]

---

## Problema 4: Concentración por Lotes de *Bacillus megatherium* en Fibra Hueca

### Enunciado
Al procesar un lote de $5\text{ L}$ de un caldo que contiene $30\text{ g/L}$ de *B. megatherium* en una unidad de fibra hueca de $0.045\text{ m}^2$ de área, la solución se concentra $5.3$ veces en $15\text{ min}$. Determine:
a) La concentración final del caldo.
b) El flux promedio de la operación.

---

### Procedimiento y Resolución

#### 1. Datos del problema
* Volumen inicial del lote ($V_0$): $5\text{ L} = 0.005\text{ m}^3$
* Concentración inicial de biomasa ($C_0$): $30\text{ g/L}$
* Área de membrana de fibra hueca ($A$): $0.045\text{ m}^2$
* Factor de concentración volumétrica ($FCV$): $5.3$
* Tiempo de operación ($t$): $15\text{ min} = 0.25\text{ h} = 900\text{ s}$

#### 2. a) Concentración final del caldo ($C_f$)
Dado que *Bacillus megatherium* es una bacteria de tamaño micrométrico ($\approx 1.5 \times 4\text{ }\mu\text{m}$), la membrana la retiene al $100\%$ (rechazo total, $R = 1$). Al concentrarse la solución $5.3$ veces, el volumen se reduce en esa misma proporción y la concentración aumenta por el mismo factor:

$$
C_f = C_0 \times FCV = \left(30\text{ }\frac{\text{g}}{\text{L}}\right)(5.3) = 159.0\text{ g/L}
$$

#### 3. b) Flux promedio de la operación ($J_{\text{prom}}$)
Primero determinamos el volumen final del concentrado ($V_f$) mediante el balance de biomasa ($V_0 C_0 = V_f C_f$):

$$
V_f = \frac{V_0}{FCV} = \frac{5\text{ L}}{5.3} = 0.9434\text{ L}
$$

Calculamos el volumen neto de permeado ($V_p$) que atravesó las fibras huecas durante los $15\text{ min}$:

$$
V_p = V_0 - V_f = 5\text{ L} - 0.9434\text{ L} = 4.0566\text{ L} = 0.0040566\text{ m}^3
$$

Calculamos el flux promedio en unidades prácticas ($\text{L/m}^2\cdot\text{h}$):

$$
J_{\text{prom}} = \frac{V_p}{A \cdot t} = \frac{4.0566\text{ L}}{(0.045\text{ m}^2)(0.25\text{ h})} = 360.59\text{ L/m}^2\cdot\text{h}
$$

Expresado también en unidades del Sistema Internacional ($\text{m/s}$):

$$
J_{\text{prom}} = \frac{0.0040566\text{ m}^3}{(0.045\text{ m}^2)(900\text{ s})} = 1.00 \times 10^{-4}\text{ m/s}
$$

### Resultados Finales (Problema 4)
* **a) Concentración final del caldo ($C_f$):** $159.0\text{ g/L}$
* **b) Flux promedio ($J_{\text{prom}}$):** $360.59\text{ L/m}^2\cdot\text{h}$ (equivalente a $1.00 \times 10^{-4}\text{ m/s}$)[cite: 44]

---

## Problema 5: Estimación del Coeficiente de Transferencia de Masa en Membranas Tubulares

### Enunciado
La concentración del líquido es de $1.2\%$ de sólidos y la de gelificación del polímero, de $2.5\%$ en peso. La densidad del líquido es de $1,000\text{ kg/m}^3$, la viscosidad de $1.5\text{ mPa}\cdot\text{s}$, y la difusividad del soluto es de $5.6 \times 10^{-11}\text{ m}^2/\text{s}$. Se pretende estimar el coeficiente de transferencia de masa para una instalación de membranas tubulares. La velocidad transversal del fluido es de $2\text{ m/s}$. Los módulos son de haz de tubos de membrana de $2.4\text{ cm}$ de diámetro interior y $2\text{ m}$ de longitud. Determine:
a) El coeficiente de transferencia de masa ($k_c$) que se puede obtener para correlaciones con número de Schmidt superiores a $1,000$ ($Sc > 1,000$) y el flujo de solvente (flux $J$) que tendremos.
b) Compárese los resultados con correlaciones específicas para tubos circulares (y con la regla empírica de Ottens *et al.*).

---

### Procedimiento y Resolución

#### 1. Propiedades del fluido y parámetros adimensionales
* Concentración en el seno del fluido ($C_b$): $1.2\%$ en peso
* Concentración de gelificación ($C_g$): $2.5\%$ en peso
* Densidad ($\rho$): $1,000\text{ kg/m}^3$
* Viscosidad dinámica ($\mu$): $1.5\text{ mPa}\cdot\text{s} = 1.5 \times 10^{-3}\text{ Pa}\cdot\text{s}$ (o $\text{kg/m}\cdot\text{s}$)
* Difusividad del soluto ($D$): $5.6 \times 10^{-11}\text{ m}^2/\text{s}$
* Velocidad transversal o axial en el tubo ($v$): $2.0\text{ m/s}$
* Diámetro interior del tubo ($d$): $2.4\text{ cm} = 0.024\text{ m}$
* Longitud del tubo ($L$): $2.0\text{ m}$

Calculamos el **Número de Reynolds ($Re$)** para determinar el régimen de flujo:

$$
Re = \frac{\rho \, v \, d}{\mu} = \frac{(1,000\text{ kg/m}^3)(2.0\text{ m/s})(0.024\text{ m})}{1.5 \times 10^{-3}\text{ kg/m}\cdot\text{s}} = 32,000
$$

Como $Re = 32,000 > 10,000$, el fluido opera en **régimen turbulento desarrollado**.

Calculamos el **Número de Schmidt ($Sc$)**:

$$
Sc = \frac{\mu}{\rho \, D} = \frac{1.5 \times 10^{-3}\text{ kg/m}\cdot\text{s}}{(1,000\text{ kg/m}^3)(5.6 \times 10^{-11}\text{ m}^2/\text{s})} = 26,785.7
$$

Se verifica que $Sc = 26,786 > 1,000$.

#### 2. a) Coeficiente $k_c$ y flux de solvente ($J$) para $Sc > 1,000$
Para flujo turbulento en conductos con números de Schmidt elevados ($Sc > 1,000$, típico de macromoléculas y polímeros en solución acuosa), se utiliza la **correlación de Deissler** (o Linton-Sherwood modificada):

$$
Sh = \frac{k_c \, d}{D} = 0.023 \, Re^{0.875} \, Sc^{0.25}
$$

Sustituimos $Re$ y $Sc$:

$$
Sh = 0.023 \, (32,000)^{0.875} \, (26,785.7)^{0.25}
$$

Calculamos cada potencia:
* $(32,000)^{0.875} = 8,756.34$
* $(26,785.7)^{0.25} = 12.793$

$$
Sh = 0.023 \times 8,756.34 \times 12.793 = 2,576.4
$$

Despejamos el coeficiente de transferencia de masa ($k_c$):

$$
k_c = \frac{Sh \cdot D}{d} = \frac{(2,576.4)(5.6 \times 10^{-11}\text{ m}^2/\text{s})}{0.024\text{ m}} = 6.01 \times 10^{-6}\text{ m/s}
$$

Calculamos el **flujo de solvente (flux limitante $J$)** en condiciones de gelificación utilizando la teoría de la película:

$$
J = k_c \ln\left(\frac{C_g}{C_b}\right) = (6.01 \times 10^{-6}\text{ m/s}) \ln\left(\frac{2.5}{1.2}\right)
$$

$$
J = (6.01 \times 10^{-6}\text{ m/s})(0.73397) = 4.41 \times 10^{-6}\text{ m/s}
$$

Convertido a unidades prácticas de membrana ($\text{L/m}^2\cdot\text{h}$):

$$
J = (4.41 \times 10^{-6}\text{ m/s})(1000\text{ L/m}^3)(3600\text{ s/h}) = 15.88\text{ L/m}^2\cdot\text{h}
$$

#### 3. b) Comparación con correlaciones específicas para tubos circulares
Para tubos circulares en régimen turbulento estándar, aplicamos la **correlación clásica de Dittus-Boelter** (analogía de Chilton-Colburn para transferencia de masa):

$$
Sh = \frac{k_c \, d}{D} = 0.023 \, Re^{0.8} \, Sc^{0.33}
$$

Evaluamos las potencias:
* $(32,000)^{0.8} = 4,020.43$
* $(26,785.7)^{0.33} = 28.865$

$$
Sh = 0.023 \times 4,020.43 \times 28.865 = 2,669.1
$$

Despejando $k_c$:

$$
k_c = \frac{(2,669.1)(5.6 \times 10^{-11}\text{ m}^2/\text{s})}{0.024\text{ m}} = 6.23 \times 10^{-6}\text{ m/s}
$$

Y el flux resultante con Dittus-Boelter es:

$$
J = (6.23 \times 10^{-6}\text{ m/s}) \ln\left(\frac{2.5}{1.2}\right) = 4.57 \times 10^{-6}\text{ m/s} = 16.46\text{ L/m}^2\cdot\text{h}
$$

*(Nota comparativa: Si se contrasta adicionalmente con la regla empírica de Ottens et al. (2011), $k_c / v \approx 10^{-5} \implies k_c = 2.0 \times 10^{-5}\text{ m/s}$, la estimación empírica sobreestima aproximadamente 3.2 veces el valor teórico debido a que no penaliza la baja difusividad del polímero).*

### Resumen Comparativo (Problema 5)

| Modelo / Correlación | Ecuación Utilizada | $Sh$ | $k_c$ (m/s) | Flux $J$ (m/s) | Flux $J$ (L/m²·h) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **a) Turbulento ($Sc > 1,000$)** | $Sh = 0.023 Re^{0.875} Sc^{0.25}$ | $2,576$ | $6.01 \times 10^{-6}$ | $4.41 \times 10^{-6}$ | $15.88$ |
| **b) Tubos circulares (Dittus-Boelter)** | $Sh = 0.023 Re^{0.8} Sc^{0.33}$ | $2,669$ | $6.23 \times 10^{-6}$ | $4.57 \times 10^{-6}$ | $16.46$ |
| **Diferencia relativa** | — | $+3.6\%$ | $+3.6\%$ | $+3.6\%$ | $+3.6\%$ |

Ambos modelos teóricos concuerdan estrechamente (diferencia menor al $4\%$), confirmando la consistencia del diseño hidráulico del módulo tubular[cite: 34, 44].

---

## Problema 6: Concentración de Interferón en Módulos de Fibra Hueca

### Enunciado
En la concentración de una solución de Interferón utilizando módulos de fibra hueca, se obtuvieron los siguientes datos:

| Concentración de soluto $C$ (mg/mL) | 5 | 10 | 20 | 30 | 40 | 50 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Flux $J$ ($\text{mL/cm}^2\cdot\text{s}$) $\times 10^{-5}$** | 15.1 | 12.0 | 11.0 | 8.5 | 7.0 | 6.5 |

Determine:
a) El coeficiente de transferencia de masa ($k$).
b) La concentración de gel del interferón ($C_g$).

---

### Procedimiento y Resolución

#### 1. Conversión de unidades y linealización de datos
Primero convertimos el flux $J$ de $\text{mL/cm}^2\cdot\text{s}$ a unidades consistentes del Sistema Internacional ($\text{m/s}$ o $\text{m}^3/\text{m}^2\cdot\text{s}$), sabiendo que $1\text{ mL} = 1\text{ cm}^3$:

$$
1\text{ }\frac{\text{mL}}{\text{cm}^2\cdot\text{s}} = 1\text{ }\frac{\text{cm}^3}{\text{cm}^2\cdot\text{s}} = 1\text{ }\frac{\text{cm}}{\text{s}} = 10^{-2}\text{ }\frac{\text{m}}{\text{s}}
$$

Por lo tanto, el factor de conversión es:

$$
J\text{ (m/s)} = \left(J_{\text{tabla}} \times 10^{-5}\text{ }\frac{\text{cm}}{\text{s}}\right) \left(\frac{1\text{ m}}{100\text{ cm}}\right) = J_{\text{tabla}} \times 10^{-7}\text{ m/s}
$$

*(Nota: Las concentraciones $C$ en $\text{mg/mL}$ son numéricamente idénticas a $\text{kg/m}^3$ o $\text{g/L}$, y como entran dentro de un logaritmo adimensional $\ln(C_g/C_b)$, conservan sus unidades originales).*

Construimos la tabla de linealización $J$ vs. $\ln(C)$:

| Punto ($i$) | $C_b$ (mg/mL) | $x_i = \ln(C_b)$ | $J$ ($\times 10^{-5}$ cm/s) | $y_i = J$ (m/s) |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 5 | 1.60944 | 15.1 | $1.51 \times 10^{-6}$ |
| 2 | 10 | 2.30259 | 12.0 | $1.20 \times 10^{-6}$ |
| 3 | 20 | 2.99573 | 11.0 | $1.10 \times 10^{-6}$ |
| 4 | 30 | 3.40120 | 8.5 | $8.50 \times 10^{-7}$ |
| 5 | 40 | 3.68888 | 7.0 | $7.00 \times 10^{-7}$ |
| 6 | 50 | 3.91202 | 6.5 | $6.50 \times 10^{-7}$ |

#### 2. Regresión lineal por mínimos cuadrados
Aplicamos el modelo linealizado de polarización por gelificación:

$$
J = -k \ln(C_b) + k \ln(C_g) \implies y = m x + b
$$

Calculamos las sumatorias para $n = 6$ puntos:
* $\sum x_i = 17.90986$
* $\sum y_i = 6.01 \times 10^{-6}\text{ m/s}$
* $\sum x_i^2 = 57.16956$
* $\sum x_i y_i = 1.65319 \times 10^{-5}$

Calculamos la pendiente ($m$):

$$
m = \frac{n \sum (x_i y_i) - (\sum x_i)(\sum y_i)}{n \sum (x_i^2) - (\sum x_i)^2}
$$

$$
m = \frac{6(1.65319 \times 10^{-5}) - (17.90986)(6.01 \times 10^{-6})}{6(57.16956) - (17.90986)^2}
$$

$$
m = \frac{9.91914 \times 10^{-5} - 1.07638 \times 10^{-4}}{343.01736 - 320.76309} = \frac{-8.44686 \times 10^{-6}}{22.25427} = -3.7956 \times 10^{-7}\text{ m/s}
$$

Calculamos la ordenada al origen ($b$):

$$
b = \frac{\sum y_i - m \sum x_i}{n} = \frac{6.01 \times 10^{-6} - (-3.7956 \times 10^{-7})(17.90986)}{6}
$$

$$
b = \frac{6.01 \times 10^{-6} + 6.79787 \times 10^{-6}}{6} = \frac{1.28079 \times 10^{-5}}{6} = 2.1346 \times 10^{-6}\text{ m/s}
$$

*(Coeficiente de determinación: $R^2 = 0.967$).*

#### 3. a) Coeficiente de transferencia de masa ($k$)
De la pendiente de la recta ($m = -k$):

$$
k = 3.80 \times 10^{-7}\text{ m/s} \quad \left(\text{o } 3.80 \times 10^{-5}\text{ cm/s}\right)
$$

#### 4. b) Concentración de gel del interferón ($C_g$)
De la ordenada al origen ($b = k \ln(C_g)$):

$$
\ln(C_g) = \frac{b}{k} = \frac{2.1346 \times 10^{-6}\text{ m/s}}{3.7956 \times 10^{-7}\text{ m/s}} = 5.6239
$$

Aplicando la función exponencial en ambos lados:

$$
C_g = e^{5.6239} = 276.97\text{ mg/mL} \approx 277\text{ mg/mL}
$$

### Resultados Finales (Problema 6)
* **a) Coeficiente de transferencia de masa ($k$):** $3.80 \times 10^{-7}\text{ m/s}$ ($3.80 \times 10^{-5}\text{ cm/s}$)
* **b) Concentración de gel del interferón ($C_g$):** $277.0\text{ mg/mL}$ (equivalente a $277.0\text{ kg/m}^3$)[cite: 44]
