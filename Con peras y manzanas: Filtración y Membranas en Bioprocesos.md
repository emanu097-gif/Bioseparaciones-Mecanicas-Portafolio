# 🍎🍐 Con peras y manzanas: Filtración y Membranas en Bioprocesos

> *"Que no te dé pena necesitar que te expliquen con peras y manzanas. A veces, entre tantas integrales, resistencias y pendientes de recta, se nos olvida qué está pasando realmente adentro del equipo."*

Si ya te mareaste con tanta ecuación de Darcy, tortas compresibles y polarización por concentración, aquí tienes la traducción al español de la vida real para las Clases 9, 10 y 11.

---

## 1. ¿Cómo funciona realmente filtrar? (Clase 9)

Imagina que preparas café de olla y lo pasas por una coladera de tela. El agua pasa (el **filtrado** o **permeado**) y los granos de café se quedan arriba formando una plasta húmeda (la **torta**).

En biotecnología hacemos exactamente lo mismo para separar células o residuos, pero con tres estrategias distintas:

* **Filtración convencional (de torta):** Avientas el caldo directo contra la tela. Mientras más tiempo pasa, más gruesa se hace la plasta de células arriba. Como la capa es cada vez más gruesa, al líquido le cuesta muchísimo más trabajo pasar (sube la resistencia $R_t$) y el flujo cae en picada.
* **Filtración de lecho profundo:** En lugar de una tela delgada, haces pasar el líquido por un tanque lleno de arena, fibras o tierras de diatomeas. La mugre no se queda en la superficie, se va quedando atrapada *adentro* del laberinto del relleno. Es el pre-filtro perfecto para quitar lo más grueso antes de meter el caldo a equipos caros.
* **Filtración tangencial (Cross-Flow):** En lugar de aventar el líquido de frente contra el filtro, lo haces pasar **de ladito** (paralelo a la membrana) a toda velocidad. Así, la misma corriente barre la superficie y evita que se forme una torta gruesa.

**¿Para qué sirve la Ley de Darcy?**
Es simplemente sentido común puesto en ecuación: mientras más fuerte empujes el líquido (mayor $\Delta P$), más rápido sale; pero si el líquido está muy espeso (viscosidad $\mu$) o el filtro ya está súper tapado (resistencias $R_t + R_m$), el flujo se frena.

---

## 2. Los trucos del ingeniero en planta: Lotes y Tortas (Clase 10)

Cuando operas un filtro por lotes (como un filtro prensa de marcos y placas en la industria), te topas con tres problemas de la vida real:

### A. El arranque suave (Para no tapar la tela a los 5 segundos)
Si prendes la bomba al máximo desde el segundo cero, las células chiquitas salen disparadas como balas y se incrustan adentro de los poros de la tela, tapándola por completo. 
* **El truco:** Arrancas despacio (a flujo constante) subiendo la presión poco a poco hasta que se forma una primera capita de células sobre la tela ($t_s, V_s$). Esa misma capa de células sirve como filtro natural y ya puedes meterle presión constante sin miedo.

### B. El problema de las "tortas esponja" (Compresibilidad)
Si filtras arena, por más que la aplastes, los granos siguen dejando huecos por donde pasa el agua (torta incompresible, $s = 0$). Pero las células y proteínas son blanditas como esponjas. Si les metes demasiada presión para intentar filtrar más rápido, **las aplastas**, cierras todos los huecos y terminas bloqueando el paso del agua. A eso le llamamos índice de compresibilidad ($s$).

### C. La gráfica de la línea recta
¿Para qué diablos graficamos $\frac{A t}{V}$ contra $\frac{V}{A}$? Porque en el laboratorio haces una prueba de 15 minutos con un filtrito chiquito, sacas la pendiente y la ordenada de esa recta, y con esos dos numeritos ya sabes exactamente qué tan pegajosa es tu torta ($\alpha$) y cuánto estorba tu tela ($R_m$) para comprar el filtro gigante de la fábrica.

### D. El dilema del tiempo de ciclo (Optimización)
Si paras el filtro cada 10 minutos para limpiarlo, pierdes todo el día abriendo y cerrando la máquina. Si lo dejas trabajando 10 horas seguidas, la torta se hace tan gruesa que en las últimas 5 horas ya casi no sale ni una gota. El trabajo del ingeniero es calcular el punto exacto donde maximizas los litros filtrados por día contando el tiempo de limpieza.

---

## 3. Las membranas: Coladeras a nivel molecular (Clase 11)

Aquí ya no filtramos grumos visibles; usamos láminas súper finas (membranas) para separar moléculas disueltas. Dependiendo del tamaño del "agujerito" (poro o **MWCO**), decides qué pasa y qué se queda:

* **Microfiltración:** Detiene bacterias y células enteras (como un cadenero de antro).
* **Ultrafiltración:** Deja pasar agua y sales, pero atrapa proteínas grandes, virus y anticuerpos.
* **Nanofiltración / Ósmosis Inversa:** Son tan cerradas que detienen hasta las sales y azúcares; prácticamente solo dejan pasar moléculas de agua pura.

### Los dos enemigos mortales de las membranas:
1. **Polarización por concentración:** Como las proteínas no pueden cruzar la membrana, se empiezan a amontonar justo pegadas a la pared (como gente empujando en la entrada de un concierto). Esa aglomeración bloquea el paso del agua y genera **presión osmótica** (el agua quiere regresarse a diluir esa zona súper concentrada, restándole fuerza a tu bomba).
2. **La Capa Gel y el Flux Limitante:** Si te pones necio y le subes más y más a la presión de la bomba para que salga más líquido, las proteínas amontonadas en la pared se compactan tanto que forman una gelatina sólida (**capa gel**). Una vez que se forma esa gelatina, no importa cuánta presión le metas: el flujo se estanca en un techo máximo (**flux limitante**). Si quieres más flujo, en lugar de subir la presión, tienes que hacer pasar el líquido más rápido de ladito (aumentar velocidad tangencial) para barrer esa gelatina[cite: 34].
