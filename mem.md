# 🧬 Tecnología de Membranas: Materiales, Aplicaciones y Equipos Industriales

En el diseño y escalamiento de operaciones de separación por membranas dentro de la industria biotecnológica, seleccionar la barrera y el módulo adecuados determina el rendimiento de recuperación, la vida útil del sistema y el control del ensuciamiento (*fouling*).

---

## 🔬 1. Características y Materiales de las Membranas

Las membranas industriales se fabrican a partir de **polímeros sintéticos** o **materiales inorgánicos (cerámicos y metálicos)**. La elección depende de la compatibilidad química con el caldo de cultivo, la resistencia térmica (esterilización con vapor o CIP) y la tendencia a adsorber proteínas.

### Materiales Poliméricos (Orgánicos)
Son los más utilizados por su bajo costo y facilidad de manufactura en distintas geometrías:

| Material | Abreviatura | Rango de pH | Temp. Máx. | Características y Comportamiento en Bioprocesos |
| :--- | :---: | :---: | :---: | :--- |
| **Polietersulfona / Polisulfona** | PES / PSU | 1 – 14 | 80 – 125 °C | Estándar en biotecnología (UF y MF). Alta resistencia química y térmica; hidrofóbicas de base, pero se modifican superficialmente para reducir la adsorción de proteínas. |
| **Fluoruro de polivinilideno** | PVDF | 1 – 11 | 80 – 100 °C | Excelente resistencia a oxidantes (hipoclorito) y solventes. Muy usada en microfiltración y biorreactores de membrana (MBR). |
| **Celulosa regenerada / Acetato de celulosa** | RC / CA | 3 – 8 (CA)<br>1 – 12 (RC) | 30 – 50 °C | Extremadamente hidrofílicas; presentan el **menor ensuciamiento por proteínas** (*low protein binding*), ideales para purificación de anticuerpos y enzimas sensibles, aunque son frágiles ante químicos agresivos. |
| **Poliamida aromática (Película delgada)** | PA (TFC) | 2 – 11 | 45 – 50 °C | Capa activa ultradelgada sobre soporte de polisulfona. Es el material dominante en **Nanofiltración y Ósmosis Inversa** por su altísimo rechazo de sales, pero es muy sensible al cloro libre. |
| **Politetrafluoroetileno** | PTFE | 0 – 14 | 130 – 260 °C | Hidrofóbico por naturaleza e inerte químicamente; se usa para filtración estéril de gases/aire en fermentadores y solventes orgánicos. |

### Materiales Inorgánicos (Cerámicos)
Fabricados con óxidos metálicos como **alúmina ($\text{Al}_2\text{O}_3$)**, **zirconia ($\text{ZrO}_2$)** o **titania ($\text{TiO}_2$)** sinterizados sobre soportes macroporosos:
* **Ventajas:** Soportan pH de 0 a 14, temperaturas superiores a 300 °C (esterilización directa en autoclave o vapor *in situ*), presiones elevadas y retrolavados agresivos sin deformarse.
* **Desventajas:** Mayor costo inicial por metro cuadrado, fragilidad mecánica ante impactos y menor densidad de empaquetamiento que los módulos poliméricos.

---

## 📏 2. Tamaños de Poro, Productos Retenidos y Aplicaciones

La capacidad de separación se clasifica según el diámetro de poro (en MF y UF) o el **corte molecular nominal (MWCO)** expresado en Daltons (Da) o kilodaltons (kDa):

| Proceso | Tamaño de Poro / MWCO | Especies Retenidas | Productos y Aplicaciones Comunes en Biotecnología |
| :--- | :--- | :--- | :--- |
| **Microfiltración (MF)** | 0.05 – 10 µm<br>*(Estándar estéril: 0.22 µm)* | Bacterias, levaduras, hongos, restos celulares, emulsiones y microplásticos. | • **Esterilización en frío** de medios de cultivo, sueros y soluciones termolábiles.<br>• **Cosecha celular** (separación de biomasa de *E. coli* o *S. cerevisiae* del caldo fermentado).<br>• Clarificación previa a columnas cromatográficas. |
| **Ultrafiltración (UF)** | 1 – 100 nm<br>*(1 a 1,000 kDa)* | Proteínas, enzimas, anticuerpos monoclonales (mAbs), virus, endotoxinas y polisacáridos. | • **Concentración** de enzimas industriales (amilasas, proteasas) y proteínas recombinantes.<br>• **Diafiltración** para desalado (remoción de sulfato de amonio) e intercambio de buffer.<br>• Remoción de pirógenos y virus en agua grado inyectable (WFI). |
| **Nanofiltración (NF)** | 1 – 10 nm<br>*(150 a 1,000 Da)* | Iones divalentes ($\text{Ca}^{2+}, \text{Mg}^{2+}, \text{SO}_4^{2-}$), azúcares (lactosa, sacarosa) y antibióticos. | • **Concentración y desalinización simultánea** de antibióticos (penicilinas, cefalosporinas) y péptidos pequeños.<br>• Fraccionamiento de suero lácteo y recuperación de aminoácidos. |
| **Ósmosis Inversa (OI)** | menor a 1 nm<br>*(menor a 150 Da)* | Iones monovalentes ($\text{Na}^+, \text{Cl}^-$), sales disueltas y moléculas orgánicas de bajo peso molecular. | • Producción de **agua purificada y ultrapura** para formulación farmacéutica y preparación de medios.<br>• Preconcentración de extractos vegetales, jugos y caldos diluidos sin degradación térmica. |

---

## ⚙️ 3. Equipos y Módulos Industriales de Membrana

Para acomodar grandes áreas de filtración en espacios reducidos y controlar la polarización por concentración, las membranas se ensamblan en **cuatro configuraciones comerciales de módulos**:

### 1. Módulo de Placa y Marco (*Plate-and-Frame* / Casetes)
Consiste en láminas planas de membrana apiladas entre placas de soporte y espaciadores de malla que crean canales delgados para el flujo tangencial.
* **Características:** Muy utilizados a escala piloto y en biofarmacéutica (casetes desechables o reutilizables de TFF). Permiten manejar fluidos viscosos con alta transferencia de masa gracias a las mallas promotoras de turbulencia.
* **Ventajas y limitaciones:** Fácil inspección y reemplazo de membranas dañadas, pero tienen baja densidad de empaquetamiento ($100 - 400\text{ m}^2/\text{m}^3$) y requieren sellos rigurosos para evitar fugas.

### 2. Módulo Espiral (*Spiral-Wound*)
Se construye enrollando varias hojas planas de membrana alrededor de un tubo central colector de permeado, separadas por mallas espaciadoras para la alimentación y el permeado.
* **Características:** Es el estándar mundial en **Ósmosis Inversa y Nanofiltración** (tratamiento de aguas y desalinización).
* **Ventajas y limitaciones:** Excelente relación área/volumen ($300 - 1,000\text{ m}^2/\text{m}^3$) y bajo costo por metro cuadrado. Sin embargo, las mallas espaciadoras se obstruyen fácilmente si el fluido contiene sólidos suspendidos, por lo que exige una prefiltración estricta.

### 3. Módulo Tubular (*Tubular*)
Está formado por uno o varios tubos rígidos de membrana (diámetro interno de $5\text{ a }25\text{ mm}$) alojados dentro de una carcasa cilíndrica externa. El caldo circula por el interior de los tubos a alta velocidad y el permeado se recoge en la carcasa.
* **Características:** Fabricados frecuentemente en materiales cerámicos o polímeros reforzados.
* **Ventajas y limitaciones:** Alta tolerancia a **sólidos en suspensión, partículas gruesas y fluidos muy viscosos** sin taparse; admiten limpieza mecánica con bolas de esponja y limpieza química severa. Su principal desventaja es su baja densidad de empaquetamiento (menor a $300\text{ m}^2/\text{m}^3$) y alto consumo energético de bombeo para mantener flujo turbulento.

### 4. Módulo de Fibra Hueca (*Hollow Fiber*)
Compuesto por miles de capilares flexibles y autosoportados (diámetro interno de $0.2\text{ a }2.0\text{ mm}$) empacados en paralelo dentro de un cartucho cilíndrico sellado en ambos extremos con resinas epóxicas o poliuretano.
* **Características:** Operan generalmente de adentro hacia afuera (*inside-out*): la alimentación entra por el lumen de las fibras y el permeado atraviesa radialmente la pared hacia la carcasa.
* **Ventajas y limitaciones:** Poseen la **mayor densidad de empaquetamiento** de todos los diseños ($1,000 - 10,000\text{ m}^2/\text{m}^3$), bajo volumen muerto (*hold-up*) y permiten realizar **retrolavados** (*backflushing*) invirtiendo la presión para despegar el ensuciamiento. Son sensibles al taponamiento si entran partículas mayores al diámetro del lumen, y si una fibra se rompe, suele desecharse todo el cartucho.

---

## 📊 4. Comparativa Técnica de Módulos de Membrana

| Parámetro de Diseño | Placa y Marco (Casetes) | Espiral (*Spiral-Wound*) | Tubular | Fibra Hueca (*Hollow Fiber*) |
| :--- | :---: | :---: | :---: | :---: |
| **Densidad de empaquetamiento ($\text{m}^2/\text{m}^3$)** | Baja ($100 - 400$) | Alta ($300 - 1,000$) | Muy baja (menor a $300$) | Muy alta ($1,000 - 10,000$) |
| **Tolerancia a sólidos suspendidos** | Moderada | Muy baja (se tapa fácil) | Muy alta | Baja a moderada |
| **Control de polarización (*fouling*)** | Bueno (por mallas) | Moderado | Excelente (flujo turbulento) | Moderado a bueno |
| **Facilidad de limpieza (CIP / retrolavado)** | Buena (desarmable) | Difícil | Excelente (mecánica y química) | Buena (admite retrolavado) |
| **Costo por $\text{m}^2$ de membrana** | Alto | Bajo | Muy alto | Moderado a bajo |
| **Aplicación biotecnológica típica** | Purificación de mAbs y proteínas (UF) | Desalinización y OI de agua | Clarificación de caldos crudos con biomasa | Cosecha celular (MF) y concentración de proteínas (UF) |[cite: 74]
