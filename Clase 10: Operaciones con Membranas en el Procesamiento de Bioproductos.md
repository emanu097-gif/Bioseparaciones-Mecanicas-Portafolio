# 🧬 Operaciones con Membranas en el Procesamiento de Bioproductos

Las membranas son barreras semipermeables delgadas que permiten fraccionar mezclas complejas a nivel microscópico y molecular. Dependiendo de la selectividad que busquemos, sirven para separar sistemas partícula-líquido, partícula-soluto, soluto-solvente o incluso soluto-soluto.

En la industria biotecnológica son indispensables para concentrar productos, esterilizar caldos sin aplicar calor, fraccionar proteínas, desalinizar, purificar y clarificar corrientes.

---

## 🔍 1. Fundamentos, Estructura y Mecanismos de Transporte

Al diseñar o seleccionar una operación con membranas, debemos evaluar las propiedades críticas de la especie que queremos retener o dejar pasar:
* Tamaño del soluto
* Carga electrostática
* Difusividad
* Forma geométrica del soluto

### Mecanismos de Transferencia de Materia
El transporte a través de la barrera ocurre por dos fuerzas impulsoras principales:
* **Convección:** El flujo es arrastrado por una diferencia de presión aplicada a través de la barrera (**presión transmembranal**). Los cambios de presión gobiernan la velocidad del proceso.
* **Difusión:** El transporte ocurre de forma espontánea debido a un **gradiente de concentración** entre ambos lados de la membrana.

### Clasificación Estructural y Comercial
* **Por su morfología interna:**
  * **Simétricas (isotrópicas):** Tienen una estructura uniforme en todo su espesor (pueden ser densas o porosas).
  * **Asimétricas (anisotrópicas):** Constan de una capa activa muy delgada (densa o microporosa) fusionada sobre una capa de soporte más gruesa y altamente porosa que le da resistencia mecánica.
* **Por su geometría comercial:** Se fabrican en módulos de **hojas planas**, **tubulares** y de **fibras huecas** (donde el permeado fluye radialmente hacia afuera mientras el retenido avanza axialmente).

---

## 📊 2. Clasificación de los Procesos de Membrana

Cada proceso opera en un rango distinto de tamaño de poro (o exclusión molecular) y presión transmembranal:

| Proceso | Abertura / Corte (MWCO) | Presión Típica | Fuerza Impulsora y Aplicaciones Principales |
| :--- | :--- | :--- | :--- |
| **Microfiltración (MF)** | 0.05 – 1 µm | 1 – 50 psi | **Presión.** Retención de células intactas, bacterias, restos celulares y emulsiones. Suele usar membranas simétricas. |
| **Ultrafiltración (UF)** | 1 – 100 nm (1 a 1,000 kDa) | 10 – 100 psi | **Presión.** Exclusión molecular para retener proteínas, anticuerpos, polisacáridos, virus y cuerpos de inclusión. Usa membranas asimétricas. |
| **Diafiltración** | 1 – 100 nm | 10 – 100 psi | **Presión.** Lavado de sales o contaminantes del retenido (ej. remoción de sulfato de amonio) y cambio de tampón antes o después de cromatografía. |
| **Nanofiltración (NF)** | 1 – 10 nm | 40 – 200 psi | **Presión.** Separación de sales divalentes y moléculas orgánicas pequeñas. Usa membranas asimétricas. |
| **Ósmosis Inversa (OI)** | 0.3 – 1 nm (menor a 1 kDa) | 200 – 300 psi | **Presión.** Retiene prácticamente todas las especies disueltas dejando pasar solo agua. Útil para potabilización y concentración de azúcares o antibióticos. |
| **Diálisis** | menor a 5 nm | — | **Gradiente de concentración.** Separación difusiva de solutos pequeños (ej. hemodiálisis). |
| **Electrodiálisis** | menor a 5 nm | — | **Potencial eléctrico.** Remoción de iones y sales disueltas en tratamiento de aguas. |

> **Nota sobre el MWCO (Molecular Weight Cut-Off):** Es el corte molecular que define la selectividad de la membrana. Por ejemplo, una membrana con un MWCO de 10 kDa retendrá eficazmente macromoléculas con peso molecular igual o superior a 10 kDa.

---

## ⚙️ 3. Presión Transmembranal (PTM) y Flujo Tangencial

En la operación en flujo tangencial (*cross-flow*), el caldo circula paralelo a la membrana para barrer los sólidos y evitar que se forme una torta gruesa (a diferencia de la filtración convencional o *dead-end*, donde el flux cae continuamente hasta detenerse).

```text
Esquema de Operación en Flujo Tangencial (Cross-Flow)

   Alimentación (Pi) ─────────────────────────► Retenido / Concentrado (Po)
                     ═════════════════════════  (Membrana)
                         │       │       │
                         ▼       ▼       ▼
                        Permeado / Filtrado (Pp)
```

Como el fluido pierde presión por fricción a lo largo del módulo (de $P_i$ a $P_o$), la **Presión Transmembranal ($\Delta P$ o PTM)** se calcula usando el promedio entre la entrada y la salida respecto a la presión del lado del permeado ($P_p$):

$$
\Delta P = \frac{P_i + P_o}{2} - P_p
$$

Cuando trabajamos con soluciones concentradas de macromoléculas, la presión osmótica ($\Pi$) del lado de la alimentación se opone al paso del solvente. La presión efectiva de transporte se corrige restando la diferencia de presión osmótica ($\Delta \Pi$):

$$
\Delta P_{\text{efectiva}} = (P_m - P_p) - (\Pi_F - \Pi_p) = (P_F - P_p) - \Delta \Pi
$$

*(Si el rechazo de la macromolécula es total, $R = 1$, y los solutos pequeños pasan libremente, $R = 0$, la presión osmótica del permeado debida a la macromolécula se considera nula: $\Pi_p = 0$).*

---

## 📉 4. Flux de Permeado, Ensuciamiento (Fouling) y Polarización

### Modelo de Flujo de Poro e Hidráulica de Membrana
Suponiendo una membrana ideal con poros cilíndricos paralelos de longitud $l_p$ y diámetro $d_p$, el **flux volumétrico de permeado ($J_v$)** (en m³/m²·s o m/s) se rige por la ecuación de Hagen-Poiseuille:

$$
J_v = \frac{\varepsilon_m d_p^2 \Delta P}{32 \mu l_p}
$$

Donde $\varepsilon_m$ es la porosidad de la membrana y $\mu$ la viscosidad del fluido. Como las membranas reales tienen estructuras tortuosas, agrupamos sus propiedades geométricas en la **resistencia hidráulica intrínseca de la membrana ($R_m$)** (o $R_m'$):

$$
J_v = \frac{\Delta P}{R_m'}
$$

### Polarización por Concentración y Capa Gel
Durante la operación, el flux decae con el tiempo debido al ensuciamiento (*fouling*), que puede ser **externo** (bloqueo en la superficie) o **interno** (adsorción dentro de los poros).

Además, al retener macromoléculas cerca de la superficie, se forma una capa límite muy concentrada conocida como **polarización por concentración**. Esta capa genera una resistencia hidráulica adicional ($R_{cp}$) y aumenta la presión osmótica local ($\Delta \Pi$):

$$
J_v = \frac{\Delta P - \Delta \Pi}{R_m + R_{cp}}
$$

Si la concentración en la pared alcanza el límite de solubilidad o gelificación ($C_g$), se solidifica una **capa gel** sobre la membrana con resistencia propia ($R_g$):

$$
J_v = \frac{\Delta P - \Delta \Pi}{R_m + R_{cp} + R_g}
$$

### Perfil de Flux vs. Presión (Flux Limitante)
* **A bajas presiones:** El flux aumenta linealmente con la PTM (zona controlada por la presión).
* **A presiones intermedias:** La polarización por concentración frena el crecimiento lineal.
* **A altas presiones:** Se consolida la capa gel. Subir más la presión solo compacta el gel y aumenta $R_g$, por lo que el flux se estanca en una meseta constante llamada **flux limitante ($J_{\text{lim}}$)** (zona independiente de la presión).

### Balance de Masa en la Capa Límite (Teoría de la Película)
En estado estacionario, el transporte convectivo de soluto hacia la membrana ($J_v C$) se equilibra con el soluto que logra cruzar al permeado ($J_v C_p$) más el soluto que regresa al seno del fluido por retrodifusión ($-D \frac{dC}{dx}$):

$$
J_v C - J_v C_p + D \frac{dC}{dx} = 0
$$

Integrando a través del espesor de la capa límite de polarización ($\delta_b$), desde la superficie de la membrana ($x = 0$, $C = C_w$) hasta el seno de la alimentación ($x = \delta_b$, $C = C_b$), obtenemos la ecuación de polarización por concentración:

$$
J_v = k \ln\left( \frac{C_w - C_p}{C_b - C_p} \right)
$$

Donde $k = \frac{D}{\delta_b}$ es el **coeficiente de transferencia de masa**. 

Para un sistema con **rechazo total** ($C_p = 0$), la ecuación se simplifica a:

$$
J_v = k \ln\left( \frac{C_w}{C_b} \right)
$$

*(Nota de diseño: Cuando se alcanza la concentración de gelificación en la pared, $C_w = C_g$, la ecuación permite determinar el flux limitante $J_{\text{lim}} = k \ln(C_g / C_b)$. Al graficar $J_{\text{lim}}$ contra $\ln(C_b)$ a distintas velocidades de flujo, obtenemos líneas rectas cuya pendiente negativa equivale a $-k$ y todas convergen en el eje horizontal en $\ln(C_g)$).*[cite: 34]
