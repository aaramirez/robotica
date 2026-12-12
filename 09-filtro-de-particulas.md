---
titulo: "Filtro de partículas y localización de Monte Carlo"
curso: "Robótica"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/robotica/09-filtro-de-particulas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Filtro de partículas y localización de Monte Carlo

*El filtro de Kalman del capítulo anterior guarda una creencia con una sola joroba. Pero una aspiradora que despierta en una casa de la que conoce el plano no sabe en cuál habitación está: tiene varias hipótesis a la vez. Este capítulo representa esa creencia con mil muestras, las partículas, que se mueven, se pesan según lo que ve el lidar y se vuelven a sortear. Explica el remuestreo de baja varianza con un ejemplo a mano, localiza a la aspiradora en el plano de la casa con 36 rayos de lidar, la secuestra de la sala a la cocina y calcula cuántas partículas hacen falta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/09-filtro-de-particulas.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: la aspiradora ya sabe estimar su posición cuando parte de un lugar conocido y ve balizas ([capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html)). Ahora le agregamos lo que le faltaba para usar **solo el plano de la casa**: localizarse desde cero, sin balizas, comparando lo que ve su lidar con el mapa, y recuperarse si alguien la levanta y la deja en otra habitación. Usa el modelo de haz del [capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html), el uniciclo con ruido del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html) y el ciclo de Bayes del capítulo anterior. El mapa mismo se construirá en el [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html).

## Cuando la creencia no es una gaussiana: varias hipótesis a la vez

> **Imagínalo así.** Te dejan con los ojos vendados en un edificio de oficinas de pisos idénticos, te quitan la venda y ves un pasillo con una puerta a la izquierda. No sabes en qué piso estás: la creencia tiene un pico por cada piso. Una gaussiana te diría «estoy entre el piso 3 y el 4», que es el único lugar donde seguro no estás. Lo honesto es guardar varias hipótesis separadas y descartarlas conforme ves cosas: una escalera, una ventana, un número en la pared.

Se distinguen tres problemas de localización, de menor a mayor dificultad:

1. **Seguimiento de la pose** (*pose tracking*): se conoce la pose inicial y solo hay que corregir el error pequeño que acumula el movimiento. Una gaussiana alcanza, y es lo que hizo el filtro de Kalman.
2. **Localización global** (*global localization*): no se conoce nada, y la creencia inicial es **uniforme** sobre todo el piso libre. Al principio hay muchas poses compatibles con lo que se ve, y la creencia tiene **varios picos**.
3. **Robot secuestrado** (*kidnapped robot*): el robot creía saber dónde estaba y lo mueven a otro lugar sin avisarle. Es la versión más dura, porque el filtro está *seguro y equivocado*.

*Diagrama: **Tres problemas de localización en la casa.** Seguimiento: la nube es chica y acompaña al robot. Global: la nube cubre todo el piso libre. Secuestro: el robot real aparece en la cocina, pero la nube concentrada sigue en la sala.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-1))

Para la localización global, ni un filtro de Kalman (una sola joroba) ni un histograma de $(x, y, \theta)$ con 345.600 celdas ([capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html)) son una buena opción. Hace falta una representación que (a) acepte cualquier forma, incluidas las de muchos picos, y (b) gaste su esfuerzo donde hay probabilidad y no en las celdas vacías. Esa representación son las **muestras**.

## Partículas: muestrear, ponderar y remuestrear

El **filtro de partículas** (*particle filter*; también *método secuencial de Monte Carlo*; el primer filtro de este tipo, el *bootstrap filter*, es de Gordon, Salmond y Smith, 1993) representa la creencia con un conjunto de $M$ **partículas**, cada una una pose posible $x_t^{[m]} = (x, y, \theta)$ con un peso. Dónde hay muchas partículas, la creencia es alta. En cada ciclo de 0,05 s hace tres cosas, que son el filtro de Bayes del capítulo anterior con las integrales reemplazadas por muestras:

1. **Muestrear** (*sample*): cada partícula avanza con la odometría $u_t$ más un ruido sorteado, $x_t^{[m]} \sim p(x_t \mid x_{t-1}^{[m]}, u_t)$. Es el paso de **predecir**: la nube se mueve y se ensancha. En la aspiradora, cada una recibe $v + \mathcal N(0, 0{,}03)$ m/s y $\omega + \mathcal N(0, 0{,}08)$ rad/s y avanza con el uniciclo.
2. **Ponderar** (*weight*): cada partícula recibe un peso igual a la **verosimilitud** (*likelihood*: qué tan probable es lo medido si el robot estuviera en esa pose) de la medición, $w_t^{[m]} = p(z_t \mid x_t^{[m]})$. Es el paso de **corregir**: «si estuvieras en esta pose, ¿qué tan probable sería lo que el lidar acaba de ver?». Las poses compatibles con la lectura pesan mucho; las demás, casi nada.
3. **Remuestrear** (*resample*): se sortean $M$ partículas nuevas **con reemplazo**, con probabilidad proporcional al peso. Las pesadas se copian varias veces, las livianas desaparecen, y todas vuelven a pesar lo mismo.

*Diagrama: **El ciclo en una dimensión con doce partículas.** Arriba, partículas iguales tras moverse. En el centro, la medición (curva verde) hace crecer a las que están donde la lectura es probable. Abajo, el remuestreo copia las de mucho peso y descarta las de poco, y todas pesan igual de nuevo.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-2))

**Por qué funciona.** Es muestreo por importancia (*importance sampling*). Se quiere una muestra de la creencia posterior, $\mathrm{bel}(x_t) = \eta\,p(z_t \mid x_t)\,\overline{\mathrm{bel}}(x_t)$, pero solo se sabe sortear de la creencia a priori $\overline{\mathrm{bel}}$, que es lo que sale de mover las partículas. Cuando no se puede sortear de la distribución objetivo $f$, se sortea de otra, $g$, y se corrige cada muestra con el cociente $f/g$. Aquí el cociente es

$$
\frac{f(x)}{g(x)} = \frac{\eta\,p(z_t \mid x)\,\overline{\mathrm{bel}}(x)}{\overline{\mathrm{bel}}(x)} = \eta\,p(z_t \mid x)
$$

es decir, el peso es exactamente la verosimilitud (y $\eta$ se absorbe al normalizar los pesos para que sumen 1). Remuestrear según esos pesos convierte la muestra con pesos en una muestra sin pesos de la creencia corregida. Con $M \to \infty$ la nube representa la creencia exacta, sin suponer que sea gaussiana ni lineal.

**La verosimilitud del lidar.** Para cada rayo $k$ de los 36 que se usan (uno cada 10°, de los 360 del lidar, para que corra fluido), la partícula calcula con el mapa la lectura esperada $\hat z_k$ y la compara con la medida $z_k$ con el **modelo de haz** del capítulo 6, una mezcla de cuatro comportamientos con los pesos del curso: acierto con ruido gaussiano ($z_{hit}$ = 0,90), objeto inesperado más cerca ($z_{short}$ = 0,04, exponencial con $\lambda$ = 1 m⁻¹), lectura máxima porque el rayo no encontró eco ($z_{max}$ = 0,03) y lectura al azar ($z_{rand}$ = 0,03, uniforme en 0–6 m):

$$
p(z_k \mid \hat z_k) = z_{hit}\,\mathcal N(z_k;\hat z_k,\sigma^2) + z_{short}\,p_{short}(z_k) + z_{max}\,\mathbb 1[z_k = z_{\max}] + z_{rand}\,\tfrac{1}{6}
$$

La lectura máxima importa en la casa: desde la base, 20 de los 360 rayos no devuelven eco porque salen por las puertas, y una partícula que «ve» pared donde el sensor dio la lectura máxima debe castigarse, no ignorarse. Los rayos se multiplican, $p(z_t \mid x) \propto \prod_k p(z_k \mid \hat z_k)^{0{,}2}$. El exponente 0,2 es una concesión práctica: los rayos vecinos ven la misma pared y no son independientes, así que multiplicarlos todos con su peso completo vuelve la verosimilitud tan afilada que una sola partícula se queda con todo el peso (**degeneración**, *particle degeneracy*). Y el $\sigma$ del acierto es una **tolerancia** de 0,30 m, mucho mayor que los 2 cm del sensor: con mil partículas ninguna cae exactamente sobre la pose real, y una verosimilitud demasiado fina no distinguiría la partícula a 10 cm de la que está a 1 m. El laboratorio deja moverla.

## Remuestreo de baja varianza

Remuestrear «con reemplazo» se puede hacer sorteando $M$ números al azar, uno por partícula nueva. Tiene un defecto: **añade ruido que no estaba en el problema**. Con $M$ partículas de pesos iguales, el sorteo debería copiarlas todas una vez, pero por puro azar unas salen dos veces y otras ninguna, y se pierde diversidad sin que ninguna medición lo pida.

El **remuestreo de baja varianza** (*low-variance resampling*, o *sistemático*; está en Thrun, Burgard y Fox) usa **un solo número al azar** $r \in [0, 1/M)$ y $M$ punteros equiespaciados, $U_m = r + (m-1)/M$. Se recorre el peso acumulado y la partícula $j$ se escoge cada vez que un puntero cae dentro de su tramo.

Ejemplo con cinco partículas de pesos $0{,}1;\ 0{,}1;\ 0{,}5;\ 0{,}2;\ 0{,}1$ y $r = 0{,}07$. Los acumulados son $0{,}1;\ 0{,}2;\ 0{,}7;\ 0{,}9;\ 1{,}0$ y los punteros $0{,}07;\ 0{,}27;\ 0{,}47;\ 0{,}67;\ 0{,}87$. El 0,07 cae en el tramo de la partícula 1 (0–0,1); el 0,27, el 0,47 y el 0,67 caen en el tramo de la 3 (0,2–0,7); el 0,87, en el de la 4 (0,7–0,9). Resultado: $[1, 3, 3, 3, 4]$.

*Diagrama: **Baja varianza con cinco partículas.** El segmento de 0 a 1 se parte en tramos del tamaño de cada peso; cinco punteros separados 0,2 y un solo azar $r = 0{,}07$ escogen $[1, 3, 3, 3, 4]$. La partícula 3, con $5 \times 0{,}5 = 2{,}5$ copias esperadas, sale 3 veces.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-3))

La propiedad que se busca: **cada partícula se copia $\lfloor M w \rfloor$ o $\lceil M w \rceil$ veces**. La 3 esperaba 2,5 copias y sale 3; con pesos todos iguales ($w = 1/M$) cada una sale exactamente una vez. Cuesta una pasada por las partículas, $O(M)$, y un solo número aleatorio.

Remuestrear tampoco es gratis: **elimina diversidad**. Con cada remuestreo varias partículas quedan idénticas, y si se hace demasiado seguido toda la nube se reduce a unas pocas poses (empobrecimiento de muestras, *sample impoverishment*). Por eso se hace solo cuando hace falta. La medida es el **tamaño efectivo de la muestra** (*effective sample size*, cuántas partículas «útiles» quedan, según qué tan parejos están los pesos):

$$
N_{ef} = \frac{1}{\sum_m \big(w^{[m]}\big)^2}
$$

Vale $M$ si todos los pesos son iguales y 1 si uno solo concentra todo. Se remuestrea cuando $N_{ef} < M/2$. Después de remuestrear se agrega un temblor chico a cada pose (2 cm y 0,03 rad) para que las copias no sean idénticas.

## Localización de Monte Carlo (MCL) con el mapa de la casa

La **localización de Monte Carlo** (*Monte Carlo Localization*, MCL; Dellaert, Fox, Burgard y Thrun, 1999) es este filtro aplicado a un robot con un mapa conocido. La pose es $(x, y, \theta)$, el mapa es el plano de la casa, y el sensor es el lidar de 36 rayos. En cada ciclo de 0,05 s las partículas avanzan con la odometría; cada 0,2 s, con un barrido nuevo, se ponderan y, si $N_{ef} < M/2$, se remuestrean. La **estimación** que se reporta no es la media de toda la nube (con varias hipótesis la media cae en medio de la nada, como en el capítulo 8): se toma el grupo más denso (la celda de 0,5 m con más partículas) y se promedian las partículas a menos de 0,75 m de él.

La aspiradora real recorre el lazo de la sala, el dormitorio y la cocina con la persecución pura del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html), y su odometría tiene el ruido y el sesgo del capítulo 8. Con 1.000 partículas sueltas por todo el piso libre y la aspiradora partiendo junto al sofá, la práctica da un error de 0,02 m a los 40 s. El éxito depende del número de partículas. En 20 semillas distintas (cada una con otra nube inicial y otro ruido) el filtro termina con un error menor que 0,30 m a los 40 s en:

| Partículas | Semillas con éxito (de 20) |
|---|---|
| 30 | 8 |
| 100 | 11 |
| 300 | 17 |
| 1.000 | 20 |

Con pocas partículas puede que ninguna caiga cerca de la pose real, y una vez que se juntan en otro lugar parecido no hay forma de volver. El caso extremo del que hay que cuidarse es el opuesto: una casa con salas iguales, donde dos poses distintas dan el mismo barrido. En la casa del curso, la asimetría de las habitaciones y los muebles lo evita.

*Diagrama: **MCL con 1.000 partículas, en cuatro instantes.** La aspiradora (punto azul) parte junto al sofá. Después de la primera lectura la nube se reduce a pocos grupos compatibles; al moverse y volver a medir, los incompatibles se quedan sin partículas y queda una nube pequeña sobre la pose real.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-4))

> **Laboratorio interactivo: MCL en la casa: suelta mil partículas, mueve la aspiradora y mira la nube converger a su pose**
>
> La nube cubre todo el piso libre, y la aspiradora (azul) empieza a recorrer el lazo. En cada barrido de 36 rayos (los trazos azules tenues) el filtro pondera, remuestrea cuando hace falta y la nube se junta. Pruebas: (1) con 1.000 partículas y la aspiradora en la sala, mira el error caer de varios metros a centímetros en pocos segundos; (2) baja a 100 partículas y reinicia con varias semillas («Otra semilla»): a veces la nube se junta en otro lugar y se queda mal; (3) sube la tolerancia σ a 0,6 m y mira cómo tarda más en decidirse; bájala a 0,1 m con pocas partículas y mira cómo se pierden; (4) usa «Un barrido» para mirar cada paso con calma; el 5.000 de partículas es lento. La semilla es fija (42) por omisión.
>
> Se usa en la página: https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-lab-1

En **ROS 2** (*Robot Operating System 2*, un conjunto de herramientas y convenciones para conectar los programas de un robot), este mismo algoritmo es el nodo `amcl` (*Adaptive Monte Carlo Localization*) de **Nav2** (*Navigation 2*, la pila de navegación de ROS 2: planificar, seguir la ruta y evitar obstáculos): se suscribe a `/scan` (el lidar), a `/map` (el mapa) y a `initialpose` (la pose inicial que se le da a mano), toma la odometría de la transformada `odom → base_link` que viaja por `/tf` (no del tema `/odom`) y publica la pose y la transformación `map → odom`. Su parte «adaptativa» es el **KLD** (*Kullback-Leibler distance sampling*: ajustar cuántas partículas se usan según qué tan dispersa está la nube), que se explica en la última sección. Lo conectamos con el resto del sistema en el [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html).

### Práctica (en la terminal): Suelta mil partículas en la casa con NumPy: localización global y robot secuestrado

Necesitas la carpeta `robotica` con el entorno activado y los scripts `casa.py` ([capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html)), `pid.py` ([capítulo 7](https://aaramirez.github.io/robotica/07-control.html)) y `kalman.py` ([capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html)). Usa NumPy y Matplotlib; en un portátil común tarda del orden de diez segundos por corrida con 1.000 partículas.

1. Guarda este script como `mcl.py`:

```
"""mcl.py: localización de Monte Carlo de la aspiradora en la casa del curso, con 36 rayos del lidar.

Uso:
    python mcl.py                      1.000 partículas, suelta global, 40 s de recorrido
    python mcl.py --n 100              pocas partículas: mira cuántas veces se pierde
    python mcl.py --secuestro 20       a los 20 s la aspiradora aparece en la cocina sin avisar
    python mcl.py --secuestro 20 --aleatorias 0.05    ... y el filtro inyecta 5 % de partículas al azar
Necesita casa.py, pid.py y kalman.py (capítulos 1, 7 y 8) en la misma carpeta.
"""
import argparse
import math

import numpy as np

from casa import ROBOT, mover, rejilla, segmentos
from kalman import RUTA, V_RUTA, angulo
from pid import persecucion_pura

DT = 1 / ROBOT["hz_control"]
NR = 36                                  # rayos usados: uno cada 10°
R_MAX = ROBOT["lidar"]["r_max"]
SEGS = segmentos()
LIBRE = rejilla(ROBOT["radio"]) == 0     # celdas donde cabe el centro del robot (10 cm)
CELDAS_LIBRES = np.argwhere(LIBRE)       # (fila j, columna i)

def esperado(P):
    """Lectura que daría cada partícula en cada uno de los 36 rayos. P es (n, 3); devuelve (n, 36)."""
    ang = P[:, 2:3] + 2 * np.pi * np.arange(NR)[None, :] / NR                 # (n, 36)
    dx, dy = np.cos(ang)[:, :, None], np.sin(ang)[:, :, None]
    x1, y1, x2, y2 = (SEGS[:, k][None, None, :] for k in range(4))
    ex, ey = x2 - x1, y2 - y1
    den = dx * ey - dy * ex
    with np.errstate(divide="ignore", invalid="ignore"):
        t = ((x1 - P[:, 0][:, None, None]) * ey - (y1 - P[:, 1][:, None, None]) * ex) / den
        u = ((x1 - P[:, 0][:, None, None]) * dy - (y1 - P[:, 1][:, None, None]) * dx) / den
    ok = (np.abs(den) > 1e-12) & (t > 1e-9) & (u >= 0) & (u <= 1)
    return np.minimum(np.where(ok, t, np.inf).min(axis=2), R_MAX)

def al_azar(n, rng):
    """n poses uniformes sobre el piso libre."""
    celdas = CELDAS_LIBRES[rng.integers(len(CELDAS_LIBRES), size=n)]
    x = (celdas[:, 1] + rng.random(n)) * 0.1
    y = (celdas[:, 0] + rng.random(n)) * 0.1
    return np.column_stack([x, y, rng.uniform(-np.pi, np.pi, n)])

def libre_en(P):
    i = np.clip((P[:, 0] / 0.1).astype(int), 0, LIBRE.shape[1] - 1)
    j = np.clip((P[:, 1] / 0.1).astype(int), 0, LIBRE.shape[0] - 1)
    return LIBRE[j, i] & (P[:, 0] > 0) & (P[:, 1] > 0)

def predecir(P, v, w, rng, sv=0.03, sw=0.08):
    n = len(P)
    vv, ww = v + rng.normal(0, sv, n), w + rng.normal(0, sw, n)
    th2 = P[:, 2] + ww * DT
    recto = np.abs(ww) < 1e-9
    wsafe = np.where(recto, 1.0, ww)
    x = np.where(recto, P[:, 0] + vv * DT * np.cos(P[:, 2]), P[:, 0] + vv / wsafe * (np.sin(th2) - np.sin(P[:, 2])))
    y = np.where(recto, P[:, 1] + vv * DT * np.sin(P[:, 2]), P[:, 1] - vv / wsafe * (np.cos(th2) - np.cos(P[:, 2])))
    return np.column_stack([x, y, np.arctan2(np.sin(th2), np.cos(th2))])

Z_HIT, Z_SHORT, Z_MAX, Z_RAND, LAMBDA = 0.90, 0.04, 0.03, 0.03, 1.0   # las cuatro mezclas del modelo de haz (capítulo 6)

def pesos(P, z, sigma=0.3, expo=0.2):
    """Verosimilitud de la lectura z (36 rayos) con el modelo de haz de cuatro mezclas, por rayo.
    sigma es la tolerancia del acierto: mayor que los 2 cm del sensor porque ninguna partícula cae exactamente sobre la pose real."""
    e = esperado(P)
    zz = z[None, :]
    p_hit = np.exp(-0.5 * ((zz - e) / sigma) ** 2) / (sigma * math.sqrt(2 * math.pi))
    corto = (zz < e) & (zz < R_MAX)                                    # objeto inesperado: lectura más corta que lo esperado
    p_short = np.where(corto, LAMBDA * np.exp(-LAMBDA * zz) / (1 - np.exp(-LAMBDA * e) + 1e-12), 0.0)
    p_max = np.where(zz >= R_MAX - 1e-9, 1.0, 0.0)                     # lectura máxima: el rayo no encontró eco
    p_rand = np.where(zz < R_MAX, 1 / R_MAX, 0.0)
    p = Z_HIT * p_hit + Z_SHORT * p_short + Z_MAX * p_max + Z_RAND * p_rand
    lw = expo * np.log(p + 1e-300).sum(axis=1)                         # el exponente atenúa el producto de rayos que no son independientes
    lw[~libre_en(P)] = -1e9
    w = np.exp(lw - lw.max())
    return w / w.sum()

def remuestrear(P, w, rng, aleatorias=0.0):
    """Remuestreo de baja varianza; una fracción de las partículas nuevas se sortea al azar sobre el piso libre."""
    n = len(P)
    n_ale = int(n * aleatorias)
    m = n - n_ale
    posiciones = (rng.random() + np.arange(m)) / m
    idx = np.minimum(np.searchsorted(np.cumsum(w), posiciones), n - 1)
    Q = P[idx] + rng.normal(0, [0.02, 0.02, 0.03], (m, 3))
    return np.vstack([Q, al_azar(n_ale, rng)]) if n_ale else Q

def estimar(P):
    """Media de las partículas cercanas a la celda de 0,5 m con más partículas (la moda), y qué fracción son."""
    celdas = np.floor(P[:, :2] / 0.5).astype(int)
    llaves, cuentas = np.unique(celdas, axis=0, return_counts=True)
    c = (llaves[cuentas.argmax()] + 0.5) * 0.5
    cerca = np.hypot(P[:, 0] - c[0], P[:, 1] - c[1]) < 0.75
    Q = P[cerca]
    return np.array([Q[:, 0].mean(), Q[:, 1].mean(), math.atan2(np.sin(Q[:, 2]).mean(), np.cos(Q[:, 2]).mean())]), cerca.mean()

def escanear(pose, rng, sigma=0.02):
    z = esperado(np.array([pose]))[0] + rng.normal(0, sigma, NR)
    return np.where((z > R_MAX) | (z < 0.12), R_MAX, z)

def correr(n=1000, semilla=42, t_fin=40, inicio=12, secuestro=None, aleatorias=0.0, sigma=0.3, expo=0.2, verbose=True, callback=None):
    rng, rng_mundo = np.random.default_rng(semilla), np.random.default_rng(semilla + 1000)
    P = al_azar(n, rng)
    x0, y0 = RUTA[inicio]
    x1, y1 = RUTA[inicio + 1]
    verdad = (x0, y0, math.atan2(y1 - y0, x1 - x0))
    i, w_real, errores = inicio, 0.0, []
    for k in range(round(t_fin / DT)):
        if secuestro is not None and k == round(secuestro / DT):
            verdad, i = (6.0, 4.3, 0.0), 7                          # a la cocina, sin avisarle al filtro
        _, w, i, _ = persecucion_pura(verdad, RUTA, i, 0.4, ciclica=True)
        w_real += (w - w_real) * DT / 0.3
        verdad = mover(verdad, V_RUTA, w_real, DT)
        vm, wm = V_RUTA + rng_mundo.normal(0, 0.02), w_real + 0.01 + rng_mundo.normal(0, 0.05)   # odometría ruidosa
        P = predecir(P, vm, wm, rng)
        if k % 4 == 3:                                              # un barrido cada 0,2 s
            ww = pesos(P, escanear(verdad, rng_mundo), sigma, expo)
            if 1 / np.sum(ww ** 2) < 0.5 * n:
                P = remuestrear(P, ww, rng, aleatorias)
            est, frac = estimar(P)
            err = math.hypot(est[0] - verdad[0], est[1] - verdad[1])
            errores.append((k * DT, err, frac))
            if callback:
                callback(k * DT, P, verdad)
            if verbose and (k % 100 == 99):
                print(f"t = {k * DT:5.1f} s   error {err:5.2f} m   partículas cerca de la estimación {100 * frac:3.0f} %")
    return errores

def recuperacion(errores, t_secuestro, umbral=0.3):
    """Instante desde el que el error queda por debajo del umbral hasta el final; None si no se recupera."""
    despues = [(t, e) for t, e, _ in errores if t >= t_secuestro]
    t_rec = None
    for t, e in despues:
        if e < umbral:
            if t_rec is None:
                t_rec = t
        else:
            t_rec = None
    return t_rec

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--n", type=int, default=1000)
    ap.add_argument("--semilla", type=int, default=42)
    ap.add_argument("--secuestro", type=float, default=None)
    ap.add_argument("--aleatorias", type=float, default=0.0)
    ap.add_argument("--t", type=float, default=40.0)
    a = ap.parse_args()
    errores = correr(a.n, a.semilla, a.t, secuestro=a.secuestro, aleatorias=a.aleatorias)
    if a.secuestro is not None:
        t_rec = recuperacion(errores, a.secuestro)
        print(f"Recuperación tras el secuestro: " + (f"error < 0,3 m y se mantiene a los {t_rec - a.secuestro:.2f} s" if t_rec is not None else "no se recupera"))
    final = errores[-1][1]
    print(f"Error final {final:.2f} m: " + ("la aspiradora sabe dónde está" if final < 0.3 else "el filtro está perdido"))
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        t, e, _ = zip(*errores)
        fig, ax = plt.subplots(figsize=(8, 3.5))
        ax.plot(t, e)
        ax.set_xlabel("t (s)")
        ax.set_ylabel("error de posición (m)")
        ax.set_yscale("log")
        fig.savefig("mcl.png", dpi=100, bbox_inches="tight")
        print("Listo: mcl.png")
    except ImportError:
        pass
```

2. Ejecútalo con 1.000 partículas, que localiza globalmente desde la sala:

```
python mcl.py
```

3. Prueba con muy pocas partículas y con varias semillas, y mira cuántas veces el filtro termina perdido:

```
python mcl.py --n 100 --semilla 1
python mcl.py --n 100 --semilla 2
python mcl.py --n 30 --semilla 3
```

4. Secuestra a la aspiradora a los 20 s, sin y con partículas aleatorias, y abre `mcl.png` después de cada corrida:

```
python mcl.py --secuestro 20 --t 60
python mcl.py --secuestro 20 --t 60 --aleatorias 0.05
```

**Qué observar:** con 1.000 partículas y la semilla 42, el error baja de 0,3 m a los pocos segundos y termina en 0,02 m a los 40 s. Con 100 o 30 partículas hay semillas donde termina perdido (en 20 semillas: 11 y 8 éxitos). Con el secuestro, sin partículas aleatorias el filtro ya colapsó en la sala, queda seguro y equivocado, y el error a los 60 s sigue en 2,44 m. Con el 5 % de aleatorias, el script imprime en qué instante el error baja de 0,3 m y se mantiene así hasta el final: con la semilla 42 ocurre unos 9 s después del secuestro (8,95 s); con las semillas 1 a 4, a los 8,15, 5,95, 0,35 y 4,55 s. Cuidado al leer la curva: en la semilla 42 el punto del secuestro cae a solo 0,26 m de donde el filtro creía estar, así que el error empieza bajo; luego la nube, que sigue la odometría, se separa de la aspiradora y el error sube hasta unos 2 m a los 28,8 s. Por eso se mide como «baja de 0,3 m y se mantiene», no como «baja de 0,3 m alguna vez». A los 60 s el error es de 0,00 m. Son los números de esta corrida: el laboratorio, con otro generador de azar, da otras cifras.

## El robot secuestrado y las partículas aleatorias

El secuestro es el problema que más enseña. Si la aspiradora está bien localizada, su nube es una bola concentrada en la sala. Alguien la levanta y la deja en la cocina. Las lecturas ahora no coinciden con **ninguna** partícula de la nube, pero todas las partículas pesan casi cero por igual, el remuestreo escoge entre ellas casi al azar, y la nube **no puede salir de la sala**: ninguna partícula está en la cocina, y ninguna operación del filtro (mover, ponderar, copiar) crea una. El filtro queda seguro y equivocado. En otras palabras: una creencia con probabilidad cero en la verdad nunca la recupera.

La solución es modesta: **sortear una fracción de las partículas nuevas al azar** sobre todo el piso libre en cada remuestreo, por ejemplo el 5 %. Casi todas son basura y mueren en el siguiente ponderado, pero con 1.000 partículas son 50 por ciclo, y alguna cae cerca de la pose real de la cocina: sus lecturas coinciden con el barrido, su peso crece, se copia, y en unos ciclos la nube se muda a la cocina. El costo es una pequeña pérdida de precisión en régimen (5 % de partículas inútiles).

*Diagrama: **El robot secuestrado a los 20 s.** Arriba, el error de posición: sin partículas aleatorias (gris) el filtro sigue perdido a los 60 s, a 2,44 m (el trazo se corta en 3 m); con el 5 % (naranja) el error vuelve a bajar de 0,30 m y se mantiene unos 9 s después del secuestro, con la semilla 42. Abajo, el estado de los dos filtros a los 35 s: A sigue en la sala, B ya está en la cocina con la aspiradora.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-5))

La versión adaptativa se llama **MCL aumentado** (*augmented MCL*) y evita pagar el 5 % siempre. Lleva dos promedios móviles de la verosimilitud media de las partículas, uno lento ($w_{slow}$) y uno rápido ($w_{fast}$). Cuando la aspiradora está bien localizada, los dos son parecidos. Si de golpe las lecturas dejan de coincidir con el mapa (un secuestro), $w_{fast}$ cae antes que $w_{slow}$, y el filtro inyecta partículas aleatorias con probabilidad $\max(0,\ 1 - w_{fast}/w_{slow})$. Es un detector de «mi modelo dejó de explicar lo que veo».

> **Laboratorio interactivo: Secuestra al robot: muévelo a otra habitación y compara el filtro con y sin partículas aleatorias**
>
> Dos filtros ven exactamente lo mismo: el mismo recorrido, la misma odometría y los mismos barridos del lidar. El **A** no sortea partículas aleatorias; el **B** sortea la fracción que elijas (5 % por omisión). Los dos empiezan ya localizados. A los 20 s (o cuando pulses «Secuestrar ahora») la aspiradora real pasa de la sala a la cocina sin avisarles. Mira el error de cada uno: ¿quién se recupera y en cuánto tiempo? Pruebas: (1) 0 % en B: son iguales; (2) 1 %, 5 % y 20 %: ¿la recuperación es más rápida? ¿qué precio se paga en el error antes del secuestro?; (3) baja a 200 partículas: ¿alcanza el 5 % (10 aleatorias por ciclo)?; (4) reinicia con otra semilla.
>
> Se usa en la página: https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-lab-2

## Cuántas partículas: KLD y el costo de la dimensión

¿Cuántas partículas hacen falta? Con la creencia concentrada (la aspiradora bien localizada) bastan unas decenas; con la creencia repartida por toda la casa (localización global) hacen falta más de mil. Usar siempre la cifra más grande es desperdicio, y usar siempre la más chica es arriesgado. El muestreo KLD (el de `amcl`; Fox, 2001–2003) ajusta el número en cada ciclo.

La **divergencia de Kullback-Leibler** mide qué tan distinta es una distribución de otra. La idea de KLD es escoger $n$ de modo que, con probabilidad $1 - \delta$, la divergencia entre la distribución que representan las partículas y la verdadera no pase de un error $\varepsilon$. Se divide el espacio de poses en una rejilla de celdas y se cuenta $k$, el número de celdas que tienen al menos una partícula. Con una aproximación de la chi cuadrada, el número necesario es

$$
n = \frac{k-1}{2\varepsilon}\left\{1 - \frac{2}{9(k-1)} + \sqrt{\frac{2}{9(k-1)}}\; z_{1-\delta}\right\}^3
$$

con $z_{1-\delta}$ el cuantil de la normal estándar. Con $\varepsilon = 0{,}05$ y $\delta = 0{,}01$ ($z$ = 2,33): si la nube ocupa solo 2 celdas, $n = 66$; con $k = 10$, $n = 217$; con 50, $n = 749$; con 100, $n = 1.347$. **Más partículas solo si la nube está dispersa.** Es lo que hace el nodo `amcl`: parte de un máximo grande y baja hasta un mínimo cuando la nube se concentra.

*Diagrama: **Cuántas partículas.** A la izquierda, el $n$ que pide KLD según las celdas $k$ que ocupa la nube. A la derecha, por qué un histograma no escala: con 10 celdas por dimensión, el costo es $10^d$; con 3 dimensiones, 1.000 celdas, y con 6, un millón.* ([ver el diagrama](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html#09-diagrama-6))

Esa es la razón de fondo del filtro de partículas: **no paga el espacio vacío**. Un histograma reparte el cómputo sobre todo el espacio, y su costo crece como el número de celdas por dimensión elevado a la dimensión: la **maldición de la dimensionalidad** (*curse of dimensionality*). Las partículas solo cubren donde hay probabilidad. Para una pose de tres números funciona muy bien; para el estado de un brazo con seis articulaciones, o para un robot que además estima un mapa (el **SLAM**, *Simultaneous Localization And Mapping*, localización y mapeo simultáneos, del [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html)), el filtro de partículas puro no alcanza, y se combina con otras técnicas (en FastSLAM, cada partícula lleva su propio mapa y se factoriza el problema).

> **Un caso real.** **Un robot de bodega que se «teletransporta».** Un operador logístico de la región usa carros autónomos que se localizan con un filtro de partículas sobre el plano de la bodega. A veces un operario levanta uno de la línea 3 y lo apoya en la 7, o el carro pierde la lectura del lidar durante un tramo por una estantería recién movida. Sin partículas aleatorias, el carro seguiría convencido de estar en la línea 3 y chocaría con una estantería «que no existe». Con la inyección de partículas, a los pocos segundos de moverse el filtro vuelve a localizarse. Parte de la configuración que más se ajusta en campo es el porcentaje de partículas aleatorias y la tolerancia del modelo del sensor.

## La idea clave

**Si no se puede escribir la distribución, se representa con muestras.** El filtro de partículas guarda la creencia como una nube de poses, y cada ciclo hace lo que el filtro de Bayes: **muestrear** (mover cada partícula con ruido: predecir), **ponderar** (pesarla con la verosimilitud de la medición: corregir) y **remuestrear** (copiar las pesadas, descartar las livianas, con baja varianza y solo cuando $N_{ef} < M/2$). Con el mapa de la casa y el lidar, es la localización de Monte Carlo: acepta varias hipótesis, resuelve la localización global y no paga el espacio vacío. Su punto ciego es el robot secuestrado, y se arregla sorteando una fracción de partículas al azar. KLD ajusta cuántas usar. El [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html) quita la última suposición: que el mapa ya existe.

## Pruébate

### Pruébate

- **¿Por qué una gaussiana no sirve para la localización global de la aspiradora en la casa?**
  Respuesta: Porque al principio hay varias poses compatibles con lo que ve el lidar, y la creencia tiene varios picos; una gaussiana tiene una sola joroba y los promediaría en un punto, que puede ser una pared donde no hay ninguna hipótesis.
- **¿Cuáles son los tres pasos del filtro de partículas y a qué paso del filtro de Bayes corresponde cada uno?**
  Respuesta: Muestrear con el movimiento y ruido (predecir), ponderar con la verosimilitud de la medición (corregir) y remuestrear (convertir la muestra con pesos en una sin pesos).
- **Cinco partículas pesan $0{,}1;\ 0{,}1;\ 0{,}5;\ 0{,}2;\ 0{,}1$. Con $r = 0{,}07$ y remuestreo de baja varianza, ¿cuáles se copian?**
  Respuesta: Punteros $0{,}07;\ 0{,}27;\ 0{,}47;\ 0{,}67;\ 0{,}87$ contra acumulados $0{,}1;\ 0{,}2;\ 0{,}7;\ 0{,}9;\ 1{,}0$: salen las partículas 1, 3, 3, 3 y 4.
- **Cuatro partículas con pesos $0{,}7;\ 0{,}1;\ 0{,}1;\ 0{,}1$, ¿cuánto vale $N_{ef}$ y se remuestrea?**
  Respuesta: $N_{ef} = 1/(0{,}49 + 0{,}01 + 0{,}01 + 0{,}01) = 1/0{,}52 = 1{,}92$, menor que $M/2 = 2$: sí se remuestrea.
- **¿Por qué un robot secuestrado nunca se recupera con un filtro de partículas sin partículas aleatorias, y qué lo arregla?**
  Respuesta: Porque ninguna partícula está cerca de su nueva pose y ninguna operación del filtro crea una; la probabilidad de la verdad es cero. Sortear una fracción pequeña (por ejemplo 5 %) de partículas uniformes en el piso libre en cada remuestreo, o hacerlo cuando $w_{fast}/w_{slow}$ cae.
- **Un histograma de $(x, y, \theta)$ con 10 cm y 5° para la casa de 8 × 6 m, ¿cuántas celdas tiene, y cuántas partículas pide KLD si la nube ocupa 50 celdas con $\varepsilon = 0{,}05$ y $\delta = 0{,}01$?**
  Respuesta: $80 \times 60 \times 72 = 345.600$ celdas, contra $n = 749$ partículas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el filtro de partículas Rao-Blackwellizado y cómo lo usa FastSLAM para que cada partícula lleve su propio mapa sin que el costo explote con la dimensión?
2. ¿Qué diferencia hay entre el remuestreo multinomial, el estratificado, el sistemático (el de baja varianza) y el residual, y cuál tiene menos varianza?
3. ¿Qué es la divergencia de Kullback-Leibler y por qué no es simétrica, es decir, por qué $D_{KL}(P\|Q) \neq D_{KL}(Q\|P)$?
4. ¿Qué es la distribución de propuesta óptima de un filtro de partículas y por qué usar el modelo de movimiento como propuesta (como aquí) es ineficiente cuando el sensor es muy preciso?
5. En el nodo `amcl` de Nav2, ¿qué pasa cuando se usan `recovery_alpha_fast` y `recovery_alpha_slow` con valores distintos de cero, y cuántas partículas aleatorias inyecta en la práctica con sus valores por omisión? Compruébalo en la documentación de Nav2 y con `ros2 param get` en un robot simulado.
6. ¿Qué es una rejilla de campo de verosimilitud (*likelihood field*) y por qué evita trazar rayos para cada partícula?

## Para saber más

### Para saber más

- [Thrun, Burgard y Fox, Probabilistic Robotics (2005)](https://www.goodreads.com/book/show/1230987.Probabilistic_Robotics) · los capítulos 4 y 8 son este tema (filtro de partículas, MCL, MCL aumentado), en inglés
- [Localización de Monte Carlo, Wikipedia](https://en.wikipedia.org/wiki/Monte_Carlo_localization) · resumen del algoritmo y del artículo original de 1999, en inglés
- [Filtro de partículas, Wikipedia](https://en.wikipedia.org/wiki/Particle_filter) · variantes, remuestreo y KLD, en inglés
- [Documentación de Nav2](https://docs.nav2.org/) · el nodo amcl y sus parámetros en un robot real, en inglés
- [Labbe, Kalman and Bayesian Filters in Python, capítulo de filtros de partículas](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · una explicación interactiva, en inglés
- [Temario de Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html) · el muestreo por importancia y la divergencia de Kullback-Leibler
