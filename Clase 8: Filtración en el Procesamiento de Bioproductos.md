# 🕸️ Filtración en el Procesamiento de Bioproductos

La filtración es una operación unitaria fundamental donde separamos partículas sólidas suspendidas en un fluido haciéndolos pasar a través de un medio poroso permeable mediante un gradiente de presión.

## 🔍 Modalidades de Filtración

Dependiendo de dónde queden atrapados los sólidos y de la dirección del flujo respecto al medio filtrante, distinguimos tres configuraciones principales:

* **Filtración convencional (con formación de torta):** Los sólidos se retienen sobre la superficie del medio filtrante, acumulándose poco a poco hasta formar una capa o pasta llamada *torta*.
* **Filtración de lecho profundo:** Los sólidos penetran en la matriz empacada y se quedan atrapados *dentro* del medio filtrante.
* **Filtración por membrana (Flujo tangencial):** Se emplean membranas con poros muy pequeños operando con un flujo paralelo a la superficie. Esto evita que se acumule una torta gruesa, manteniendo el flujo estable y logrando concentrar el caldo (retenido) mientras pasa el líquido limpio (permeado).

```text
Esquema Comparativo de Flujo

[Filtración Convencional / Dead-End]      [Filtración Tangencial / Cross-Flow]
       Alimentación (Feed)                       Alimentación ──► ──────────────► Retenido
               │                                                    ══════════════ (Membrana)
               ▼                                                    │     │      │
       ═══════════════════ (Torta)                                  ▼     ▼      ▼
       ─────────────────── (Medio)                                Permeado (Filtrado)
         │      │      │
         ▼      ▼      ▼
       Permeado (Filtrado)
```

---

## 🧱 Filtración Convencional y Ley de Darcy

Cuando se forma una torta de espesor $L$ sobre el medio filtrante, el flujo del líquido está gobernado por la **Ley de Darcy** (1856). Para lechos cortos donde despreciamos los efectos de la gravedad, la velocidad superficial de filtración ($v$) es proporcional al gradiente de presión ($\Delta P$) e inversamente proporcional a la viscosidad ($\mu$) y al espesor del lecho ($\ell$):

$$v = \frac{k \Delta P}{\mu \ell}$$

Donde $k$ es la permeabilidad del medio poroso. En la práctica, es mucho más fácil medir el volumen de filtrado recolectado ($V$) respecto al tiempo ($t$) sobre un área de filtración ($A$):

$$v = \frac{1}{A} \frac{dV}{dt}$$

Si agrupamos las propiedades geométricas del lecho y la permeabilidad en términos de **resistencia hidráulica** ($R$), la ecuación general de filtración queda así:

$$\frac{1}{A} \frac{dV}{dt} = \frac{\Delta P}{\mu R}$$

La resistencia total ($R$) es la suma de dos resistencias en serie: la resistencia de la torta acumulada ($R_t$) y la resistencia propia del medio filtrante ($R_m$):

$$R = R_t + R_m$$

$$\frac{1}{A} \frac{dV}{dt} = \frac{\Delta P}{\mu (R_t + R_m)}$$

---

## ⏳ Filtración de Lecho Profundo

Se utiliza principalmente para procesar suspensiones diluidas, removiendo bacterias, coloides y restos celulares (muy común en la clarificación de caldos de anticuerpos monoclonales, remoción de ADN y como pre-filtro para proteger membranas esterilizantes).

La disminución de la concentración de partículas ($C$) a lo largo de la profundidad del lecho ($z$) se modela mediante una cinética de primer orden:

$$\frac{dC}{dz} = -\left[ \frac{a(1 - \varepsilon)}{d_e} \right] C$$

Integrando desde la entrada ($z = 0$, $C = C_0$) hasta la salida del lecho ($z = L$, $C = C_e$), obtenemos la fracción de partículas que logran atravesar el filtro sin ser retenidas:

$$\frac{C_e}{C_0} = \exp\left[ -\frac{a(1 - \varepsilon)L}{d_e} \right]$$

Donde:
* $C_0, C_e$ = Concentración de sólidos a la entrada y a la salida, respectivamente
* $\varepsilon$ = Porosidad del lecho empacado
* $d_e$ = Diámetro equivalente de las partículas del empaque
* $L$ = Longitud o altura total del lecho
* $a$ = Coeficiente empírico de eficiencia de captura (depende del flujo y de las interacciones partícula-medio)

---

## ⚙️ Filtración por Lotes (Batch)

A nivel industrial, existen dos formas principales de operar un filtro por lotes con formación de torta:

| Parámetro | Caída de Presión Constante ($\Delta P = \text{cte}$) | Flujo Constante ($Q = \text{cte}$) |
| :--- | :--- | :--- |
| **Comportamiento del Flujo** | El flujo disminuye gradualmente conforme crece el espesor de la torta. | El flujo se mantiene fijo gracias a bombas de desplazamiento positivo. |
| **Comportamiento de la Presión** | Se mantiene constante durante toda la corrida. | La caída de presión aumenta continuamente para vencer la resistencia de la torta. |
| **Aplicación Principal** | Muy útil a nivel laboratorio para obtener parámetros experimentales de diseño ($V$ vs $t$). | Operación estándar de alimentación continua con bombas industriales. |

### Modelado de Tortas Incompresibles a $\Delta P$ Constante

En una torta incompresible (cuya porosidad no cambia aunque aumente la presión), la resistencia de la torta ($R_t$) es directamente proporcional a la masa de sólidos secos depositados por unidad de área ($w$):

$$R_t = \alpha w$$

Sabiendo que $w = \rho_o \left(\frac{V}{A}\right)$, donde $\rho_o$ es la masa de sólidos secos depositados por unidad de volumen de filtrado y $\alpha$ es la **resistencia específica de la torta**:

$$R_t = \alpha \rho_o \left(\frac{V}{A}\right)$$

Sustituyendo $R_t$ en nuestra ecuación general de velocidad de filtración:

$$\frac{1}{A} \frac{dV}{dt} = \frac{\Delta P}{\mu \left[ \alpha \rho_o \left(\frac{V}{A}\right) + R_m \right]}$$

Despejando el caudal volumétrico ($\frac{dV}{dt}$):

$$\frac{dV}{dt} = \frac{A \Delta P}{\mu \left[ \alpha \rho_o \left(\frac{V}{A}\right) + R_m \right]}$$

Al integrar esta ecuación diferencial desde el inicio de la filtración ($t = 0, V = 0$) hasta un tiempo $t$ y volumen $V$ (considerando $\Delta P$, $\mu$, $\alpha$ y $\rho_o$ constantes), llegamos a la **ecuación linealizada de filtración**:

$$\frac{A t}{V} = \left( \frac{\mu \alpha \rho_o}{2 \Delta P} \right) \frac{V}{A} + \frac{\mu R_m}{\Delta P}$$

*Nota práctica:* Esta última ecuación tiene la forma de una línea recta ($y = m x + b$), donde al graficar $\frac{A t}{V}$ contra $\frac{V}{A}$, la pendiente nos permite calcular experimentalmente la resistencia específica de la torta ($\alpha$) y la ordenada al origen nos da la resistencia del medio filtrante ($R_m$).
