---
titulo: "Mapeo y SLAM"
curso: "Robótica"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/robotica/10-mapeo-y-slam.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mapeo y SLAM

*Hasta aquí la aspiradora sabía dónde estaba dentro de un mapa que alguien le entregó. Este capítulo le quita esa muleta: le enseña a dibujar el mapa de la casa con su lidar, a medir cuánto se tuerce ese dibujo cuando la odometría falla y a repararlo con la idea más importante del SLAM: reconocer un lugar ya visitado. Recorre la rejilla de ocupación con su actualización en log-odds (deducida), los mapas de características y topológicos, el SLAM con filtro de Kalman extendido (EKF-SLAM, *Extended Kalman Filter*) y su costo cuadrático, el alineamiento de lecturas con ICP (*iterative closest point*, deducido con la descomposición en valores singulares, SVD) y el grafo de poses con mínimos cuadrados, y termina con la vuelta completa de la casa, el cierre de lazo y el mapa que queda recto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/10-mapeo-y-slam.html.

El material de Computación está en proceso de curado: puede tener errores.

*Lo que este capítulo le agrega a la aspiradora:* hasta el [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html) el mapa de la casa era un dato; ahora lo dibuja ella misma con su lidar y aprende a corregirlo cuando la odometría se equivoca.

## Mapas de rejilla de ocupación y la actualización en log-odds

> **Imagínalo así.** Entras a una casa a oscuras con una linterna que solo ilumina en línea recta. Cada vez que el haz atraviesa un tramo sin tocar nada, anotas con lápiz en una cuadrícula «aquí parece libre»; cada vez que el haz choca contra algo, anotas «aquí parece haber algo». Si por una celda pasaron diez haces y solo uno chocó, la dejas como libre. Al final tienes una hoja con tres cosas: libre, ocupado y sin explorar (la hoja en blanco). Esa hoja es una rejilla de ocupación.

Una **rejilla de ocupación** (*occupancy grid*) divide el piso en celdas iguales y guarda, para cada una, la probabilidad de que esté ocupada. Hans Moravec y Alberto Elfes la propusieron en 1985 para mapear con sonar. La casa del curso, de 8 × 6 m, con celdas de 10 cm son $80 \times 60 = 4.800$ celdas (5.084 en los laboratorios, que agregan un anillo de una celda de margen para que la pared exterior no caiga justo en el borde de la rejilla). Cada celda se trata como una variable aleatoria independiente $m_i \in \{\text{libre}, \text{ocupada}\}$: es una simplificación (los obstáculos reales ocupan varias celdas vecinas a la vez), pero hace el cálculo trivial y funciona muy bien.

**El modelo inverso del sensor.** El lidar da una distancia $d$ por rayo. De ella se deduce un hecho sobre las celdas que el rayo cruzó (*inverse sensor model*): las anteriores al impacto están libres, la del impacto está ocupada y las de más allá son un misterio (el rayo no pasó). Si la lectura es la máxima (6,0 m, nada a la vista), el rayo declara libre todo su recorrido y no marca ninguna celda como ocupada. El modelo de haz del [capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html) iba en sentido contrario (dado el mapa, ¿qué lectura es probable?); aquí se invierte: dada la lectura, ¿qué creer de cada celda?

El curso usa un modelo muy simple: una celda atravesada por el rayo recibe $p(\text{ocupada}\mid z) = 0{,}4$ y la del impacto, $p(\text{ocupada}\mid z) = 0{,}7$. Para combinar muchas lecturas sin multiplicar probabilidades que se aplastan contra 0 y 1, se trabaja con **log-odds** (*log-odds*, logaritmo de las posibilidades a favor):

$$
l = \ln\frac{p}{1-p}, \qquad p = \frac{1}{1 + e^{-l}}
$$

**Deducción de la actualización.** Sea $m$ la ocupación de una celda y $z_{1:t}$ las lecturas hasta $t$. Por el teorema de Bayes, suponiendo que las lecturas son independientes dados el estado de la celda,

$$
p(m \mid z_{1:t}) = \frac{p(z_t \mid m)\, p(m \mid z_{1:t-1})}{p(z_t \mid z_{1:t-1})}, \qquad p(\neg m \mid z_{1:t}) = \frac{p(z_t \mid \neg m)\, p(\neg m \mid z_{1:t-1})}{p(z_t \mid z_{1:t-1})}
$$

Al dividir una por otra desaparece el denominador, que es común:

$$
\frac{p(m \mid z_{1:t})}{p(\neg m \mid z_{1:t})} = \frac{p(z_t \mid m)}{p(z_t \mid \neg m)} \cdot \frac{p(m \mid z_{1:t-1})}{p(\neg m \mid z_{1:t-1})}
$$

El factor de verosimilitud se escribe con el modelo inverso, aplicando Bayes otra vez a $p(m \mid z_t)$ y a su complemento, y el cociente de los dos priors a favor de $m$ queda como $\frac{p(m)}{1-p(m)}$ de signo cambiado:

$$
\frac{p(z_t \mid m)}{p(z_t \mid \neg m)} = \frac{p(m \mid z_t)}{1 - p(m \mid z_t)} \cdot \frac{1 - p(m)}{p(m)}
$$

Al tomar logaritmos, el producto se vuelve una suma:

$$
\boxed{\,l_t = l_{t-1} + \ln\frac{p(m \mid z_t)}{1 - p(m \mid z_t)} - l_0\,}
$$

con $l_0 = \ln\frac{p(m)}{1-p(m)}$ el log-odds a priori. Con prior de 0,5, $l_0 = 0$ y la actualización es una **suma**: cada lectura aporta un incremento fijo. Con los valores del curso, $\ln(0{,}7/0{,}3) = +0{,}85$ para un impacto y $\ln(0{,}4/0{,}6) = -0{,}41$ para un rayo que pasa. Una celda con un impacto y dos pases queda en $0{,}85 - 0{,}82 = +0{,}03$: apenas ocupada. En general, una celda termina ocupada ($l > 0$) cuando $0{,}85\,h > 0{,}41\,f$, es decir, cuando los impactos $h$ superan la mitad de los pases $f$ (aproximadamente $h > 0{,}48 f$).

*Diagrama: **El modelo inverso del sensor y la suma de log-odds.** Un rayo del lidar resta 0,41 a cada celda libre que cruza, suma 0,85 a la del impacto y no toca las de más allá. A la derecha, una celda con tres impactos y una lectura libre llega a $l = 2{,}14$ ($p = 0{,}89$); con el límite ±5, la probabilidad queda entre 0,007 y 0,993.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-1))

**Recortar los log-odds.** Si la celda de una pared suma +0,85 en cada barrido, tras 100 barridos vale +85 y nunca más podrá cambiar de opinión: si la silla se mueve, la celda tardaría decenas de rayos libres en volverse libre. Por eso la suma se **recorta** a un intervalo, $l \leftarrow \operatorname{clamp}(l + \Delta,\,-l_{max},\,l_{max})$; con $l_{max} = 5$, la probabilidad queda entre 0,007 y 0,993 y bastan 13 lecturas libres seguidas para pasar de $+5$ a una celda libre. Es un compromiso entre confiar en lo acumulado y poder olvidar, y el laboratorio lo muestra con una celda concreta.

> **Laboratorio interactivo: Rejilla de ocupación: recorre la casa con el lidar y mira el mapa llenarse de libre, ocupado y desconocido**
>
> La aspiradora recorre la vuelta completa de la casa, la ruta del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) (sala, dormitorio, sala, cocina, sala: nunca pasa por la puerta entre el dormitorio y la cocina; 83,45 s, 418 barridos del lidar de 360 rayos a 5 Hz) con su pose conocida, y cada barrido actualiza la rejilla con el modelo inverso. El laboratorio arranca detenido a los 12 s de recorrido; pulsa «Iniciar» (o arrastra «Avance de la vuelta») y mira cómo el gris desconocido se vuelve blanco libre y negro ocupado. Con los valores de partida (0,70 y 0,40, σ = 2 cm, límite ±5, semilla 42) la vuelta termina con 84,1 % de las celdas conocidas, 575 ocupadas (todas a menos de 10 cm de una pared o un mueble reales) y 4 celdas de mueble marcadas libres. Cambia el ruido: con σ = 0 salen 467 ocupadas, con σ = 5 cm salen 694 y con σ = 10 cm, 811 ocupadas, solo 94,9 % a menos de 10 cm de un obstáculo real y 16 celdas de mueble marcadas libres: el ruido engorda las paredes y, si es grande, agujerea los muebles. Cambia el modelo: con 0,90 y 0,10 (incrementos simétricos ±2,2) quedan 459 ocupadas, y con 0,55 y 0,45, 431; cuanto más pesa un pase frente a un impacto, más impactos hacen falta para que la celda quede ocupada. Mira la celda naranja, una del borde de la silla: con el límite ±5 llega a +5 hacia el barrido 95 y la vuelta la deja en −3,44 (libre: la cara de la silla cae a mitad de esa celda y, ya saturada en +5, cada rayo que la cruza le resta 0,41 sin que los impactos de antes cuenten); con el límite en 10 termina en +1,56. Puedes ver los log-odds como colores, o solo las tres clases.
>
> Se usa en la página: https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-lab-1

### Práctica (en la terminal): Construye el mapa de la casa con el lidar: la rejilla de ocupación en log-odds

Necesitas la carpeta `robotica` con el entorno activado (`pip install numpy matplotlib`) y el `casa.py` del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html) en la misma carpeta.

1. Guarda este script como `mapear.py`:

```
"""mapear.py: mapa de rejilla de ocupación en log-odds con el lidar de la aspiradora (poses conocidas).

Recorre la vuelta sala -> dormitorio -> sala -> cocina -> sala con la pose verdadera y actualiza, en cada
barrido (5 por segundo), las celdas de 10 cm que cruza cada rayo. Usa casa.py (capítulo 1).
Uso:  python mapear.py   (escribe mapa.png)
"""
import math

import numpy as np

from casa import CASA, CELDA, ROBOT, lidar, mover, segmentos

P_OCUPADA, P_LIBRE, LIMITE = 0.7, 0.4, 5.0          # modelo inverso del sensor y recorte de los log-odds
L_OCUPADA = math.log(P_OCUPADA / (1 - P_OCUPADA))   # +0,85
L_LIBRE = math.log(P_LIBRE / (1 - P_LIBRE))         # -0,41
NX, NY, DT = 82, 62, 0.05      # 80 x 60 celdas de la casa más un anillo de margen para la pared de afuera
RUTA = [(0.5, 0.3), (1.2, 0.7), (4.3, 0.7), (4.3, 1.3), (5.9, 1.3), (5.9, 1.7), (4.6, 1.7), (4.6, 4.3),
        (6.4, 4.3), (6.4, 4.7), (4.6, 4.7), (4.0, 4.0), (1.0, 3.8), (0.5, 0.8), (0.5, 0.3)]   # la RUTA del capítulo 8: siempre por las puertas de la sala

def angulo(a):
    return math.atan2(math.sin(a), math.cos(a))

def comandos():
    """(v, w) por ciclo de 0,05 s: gira en el sitio hacia el siguiente punto y avanza recto a 0,30 m/s."""
    cmds, th = [], CASA["base"][2]
    destinos = [(math.atan2(y1 - y0, x1 - x0), math.hypot(x1 - x0, y1 - y0)) for (x0, y0), (x1, y1) in zip(RUTA, RUTA[1:])]
    destinos.append((CASA["base"][2], 0.0))
    for objetivo, largo in destinos:
        d = angulo(objetivo - th)
        n = math.ceil(abs(d) / (ROBOT["w_max"] * DT))
        cmds += [(0.0, d / (n * DT))] * n
        th = objetivo
        n = round(largo / (ROBOT["v_max"] * DT))
        cmds += [(largo / (n * DT), 0.0)] * n if n else []
    return cmds

def actualizar(L, tocada, pose, barrido):
    """Modelo inverso del sensor: libres las celdas que cruza el rayo, ocupada la del impacto."""
    x, y, th = pose
    for i, d in enumerate(barrido):
        a = th + 2 * math.pi * i / len(barrido)
        c, s = math.cos(a), math.sin(a)
        golpe = d < ROBOT["lidar"]["r_max"] - 1e-9
        impacto = (int((y + d * s) // CELDA) + 1, int((x + d * c) // CELDA) + 1) if golpe else None
        ultima = None
        for r in np.arange(0.0, d - 1e-9, 0.04):
            celda = (int((y + r * s) // CELDA) + 1, int((x + r * c) // CELDA) + 1)
            if not (0 <= celda[0] < NY and 0 <= celda[1] < NX):
                break
            if celda == ultima or celda == impacto:
                continue
            ultima = celda
            L[celda] = np.clip(L[celda] + L_LIBRE, -LIMITE, LIMITE)
            tocada[celda] = True
        if impacto and 0 <= impacto[0] < NY and 0 <= impacto[1] < NX:
            L[impacto] = np.clip(L[impacto] + L_OCUPADA, -LIMITE, LIMITE)
            tocada[impacto] = True

def distancia_a_obstaculo(segs):
    """Distancia del centro de cada celda a la pared o al mueble más cercano (0 dentro de un mueble)."""
    x = (np.arange(NX) - 0.5) * CELDA
    y = (np.arange(NY) - 0.5) * CELDA
    X, Y = np.meshgrid(x, y)
    d = np.full(X.shape, np.inf)
    for x1, y1, x2, y2 in segs:
        ex, ey = x2 - x1, y2 - y1
        t = np.clip(((X - x1) * ex + (Y - y1) * ey) / (ex * ex + ey * ey), 0, 1)
        d = np.minimum(d, np.hypot(X - x1 - t * ex, Y - y1 - t * ey))
    for a, b, c, e in CASA["muebles"].values():
        d[(X >= a) & (X <= c) & (Y >= b) & (Y <= e)] = 0.0
    return d

def main():
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    rng, segs = np.random.default_rng(42), segmentos()
    L, tocada = np.zeros((NY, NX)), np.zeros((NY, NX), bool)
    pose, barridos = CASA["base"], 0
    for k, (v, w) in enumerate(comandos()):
        if k % 4 == 0:                                  # lidar a 5 Hz, control a 20 Hz
            actualizar(L, tocada, pose, lidar(pose, segs, rng))
            barridos += 1
        pose = mover(pose, v, w, DT)

    ocupada = L > 0
    cerca = distancia_a_obstaculo(segs) <= 0.1 + 1e-9
    print(f"{barridos} barridos de {len(comandos()) * DT:.2f} s")
    print(f"Celdas conocidas: {tocada.mean() * 100:.1f} % de {NX * NY}")
    print(f"Celdas ocupadas: {ocupada.sum()}, de ellas {(ocupada & cerca).sum() / ocupada.sum() * 100:.1f} % "
          f"a 10 cm o menos de una pared o un mueble reales")

    p = 1 / (1 + np.exp(-L))
    fig, ejes = plt.subplots(1, 2, figsize=(11, 4.2))
    ejes[0].imshow(1 - p, origin="lower", extent=(-0.1, 8.1, -0.1, 6.1), cmap="gray", vmin=0, vmax=1)
    ejes[0].set_title("Probabilidad de ocupada (negro = ocupada, gris = desconocida)")
    clases = np.where(~tocada, 0.5, np.where(ocupada, 0.0, 1.0))
    ejes[1].imshow(clases, origin="lower", extent=(-0.1, 8.1, -0.1, 6.1), cmap="gray", vmin=0, vmax=1)
    ejes[1].set_title("Tres clases: libre, ocupada, desconocida")
    fig.savefig("mapa.png", dpi=110, bbox_inches="tight")
    print("Listo: mapa.png")

if __name__ == "__main__":
    main()
```

2. Con el entorno activado, ejecútalo:

```
python mapear.py
```

3. Abre `mapa.png`. Cambia `P_OCUPADA` a `0.9` y `P_LIBRE` a `0.1`, o `LIMITE` a `1.0`, y vuelve a ejecutar.

**Qué observar:** el script imprime 418 barridos de 83,45 s, 84,1 % de las celdas conocidas y 582 ocupadas, todas a 10 cm o menos de un obstáculo real. En `mapa.png`, el negro es ocupado, el blanco libre y el gris desconocido: el interior del sofá, de la mesa y de la cama queda sin explorar (el lidar solo ve la cara que mira al robot). Con 0,9 y 0,1 las ocupadas bajan a 470 (el impacto pesa lo mismo que un pase) y con el límite en 1 son 540. El mapa coincide, salvo por el azar de numpy (otra secuencia que la del navegador), con el del laboratorio (575 ocupadas allá); la duración es la misma, 1.669 ciclos de 0,05 s.

## Mapas de características y mapas topológicos

> **Imagínalo así.** Si te pido que le expliques a un visitante cómo llegar a la cocina, no le das la cuadrícula del piso: le dices «cruza la sala, pasa por la puerta junto al sofá y gira a la derecha». Eso es un mapa topológico. Si en cambio le das el plano con la posición de cada columna y de cada esquina, le das un mapa de características. La rejilla es el plano milimetrado: sirve para todo, pero pesa.

La rejilla guarda **todo el espacio**, también el vacío. Hay dos alternativas más compactas, que se ven en el diagrama de abajo sobre la misma casa:

- Un **mapa de características** (*feature-based map*, o de *landmarks*) es una lista: cada marca (una esquina, una puerta, una columna, una baliza como las del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html)) tiene su posición y su incertidumbre. Ocupa muy poco y es el que usa el **SLAM** (*Simultaneous Localization And Mapping*, localización y mapeo simultáneos; la sección 3 lo define) con **filtro de Kalman extendido** (*Extended Kalman Filter*, **EKF**), el EKF-SLAM de la sección 4, pero exige poder **extraer** las marcas de la lectura y **reconocer** cuál es cuál (la **asociación de datos**, *data association*, que es la parte difícil). Con un lidar de paredes lisas, las marcas útiles son las esquinas y los bordes de las puertas.
- Un **mapa topológico** (*topological map*) es un grafo: los **nodos** (*nodes*) son lugares (la sala, el dormitorio, la cocina) y las **aristas** (*edges*) dicen cómo se pasa de uno a otro (la puerta). En la casa del curso solo hay dos, sala–dormitorio y sala–cocina: la puerta entre el dormitorio y la cocina no figura, porque la aspiradora no cabe (entre la cama y el muro quedan 0,40 m y, con 0,17 m de radio a cada lado, la rejilla inflada la cierra, como se ve en el [capítulo 11](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html)). No tiene medidas, o tiene muy pocas (una distancia aproximada por arista). No sirve para esquivar una silla, pero sí para decidir «de la sala a la cocina» sin recorrer 4.800 celdas; los planificadores de ruta de la ciudad (la red de calles) son mapas topológicos.

*Diagrama: **Tres mapas de la misma casa.** La rejilla guarda cada celda de 10 cm (aquí dibujada de 50 cm), con libres, ocupadas y desconocidas; el mapa de características guarda una lista de marcas con su posición; el topológico guarda lugares y las puertas por donde cabe la aspiradora (sin la de dormitorio a cocina), sin medidas. Cuanto menos geométrico es el mapa, menos pesa y menos sirve para esquivar obstáculos.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-2))

En la práctica se combinan: una rejilla para moverse con precisión por el cuarto y una capa topológica por encima para decidir la secuencia de cuartos. Es la misma jerarquía que tiene el mapa de calles de cualquier aplicación de navegación frente a la foto satelital.

## El problema del huevo y la gallina: localizar y mapear a la vez

> **Imagínalo así.** Te sueltan en una casa desconocida con los ojos vendados a medias y te piden dibujar el plano. Para saber dónde dibujar la pared necesitas saber dónde estás; para saber dónde estás, necesitarías el plano. Si cuentas tus pasos y te equivocas un poco al principio, tu plano sale torcido, y como tu plano está torcido, te crees en un lugar que no es. Cada error alimenta al otro.

Los capítulos [8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y [9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html) resolvieron la localización suponiendo un mapa **conocido**. Con la pose conocida, este capítulo ya resolvió el mapeo (primer laboratorio, donde el lidar tenía la pose verdadera). Lo difícil es que **ninguna de las dos cosas se conoce**: es el **SLAM**. Formalmente se quiere la distribución conjunta de la trayectoria y el mapa dadas las lecturas $z$ y las órdenes (o la odometría) $u$:

$$
p(x_{1:t},\, m \mid z_{1:t},\, u_{1:t})
$$

El problema se vuelve visible con la odometría del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html), una cuenta que solo acumula: en el segundo laboratorio de este capítulo (una rueda 0,3 % más ancha de lo que el robot cree y 1 % de ruido en cada rueda) el error de giro se acumula y, al volver a la base, la odometría dice que está a 1,20 m de ella y torcida 16,9°. Los puntos del lidar se colocan según esa pose equivocada y cada pared aparece dos veces, una por cada pasada. Ningún sensor corrige eso solo: el lidar mide la distancia a la pared, no dónde está el robot en el mundo.

*Diagrama: **Localizar necesita el mapa, mapear necesita la pose.** Cada uno de los dos problemas, por separado, supone el otro resuelto. SLAM estima la trayectoria y el mapa juntos, con la distribución conjunta de la derecha; las tres familias de solución son los filtros, las partículas y los grafos.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-3))

Las soluciones se agrupan en tres familias, en orden cronológico: los **filtros** (EKF-SLAM, Smith, Self y Cheeseman, 1986-1990), las **partículas** (FastSLAM, Montemerlo y colaboradores, 2002, y su versión de rejilla, `gmapping`, que lleva un mapa por partícula, como el filtro del [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html)) y los **grafos de poses** (Lu y Milios, 1997; Thrun y Montemerlo, 2006). Es habitual dividir cualquier sistema en un **frente** (*front-end*), que convierte las lecturas en restricciones (alinear dos barridos, reconocer un lugar), y una **retaguardia** (*back-end*), que optimiza la trayectoria y el mapa con esas restricciones. Las dos secciones siguientes son el frente (ICP) y la retaguardia (el grafo).

## EKF-SLAM y su costo cuadrático

> **Imagínalo así.** Imagina un grupo de excursionistas atados con cuerdas elásticas: cuando uno avanza, los demás sienten el tirón. Si de pronto uno de ellos encuentra un mojón conocido y se corrige, el tirón se reparte por todas las cuerdas y todos se corrigen un poco. En EKF-SLAM las «cuerdas» son las correlaciones entre lo que el robot cree del mapa y de sí mismo, y guardarlas es lo que lo hace caro.

El **EKF-SLAM** aplica el filtro de Kalman extendido del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) a un estado que junta al robot y a todas las marcas, $N$ de ellas:

$$
\mu = (x,\ y,\ \theta,\ m_{1,x},\ m_{1,y},\ \dots,\ m_{N,x},\ m_{N,y})^\top, \qquad \Sigma \in \mathbb{R}^{(3+2N)\times(3+2N)}
$$

La **predicción** con el movimiento solo cambia la pose: las marcas no se mueven, así que solo se actualiza el bloque del robot y sus cruces con las marcas. La **corrección** con la marca $j$ (distancia y rumbo, como las balizas del capítulo 8) usa la ganancia de siempre,

$$
K = \bar\Sigma\, H^\top (H \bar\Sigma H^\top + R)^{-1}, \qquad \Sigma = (I - K H)\,\bar\Sigma
$$

con $H$ nula salvo en las columnas de la pose y de la marca $j$. Lo notable es que $K$ **no es nula en las demás marcas**: como la covarianza $\bar\Sigma$ guarda las correlaciones entre todo lo estimado, ver una marca mejora la estimación de las que se veían junto a ella. Cuando el robot reconoce una marca vista hace mucho, la corrección viaja por esas correlaciones hasta la pose y todo el mapa. Ese reparto es el corazón del cierre de lazo, y es lo que hace correcta la solución.

También es lo que la encarece. $\Sigma$ es densa y tiene $(3 + 2N)^2$ entradas; cada corrección es una actualización de rango bajo de toda la matriz, de costo $O(N^2)$ en tiempo (y en memoria). Con 100 marcas son 41.209 entradas; con 1.000, más de cuatro millones; con 10.000, cuatrocientos millones.

*Diagrama: **La estructura del EKF-SLAM.** El estado junta la pose (3 números) con 2 por marca; la covarianza tiene bloques de pose contra pose, pose contra marcas y marcas contra marcas, y se actualiza completa en cada corrección. La tabla da su tamaño según el número de marcas $N$: crece con el cuadrado.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-4))

Hay otros límites. El EKF linealiza en un solo punto, y con errores de giro grandes la linealización falla y el filtro se vuelve **inconsistente** (cree saber más de lo que sabe). Una marca mal asociada contamina todo y no se puede deshacer. Por eso el EKF-SLAM sirvió para entender el problema (y para mapas chicos) y hoy casi nadie lo usa en robots de interior; los sistemas de lidar y los de cámara, como se verá, usan grafos.

## Alinear lecturas: ICP (*iterative closest point*)

> **Imagínalo así.** Tienes dos calcos de la misma planta de una casa hechos desde dos puestos distintos, a mano alzada. Los pones uno sobre otro en la mesa a la luz de una ventana: no coinciden. Mueves y giras uno hasta que la mayoría de los trazos casi se tocan; luego lo repites con más cuidado. Eso es ICP: emparejar cada punto con el trazo más cercano del otro, mover el calco para que esos pares se acerquen lo más posible y volver a empezar.

Un barrido del lidar es una nube de puntos en el marco del robot. Si el robot se movió entre dos barridos, la misma pared aparece en lugares distintos; **alinear** los barridos (*scan matching*) da cuánto se movió, sin usar las ruedas. El **ICP** (*Iterative Closest Point*, punto más cercano iterativo; Besl y McKay, 1992, y Chen y Medioni, 1992) lo hace así, con una nube $P = \{p_i\}$ por mover y una nube $Q$ de referencia:

1. **Emparejar.** Para cada $p_i$ (ya transformado con la estimación actual) tomar su vecino más cercano $q_i$ en $Q$; descartar los pares a más de una distancia máxima (0,5 m aquí) por si el punto no tiene pareja.
2. **Alinear.** Hallar el giro $R$ y la traslación $t$ que minimicen $\sum_i \lVert R p_i + t - q_i \rVert^2$ para esos pares.
3. **Aplicar y repetir** hasta que la transformación casi no cambie.

El paso 2 tiene una solución cerrada. Derivando respecto de $t$ se obtiene $t = \bar q - R\bar p$, con $\bar p$ y $\bar q$ las medias de los puntos emparejados. Sustituyendo y centrando ($p'_i = p_i - \bar p$, $q'_i = q_i - \bar q$), queda por minimizar $\sum_i \lVert R p'_i - q'_i \rVert^2$. Como $R$ es una rotación, $\lVert R p'_i \rVert = \lVert p'_i \rVert$, y al expandir el cuadrado solo importa el término cruzado:

$$
\sum_i \lVert R p'_i - q'_i \rVert^2 = \sum_i \lVert p'_i \rVert^2 + \sum_i \lVert q'_i \rVert^2 - 2\sum_i {q'_i}^\top R\, p'_i
$$

Minimizar equivale a **maximizar** $\sum_i {q'_i}^\top R\, p'_i = \operatorname{tr}(R H)$, con la matriz $H = \sum_i p'_i {q'_i}^\top$ (de 2 × 2 en el plano). Sea $H = U S V^\top$ su **descomposición en valores singulares** (SVD; el álgebra detrás está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Entonces $\operatorname{tr}(R U S V^\top) = \operatorname{tr}(S\, V^\top R U)$, y como $M = V^\top R U$ es ortogonal, sus entradas valen a lo sumo 1 y la traza queda acotada por $\operatorname{tr}(S)$, que se alcanza con $M = I$. De ahí:

$$
R = V U^\top
$$

Si $\det(V U^\top) = -1$ el resultado sería una reflexión y no un giro; se corrige cambiando el signo de la última columna de $V$. En el plano la SVD se reduce a un arcotangente: $\theta = \operatorname{atan2}\!\big(\sum_i (p'_{i,x} q'_{i,y} - p'_{i,y} q'_{i,x}),\ \sum_i (p'_{i,x} q'_{i,x} + p'_{i,y} q'_{i,y})\big)$, que es lo que usa el laboratorio; la práctica usa la SVD general, la que sirve en 3D.

*Diagrama: **Una iteración de ICP.** Se empareja cada punto de la fuente con el más cercano del objetivo, se centran las nubes, se calcula la SVD de $H$ y se obtienen $R = VU^\top$ y $t = \bar q - R\bar p$; se mueve la fuente y se repite. Converge a un mínimo local: la suposición inicial importa.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-5))

ICP converge siempre, pero a un **mínimo local**: los emparejamientos de la primera vuelta pueden ser casi todos erróneos si las nubes empiezan muy desalineadas. Por eso se arranca con la odometría como suposición inicial, y por eso hay variantes (punto a línea, *Generalized ICP*, **NDT**, *Normal Distributions Transform*, transformada de distribuciones normales) y un chequeo de calidad (residuo y número de pares) antes de confiar en el resultado. En esta casa, con un par de barridos desde poses cercanas, la práctica recupera el desplazamiento con menos de 4 cm de error hasta 40° de giro y falla con 80°.

### Práctica (en la terminal): Alinea dos barridos del lidar con ICP y SVD, y mira dónde deja de funcionar

Necesitas la carpeta `robotica` con el entorno activado, `casa.py` y SciPy (`pip install scipy`, ya instalado desde el [capítulo 2](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html)).

1. Guarda este script como `icp.py`:

```
"""icp.py: alinear dos barridos del lidar con ICP (punto a punto, SVD) y ver hasta dónde aguanta.

Dos barridos desde poses cercanas de la sala; ICP busca la transformación entre ellos y se compara con la
verdad. Usa casa.py (capítulo 1) y SciPy (cKDTree para el vecino más cercano). Uso:  python icp.py
"""
import math

import numpy as np
from scipy.spatial import cKDTree

from casa import ROBOT, lidar, segmentos

def puntos(pose, barrido):
    """Puntos del barrido en el marco del propio robot, sin las lecturas máximas."""
    a = 2 * math.pi * np.arange(len(barrido)) / len(barrido)
    ok = barrido < ROBOT["lidar"]["r_max"] - 1e-6
    return np.column_stack([barrido[ok] * np.cos(a[ok]), barrido[ok] * np.sin(a[ok])])

def alinear(P, Q):
    """Mínimos cuadrados cerrado: R, t tales que R p + t ≈ q (centrar, SVD de H, R = V Uᵀ)."""
    pc, qc = P.mean(axis=0), Q.mean(axis=0)
    H = (P - pc).T @ (Q - qc)
    U, _, Vt = np.linalg.svd(H)
    D = np.diag([1.0, np.sign(np.linalg.det(Vt.T @ U.T))])   # evita una reflexión
    R = Vt.T @ D @ U.T
    return R, qc - R @ pc

def icp(P, Q, R0=np.eye(2), t0=np.zeros(2), max_dist=0.5, iteraciones=60):
    """Alinea la nube P con Q. Cada vuelta: emparejar, descartar pares lejanos, alinear, repetir."""
    arbol = cKDTree(Q)
    R, t = R0.copy(), t0.copy()
    for k in range(iteraciones):
        d, j = arbol.query(P @ R.T + t)
        buenos = d < max_dist
        if buenos.sum() < 10:
            break
        dR, dt = alinear(P[buenos] @ R.T + t, Q[j[buenos]])
        R, t = dR @ R, dR @ t + dt
        if np.hypot(*dt) + abs(math.atan2(dR[1, 0], dR[0, 0])) < 1e-8:
            break
    d, j = arbol.query(P @ R.T + t)
    buenos = d < max_dist
    return R, t, math.sqrt(np.mean(d[buenos] ** 2)), int(buenos.sum()), k + 1

def pose_relativa(a, b):
    """Pose de b vista desde a: a⁻¹ ∘ b, como (x, y, θ)."""
    c, s = math.cos(a[2]), math.sin(a[2])
    dx, dy = b[0] - a[0], b[1] - a[1]
    return c * dx + s * dy, -s * dx + c * dy, math.atan2(math.sin(b[2] - a[2]), math.cos(b[2] - a[2]))

def main():
    rng, segs = np.random.default_rng(42), segmentos()
    A = (1.5, 3.8, 0.0)
    barrido_a = lidar(A, segs, rng)
    Q = puntos(A, barrido_a)
    print("desplazamiento verdadero -> ICP (x, y, giro) y residuo")
    for dx, dy, giro in [(0.2, 0.1, 5), (0.5, -0.4, 20), (0.8, 0.5, 40), (1.0, 0.2, 80), (0.5, 0.5, 120)]:
        B = (A[0] + dx, A[1] + dy, math.radians(giro))
        P = puntos(B, lidar(B, segs, rng))
        verdad = pose_relativa(A, B)
        R, t, res, n, it = icp(P, Q)
        est = (t[0], t[1], math.degrees(math.atan2(R[1, 0], R[0, 0])))
        err = math.hypot(est[0] - verdad[0], est[1] - verdad[1])
        err_giro = abs(est[2] - math.degrees(verdad[2]))
        estado = f"error {err * 100:5.1f} cm y {err_giro:4.1f}°: " + ("bien" if err < 0.10 and err_giro < 2 else "FALLÓ")
        print(f"  ({verdad[0]:+.2f} {verdad[1]:+.2f} {math.degrees(verdad[2]):+6.1f}°) -> "
              f"({est[0]:+.2f} {est[1]:+.2f} {est[2]:+6.1f}°)  residuo {res * 100:5.1f} cm, "
              f"{n:3d} pares, {it:2d} iter.  {estado}")

if __name__ == "__main__":
    main()
```

2. Ejecútalo:

```
python icp.py
```

3. Cambia la lista de desplazamientos al final de `main` (por ejemplo, `(0.5, 0.0, 60)`) o `max_dist` de 0,5 a 0,2 y mira qué cambia.

**Qué observar:** el script imprime cinco pares de barridos con desplazamientos crecientes. Los tres primeros (hasta 40° de giro) se recuperan con 0,3 a 3,7 cm de error y menos de 1°; los dos últimos (80° y 120°) fallan por más de un metro y casi 100° de giro: ICP cayó en un mínimo local, con un residuo de 17 a 23 cm contra 3 a 7 cm. Fíjate también en que el residuo de un alineamiento correcto no es cero (3 a 7 cm): dos barridos desde poses distintas no muestrean los mismos puntos de la pared.

## SLAM con grafos de poses y optimización por mínimos cuadrados

> **Imagínalo así.** Colocas clavos en una pared: uno por cada lugar donde estuvo la aspiradora. Entre cada par de clavos consecutivos amarras un resorte cuya longitud de reposo es lo que dijo la odometría. Los resortes tiran de los clavos hasta un equilibrio en el que cada uno queda casi donde dijo la odometría. Un día la aspiradora reconoce que el último clavo debería estar sobre el primero y amarras entre ellos un resorte nuevo, de longitud cero. De golpe todos los clavos se reacomodan: el error se reparte por toda la cadena. Esa pared de clavos y resortes es un **grafo de poses**.

Un **grafo de poses** (*pose graph*) tiene un **nodo** (*node*) por cada pose del robot $x_i = (x, y, \theta)$ en que se dejó un barrido (aquí, uno por segundo: 85 nodos en la vuelta de la casa) y una **arista** (*edge*) por cada medición de la pose relativa entre dos nodos: la odometría une consecutivos, y ICP o el cierre de lazo unen los lejanos. Una arista $(i, j)$ trae la pose relativa medida $z_{ij}$ y su **información** $\Omega_{ij}$ (*information matrix*, matriz de información: la inversa de su covarianza, cuanto más confiable la medición, más rígido el resorte). El **error** de la arista es cuánto difiere lo que dicen los nodos de lo que dice la medición:

$$
e_{ij}(x) = \big[\, Z_{ij}^{-1}\,\big(X_i^{-1} X_j\big)\,\big]_{(x,\,y,\,\theta)}
$$

donde $X$ y $Z$ son las matrices homogéneas del [capítulo 2](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html) y $X_i^{-1}X_j$ es la pose del nodo $j$ vista desde el $i$. El problema es un **problema de mínimos cuadrados** (*least squares*):

$$
x^* = \arg\min_x \sum_{(i,j)} e_{ij}(x)^\top\, \Omega_{ij}\, e_{ij}(x)
$$

No tiene solución cerrada (las poses entran con senos y cosenos), así que se resuelve con **Gauss-Newton**: se linealiza el error alrededor de la estimación actual, $e_{ij}(x + \Delta x) \approx e_{ij} + J_{ij}\Delta x$; al derivar la suma e igualar a cero se obtiene el sistema normal

$$
\Big(\sum J_{ij}^\top \Omega_{ij} J_{ij}\Big)\,\Delta x = -\sum J_{ij}^\top \Omega_{ij}\, e_{ij}, \qquad x \leftarrow x + \Delta x
$$

Con $e_t = R_{ij}^\top\big(R_i^\top (t_j - t_i) - t_{ij}\big)$ y $e_\theta = \theta_j - \theta_i - \theta_{ij}$, el jacobiano de una arista solo tiene dos bloques de 3 × 3 distintos de cero:

$$
A_{ij} = \begin{pmatrix} -R_{ij}^\top R_i^\top & R_{ij}^\top \dfrac{\partial R_i^\top}{\partial\theta_i}(t_j - t_i) \\ 0 & -1 \end{pmatrix}, \qquad B_{ij} = \begin{pmatrix} R_{ij}^\top R_i^\top & 0 \\ 0 & 1 \end{pmatrix}
$$

(en el laboratorio el jacobiano se calcula por diferencias finitas; con las fórmulas de arriba es lo mismo). Como cada arista toca solo dos nodos, la matriz del sistema es **rala** (*sparse*, casi todo ceros), y por eso las bibliotecas que resuelven grafos de miles de nodos en tiempo real (g2o, *general graph optimization*; GTSAM, *Georgia Tech Smoothing And Mapping*; Ceres) la factorizan con métodos para matrices ralas. Falta una cosa: el sistema no tiene solución única, porque desplazar o girar **todo** el grafo no cambia ningún error. Se resuelve **anclando** el primer nodo, que es el origen del mapa.

Un caso de juguete en una dimensión (donde las poses son un solo número) muestra el reparto. La aspiradora da tres pasos de 1,0 m medidos por la odometría y, además, un cierre de lazo dice que el último nodo está a 2,7 m del primero. Las cuatro mediciones tienen el mismo peso. Se minimiza $\sum_{i=1}^{3}(d_i - 1)^2 + (d_1 + d_2 + d_3 - 2{,}7)^2$ y, por simetría, $d_i = d$ con $6(d - 1) + 6(3d - 2{,}7) = 0$, es decir $d = 0{,}925$ m. Los 0,3 m de desacuerdo se repartieron entre los resortes: 0,075 m por cada paso y 0,075 m del cierre. Si el cierre fuese cien veces más rígido ($\Omega$ cien veces mayor), ganaría casi por completo: $d = 0{,}900$ y el último nodo en 2,70 m.

*Diagrama: **El grafo de poses y la arista de cierre.** Izquierda: la odometría deriva y el último nodo (naranja) queda lejos del primero (azul). Centro: ICP reconoce el lugar y agrega una arista de cierre (verde). Derecha: tras optimizar, el error se reparte por toda la cadena. Abajo, la función que se minimiza y el sistema de Gauss-Newton.* ([ver el diagrama](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-diagrama-6))

### Práctica (en la terminal): Optimiza un grafo de poses con SciPy y cierra una vuelta cuadrada

Necesitas la carpeta `robotica` con el entorno activado y SciPy. Este script no usa la casa: simula una vuelta cuadrada de 2 m de lado.

1. Guarda este script como `grafo.py`:

```
"""grafo.py: SLAM con un grafo de poses y mínimos cuadrados (SciPy), con una vuelta cuadrada de 2 m de lado.

La aspiradora da una vuelta, su odometría deriva y, al volver al punto de partida, un cierre de lazo (que en el
capítulo sale de ICP) agrega una arista entre el último nodo y el primero. Minimiza la suma de errores de
todas las aristas con scipy.optimize.least_squares. Uso:  python grafo.py   (escribe grafo.png)
"""
import math

import numpy as np
from scipy.optimize import least_squares

def ang(a):
    return math.atan2(math.sin(a), math.cos(a))

def componer(a, b):
    c, s = math.cos(a[2]), math.sin(a[2])
    return np.array([a[0] + c * b[0] - s * b[1], a[1] + s * b[0] + c * b[1], ang(a[2] + b[2])])

def relativa(a, b):
    """a⁻¹ ∘ b: la pose de b vista desde a."""
    c, s = math.cos(a[2]), math.sin(a[2])
    dx, dy = b[0] - a[0], b[1] - a[1]
    return np.array([c * dx + s * dy, -s * dx + c * dy, ang(b[2] - a[2])])

def vuelta_cuadrada(rng, lado=2.0, paso=0.2):
    """Poses verdaderas de la vuelta y las poses relativas que mide la odometría (con ruido y sesgo de giro)."""
    n_lado = round(lado / paso)
    verdad, rel_odo = [np.array([0.0, 0.0, 0.0])], []
    for _ in range(4):
        for i in range(n_lado):
            giro = math.pi / 2 if i == n_lado - 1 else 0.0               # gira 90° al final de cada lado
            mov = np.array([paso, 0.0, giro])
            verdad.append(componer(verdad[-1], mov))
            ruido = np.array([rng.normal(0, 0.01), rng.normal(0, 0.01), rng.normal(0, 0.01) + math.radians(0.7)])
            rel_odo.append(mov + ruido)
    return verdad, rel_odo

def residuos(v, aristas, x0):
    X = np.vstack([x0, v.reshape(-1, 3)])                        # el nodo 0 queda fijo (el origen del mapa)
    r = []
    for i, j, z, sigma in aristas:
        e = relativa(z, relativa(X[i], X[j]))                    # Z⁻¹ (Xᵢ⁻¹ Xⱼ): vale 0 si la arista se cumple
        r.extend(e / sigma)
    return np.array(r)

def main():
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    rng = np.random.default_rng(42)
    verdad, rel_odo = vuelta_cuadrada(rng)
    n = len(verdad)
    X0 = [verdad[0]]
    for z in rel_odo:                                            # la odometría sola: componer paso a paso
        X0.append(componer(X0[-1], z))
    X0 = np.array(X0)
    sigma_odo = np.array([0.02, 0.02, 0.02])
    aristas = [(i, i + 1, rel_odo[i], sigma_odo) for i in range(n - 1)]
    aristas.append((0, n - 1, np.array([0.0, 0.0, 0.0]), np.array([0.01, 0.01, 0.005])))   # el cierre: «aquí ya estuve»

    sol = least_squares(residuos, X0[1:].ravel(), args=(aristas, X0[0]))
    X1 = np.vstack([X0[0], sol.x.reshape(-1, 3)])

    def ate(X):
        return math.sqrt(np.mean(np.sum((X[:, :2] - np.array(verdad)[:, :2]) ** 2, axis=1)))

    print(f"{n} nodos, {len(aristas)} aristas")
    print(f"Distancia entre el último nodo y el primero (deben coincidir): {np.hypot(*X0[-1][:2]):.2f} m con la odometría, "
          f"{np.hypot(*X1[-1][:2]):.2f} m con el grafo")
    print(f"Error de posición medio de los nodos: {ate(X0):.3f} m antes, {ate(X1):.3f} m después "
          f"({sol.nfev} evaluaciones, costo {2 * sol.cost:.1f})")

    V = np.array(verdad)
    fig, ax = plt.subplots(figsize=(5.5, 5.5))
    ax.plot(V[:, 0], V[:, 1], "k--", label="verdad")
    ax.plot(X0[:, 0], X0[:, 1], "o-", ms=3, color="#d1495b", label="odometría sola")
    ax.plot(X1[:, 0], X1[:, 1], "o-", ms=3, color="#2a6fdb", label="grafo optimizado")
    ax.set_aspect("equal")
    ax.legend()
    fig.savefig("grafo.png", dpi=110, bbox_inches="tight")
    print("Listo: grafo.png")

if __name__ == "__main__":
    main()
```

2. Ejecútalo:

```
python grafo.py
```

3. Abre `grafo.png`. Cambia el sesgo de giro por paso (`math.radians(0.7)`) a `0.0` y a `1.5`, o las desviaciones de la arista de cierre (`0.01, 0.01, 0.005`) a `0.5, 0.5, 0.25`, y vuelve a ejecutar.

**Qué observar:** el script imprime 41 nodos y 41 aristas, y que el último nodo estaba a 0,65 m del primero con la odometría y a 0,00 m con el grafo; el error de posición medio baja de 0,343 a 0,021 m. En `grafo.png` la línea roja (odometría) no cierra el cuadrado y la azul (grafo) coincide con la punteada (verdad). Con sesgo `0.0` la odometría casi no deriva (0,025 m de error medio) y el grafo casi no tiene qué corregir (0,021 m); con `1.5` la odometría termina a 1,27 m del primer nodo (0,689 m de error medio) y el grafo la deja en 0,021 m. Con las desviaciones del cierre en `0.5, 0.5, 0.25` la arista es tan blanda que el error medio solo baja de 0,343 a 0,250 m, igual que el cierre con σ = 20 cm del laboratorio.

## El cierre de lazo: reconocer un lugar ya visitado

> **Imagínalo así.** Caminas por un bosque sin brújula, contando pasos, y tu cuenta se desvía poco a poco. Pero de pronto reconoces el árbol retorcido junto al que pasaste hace una hora. En ese instante sabes algo que ninguna cuenta de pasos te daba: «estoy exactamente donde estuve». No solo corriges tu posición actual: entiendes que todo el recorrido intermedio estaba un poco torcido y lo puedes enderezar.

La odometría acumula error sin límite: cada paso agrega un poco y nada lo compensa. Un **cierre de lazo** (*loop closure*) es el momento en que el robot reconoce que está en un lugar donde ya estuvo; es la única información que **acota** el error, porque conecta dos nodos lejanos en el tiempo con una medición independiente de la deriva. Tiene dos partes:

1. **Detectar el lugar.** Hay que proponer candidatos: nodos viejos cuya pose estimada esté cerca de la actual (así se hace en el laboratorio: el último barrido contra el primero) o, sin depender de la odometría, un descriptor del barrido o de la imagen que se compare con una base de lugares vistos (en cámara, el tema es de [Visión por computador](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html); con lidar, métodos como el *scan matching* con búsqueda amplia que usa Cartographer).
2. **Medir la diferencia.** ICP entre los dos barridos da la pose relativa $z_{0,N}$, con una información $\Omega$ alta, y se agrega al grafo como una arista más.

Un cierre **falso** es peor que ninguno. Si dos pasillos iguales se confunden (*perceptual aliasing*, confusión perceptual), la arista equivocada dobla el mapa sobre sí mismo y la optimización lo deja torcido sin remedio. Por eso un sistema serio verifica el candidato (el residuo de ICP y el número de pares deben ser buenos, como en la práctica) y los respaldos modernos usan funciones de pérdida robustas que aceptan que alguna arista esté mal.

> **Laboratorio interactivo: Cierre de lazo: da una vuelta completa, activa el cierre y mira cómo el grafo de poses corrige el mapa torcido**
>
> Con la semilla 42 la aspiradora da la vuelta sala, dormitorio, sala, cocina, sala (la del capítulo 8: la puerta entre el dormitorio y la cocina no se cruza), con la odometría de ruedas con ruido de 1 % y una rueda derecha 0,3 % más ancha de lo supuesto. El laboratorio abre con la vuelta ya recorrida (85 nodos, uno por segundo): la odometría cree que terminó a 1,20 m de la base y torcida 16,9°, y el mapa tiene paredes dobles (el error medio de los puntos del lidar contra la pared real es de 18,3 cm). Pulsa «Cerrar el lazo»: ICP entre el último barrido y el primero (43 iteraciones, 340 pares, residuo de 2,1 cm) dice que la base está a (0,000; −0,001) m y −0,01° del primer nodo; el grafo se optimiza con Gauss-Newton (la suma de errores al cuadrado baja de 4.470 a 3,51 en el primer paso y a 2,62 en el segundo, y ya no cambia) y el mapa se endereza: el error cuadrático medio de las 85 poses baja de 0,502 a 0,019 m y el de los puntos del mapa, de 18,3 a 1,9 cm. Baja la confianza en el cierre a σ = 20 cm: el error de las poses solo baja a 0,073 m, porque una arista blanda no vence a la cadena. Sube la diferencia entre ruedas a 0,45 %: la odometría llega a 1,73 m de error en la base (error medio 0,736 m) y el cierre todavía funciona (0,020 m); con 0,5 %, ICP falla (residuo de 15,2 cm) y no se agrega ninguna arista. Sube el ruido aleatorio de las ruedas a 3 %: el cierre sigue corrigiendo (de 0,555 a 0,054 m), pero queda más error que con 1 % (0,019 m) y que sin ruido (0,005 m), porque el grafo repara la deriva y no el ruido de cada paso. Con la semilla 7, de 0,427 a 0,037 m.
>
> Se usa en la página: https://aaramirez.github.io/robotica/10-mapeo-y-slam.html#10-lab-2

El laboratorio hace honor a la deriva de verdad: los errores vienen de dos fuentes distintas, el ruido aleatorio (cada rueda mide con un error relativo) y el **sesgo** (la rueda derecha tiene un diámetro algo diferente del que cree la odometría). El primero se promedia solo; el segundo se acumula siempre en el mismo sentido, y es el que tuerce el mapa. Una vez cerrado el lazo, el grafo puede dividir esa deriva entre todos los nodos de la vuelta, no solo corregir el último.

## SLAM visual en una línea (en Visión por computador)

Cuando el sensor es una cámara en lugar de un lidar, el mismo esquema (frente que extrae y empareja, retaguardia que optimiza un grafo, cierre de lazo por reconocimiento de lugar) se llama **SLAM visual** (*visual SLAM*). ORB-SLAM (Mur-Artal, Montiel y Tardós, 2015) es el ejemplo más citado. Cómo se emparejan los puntos de dos imágenes, cómo se triangulan y cómo se ajustan los haces de rayos (*bundle adjustment*) se explica en [Visión por computador, cap. 6](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html); aquí solo importa que, desde la retaguardia, es el mismo problema de mínimos cuadrados.

> **Un caso real.** **Mapear una bodega que se parece demasiado a sí misma.** Un operador logístico de la región mapea con lidar los pasillos de una bodega para sus robots de transporte, con una pila de navegación de ROS 2 (*Robot Operating System*, el sistema que se verá en el [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html)) y un SLAM de grafos de poses. Cada pasillo mide lo mismo y tiene estantes idénticos, y ahí está el problema: el mapa sale bien en tramos cortos, pero en los pasillos largos la deriva se acumula y, cuando el robot cruza un pasillo paralelo, el sistema propone un cierre de lazo con el pasillo equivocado. Lo que se hace es medir el costo de equivocarse: se exige que el alineamiento tenga un residuo bajo y que el candidato sea consistente con la pose estimada, se marcan unos pocos puntos distintivos (una columna, un puesto de carga) y, cuando el mapa final se valida, se recorre con un robot más y se compara con el plano del edificio. Un mapa torcido 30 cm es suficiente para que un robot choque con un estante, de modo que el control de calidad del mapa importa tanto como el algoritmo.

## La idea clave

**Localizar y mapear a la vez** es posible porque las mediciones se cuentan como **restricciones entre poses**. La **rejilla de ocupación** reduce el mapa a una suma de log-odds por celda, con incrementos fijos (+0,85 y −0,41) y un recorte que permite olvidar; **ICP** alinea dos barridos con vecinos más cercanos y una SVD; y el **grafo de poses** pone todas las poses y todas las mediciones en una sola función de mínimos cuadrados. La odometría acumula error sin límite, el cierre de lazo (reconocer un lugar ya visitado) agrega una arista que lo acota, y el grafo reparte ese error por toda la vuelta. **El error se acumula hasta que reconocer un lugar conocido lo reparte.**

## Pruébate

### Pruébate

- **Una celda recibe un impacto y dos rayos que pasan, con el modelo +0,85 y −0,41. ¿Cuánto vale su log-odds y qué probabilidad de ocupada es?**
  Respuesta: $l = 0{,}85 - 0{,}82 = +0{,}03$, así que $p = 1/(1 + e^{-0{,}03}) = 0{,}507$: casi indecisa, apenas ocupada. Dos impactos y un pase darían $+1{,}29$ y $p = 0{,}78$.
- **Una celda está en el límite $+5$. ¿Cuántas lecturas libres seguidas la vuelven libre con el límite ±5, y por qué conviene recortar?**
  Respuesta: $5 - 0{,}405\,n < 0$ cuando $n > 12{,}3$: 13 lecturas. Se recorta para que la celda pueda cambiar de opinión (una silla que se movió); sin recorte, la celda de una pared vista 100 veces necesitaría más de 200 lecturas libres.
- **Un EKF-SLAM tiene 200 marcas. ¿Cuántas entradas tiene la covarianza y qué pasa con el costo si se duplican las marcas?**
  Respuesta: El estado tiene $3 + 2\cdot 200 = 403$ números y $\Sigma$ tiene $403^2 = 162.409$ entradas. Con 400 marcas el estado es de 803 y $\Sigma$ de 644.809: el costo se multiplica por unas cuatro (cuadrático).
- **¿Por qué ICP necesita una suposición inicial cercana?**
  Respuesta: Porque el emparejamiento por vecino más cercano solo es correcto cuando las nubes ya están casi alineadas; si no, la mayoría de los pares son falsos y el alineamiento converge a un mínimo local. La odometría da esa suposición, y por eso falla con deriva grande.
- **En el grafo de una dimensión del texto, ¿qué pasa con los pasos si el cierre de lazo mide 2,7 m con un peso nueve veces mayor que cada paso de odometría?**
  Respuesta: Se minimiza $\sum (d_i - 1)^2 + 9(\sum d_i - 2{,}7)^2$; con $d_i = d$, $6(d - 1) + 54(3d - 2{,}7) = 0$ da $d = 151{,}8/168 = 0{,}904$, y el último nodo queda en 2,71 m, casi donde dice el cierre. La arista rígida gana.
- **¿Por qué hay que anclar un nodo del grafo y qué ocurre si no se hace?**
  Respuesta: Porque trasladar o girar todo el grafo no cambia ningún error de ninguna arista: hay infinitas soluciones y el sistema normal es singular. El nodo anclado fija el origen del mapa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la factorización de Cholesky de una matriz rala depende del orden en que se eliminan las variables, y qué es el relleno (*fill-in*) que algoritmos como AMD intentan evitar en un grafo de miles de nodos?
   Pista: busca «sparse Cholesky fill-in AMD ordering SLAM».
2. ¿Qué diferencia hay entre ICP punto a punto, punto a línea, Generalized ICP y NDT, y cuándo conviene cada uno con un lidar de interior?
3. Cartographer busca el alineamiento de un barrido nuevo con una búsqueda *branch and bound* sobre rejillas de varias resoluciones. ¿Cómo evita probar todas las poses de la ventana de búsqueda?
   Pista: busca «Real-time loop closure in 2D LIDAR SLAM Hess».
4. ¿Cómo decide un optimizador con restricciones conmutables (*switchable constraints*, de Sünderhauf y Protzel) que un cierre de lazo es falso y lo apaga, y en qué se parece a RANSAC?
   Pista: busca «switchable constraints Sünderhauf Protzel»
5. ¿Qué es un grafo de factores y qué hace iSAM2 para actualizar la solución con cada nodo nuevo sin resolver todo otra vez?
   Pista: busca «GTSAM iSAM2 Bayes tree».
6. ¿Cómo se representa un mapa de ocupación en 3D (OctoMap, voxel hashing) y qué cambia con el costo de memoria?

## Para saber más

### Para saber más

- [Thrun, Burgard y Fox, Probabilistic Robotics (MIT Press, 2005)](https://openlibrary.org/isbn/9780262201629) · la ficha del libro de referencia: rejillas de ocupación (cap. 9), EKF-SLAM (cap. 10), FastSLAM y GraphSLAM, en inglés
- [Grisetti, Kümmerle, Stachniss y Burgard, «A Tutorial on Graph-Based SLAM» (2010)](http://ais.informatik.uni-freiburg.de/publications/papers/grisetti10titsmag.pdf) · la deducción del jacobiano y del sistema normal de este capítulo, paso a paso, en inglés
- [Cadena y colaboradores, «Past, Present, and Future of Simultaneous Localization And Mapping» (2016)](https://arxiv.org/abs/1606.05830) · un panorama del área, del frente a la retaguardia, en inglés
- [Tutorial de GTSAM: grafos de factores](https://gtsam.org/tutorials/intro.html) · los grafos de factores y la optimización, con código, en inglés
- [Tutorial de ICP de Open3D](https://www.open3d.org/docs/release/tutorial/pipelines/icp_registration.html) · ICP punto a punto y punto a plano con código, en inglés (el artículo original es Besl y McKay, A Method for Registration of 3-D Shapes, 1992)
- [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) · el SLAM de grafos de poses para ROS 2 que recomienda la documentación de Nav2, en inglés
- [Cartographer](https://google-cartographer.readthedocs.io/) · SLAM de lidar 2D y 3D con cierre de lazo por búsqueda en ramas y cotas, en inglés
