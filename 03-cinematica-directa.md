---
titulo: "Cinemática directa: de las articulaciones y las ruedas a la pose"
curso: "Robótica"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/robotica/03-cinematica-directa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cinemática directa: de las articulaciones y las ruedas a la pose

*Si sabes cuánto giró cada articulación de un brazo, ¿dónde quedó su punta? Si sabes cuánto giró cada rueda de la aspiradora, ¿dónde quedó ella? Las dos preguntas son la misma: la cinemática directa convierte lo que el robot mide de sí mismo en la pose que tiene en el mundo. Este capítulo la resuelve para un brazo de dos y tres eslabones con la convención de Denavit-Hartenberg y para la aspiradora de dos ruedas con el modelo del uniciclo, y termina con la odometría: la cuenta que permite al robot estimar dónde está, y por qué esa cuenta se equivoca un poco más en cada paso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/03-cinematica-directa.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo usa el lenguaje de marcos y matrices del [capítulo 2](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html) para responder, con números, a la pregunta «¿dónde estoy?» a partir de lo que el robot sabe de su propio cuerpo. La aspiradora de la casa del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html) deja aquí su primera estimación de pose, la **odometría** (*odometry*, del griego «medir el camino»: estimar la pose sumando cuánto giró cada rueda), que el [filtro de Kalman](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) corregirá más adelante. El [capítulo 4](https://aaramirez.github.io/robotica/04-cinematica-inversa.html) hará el camino contrario.

## Eslabones, articulaciones y grados de libertad

> **Imagínalo así.** Tu brazo es una cadena: el hombro mueve el brazo, el codo mueve el antebrazo y la muñeca mueve la mano. Si te dicen cuánto está girada cada articulación, puedes decir dónde queda tu mano sin mirarla. Eso es la cinemática directa. Preguntar lo contrario («¿cómo pongo la mano aquí?») es la inversa.

La **cinemática** (*kinematics*) estudia el movimiento sin preguntar por las fuerzas que lo causan: posiciones, velocidades, geometría. De la causa del movimiento se ocupa la dinámica, en el [capítulo 5](https://aaramirez.github.io/robotica/05-dinamica.html). Un brazo robótico es una cadena de **eslabones** (*links*, piezas rígidas) unidos por **articulaciones** (*joints*). Hay dos tipos básicos:

- **Rotacional** (R, *revolute*): un eslabón gira respecto del anterior alrededor de un eje. La variable es un ángulo $q$, en radianes. Es el codo de un brazo.
- **Prismática** (P, *prismatic*): un eslabón se desliza respecto del anterior a lo largo de un eje. La variable es una longitud $q$, en metros. Es el émbolo de un cilindro, o el carro de una impresora 3D.

Las variables de las articulaciones forman el vector $q = (q_1, \dots, q_n)$, la **configuración** del brazo. Los **grados de libertad** (*degrees of freedom*, DOF) son el número de variables independientes que fijan la pose: un brazo con $n$ articulaciones de un solo eje tiene $n$. Un cuerpo rígido libre en el espacio tiene seis (tres de posición y tres de orientación), así que un brazo con menos de seis no puede poner su punta en cualquier pose 3D, y uno con más de seis tiene redundancia.

El brazo del curso es **planar** (se mueve en un plano), con dos articulaciones rotacionales y eslabones de $l_1 = 0{,}4$ m y $l_2 = 0{,}3$ m, con la base en el origen. Un tercer eslabón opcional, de $l_3 = 0{,}1$ m, hace de muñeca. Con dos grados de libertad para una punta con dos coordenadas $(x, y)$, no sobra ni falta ninguno.

*Diagrama: **Eslabones y articulaciones.** Arriba, las dos clases de articulación: la rotacional gira un eslabón (variable, un ángulo en radianes) y la prismática lo desliza (variable, una longitud en metros). Abajo, el brazo del curso como cadena: base, articulación $R_1$, eslabón de 0,4 m, articulación $R_2$, eslabón de 0,3 m y punta.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-1))

## Cinemática directa de un brazo planar de dos eslabones

La **cinemática directa** (*forward kinematics*) calcula la pose de la punta a partir de $q$. Con trigonometría, y con los ángulos medidos **relativos** al eslabón anterior (el ángulo $q_2$ es el del codo, no el del eslabón 2 respecto del mundo), el primer eslabón apunta a $q_1$ y el segundo a $q_1 + q_2$:

$$
x = l_1 \cos q_1 + l_2 \cos(q_1 + q_2), \qquad y = l_1 \sin q_1 + l_2 \sin(q_1 + q_2), \qquad \varphi = q_1 + q_2 .
$$

Es una suma de dos vectores: la punta del eslabón 1 está en $l_1(\cos q_1, \sin q_1)$ y a ella se suma el eslabón 2, girado el ángulo acumulado. Con $q_1 = 30°$ y $q_2 = 50°$:

$$
x = 0{,}4 \cos 30° + 0{,}3 \cos 80° = 0{,}3464 + 0{,}0521 = 0{,}3985, \qquad y = 0{,}4 \sin 30° + 0{,}3 \sin 80° = 0{,}2 + 0{,}2954 = 0{,}4954 .
$$

La función $q \mapsto (x, y)$ es **única**: cada configuración tiene una sola punta. La inversa no lo es. Con $q = (2{,}48°;\ 67{,}98°)$ la punta llega a $(0{,}5;\ 0{,}3)$, y con $q = (59{,}45°;\ -67{,}98°)$ llega al mismo punto: son el **codo abajo** y el **codo arriba**. Dos brazos distintos, una sola punta, y de ahí sale lo que veremos en el capítulo 4: la cinemática inversa puede tener varias soluciones, una, o ninguna.

*Diagrama: **El brazo planar de dos eslabones.** Con $q_1 = 2{,}48°$ y $q_2 = 67{,}98°$ la punta llega a $(0{,}5;\ 0{,}3)$. A la derecha, las ecuaciones de la cinemática directa, la tabla de Denavit-Hartenberg del brazo y su espacio de trabajo, un anillo.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-3))

### El espacio de trabajo

El **espacio de trabajo** (*workspace*) es el conjunto de puntos que la punta puede alcanzar. Con dos eslabones, la distancia $r$ de la punta a la base va de $|l_1 - l_2|$ (brazo doblado) a $l_1 + l_2$ (estirado): un **anillo** entre 0,1 y 0,7 m, de área $\pi(0{,}7^2 - 0{,}1^2) = 1{,}508$ m². Fuera del anillo no se llega, sin importar los ángulos. Con tres eslabones el alcance máximo sube a 0,8 m y el mínimo baja a cero: la punta puede volver a la base. Los límites mecánicos de cada articulación (un codo no gira 360°) recortan el anillo más todavía.

> **Laboratorio interactivo: Mueve las articulaciones de un brazo de dos o tres eslabones y mira dónde queda su punta**
>
> Con los controles deslizantes cambia q₁, q₂ y, con tres eslabones, q₃, y compara la lectura con las fórmulas del capítulo: con (30°; 50°) la punta está en (0,399; 0,495). Pulsa «Alcanzar (0,5; 0,3) con el codo abajo» y después «con el codo arriba»: dos configuraciones muy distintas con la misma punta. Pulsa «Brazo estirado» y mira que la punta queda sobre el borde gris del espacio de trabajo. Activa los marcos de Denavit-Hartenberg y verifica que el último es el de la punta. Cambia a tres eslabones y mueve q₃: la posición de la punta cambia y su orientación, también.
>
> Se usa en la página: https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-lab-1

## La convención de Denavit-Hartenberg

Para un brazo con muchas articulaciones, la suma de vectores se vuelve engorrosa. La alternativa es lo que vimos en el capítulo 2: **una transformación por eslabón, y multiplicar**. La pose de la punta respecto de la base es

$$
T = A_1(q_1)\,A_2(q_2) \cdots A_n(q_n),
$$

con $A_i$ la matriz que lleva del marco $i-1$ al marco $i$. Para que todas las $A_i$ tengan la misma forma, **Denavit y Hartenberg** (1955) propusieron una regla: poner los marcos de modo que pasar de uno al siguiente requiera solo **cuatro números**, $(\theta_i, d_i, a_i, \alpha_i)$, en cuatro movimientos:

1. girar $\theta_i$ alrededor de $z_{i-1}$;
2. desplazarse $d_i$ a lo largo de $z_{i-1}$;
3. desplazarse $a_i$ a lo largo del nuevo eje $x_i$;
4. girar $\alpha_i$ alrededor de $x_i$.

La matriz de cada eslabón es el producto $A_i = R_z(\theta_i)\,T_z(d_i)\,T_x(a_i)\,R_x(\alpha_i)$, y multiplicando se obtiene

$$
A_i = \begin{pmatrix} \cos\theta_i & -\sin\theta_i\cos\alpha_i & \sin\theta_i\sin\alpha_i & a_i\cos\theta_i \\ \sin\theta_i & \cos\theta_i\cos\alpha_i & -\cos\theta_i\sin\alpha_i & a_i\sin\theta_i \\ 0 & \sin\alpha_i & \cos\alpha_i & d_i \\ 0 & 0 & 0 & 1 \end{pmatrix}.
$$

En una articulación rotacional la variable es $\theta_i$ (los otros tres números son fijos y salen de la geometría del brazo); en una prismática, $d_i$. Un brazo se describe entonces con una **tabla** de $n$ filas y cuatro columnas. Para el brazo planar, todos los ejes $z$ son paralelos (sale de la hoja), así que $d_i = 0$ y $\alpha_i = 0$:

| $i$ | $\theta_i$ | $d_i$ | $a_i$ | $\alpha_i$ |
|---|---|---|---|---|
| 1 | $q_1$ | 0 | $l_1$ | 0 |
| 2 | $q_2$ | 0 | $l_2$ | 0 |

y $A_i$ queda en un giro más una traslación a lo largo del eslabón girado, la matriz homogénea del capítulo 2. Multiplicar $A_1 A_2$ reproduce las fórmulas de $x$ e $y$ de arriba (en la práctica de este capítulo se comprueba numéricamente). La convención tiene variantes: la «modificada» (de Craig) cambia el orden de los cuatro pasos, y hay que saber cuál usa el libro o el fabricante antes de copiar una tabla.

*Diagrama: **Denavit-Hartenberg.** Los cuatro movimientos que llevan del marco $i-1$ al marco $i$ (el giro $\theta$, el desplazamiento $d$, el desplazamiento $a$ y el giro $\alpha$) y la matriz que sale de multiplicarlos.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-2))

### Tres eslabones y la orientación de la punta

Con la muñeca ($l_3 = 0{,}1$ m) hay una fila más con $a_3 = l_3$. La posición de la punta es la suma de tres vectores y su **orientación** es la suma de los tres ángulos, $\varphi = q_1 + q_2 + q_3$. Con $q = (30°,\ 45°,\ -20°)$, las articulaciones quedan en $(0{,}346;\ 0{,}200)$ y $(0{,}424;\ 0{,}490)$, la punta en $(0{,}481;\ 0{,}572)$ y $\varphi = 55°$. Ahora una tarea puede pedir posición y orientación a la vez (por ejemplo, apuntar una cámara), lo que en dos dimensiones exige tres articulaciones.

### Práctica (en la terminal): Calcula la cinemática directa de un brazo planar con Denavit-Hartenberg y dibuja su espacio de trabajo

Necesitas la carpeta `robotica` del capítulo 1, con el entorno activado y NumPy instalado.

1. Guarda este script como `brazo.py`:

```
"""brazo.py: cinemática directa de un brazo planar con la convención de Denavit-Hartenberg.

Uso:
    python brazo.py            imprime la punta del brazo para algunos ángulos y el tamaño del espacio de trabajo
    python brazo.py --png      además guarda brazo.png: el brazo y su espacio de trabajo
Necesita:  pip install numpy matplotlib
"""
import sys

import numpy as np

L = (0.4, 0.3, 0.1)       # eslabones l1, l2, l3 en metros (los del curso)

def dh(theta, d, a, alfa):
    """Matriz homogénea 4 x 4 de un eslabón con los parámetros de Denavit-Hartenberg (versión estándar)."""
    ct, st, ca, sa = np.cos(theta), np.sin(theta), np.cos(alfa), np.sin(alfa)
    return np.array([[ct, -st * ca,  st * sa, a * ct],
                     [st,  ct * ca, -ct * sa, a * st],
                     [0.0,      sa,       ca,      d],
                     [0.0,     0.0,      0.0,    1.0]])

def directa(q, l=L):
    """Cinemática directa del brazo planar de len(q) eslabones. q en radianes, ángulos relativos.
    Devuelve las posiciones de las articulaciones (cada fila x, y) y la matriz de la punta."""
    T = np.eye(4)
    puntos = [T[:2, 3].copy()]
    for qi, li in zip(q, l):
        T = T @ dh(qi, 0.0, li, 0.0)         # cada eslabón: theta = qi, d = 0, a = li, alfa = 0
        puntos.append(T[:2, 3].copy())
    return np.array(puntos), T

def directa_planar(q, l=L):
    """La misma cuenta sin matrices: suma de vectores con el ángulo acumulado."""
    a = np.cumsum(q)
    return np.array([np.sum(np.array(l[:len(q)]) * np.cos(a)), np.sum(np.array(l[:len(q)]) * np.sin(a))]), a[-1]

if __name__ == "__main__":
    q2 = np.radians([2.48, 67.98])
    _, T = directa(q2)
    print("Dos eslabones, q = (2,48; 67,98) grados -> punta en", np.round(T[:2, 3], 3), "m (codo abajo)")
    q2b = np.radians([59.45, -67.98])
    print("Dos eslabones, q = (59,45; -67,98) grados -> punta en", np.round(directa(q2b)[1][:2, 3], 3), "m (codo arriba)")

    q3 = np.radians([30, 45, -20])
    pts, T3 = directa(q3)
    xy, phi = directa_planar(q3)
    print("\nTres eslabones, q = (30, 45, -20) grados")
    print("articulaciones:\n", np.round(pts, 4))
    print("matriz de la punta:\n", np.round(T3, 4))
    print("por matrices:", np.round(T3[:2, 3], 4), " por suma de vectores:", np.round(xy, 4),
          " orientación de la punta:", round(float(np.degrees(phi)), 1), "grados")

    # Espacio de trabajo: muestrear los ángulos y mirar a qué distancia del origen queda la punta
    q = np.linspace(-np.pi, np.pi, 361)
    Q1, Q2 = np.meshgrid(q, q)
    x2 = L[0] * np.cos(Q1) + L[1] * np.cos(Q1 + Q2)
    y2 = L[0] * np.sin(Q1) + L[1] * np.sin(Q1 + Q2)
    r2 = np.hypot(x2, y2)
    print(f"\nDos eslabones: la punta queda entre {r2.min():.3f} y {r2.max():.3f} m del origen (teoría: {abs(L[0] - L[1]):.1f} y {L[0] + L[1]:.1f})")
    print(f"Área del anillo: {np.pi * ((L[0] + L[1]) ** 2 - (L[0] - L[1]) ** 2):.3f} m2")
    print(f"Tres eslabones: alcance máximo {sum(L):.1f} m; el mínimo es {max(0.0, L[0] - L[1] - L[2]):.1f} m (llega hasta la base)")

    if "--png" in sys.argv:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt

        fig, ax = plt.subplots(figsize=(6, 6))
        ax.scatter(x2.ravel()[::40], y2.ravel()[::40], s=1, color="#9fb7e8")
        for qq, c in ((q2, "#2a6fdb"), (q2b, "#e08e0b")):
            p, _ = directa(qq)
            ax.plot(p[:, 0], p[:, 1], "-o", color=c)
        ax.plot(0.5, 0.3, "kx")
        ax.set_aspect("equal")
        ax.set_title("Brazo de dos eslabones: el espacio de trabajo es un anillo")
        fig.savefig("brazo.png", dpi=100, bbox_inches="tight")
        print("Listo: brazo.png")
```

2. Ejecútalo (si la consola muestra mal las tildes en Windows, escribe antes `$env:PYTHONIOENCODING = "utf-8"`):

```
python brazo.py
```

3. Cambia los valores de la tupla `L` (las longitudes de los eslabones) o los ángulos de la sección de tres eslabones, vuelve a ejecutar y compara con una suma de vectores hecha a mano.

**Qué observar:** con (2,48°; 67,98°) y con (59,45°; −67,98°) el resultado es el mismo, `[0.5 0.3]`: el codo abajo y el codo arriba. Con tres eslabones, la multiplicación de matrices y la suma de vectores dan `[0.4814 0.5717]` y la orientación es de 55°. El espacio de trabajo de dos eslabones es el anillo de 0,100 a 0,700 m y 1,508 m² de área. Con tres eslabones el alcance máximo es 0,8 m y el mínimo es cero: la punta llega hasta la base.

## De las ruedas a la pose: tracción diferencial y el uniciclo

La aspiradora no tiene brazo: tiene **dos ruedas motrices** a los lados, separadas $b = 0{,}23$ m, y una rueda libre. Es la **tracción diferencial** (*differential drive*), la más común en robots pequeños de interior. Si las dos ruedas giran igual, el robot avanza recto; si una va más rápido, gira hacia el lado de la lenta; si giran en sentidos contrarios, gira en el sitio.

> **Imagínalo así.** Es como empujar un carrito de supermercado por los dos extremos de una barra: si empujas igual con las dos manos, avanza recto; si empujas más con la derecha, gira a la izquierda. Lo que importa es el promedio de las dos manos (cuánto avanza) y su diferencia (cuánto gira).

Si $v_I$ y $v_D$ son las velocidades de las ruedas izquierda y derecha sobre el piso (m/s), el centro del robot avanza con la **velocidad lineal** $v$ y el cuerpo gira con la **velocidad angular** $\omega$:

$$
v = \frac{v_D + v_I}{2}, \qquad \omega = \frac{v_D - v_I}{b} .
$$

La primera es un promedio. La segunda sale de que, vistas desde el centro, una rueda va $\omega b/2$ por delante y la otra por detrás. La inversa, la que usa el controlador para mandar comandos a los motores, es $v_I = v - \omega b/2$ y $v_D = v + \omega b/2$. Con $v_I = 0{,}2$ y $v_D = 0{,}3$ m/s, $v = 0{,}25$ m/s y $\omega = 0{,}1/0{,}23 = 0{,}435$ rad/s: el robot describe un círculo de radio $R = v/\omega = 0{,}575$ m alrededor del **centro instantáneo de curvatura** (ICC, *Instantaneous Center of Curvature*), un punto sobre la línea de los ejes de las ruedas, a la izquierda de la rueda lenta.

El modelo resultante es el **uniciclo** (*unicycle*): un robot con una velocidad hacia adelante y una de giro, olvidando las ruedas. Con la pose $(x, y, \theta)$,

$$
\dot x = v\cos\theta, \qquad \dot y = v\sin\theta, \qquad \dot\theta = \omega .
$$

Es el modelo de la aspiradora para el control, la planificación y la simulación de todo el curso. Dos casos particulares permiten comprobarlo: con $v_I = v_D$ es $\omega = 0$ y va recto, y con $v_I = -v_D$ es $v = 0$ y gira en el sitio. Con los límites del curso ($v_{max} = 0{,}30$ m/s, $\omega_{max} = 2{,}0$ rad/s), un giro en el sitio a $\omega_{max}$ exige que cada rueda vaya a $\omega_{max}\,b/2 = 0{,}23$ m/s.

Para **integrar** el modelo en pasos $\Delta t$ (el simulador del curso usa 0,05 s, a 20 Hz) basta, si $\omega$ es casi cero, con avanzar en línea recta. Cuando no lo es, el robot recorre un **arco** y se usa la regla del punto medio: se avanza $\Delta s = v\,\Delta t$ en la dirección promedio $\theta + \Delta\theta/2$ del paso, con $\Delta\theta = \omega\,\Delta t$. Es una aproximación de segundo orden: avanza $\Delta s$ en línea recta en vez de la cuerda del arco, que es un poco más corta, con un error relativo de unos $\Delta\theta^2/24$ (con los pasos de 0,05 s y $\omega_{max}$ son 0,04 %). La fórmula exacta del arco, que usa el script `casa.py`, da el mismo resultado a la precisión del curso.

*Diagrama: **Tracción diferencial.** La aspiradora vista desde arriba, con sus ruedas a 0,23 m. Con $v_I = 0{,}2$ y $v_D = 0{,}3$ m/s, el centro avanza a 0,25 m/s, el robot gira a 0,435 rad/s y traza un círculo de 0,575 m de radio alrededor del ICC. A la derecha, las ecuaciones del uniciclo y tres casos.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-4))

## Odometría: contar vueltas de rueda para saber dónde estás

La odometría estima la pose del robot sumando sus pequeños movimientos. Cada rueda tiene un **codificador** (*encoder*) que cuenta pulsos mientras gira; en el robot del curso, 360 pulsos por vuelta de una rueda de 3,5 cm de radio, es decir, $2\pi \cdot 0{,}035/360 = 0{,}000611$ m por pulso. En cada paso de 0,05 s, el robot lee los pulsos $n_I$ y $n_D$ y calcula:

$$
\Delta s_I = 0{,}000611\,n_I, \quad \Delta s_D = 0{,}000611\,n_D, \quad \Delta s = \frac{\Delta s_D + \Delta s_I}{2}, \quad \Delta\theta = \frac{\Delta s_D - \Delta s_I}{b},
$$

y actualiza la pose; con pasos de 0,05 s la regla del punto medio basta (el script de la práctica usa la fórmula exacta del arco, `mover` de `casa.py`, y da prácticamente lo mismo):

$$
x \mathrel{+}= \Delta s\cos(\theta + \tfrac{\Delta\theta}{2}), \qquad y \mathrel{+}= \Delta s\sin(\theta + \tfrac{\Delta\theta}{2}), \qquad \theta \mathrel{+}= \Delta\theta .
$$

Es la cinemática directa del uniciclo, repetida a 20 Hz. Se llama también *dead reckoning* (navegación a estima): el método de los navegantes antiguos, que sumaban rumbo y velocidad sin ver la costa.

El problema es que **cada paso suma su error al de todos los anteriores**, y nada lo corrige. Las fuentes de error son sistemáticas o aleatorias:

- **Radios distintos de los nominales.** Si la rueda derecha mide 1 % más que la izquierda, el robot cree ir recto mientras da una curva suave. Es un error **sistemático**: se repite igual en cada vuelta y se suma.
- **Separación entre ruedas incorrecta.** El valor de $b$ afecta cada giro: si la separación real es 2 % mayor de lo que el robot cree, el robot **sobreestima** cada giro, porque calcula $\Delta\theta = \Delta s / b$ con una $b$ menor que la real (por eso el error de rumbo de la tabla es negativo).
- **Deslizamiento** de las ruedas sobre el piso (alfombra, polvo, un escalón pequeño): la rueda gira pero el robot no avanza todo lo que el codificador dice. Es **aleatorio**.
- **Resolución:** un pulso son 0,611 mm, un error pequeño por paso que la mayoría de las veces se promedia.

Y el error de **orientación** pesa más que el de posición, porque un error de rumbo de 1° desvía la posición 1,7 cm por cada metro recorrido, y esa desviación sigue creciendo.

Para medirlo, la práctica corre la misma vuelta (14,8 m en 57,4 s, un rectángulo con giros de 90°) con cada error por separado, y el laboratorio deja jugar con ellos. Con cada fuente sola, al cerrar la vuelta, los errores son:

| Fuente de error | Error de posición | Error de rumbo |
|---|---|---|
| Ruedas perfectas | 0,00 m | −0,1° |
| Deslizamiento al azar, σ = 3 % | 0,24 m | −2,0° |
| Separación entre ruedas, 2 % | 0,33 m | −5,4° |
| Radios con 1 % de diferencia | 1,54 m | 36,8° |
| Las tres juntas | 1,08 m | 28,9° |

Una diferencia de apenas 1 % entre los radios de las ruedas, difícil de ver a simple vista, deja a la aspiradora a un metro y medio de donde cree estar, mirando casi 37° para otro lado. **La odometría es excelente a corto plazo y no es confiable a largo plazo.** Por eso hace falta corregirla con otras mediciones: el lidar y el mapa (capítulos [8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y [9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html)) y, en la cadena de marcos del capítulo 2, la transformación `map → odom` que absorbe lo que la odometría acumuló.

*Diagrama: **La odometría como proceso y su error.** De los pulsos de los codificadores salen los avances de las ruedas, de ahí el avance y el giro del robot, y la nueva pose; cada paso suma su error al anterior. Abajo, el error al cerrar la vuelta de 14,8 m con cada fuente de error por separado.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-5))

> **Laboratorio interactivo: Recorre la misma vuelta con errores de odometría y mira cuánto se desvía la pose estimada**
>
> El robot real (en azul) recorre un rectángulo por la casa; la odometría (en naranja) cree estar donde la lleva su cuenta de pulsos. Con los valores iniciales (radios 0,5 %, separación 1 %, deslizamiento 3 %) las dos trayectorias se separan y la vuelta no cierra. Pulsa «Ruedas perfectas»: las dos coinciden. Sube la diferencia de radios a 1 % y mira cómo se tuerce el recorrido entero. Pulsa «Otra semilla» para cambiar el deslizamiento al azar y «50 repeticiones» para ver la nube de puntos finales: el error cambia de una repetición a otra, pero tiene un centro.
>
> Se usa en la página: https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-lab-2

### Práctica (en la terminal): Corre una vuelta con odometría y mide el error por fuente

Necesitas la misma carpeta y el mismo entorno.

1. Guarda este script como `odometria.py`:

```
"""odometria.py: la odometría de la aspiradora en una vuelta a la mesa, con ruedas imperfectas.

El robot recibe órdenes (v, w) y sus motores giran lo que se les manda. Los codificadores cuentan pulsos
y la odometría convierte esos pulsos en pose. La pose REAL, en cambio, depende de lo que de verdad hacen las
ruedas en el piso: radios algo distintos, una separación entre ruedas que no es la nominal y deslizamiento.

Uso:
    python odometria.py                       una vuelta con los valores por omisión
    python odometria.py --radios 1 --eje 2    otra combinación: diferencia de radios (%), error de la separación (%)
    python odometria.py --png                 guarda odometria.png
Necesita casa.py y reactiva.py en la misma carpeta.
"""
import math
import sys

import numpy as np

from casa import ROBOT, mover
from reactiva import Azar

DT = 1.0 / ROBOT["hz_control"]                     # 0,05 s
R, B = ROBOT["r_rueda"], ROBOT["eje"]              # radio de rueda y separación nominales
POR_PULSO = 2 * math.pi * R / ROBOT["ticks"]       # 0,000611 m de piso por pulso

# La ruta: una vuelta alrededor de la mesa y la silla, a unos 0,30 m/s, con giros en el sitio de 90 grados.
# Cada tramo es (v, w, pasos de 0,05 s); v y w se ajustan para que cada tramo cierre exacto con los pasos enteros.
# Sale de la base (0,5; 0,3), que mira a +y (90 grados).
def recta(metros):
    pasos = round(metros / (0.30 * DT))
    return (metros / (pasos * DT), 0.0, pasos)

def giro(signo):
    pasos = 32                                           # unos 1,6 s para 90 grados
    return (0.0, signo * (math.pi / 2) / (pasos * DT), pasos)

RUTA = [giro(-1), recta(4.0),          # mira a +x y avanza 4,0 m hasta (4,5; 0,3)
        giro(+1), recta(3.4),          # sube 3,4 m hasta (4,5; 3,7)
        giro(+1), recta(4.0),          # va a (0,5; 3,7)
        giro(+1), recta(3.4),          # baja 3,4 m hasta la base
        giro(+1)]                      # termina mirando a +x, no a +y: la ruta no restaura el rumbo inicial

def correr(radios=0.0, eje=0.0, deslizamiento=0.0, semilla=42):
    """Devuelve (camino real, camino de la odometría). radios y eje en %, deslizamiento = sigma en % por paso."""
    rnd = Azar(semilla)
    rI, rD = R * (1 - radios / 200), R * (1 + radios / 200)      # la rueda izquierda un poco menor, la derecha mayor
    b_real = B * (1 + eje / 100)
    x0, y0, th0 = (0.5, 0.3, math.pi / 2)
    real = (x0, y0, th0)
    odo = (x0, y0, th0)
    cuenta = [0, 0]                                  # pulsos acumulados de cada rueda
    ang = [0.0, 0.0]                                 # ángulo girado por cada rueda (rad)
    camino_real, camino_odo = [real], [odo]
    for v, w, pasos in RUTA:
        for _ in range(pasos):
            vI, vD = v - w * B / 2, v + w * B / 2    # lo que se manda a cada rueda (m/s en el piso, nominal)
            dI, dD = vI * DT / R, vD * DT / R        # ángulo que gira cada rueda en este paso
            ang[0] += dI
            ang[1] += dD
            # lo que cuentan los codificadores (se pierde lo que no completa un pulso)
            nuevo = [math.floor(a / (2 * math.pi) * ROBOT["ticks"]) for a in ang]
            pI, pD = (nuevo[0] - cuenta[0]) * POR_PULSO, (nuevo[1] - cuenta[1]) * POR_PULSO
            cuenta = nuevo
            odo = mover(odo, (pD + pI) / 2 / DT, (pD - pI) / B / DT, DT)
            # lo que de verdad avanza cada rueda sobre el piso
            sI = dI * rI * (1 + rnd.normal(deslizamiento / 100))
            sD = dD * rD * (1 + rnd.normal(deslizamiento / 100))
            real = mover(real, (sD + sI) / 2 / DT, (sD - sI) / b_real / DT, DT)
            camino_real.append(real)
            camino_odo.append(odo)
    return np.array(camino_real), np.array(camino_odo)

def error(real, odo):
    dx, dy = real[-1, 0] - odo[-1, 0], real[-1, 1] - odo[-1, 1]
    dth = math.degrees(math.atan2(math.sin(real[-1, 2] - odo[-1, 2]), math.cos(real[-1, 2] - odo[-1, 2])))
    return math.hypot(dx, dy), dth

def opcion(nombre, defecto):
    return float(sys.argv[sys.argv.index(nombre) + 1]) if nombre in sys.argv else defecto

if __name__ == "__main__":
    radios, eje, desliz = opcion("--radios", 0.5), opcion("--eje", 1.0), opcion("--deslizamiento", 3.0)
    real, odo = correr(radios, eje, desliz)
    print(f"Ruta: {(len(real) - 1) * DT:.1f} s, una vuelta de {sum(v * p * DT for v, w, p in RUTA):.1f} m")
    print(f"La odometría cree estar en ({odo[-1, 0]:.3f}; {odo[-1, 1]:.3f}), {math.degrees(odo[-1, 2]):.1f} grados")
    print(f"El robot está en        ({real[-1, 0]:.3f}; {real[-1, 1]:.3f}), {math.degrees(real[-1, 2]):.1f} grados")
    e, dth = error(real, odo)
    print(f"Error al cerrar la vuelta: {e:.2f} m de posición y {dth:.1f} grados de rumbo")
    print("\nCada fuente de error por separado (una sola vuelta):")
    for nombre, args in (("ruedas perfectas", (0, 0, 0)), ("radios 1 %", (1, 0, 0)),
                         ("separación 2 %", (0, 2, 0)), ("deslizamiento 3 %", (0, 0, 3)),
                         ("las tres juntas", (1, 2, 3))):
        e, dth = error(*correr(*args))
        print(f"  {nombre:20s} {e:5.2f} m  {dth:6.1f} grados")
    errs = [error(*correr(radios, eje, desliz, s))[0] for s in range(1, 51)]
    print(f"\nCon los valores actuales y 50 semillas: error medio {np.mean(errs):.2f} m, de {min(errs):.2f} a {max(errs):.2f} m")
    if "--png" in sys.argv:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        from casa import dibujar

        fig, ax = plt.subplots(figsize=(8, 6))
        dibujar(ax)
        ax.plot(real[:, 0], real[:, 1], color="#2a6fdb", label="real")
        ax.plot(odo[:, 0], odo[:, 1], color="#e08e0b", ls="--", label="odometría")
        ax.legend()
        ax.set_title(f"Una vuelta a la mesa: error de {e:.2f} m")
        fig.savefig("odometria.png", dpi=100, bbox_inches="tight")
        print("Listo: odometria.png")
```

2. Ejecútalo:

```
python odometria.py
```

3. Cambia los errores con las opciones `--radios` (diferencia de radios, %), `--eje` (error de la separación, %) y `--deslizamiento` (σ por paso, %), que por omisión valen 0,5, 1,0 y 3,0. Por ejemplo, `python odometria.py --radios 1 --eje 2 --deslizamiento 0` deja solo los errores sistemáticos. Después cambia la semilla (`semilla=42`) y mira cuánto varía el resultado.

**Qué observar:** con los valores iniciales la odometría cree estar en `(0.500; 0.300)` y el robot está en `(0.937; 0.084)`: 0,49 m de error de posición y 13,6° de rumbo. La tabla de fuentes por separado reproduce la del capítulo (1,54 m con radios de 1 %, 0,33 m con la separación de 2 %, 0,24 m con el deslizamiento). Con 50 semillas el error medio es 0,63 m, entre 0,09 y 1,16 m: no es un número, es una distribución.

## Restricciones no holónomas: no se puede ir de lado

La aspiradora puede ir a cualquier pose de la casa, pero no puede desplazarse **de lado**: en cada instante solo se mueve en la dirección que apunta. Matemáticamente, su velocidad cumple $\dot x \sin\theta - \dot y \cos\theta = 0$: la componente lateral es cero. Una restricción de este tipo, entre velocidades y que no se reduce a una restricción entre posiciones, se llama **no holónoma** (*nonholonomic*). Lo mismo le pasa a un coche: no puede estacionarse deslizándose de lado, pero **llega** a la acera con una maniobra de avanzar y retroceder girando.

La consecuencia práctica es la contraria a la de un brazo. Un brazo alcanza una posición con los ángulos y listo; un robot con ruedas tiene que **planificar el camino** para llegar a una pose, y no todo camino lo puede seguir. Esto vuelve más difícil el control y la planificación de movimiento, que veremos en los capítulos [7](https://aaramirez.github.io/robotica/07-control.html) y [11](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html). Los robots con ruedas omnidireccionales (de rodillos) o un brazo con una base móvil rompen esta restricción.

*Diagrama: **Restricción no holónoma.** A la izquierda, un robot con ruedas solo puede moverse en la dirección en que apunta; la perpendicular está prohibida. A la derecha, aun así llega a cualquier pose: una maniobra de estacionamiento en paralelo combina avances, retrocesos y giros.* ([ver el diagrama](https://aaramirez.github.io/robotica/03-cinematica-directa.html#03-diagrama-6))

> **Un caso real.** **El robot que no cerraba el cuadrado.** Un fabricante de robots de limpieza de la región notó que en la prueba de fábrica sus aspiradoras, programadas para recorrer un cuadrado de 2 m, volvían siempre a un punto desplazado a la izquierda. No era azar: los motores salían con radios de rueda que diferían en décimas de milímetro. La solución fue **calibrar** la odometría una vez por unidad: se mide el error del cuadrado y se corrige el radio efectivo de cada rueda en el software. El error sistemático desaparece, queda el aleatorio (deslizamiento), y de ese ya se ocupan los otros sensores.

> **En la práctica.** **Dónde vive esto hoy.** Los robots industriales (brazos de seis articulaciones) tienen su tabla de Denavit-Hartenberg en la hoja de datos, y los controladores calculan la cinemática directa miles de veces por segundo; en **ROS 2** (*Robot Operating System*, sistema operativo para robots) el paquete `robot_state_publisher` toma las articulaciones y publica la cadena de marcos del capítulo 2. Los robots móviles publican la odometría en el mensaje `nav_msgs/msg/Odometry`, con la pose y la velocidad **y** su covarianza (cuánto se confía en ella), y el paquete `diff_drive_controller` de `ros2_control` hace exactamente las ecuaciones de este capítulo para convertir un comando $(v, \omega)$ en velocidades de rueda. Los ratones ópticos y los visores de realidad virtual usan odometría visual por el mismo principio: sumar pequeños movimientos y vivir con el error que se acumula.

## La idea clave

La cinemática directa traduce lo que el robot mide de sí mismo (ángulos de articulación, giros de rueda) en la pose de su punta o de su cuerpo, y es **una multiplicación de transformaciones**, una por eslabón. En un brazo, la convención de Denavit-Hartenberg describe cada eslabón con cuatro números y su producto da la pose de la punta; el espacio de trabajo del brazo de dos eslabones es un anillo, y a un mismo punto se llega con dos configuraciones. En la aspiradora, el uniciclo convierte las velocidades de las ruedas en $(v, \omega)$, y la odometría los integra a 20 Hz. Pero esa cuenta suma sus errores: un 1 % de diferencia entre las ruedas basta para perderse un metro y medio, así que el robot debe corregirse con otros sensores.

## Pruébate

### Pruébate

- **Un brazo planar tiene $l_1 = 0{,}4$ m, $l_2 = 0{,}3$ m y $q = (0°;\ 90°)$. ¿Dónde está la punta?**
  Respuesta: $x = 0{,}4 + 0{,}3\cos 90° = 0{,}4$ y $y = 0 + 0{,}3\sin 90° = 0{,}3$: en $(0{,}4;\ 0{,}3)$, a 0,5 m de la base.
- **¿Por qué el espacio de trabajo del brazo de dos eslabones es un anillo y no un disco?**
  Respuesta: Porque la punta no puede acercarse a la base más de $|l_1 - l_2| = 0{,}1$ m: el eslabón corto no alcanza a compensar al largo. Y no puede alejarse más de $l_1 + l_2 = 0{,}7$ m.
- **¿Cuántas configuraciones del brazo de dos eslabones llevan la punta a un punto del interior del anillo?**
  Respuesta: Dos (codo arriba y codo abajo), salvo en los bordes, donde son una sola.
- **Las ruedas de la aspiradora van a 0,25 y 0,25 m/s. ¿Cuánto vale $\omega$? ¿Y si van a 0,15 y −0,15 m/s?**
  Respuesta: En el primer caso $\omega = 0$ y va recto a 0,25 m/s. En el segundo $v = 0$ y $\omega = (−0{,}15 − 0{,}15)/0{,}23 = −1{,}30$ rad/s: gira en el sitio hacia la derecha.
- **¿Cuánto avanza una rueda con 360 pulsos, de 3,5 cm de radio?**
  Respuesta: Una vuelta completa: $2\pi \cdot 0{,}035 = 0{,}220$ m.
- **¿Por qué el error de rumbo de la odometría es más grave que el de posición?**
  Respuesta: Porque un error de ángulo se convierte en un error de posición que crece con la distancia recorrida: 1° desvía cerca de 1,7 cm por cada metro, y nunca se corrige solo.
- **¿Qué significa que el robot sea no holónomo?**
  Respuesta: Que no puede moverse de lado en un instante, aunque con maniobras pueda llegar a cualquier pose.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un robot SCARA y qué tabla de Denavit-Hartenberg tiene?
   Pista: busca «SCARA robot kinematics Denavit-Hartenberg».
2. ¿Cómo se calcula la covarianza que lleva el mensaje `Odometry` de ROS y por qué crece con la distancia?
   Pista: busca «ROS odometry covariance differential drive».
3. ¿Qué es una singularidad cinemática de un brazo y qué pasa con el espacio de trabajo cuando el brazo está estirado?
   Pista: busca «kinematic singularity robot arm».
4. ¿Cómo se calibra la odometría de un robot diferencial con la prueba UMBmark?
   Pista: busca «UMBmark odometry calibration Borenstein».
5. ¿Qué es un codificador en cuadratura y cómo distingue el sentido de giro?
   Pista: busca «quadrature encoder A B channels».
6. ¿Cómo es el modelo cinemático de un robot tipo coche (Ackermann) y qué radio mínimo de giro tiene?
   Pista: busca «Ackermann steering kinematic model bicycle».

## Para saber más

### Para saber más

- [Lynch y Park, Modern Robotics (2017), cap. 4, «Forward Kinematics»](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · el producto de exponenciales y la tabla de Denavit-Hartenberg, gratis
- [Siegwart, Nourbakhsh y Scaramuzza, Introduction to Autonomous Mobile Robots, cap. 3](https://books.google.com/books?vid=ISBN9780262015356) · cinemática de robots móviles, en inglés
- [Odometría, en Wikipedia](https://en.wikipedia.org/wiki/Odometry) · qué es y de dónde vienen sus errores; la prueba UMBmark es de Borenstein y Feng, «Measurement and correction of systematic odometry errors in mobile robots», IEEE (Institute of Electrical and Electronics Engineers) Transactions on Robotics and Automation 12(6), 1996
- [Documentación del controlador diferencial de ros2_control](https://control.ros.org/rolling/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html) · la odometría diferencial en ROS 2
