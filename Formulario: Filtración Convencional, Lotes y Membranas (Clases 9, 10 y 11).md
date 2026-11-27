#  Formulario: Filtración Convencional, Lotes y Membranas (Clases 9, 10 y 11)

Aquí tienes todas las ecuaciones de las últimas tres clases agrupadas por tema, con sus variables y unidades en Sistema Internacional listas para copiar y pegar en tu repositorio o imprimir para estudiar.

---

## 1. Filtración Convencional y Lecho Profundo (Clase 9)

### Ley de Darcy y Velocidad de Filtración
* **Ley de Darcy (medios porosos, gravedad despreciable):**
$$v = \frac{k \Delta P}{\mu \ell}$$

* **Velocidad superficial en función del volumen recolectado ($V$):**
$$v = \frac{1}{A} \frac{dV}{dt}$$

* **Ecuación general con resistencias en serie ($R = R_t + R_m$):**
$$\frac{1}{A} \frac{dV}{dt} = \frac{\Delta P}{\mu (R_t + R_m)}$$

### Filtración de Lecho Profundo
* **Ecuación diferencial de remoción en el lecho:**
$$\frac{dC}{dz} = -\left[ \frac{a(1 - \varepsilon)}{d_e} \right] C$$

* **Fracción de sólidos a la salida del lecho ($z = L$):**
$$\frac{C_e}{C_0} = \exp\left[ -\frac{a(1 - \varepsilon)L}{d_e} \right]$$

| Variable | Significado | Unidades (SI) |
| :--- | :--- | :--- |
| $v$ | Velocidad superficial de filtración | m/s |
| $k$ | Permeabilidad del lecho poroso | m² |
| $\Delta P$ | Caída de presión | Pa |
| $\mu$ | Viscosidad dinámica del fluido | Pa·s |
| $\ell, L$ | Espesor de la torta o altura del lecho | m |
| $A$ | Área transversal de filtración | m² |
| $V$ | Volumen acumulado de filtrado | m³ |
| $t$ | Tiempo de filtración | s |
| $R_t, R_m$ | Resistencia de la torta y del medio filtrante | 1/m |
| $C_0, C_e$ | Concentración de partículas a la entrada y salida | kg/m³ |
| $\varepsilon$ | Porosidad del lecho empacado | Adimensional |
| $d_e$ | Diámetro equivalente del material de empaque | m |
| $a$ | Coeficiente de eficiencia de captura | Adimensional |

---

## 2. Filtración por Lotes (Batch) (Clase 10)

### Tortas Incompresibles a Caída de Presión Constante (ΔP = cte)
* **Resistencia específica de la torta:**
$$R_t = \alpha w = \alpha \rho_o \left(\frac{V}{A}\right)$$

* **Ecuación diferencial de caudal:**
$$\frac{dV}{dt} = \frac{A \Delta P}{\mu \left[ \alpha \rho_o \left(\frac{V}{A}\right) + R_m \right]}$$

* **Ecuación linealizada general ($y = mx + b$):**
$$\frac{A t}{V} = \left( \frac{\mu \alpha \rho_o}{2 \Delta P} \right) \frac{V}{A} + \frac{\mu R_m}{\Delta P}$$

* **Pendiente ($m$) y Ordenada al origen ($b$):**
$$m = \frac{\mu \alpha \rho_o}{2 \Delta P} \qquad ; \qquad b = \frac{\mu R_m}{\Delta P}$$

* **Caso A: Resistencia del medio despreciable ($R_m \approx 0$):**
$$\frac{A t}{V} = \left( \frac{\mu \alpha \rho_o}{2 \Delta P} \right) \frac{V}{A}$$

* **Caso B: Arranque a flujo constante hasta $(t_s, V_s)$ y luego $\Delta P = \text{cte}$:**
$$\frac{(t - t_s) A}{(V - V_s)} = \frac{\mu \alpha \rho_o}{2 \Delta P} \frac{(V + V_s)}{A} + \frac{\mu R_m}{\Delta P}$$

### Tortas Compresibles a Caída de Presión Constante (ΔP = cte)
* **Correlación de resistencia específica ($\alpha$) con la presión:**
$$\alpha = \alpha' \Delta P^s$$

* **Ecuación linealizada para tortas compresibles:**
$$\frac{A t}{V} = \left( \frac{\mu \alpha' \rho_o}{2 \Delta P^{1 - s}} \right) \frac{V}{A} + \frac{\mu R_m}{\Delta P}$$

### Filtración a Velocidad de Flujo Constante (Q = cte)
* **Caudal volumétrico constante:**
$$Q = \frac{A \Delta P(t)}{\mu \left( R_m + \frac{\alpha C_s Q t}{A} \right)}$$

* **Caída de presión en función del tiempo:**
$$\Delta P(t) = \frac{\mu \alpha C_s Q^2 t}{A^2} + \frac{\mu Q R_m}{A}$$

* **Si $R_m \approx 0$:**
$$\Delta P(t) = \frac{\mu \alpha C_s Q^2 t}{A^2}$$

| Variable | Significado | Unidades (SI) |
| :--- | :--- | :--- |
| $w$ | Masa de sólidos secos depositados por unidad de área | kg/m² |
| $\alpha$ | Resistencia específica de la torta | m/kg |
| $\alpha'$ | Constante empírica de compresibilidad | $\text{m}/(\text{kg}\cdot\text{Pa}^s)$ |
| $s$ | Índice de compresibilidad ($0$ incompresible a $0.8$ muy compresible) | Adimensional |
| $\rho_o, C_s$ | Masa de sólidos secos por unidad de volumen de filtrado | kg/m³ |
| $t_s, V_s$ | Tiempo y volumen en el punto de cambio a presión constante | s, m³ |
| $Q$ | Caudal volumétrico constante | m³/s |

---

## 3. Operaciones con Membranas (Clase 11)

### Presión Transmembranal (PTM)
* **Presión transmembranal promedio (flujo tangencial):**
$$\Delta P = \frac{P_i + P_o}{2} - P_p$$

* **Presión transmembranal efectiva (corregida por presión osmótica):**
$$\Delta P_{\text{ef}} = (P_m - P_p) - (\Pi_F - \Pi_p) = (P_F - P_p) - \Delta \Pi$$

### Modelos de Flux de Permeado
* **Modelo ideal de flujo de poro (Hagen-Poiseuille):**
$$J_v = \frac{\varepsilon_m d_p^2 \Delta P}{32 \mu l_p}$$

* **Flux en función de la resistencia intrínseca de la membrana:**
$$J_v = \frac{\Delta P}{R_m'}$$

* **Flux con polarización por concentración:**
$$J_v = \frac{\Delta P - \Delta \Pi}{R_m + R_{cp}}$$

* **Flux con polarización por concentración y formación de capa gel:**
$$J_v = \frac{\Delta P - \Delta \Pi}{R_m + R_{cp} + R_g}$$

### Teoría de la Película (Capa Límite de Polarización)
* **Balance diferencial de masa en estado estacionario:**
$$J_v C - J_v C_p + D \frac{dC}{dx} = 0$$

* **Ecuación integrada de polarización por concentración:**
$$J_v = k \ln\left( \frac{C_w - C_p}{C_b - C_p} \right)$$

* **Coeficiente de transferencia de masa ($k$):**
$$k = \frac{D}{\delta_b}$$

* **Flux con rechazo total ($C_p = 0$):**
$$J_v = k \ln\left( \frac{C_w}{C_b} \right)$$

* **Flux limitante ($J_{\text{lim}}$) al alcanzar concentración de gel ($C_w = C_g$):**
$$J_{\text{lim}} = k \ln\left( \frac{C_g}{C_b} \right)$$

| Variable | Significado | Unidades (SI) |
| :--- | :--- | :--- |
| $P_i, P_o$ | Presión de entrada (alimentación) y salida (retenido) | Pa |
| $P_p$ | Presión en el lado del permeado | Pa |
| $\Pi_F, \Pi_p$ | Presión osmótica en la alimentación y en el permeado | Pa |
| $J_v$ | Flux volumétrico de permeado ($Q_p / A$) | m/s (o m³/m²·s) |
| $\varepsilon_m$ | Porosidad superficial de la membrana | Adimensional |
| $d_p, l_p$ | Diámetro promedio y longitud del poro | m |
| $R_m'$ | Resistencia hidráulica de la membrana (incluye viscosidad) | Pa·s/m |
| $R_{cp}, R_g$ | Resistencia de polarización por concentración y de capa gel | Pa·s/m |
| $D$ | Difusividad del soluto en el solvente | m²/s |
| $\delta_b$ | Espesor de la capa límite de polarización | m |
| $k$ | Coeficiente de transferencia de masa | m/s |
| $C_b, C_w, C_p$ | Concentración en el seno del fluido, en la pared y en el permeado | kg/m³ (o g/L) |
| $C_g$ | Concentración de gelificación del soluto en la membrana | kg/m³ (o g/L) |
