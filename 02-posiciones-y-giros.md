---
titulo: "Representar posiciones y giros"
curso: "Robótica"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/robotica/02-posiciones-y-giros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Representar posiciones y giros

*La aspiradora dice «la mesa está a 0,85 m, a 40° de mi frente» y el mapa necesita «la mesa está en (2,29; 1,80)». Entre las dos frases hay un cambio de punto de vista, y hacerlo bien es la mitad de la robótica. Este capítulo le da a la aspiradora un lenguaje para su posición y su orientación: marcos de referencia, ángulos de Euler y su trampa, el eje y el ángulo de Rodrigues, los cuaterniones y el árbol de marcos que usa ROS, con sus números en la casa del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/02-posiciones-y-giros.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo le agrega a la aspiradora un **lenguaje para decir dónde está y hacia dónde mira**. Parte de la casa y del lidar del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html) y deja la cadena de marcos `map → odom → base_link → laser` que usan la **odometría** (*odometry*, estimar cuánto se movió el robot a partir de cuánto giró cada rueda) del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html), el filtro de Kalman del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y todo **ROS** (*Robot Operating System*, sistema operativo para robots) en el [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html).

## Marcos de referencia y la pose de un objeto

> **Imagínalo así.** Si le preguntas a alguien dónde queda el baño, «a tres pasos a tu derecha» y «en la esquina norte del segundo piso» son respuestas correctas y distintas. Las dos describen el mismo lugar desde un punto de vista diferente: la primera desde quien pregunta, la segunda desde el edificio. Un marco de referencia es un punto de vista con ejes: un origen y las direcciones de «adelante», «izquierda» y «arriba».

Un **marco de referencia** (*reference frame*, o *coordinate frame*) es un origen y unos ejes con los que se miden posiciones. En la casa del curso, el **marco del mundo** `map` tiene el origen en la esquina inferior izquierda, el eje $x$ a la derecha y el $y$ hacia arriba; el **marco del robot** `base_link` tiene el origen en el centro de la aspiradora, con $x$ hacia el frente y $y$ hacia su izquierda. Es la convención de ROS, la **REP 103** (*ROS Enhancement Proposal* 103, propuesta de mejora de ROS: el documento que fija unidades y ejes): $x$ adelante, $y$ a la izquierda, $z$ arriba, en metros y radianes, con los giros positivos en sentido antihorario visto desde arriba.

Un mismo punto tiene **coordenadas distintas en cada marco**. El borde de la mesa que el lidar mide a 0,85 m y 40° a la izquierda del frente está en $(0{,}651;\ 0{,}546)$ en el marco del robot, y en otro lugar en el del mapa: depende de dónde esté y hacia dónde mire la aspiradora.

La **pose** (*pose*) de un objeto es su posición **y** su orientación respecto de un marco. En el plano, la pose de la aspiradora son tres números, $(x, y, \theta)$: dos de posición y un ángulo. En el espacio, seis: tres de posición y tres de orientación. Decir «la pose de `base_link` en `map`» es lo mismo que decir «cómo pasar de un marco al otro»: la pose **es** una transformación entre marcos. Esa idea simple organiza todo el capítulo.

*Diagrama: **La pose es una transformación entre marcos.** A la izquierda, la casa vista desde arriba con el marco `map` y el marco `base_link` de la aspiradora, trasladado a (2; 1) m y girado 30°. El impacto del lidar es el mismo punto con dos listas de números: (0,651; 0,546) en `base_link` y (2,291; 1,799) en `map`. A la derecha, la matriz homogénea que convierte una en otra.* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-1))

## Transformaciones y coordenadas homogéneas (a fondo, en Computación gráfica)

Las **transformaciones**, las matrices de rotación y las **coordenadas homogéneas** están desarrolladas en [Computación gráfica, cap. 2](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html). Aquí solo hace falta lo mínimo para describir una pose.

Un giro de $\theta$ en el plano se escribe con la matriz $R(\theta)$ y un cambio de marco con $p_{map} = R\,p_{base} + t$: primero gira el punto y después suma la posición $t$ del origen del robot. Para poder **componer** varias de estas operaciones multiplicando, se agrega una coordenada de relleno igual a 1 al punto, $\tilde p = (x, y, 1)^T$, y se junta todo en una matriz $T$ de 3 × 3 (en el espacio, de 4 × 4):

$$
T = \begin{pmatrix} R & t \\ 0 & 1 \end{pmatrix}, \qquad \begin{pmatrix} p_{map} \\ 1 \end{pmatrix} = T \begin{pmatrix} p_{base} \\ 1 \end{pmatrix}.
$$

Con la aspiradora en $(2;\ 1)$ m y $\theta = 30°$,

$$
T = \begin{pmatrix} \cos 30° & -\sin 30° & 2 \\ \sin 30° & \cos 30° & 1 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} 0{,}866 & -0{,}5 & 2 \\ 0{,}5 & 0{,}866 & 1 \\ 0 & 0 & 1 \end{pmatrix}.
$$

Un rayo del lidar a 40° a la izquierda del frente con una lectura de 0,85 m (el borde de la mesa) da el impacto $p_{base} = (0{,}85\cos 40°,\ 0{,}85\sin 40°) = (0{,}651;\ 0{,}546)$. En el mapa:

$$
p_{map} = T\,\tilde p_{base} = \begin{pmatrix} 0{,}866 \cdot 0{,}651 - 0{,}5 \cdot 0{,}546 + 2 \\ 0{,}5 \cdot 0{,}651 + 0{,}866 \cdot 0{,}546 + 1 \end{pmatrix} = \begin{pmatrix} 2{,}291 \\ 1{,}799 \end{pmatrix}.
$$

Dos propiedades hacen útil a $T$. La primera: la **composición** se hace multiplicando, y se lee de derecha a izquierda. Si $T_{AB}$ lleva coordenadas del marco $B$ al $A$ y $T_{BC}$ del $C$ al $B$, entonces $T_{AC} = T_{AB}\,T_{BC}$. La segunda: la **inversa** lleva en sentido contrario, y no hace falta una inversión general, porque $R^{-1} = R^T$:

$$
T^{-1} = \begin{pmatrix} R^T & -R^T t \\ 0 & 1 \end{pmatrix}.
$$

(Para comprobarlo, multiplica $T\,T^{-1}$: sale $R R^T = I$ arriba y $-R R^T t + t = 0$ al lado.) Con eso, el robot ve la silla en el marco del mapa, y el mapa la ve desde el robot. La práctica del final del capítulo repite esta cuenta en Python.

## Ángulos de Euler y el bloqueo de cardán (*gimbal lock*)

> **Imagínalo así.** Piensa en tres aros de metal anidados, cada uno girando sobre el anterior, como en una brújula de barco que se mantiene horizontal aunque el barco cabecee. Si el aro de en medio se inclina hasta 90°, el aro de afuera y el de adentro quedan girando alrededor del mismo eje. Dos de los tres movimientos hacen lo mismo y ya no hay manera de girar en la tercera dirección: eso es un bloqueo de cardán.

Los **ángulos de Euler** (*Euler angles*) describen una orientación 3D como tres giros sucesivos alrededor de tres ejes. La versión que usa ROS y la aviación es **guiñada-cabeceo-alabeo** (*yaw-pitch-roll*): primero se gira $\psi$ alrededor del eje $z$ (guiñada), después $\theta$ alrededor del eje $y$ ya girado (cabeceo) y al final $\phi$ alrededor del $x$ ya girado (alabeo). La matriz es el producto

$$
R = R_z(\psi)\,R_y(\theta)\,R_x(\phi) = \begin{pmatrix} c_\psi c_\theta & c_\psi s_\theta s_\phi - s_\psi c_\phi & c_\psi s_\theta c_\phi + s_\psi s_\phi \\ s_\psi c_\theta & s_\psi s_\theta s_\phi + c_\psi c_\phi & s_\psi s_\theta c_\phi - c_\psi s_\phi \\ -s_\theta & c_\theta s_\phi & c_\theta c_\phi \end{pmatrix},
$$

con $c$ y $s$ por coseno y seno. Es legible (un humano entiende «guiñada 30°, cabeceo 20°, alabeo 10°») y compacta (tres números), pero tiene un defecto estructural. Con un cabeceo $\theta = 90°$, $c_\theta = 0$ y $s_\theta = 1$, y la matriz se simplifica:

$$
R = \begin{pmatrix} 0 & \sin(\phi - \psi) & \cos(\phi - \psi) \\ 0 & \cos(\phi - \psi) & -\sin(\phi - \psi) \\ -1 & 0 & 0 \end{pmatrix}.
$$

**Solo aparece la diferencia $\phi - \psi$.** Dos ángulos distintos dan la misma matriz (guiñada 40°, cabeceo 90°, alabeo 10° y guiñada 70°, cabeceo 90°, alabeo 40° son la misma orientación) y se perdió un grado de libertad: es el **bloqueo de cardán** (*gimbal lock*). Hay una versión dinámica: las velocidades de los ángulos se relacionan con la velocidad angular del cuerpo ($p$, $q$, $r$ en el eje $x$, $y$ y $z$ del cuerpo) con

$$
\dot\phi = p + (q \sin\phi + r \cos\phi)\tan\theta,\qquad \dot\theta = q \cos\phi - r \sin\phi,\qquad \dot\psi = \frac{q \sin\phi + r \cos\phi}{\cos\theta}.
$$

Cuando $\theta \to 90°$, $\tan\theta$ y $1/\cos\theta$ crecen sin límite: una rotación tranquila del cuerpo exige velocidades enormes de los ángulos. Un controlador o un filtro que trabajen con estos ángulos se vuelven inestables ahí. No es un problema de matemática abstracta: la plataforma inercial del módulo de mando del Apolo tenía tres cardanes mecánicos, y la tripulación debía vigilar el ángulo del cardán de en medio para no acercarse a los 90°.

Hay más defectos. Hay doce convenciones de ejes (ZYX, XYZ, ZXZ…), intrínsecas o extrínsecas, y es fácil confundirlas; los ángulos no se promedian ni se interpolan de forma natural; y componer dos giros exige pasar por matrices. Para un robot terrestre que solo gira alrededor de $z$ no importa (un solo ángulo, $\theta$, sin singularidad). Para un brazo, un dron o una **IMU** (*inertial measurement unit*, unidad de medición inercial: el chip con giróscopo y acelerómetro), sí.

*Diagrama: **El bloqueo de cardán.** A la izquierda, con un cabeceo de 20°, los tres ejes de giro (guiñada en azul, cabeceo en verde y alabeo en rojo) apuntan a direcciones distintas. A la derecha, con 90°, el eje rojo cae sobre el azul: guiñada y alabeo giran alrededor del mismo eje y la matriz solo depende de $\phi - \psi$. Abajo, la matriz simplificada y tres ternas de ángulos que dan la misma orientación.* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-2))

> **Laboratorio interactivo: Gira un objeto con ángulos de Euler hasta caer en el bloqueo de cardán y sálvalo con un cuaternión**
>
> Con «Ángulos de Euler», mueve la guiñada, el cabeceo y el alabeo y mira el avión: los tres ejes de colores son los de los giros. Lleva el cabeceo a 90°: el eje rojo cae sobre el azul, la lectura avisa del bloqueo y, desde ese punto, mover la guiñada o el alabeo hace el mismo giro. Cambia a «Un cuaternión» (se conserva la orientación) y pulsa «Cabeceo +10°»: el avión sale del bloqueo sin problema. Después ve a «Interpolar»: pon (90°, 80°, 90°) y compara el camino de la nariz con los ángulos (en rojo) contra el slerp (en azul).
>
> Se usa en la página: https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-lab-1

## Eje y ángulo, y la fórmula de Rodrigues

> **Imagínalo así.** Una puerta, sin importar cuántas bisagras tenga el edificio, solo puede hacer una cosa: girar alrededor de su eje. El **teorema de rotación de Euler** dice que cualquier cambio de orientación de un cuerpo rígido, por complicado que sea el camino, equivale a **un solo giro** de cierto ángulo alrededor de cierto eje fijo. Como abrir una puerta imaginaria.

Si cualquier giro es «un eje y un ángulo», basta una representación con esos dos datos: un vector unitario $k$ (dos números libres) y un ángulo $\theta$, o el **vector de rotación** (*rotation vector*) $\omega = \theta\,k$ (tres números, cuyo largo es el ángulo). Lo que falta es una fórmula para girar un vector $v$ con ellos. Se deduce en tres pasos, y es la **fórmula de Rodrigues** (Olinde Rodrigues, 1840).

1. **Descomponer** $v$ respecto del eje: $v = v_\parallel + v_\perp$, con $v_\parallel = (k \cdot v)\,k$ (la parte sobre el eje) y $v_\perp = v - v_\parallel$.
2. **La parte paralela no cambia** con el giro. La perpendicular gira un ángulo $\theta$ dentro del plano perpendicular al eje. Ese plano tiene dos direcciones: la de $v_\perp$ y la de $k \times v_\perp = k \times v$ (el producto cruz de $k$ con la parte paralela es cero, así que da lo mismo). Entonces $v_{\perp,rot} = \cos\theta\,v_\perp + \sin\theta\,(k \times v)$.
3. **Sumar:** $v_{rot} = v_\parallel + \cos\theta\,v_\perp + \sin\theta\,(k \times v)$. Como $v_\perp = v - v_\parallel$,

$$
v_{rot} = \cos\theta\,v + \sin\theta\,(k \times v) + (1 - \cos\theta)(k \cdot v)\,k .
$$

Si $[k]_\times$ es la matriz que hace el producto cruz ($[k]_\times v = k \times v$) y se usa $[k]_\times^2 v = k \times (k \times v) = (k \cdot v)\,k - v$, queda en forma de matriz:

$$
R = I + \sin\theta\,[k]_\times + (1 - \cos\theta)\,[k]_\times^2, \qquad [k]_\times = \begin{pmatrix} 0 & -k_z & k_y \\ k_z & 0 & -k_x \\ -k_y & k_x & 0 \end{pmatrix}.
$$

*Diagrama: **Rodrigues, en dibujo.** El eje $k$ vertical; el vector $v$ se parte en $v_\parallel$ (sobre el eje, no cambia) y $v_\perp$ (en el plano de la elipse, gira un ángulo $\theta$). El vector girado $v_{rot}$ suma las dos partes. A la derecha, los tres pasos y la fórmula con matrices.* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-3))

El eje y el ángulo son la forma más natural de **velocidad angular** (el eje alrededor del cual gira un cuerpo y a qué ritmo, lo que mide un giróscopo) y el vector de rotación es lo que devuelve la visión por computador para la pose de un objeto. Su defecto: cuando $\theta = 0$ el eje queda indefinido, y componer dos giros directamente con ejes y ángulos es incómodo. Para eso hay algo mejor.

## Cuaterniones unitarios e interpolación esférica (*slerp*)

> **Imagínalo así.** Los números complejos $a + bi$ describen giros en el plano: multiplicar por un complejo de módulo 1 gira todo un ángulo. Los **cuaterniones** son lo mismo con tres «raíces de −1» en lugar de una, y giran el espacio. Se multiplican y se leen igual que los complejos, pero hacen falta cuatro números en lugar de dos.

William Rowan Hamilton los descubrió en 1843 buscando una versión de los complejos para tres dimensiones, y escribió la regla en un puente de Dublín. Un **cuaternión** (*quaternion*) tiene una parte real y tres imaginarias, $q = w + x\,i + y\,j + z\,k$, con $i^2 = j^2 = k^2 = ijk = -1$. De ahí se deduce todo el producto. Por ejemplo, multiplicando $ijk = -1$ por $k$ a la derecha, $ij\,k^2 = -k$, y como $k^2 = -1$, $ij = k$; igual salen $jk = i$ y $ki = j$, y al revés con signo menos ($ji = -k$): **no conmutan**. En notación (parte real, parte vectorial), el producto de Hamilton es

$$
(w_1, v_1)\,(w_2, v_2) = \big(w_1 w_2 - v_1 \cdot v_2,\ \ w_1 v_2 + w_2 v_1 + v_1 \times v_2\big).
$$

Un cuaternión **unitario** ($w^2 + x^2 + y^2 + z^2 = 1$) representa un giro de ángulo $\theta$ alrededor del eje unitario $n$ con

$$
q = \big(\cos\tfrac{\theta}{2},\ \sin\tfrac{\theta}{2}\,n\big).
$$

Para girar un vector $v$, se escribe como cuaternión puro $p = (0, v)$ y se calcula $p' = q\,p\,q^*$, con $q^* = (w, -\text{vector})$ el conjugado. Con $c = \cos\frac{\theta}{2}$ y $s = \sin\frac{\theta}{2}$, se multiplican las dos partes: $q\,p = (-s\,n\cdot v,\ c\,v + s\,n \times v)$, y al multiplicar por $q^*$ la parte real se cancela y la vectorial queda

$$
c^2 v + 2cs\,(n \times v) + s^2 (n\cdot v)\,n - s^2\,(n \times v) \times n = \cos\theta\,v + \sin\theta\,(n \times v) + (1 - \cos\theta)(n \cdot v)\,n,
$$

usando $(n \times v) \times n = v - (n\cdot v)\,n$, $c^2 - s^2 = \cos\theta$, $2cs = \sin\theta$ y $2s^2 = 1 - \cos\theta$. Es **exactamente la fórmula de Rodrigues**: el cuaternión es Rodrigues empaquetado en cuatro números. Dos propiedades prácticas: **componer** es multiplicar (girar con $q_1$ y después con $q_2$ es $q_2 q_1$, y son 16 multiplicaciones, no las 27 de dos matrices 3 × 3) y $q$ y $-q$ dan **la misma rotación** (doble cobertura: dos cuaterniones por orientación). No tienen singularidad: en el laboratorio, el cuaternión sigue girando cuando los ángulos de Euler se traban.

Para **interpolar** entre dos orientaciones $q_0$ y $q_1$ hace falta que la rotación avance a velocidad constante. Interpolar los cuatro números con una recta y normalizar da un camino correcto pero de velocidad irregular. La **interpolación esférica lineal**, *slerp* (*spherical linear interpolation*, de Ken Shoemake, 1985), sigue el arco del círculo máximo entre los dos puntos de la esfera de cuaterniones unitarios. Con $\cos\Omega = q_0\cdot q_1$:

$$
\operatorname{slerp}(q_0, q_1, t) = \frac{\sin((1-t)\Omega)}{\sin\Omega}\,q_0 + \frac{\sin(t\Omega)}{\sin\Omega}\,q_1 .
$$

Si $q_0\cdot q_1 < 0$ se reemplaza $q_1$ por $-q_1$ para tomar el arco corto. Con los ángulos de Euler (0°, 0°, 0°) → (90°, 80°, 90°), el giro total es de 90,4°; el slerp avanza 22,6° en cada cuarto del recorrido, mientras interpolar los tres ángulos por separado avanza 34,9°, 29,8°, 24,9° y 21,1°.

*Diagrama: **Cuaterniones.** A la izquierda, la regla $ij = k$, $jk = i$, $ki = j$, la fórmula del cuaternión unitario y el giro $p' = q\,p\,q^*$. A la derecha, la esfera de los cuaterniones unitarios vista como un círculo: el slerp (azul) avanza a pasos iguales sobre el arco; la recta normalizada (roja) los da desiguales. El punto opuesto $-q_0$ es la misma rotación que $q_0$.* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-4))

### Práctica (en la terminal): Compón marcos, pasa de Euler a cuaternión, cae en el bloqueo de cardán y compara el slerp con SciPy

Necesitas la carpeta `robotica` de la práctica del capítulo 1, con el entorno activado. Este script agrega una dependencia, SciPy, para `scipy.spatial.transform.Rotation`.

```
pip install scipy
```

1. Guarda este script como `marcos.py`:

```
"""marcos.py: poses, marcos y giros de la aspiradora con matrices homogéneas y cuaterniones (scipy).

Uso:  python marcos.py
Necesita:  pip install numpy scipy   (con el entorno de la carpeta robotica activado)
"""
import warnings

import numpy as np
from scipy.spatial.transform import Rotation as R, Slerp

np.set_printoptions(precision=4, suppress=True)

def homogenea(rot, t):
    """Matriz 4 x 4 a partir de una rotación (objeto Rotation) y una traslación (x, y, z)."""
    T = np.eye(4)
    T[:3, :3] = rot.as_matrix()
    T[:3, 3] = t
    return T

# 1. La cadena de marcos map -> base_link -> laser ------------------------------------------
# La aspiradora está en (2; 1) m mirando a 30 grados. El lidar está en su centro, 9 cm arriba del piso.
T_map_base = homogenea(R.from_euler("z", 30, degrees=True), (2.0, 1.0, 0.0))
T_base_laser = homogenea(R.identity(), (0.0, 0.0, 0.09))
T_map_laser = T_map_base @ T_base_laser
print("T_map_laser =\n", T_map_laser)

# Un rayo del lidar: 40 grados a la izquierda del frente del robot, lectura de 0,85 m (el borde de la mesa).
d, ang = 0.85, np.radians(40)
p_laser = np.array([d * np.cos(ang), d * np.sin(ang), 0.0, 1.0])   # el impacto, visto desde el lidar
p_base = T_base_laser @ p_laser
p_map = T_map_laser @ p_laser
print("impacto en el marco laser:     ", p_laser[:3])
print("impacto en el marco base_link: ", p_base[:3])
print("impacto en el marco map:       ", p_map[:3])
# La vuelta: del mundo al sensor se usa la inversa (no hace falta calcular una inversa general).
print("de vuelta al marco laser:      ", (np.linalg.inv(T_map_laser) @ p_map)[:3])

# 2. Euler, matriz y cuaternión: tres nombres para la misma orientación ------------------------
giro = R.from_euler("ZYX", [30, 20, 10], degrees=True)   # yaw 30, pitch 20, roll 10 (convención de ROS)
print("\nmatriz de rotación:\n", giro.as_matrix())
print("cuaternión (x, y, z, w):", giro.as_quat())
print("vector de rotación (eje por ángulo, rad):", giro.as_rotvec(), "| ángulo:", np.degrees(np.linalg.norm(giro.as_rotvec())))

# 3. El bloqueo de cardán: con pitch = 90 grados, yaw y roll hacen lo mismo ----------------------
a = R.from_euler("ZYX", [40, 90, 10], degrees=True)
b = R.from_euler("ZYX", [70, 90, 40], degrees=True)    # mismo yaw - roll = 30
c = R.from_euler("ZYX", [10, 90, -20], degrees=True)    # también yaw - roll = 30
print("\n¿(40, 90, 10), (70, 90, 40) y (10, 90, -20) son la misma orientación?",
      np.allclose(a.as_matrix(), b.as_matrix()), np.allclose(a.as_matrix(), c.as_matrix()))
with warnings.catch_warnings(record=True) as avisos:
    warnings.simplefilter("always")
    print("de vuelta a Euler:", a.as_euler("ZYX", degrees=True), "| aviso:", avisos[0].message if avisos else "ninguno")
print("el cuaternión de las tres es el mismo:", a.as_quat(), b.as_quat(), c.as_quat())

# 4. Rodrigues a mano contra scipy -------------------------------------------------------------
eje = np.array([1.0, 2.0, 2.0]) / 3.0       # eje unitario
theta = np.radians(50)
K = np.array([[0, -eje[2], eje[1]], [eje[2], 0, -eje[0]], [-eje[1], eje[0], 0]])
Rrod = np.eye(3) + np.sin(theta) * K + (1 - np.cos(theta)) * K @ K
print("\nRodrigues = scipy:", np.allclose(Rrod, R.from_rotvec(theta * eje).as_matrix()))

# 5. Componer cuaterniones y la interpolación esférica ----------------------------------------
q1 = R.from_euler("z", 90, degrees=True)
q2 = R.from_euler("x", 90, degrees=True)
q12 = q1 * q2       # primero se aplica q2 y después q1: se lee de derecha a izquierda
print("\nq1*q2 =", q12.as_quat(), "| q2*q1 =", (q2 * q1).as_quat(), "(no conmutan)")
print("(1, 0, 0) con q1*q2:", q12.apply([1, 0, 0]), " con q2*q1:", (q2 * q1).apply([1, 0, 0]))

inicio = R.from_euler("ZYX", [0, 0, 0], degrees=True)
fin = R.from_euler("ZYX", [90, 80, 90], degrees=True)
slerp = Slerp([0, 1], R.concatenate([inicio, fin]))
total = np.degrees((inicio.inv() * fin).magnitude())
print(f"giro total entre inicio y fin: {total:.1f} grados; a velocidad constante, cada cuarto debería ser {total / 4:.1f}")
previo_s = previo_e = inicio
for t in (0.25, 0.5, 0.75, 1.0):
    s = slerp(t)                                           # interpolación esférica
    e = R.from_euler("ZYX", [90 * t, 80 * t, 90 * t], degrees=True)   # interpolar los tres ángulos por separado
    print(f"t={t}: slerp avanza {np.degrees((previo_s.inv() * s).magnitude()):5.1f} grados | Euler avanza {np.degrees((previo_e.inv() * e).magnitude()):5.1f} grados")
    previo_s, previo_e = s, e
```

2. Ejecútalo (si la consola muestra mal las tildes en Windows, escribe antes `$env:PYTHONIOENCODING = "utf-8"`):

```
python marcos.py
```

3. Cambia `from_euler("ZYX", [40, 90, 10], degrees=True)` por `[40, 89, 10]` y vuelve a ejecutar la sección 3: la matriz ya no coincide exactamente con la de las otras ternas. Después cambia `"ZYX"` por `"zyx"` (minúsculas son giros **extrínsecos**, sobre ejes fijos) y mira que cambia la matriz de `giro`.

**Qué observar:** el impacto del lidar sale en `map` como `[2.2907 1.7987 0.09]`, el mismo (2,291; 1,799) del dibujo, y al volver con la inversa recupera `[0.6511 0.5464 0. ]`. El cuaternión de la pose (30°, 20°, 10°) es `[0.0381 0.1893 0.2393 0.9515]` en el orden (x, y, z, w), el mismo que usa ROS. Las tres ternas con cabeceo de 90° dan la **misma matriz** y el **mismo cuaternión** (`[-0.183 0.683 0.183 0.683]` las tres), y al pasar de vuelta a Euler SciPy avisa «Gimbal lock detected» y devuelve `[30. 90. 0.]`, con el alabeo en cero: de las tres solo conserva la diferencia. Rodrigues a mano coincide con SciPy. `q1*q2` y `q2*q1` dan cuaterniones distintos (`[0.5 0.5 0.5 0.5]` y `[0.5 -0.5 0.5 0.5]`): los giros no conmutan. Y el slerp avanza `22.6` grados por cuarto, mientras Euler avanza `34.9`, `29.8`, `24.9` y `21.1`.

## Qué representación usa el robot y por qué: la orientación en el controlador, en el filtro y en ROS

No hay una representación mejor: cada una gana en un trabajo.

- **Una sola guiñada $\theta$.** La aspiradora gira sobre un plano, así que su orientación es **un ángulo**. Para el controlador del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html) es perfecto: el error es $\theta_{meta} - \theta$, que se **normaliza** a $(-\pi, \pi]$ para no girar 350° cuando bastan −10°. Sin singularidad y sin cuaterniones.
- **Matrices** para **transformar puntos**: es lo que hace el lidar al llevar sus lecturas al marco del mapa, y lo que multiplica cada nodo de la cadena de marcos.
- **Cuaterniones** para **guardar y propagar la orientación en 3D**: un filtro que integra el giróscopo de una IMU (capítulo 6) actualiza un cuaternión sin singularidad; no hay riesgo de bloqueo y la renormalización es barata. Es también lo que viaja en los mensajes de ROS: `geometry_msgs/msg/Pose` lleva una posición $(x, y, z)$ y un cuaternión $(x, y, z, w)$, y `tf2` transforma con cuaterniones. Un detalle: en ROS y en SciPy el escalar $w$ va **al final**; en otras bibliotecas va al principio.
- **Ángulos de Euler** para **que una persona lo lea**: un tablero que muestra «guiñada 30°» es más claro que $(0{,}95;\ 0{,}04;\ 0{,}19;\ 0{,}24)$. Se convierten al leer, nunca se guardan.
- **Vector de rotación (eje por ángulo)** para velocidades angulares, para el error de orientación en los filtros (se corrige con un vector de tres números, sin restricción) y para la pose de un objeto que devuelve la visión.

Resumido en una tabla, así se comparan las cuatro formas de guardar una orientación 3D:

*Diagrama: **Cuatro formas de guardar una orientación.** Matriz de rotación, ángulos de Euler, eje y ángulo, y cuaternión unitario, comparados por cuántos números usan, sus singularidades, cómo se componen dos giros (la matriz pide 27 multiplicaciones; el cuaternión, 16), si se interpolan bien y dónde se usan. Léela por filas: cada fila es una representación y cada columna, una pregunta.* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-6))

Una regla de oro: **internamente cuaterniones o matrices, en las orillas Euler**, y un solo lugar donde se convierte. La mayoría de los errores de orientación en robots reales son confusiones de convención (el orden de los ejes, el escalar $w$ al principio o al final, grados o radianes), no errores de matemática.

## El árbol de transformaciones: mundo, base, robot, sensor

> **Imagínalo así.** Una familia tiene un árbol genealógico: cada persona conoce a su padre o madre, y para saber cómo se relacionan dos primos subes hasta el abuelo y bajas. Un robot tiene un árbol de marcos: cada marco sabe cómo se relaciona con su marco padre, y para saber dónde está el lidar respecto del mapa recorres el árbol multiplicando.

Un robot real tiene muchos marcos: el mundo, el cuerpo, cada sensor, cada articulación. Guardar la transformación entre todos los pares sería un desastre, así que se guardan solo las de un **árbol**: cada marco tiene un único padre, y la transformación entre dos marcos cualesquiera sale de recorrer el árbol hacia arriba y hacia abajo, multiplicando una transformación por cada arista y usando la inversa al subir. Así lo hace `tf2` en ROS. Los marcos de la aspiradora son cuatro, con nombres estándar (REP 105):

- `map`: el mundo, fijo; la esquina de la casa.
- `odom`: el origen de la odometría. El robot arranca en él y su posición en este marco es continua (sin saltos) pero acumula error.
- `base_link`: el cuerpo de la aspiradora, con el origen en su centro.
- `laser`: el lidar. Está en el centro del robot, 9 cm arriba del piso: la transformación `base_link → laser` es una **traslación fija** de $(0;\ 0;\ 0{,}09)$ m y no gira.

¿Por qué hay un marco `odom` entre el mapa y el cuerpo? Porque cada una de las dos fuentes de posición tiene un defecto distinto. La **odometría** ([capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html)) es suave pero deriva. La **localización** ([capítulos 8 y 9](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html)) no deriva pero llega a saltos, cuando el filtro corrige. Para que ninguna rompa a la otra, la odometría publica `odom → base_link` (continua) y la localización publica **`map → odom`**: la corrección que acumula la odometría. Para saber dónde está el robot en el mapa se multiplican las dos, $T_{map,base} = T_{map,odom}\,T_{odom,base}$, y la corrección absorbe de golpe el error que la odometría acumuló.

El marco `laser` cuelga de `base_link` con una transformación que **no cambia**: se publica una sola vez como estática. El punto del lidar de la sección 2 viaja así: $(0{,}651;\ 0{,}546;\ 0)$ en `laser`, el mismo en `base_link` con $z = 0{,}09$, y con las dos transformaciones de arriba, $(2{,}291;\ 1{,}799;\ 0{,}09)$ en `map`.

*Diagrama: **El árbol de marcos de la aspiradora.** `map → odom` (la publica la localización, por ejemplo AMCL, *Adaptive Monte Carlo Localization*, localización adaptativa de Monte Carlo con un filtro de partículas, y salta), `odom → base_link` (la publica la odometría a 20 Hz, continua), `base_link → laser` (estática, 0,09 m). A la derecha, el recorrido de un punto del lidar de `laser` a `map` con la pose (2; 1; 30°).* ([ver el diagrama](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-diagrama-5))

> **Laboratorio interactivo: Cadena de marcos: mueve la aspiradora y su lidar y mira cómo cambia un punto visto desde cada marco**
>
> Mueve la aspiradora con los controles o arrastrándola sobre la casa, y cambia el ángulo del rayo del lidar: el punto verde es el impacto real y el naranja es dónde lo coloca el robot con su cadena de marcos. Con el error de la odometría en 0,20 m y 10° (los valores iniciales) los dos puntos no coinciden: la odometría arrastra el error y el robot coloca la pared mal. Marca «La localización publica map → odom»: esa transformación absorbe el error y el punto naranja cae sobre el verde. Pulsa «Sin errores» para ver la cadena exacta; la lectura escribe el punto en los cuatro marcos.
>
> Se usa en la página: https://aaramirez.github.io/robotica/02-posiciones-y-giros.html#02-lab-2

> **Un caso real.** **El mapa que se corre.** Un operador de robots de bodega de la región notó que, cada tanto, la capa de colores del mapa en el tablero de la flota «se corría» unos centímetros para un robot y volvía. No era un error: la localización de ese robot corregía su posición contra las paredes y publicaba una nueva transformación `map → odom`, mientras la odometría seguía suave. Los operarios veían el salto; el robot, no. El equipo lo resolvió separando lo que va a un tablero (la pose en `map`, con saltos) de lo que alimenta el control de las ruedas (la pose en `odom`, continua): un controlador que siguiera la pose del mapa daría un tirón cada vez que el filtro corrige.

> **En la práctica.** **Dónde vive esto hoy.** `tf2` mantiene el árbol de marcos de cualquier robot con ROS 2 y responde «¿dónde está el marco $A$ respecto de $B$ en el instante $t$?» con interpolación en el tiempo. Los mensajes de pose, de odometría y de IMU llevan cuaterniones; los comandos `ros2 run tf2_tools view_frames` y RViz dibujan el árbol (capítulo 12). Los motores de juego y de gráficos (Unity, Unreal) guardan la orientación de cada objeto como cuaternión por las mismas razones, y las bibliotecas de visión devuelven el vector de rotación de la pose de un tablero de calibración. Cada vez que un robot «sabe» dónde está su sensor, está multiplicando matrices por el árbol.

## La idea clave

Toda pose es una transformación entre marcos, y las transformaciones se componen multiplicando. En el plano, una pose son tres números $(x, y, \theta)$ y una matriz homogénea de 3 × 3; en 3D, la orientación admite varias formas. Los ángulos de Euler son legibles pero se bloquean: con cabeceo de 90° la matriz solo depende de $\phi - \psi$. El eje y el ángulo se convierten en matriz con Rodrigues, $R = I + \sin\theta\,[k]_\times + (1-\cos\theta)[k]_\times^2$. El cuaternión unitario $(\cos\frac{\theta}{2},\ \sin\frac{\theta}{2}\,n)$ es Rodrigues empaquetado: no se traba, se compone con un producto y se interpola con slerp. El robot guarda cuaterniones, la persona lee Euler, y la cadena `map → odom → base_link → laser` lleva un punto del sensor al mundo multiplicando una transformación por arista.

## Pruébate

### Pruébate

- **La aspiradora está en $(2;\ 1)$ m con $\theta = 90°$. ¿Dónde queda en el mapa el punto $(0{,}5;\ 0)$ del marco del robot?**
  Respuesta: $R(90°)\,(0{,}5, 0)^T = (0;\ 0{,}5)$, y sumando la posición: $(2;\ 1{,}5)$. Medio metro al frente de una aspiradora que mira a +y es medio metro más arriba.
- **¿Por qué no se invierte una matriz homogénea con una inversión general?**
  Respuesta: Porque $R^{-1} = R^T$, y la inversa es $\begin{pmatrix} R^T & -R^T t \\ 0 & 1 \end{pmatrix}$: más barata y exacta.
- **Con cabeceo de 90°, ¿qué orientación dan guiñada 20° con alabeo −10° y guiñada 50° con alabeo 20°?**
  Respuesta: La misma: $\psi - \phi$ vale 30° en las dos. Es el bloqueo de cardán: el cabeceo de 90° deja solo esa diferencia.
- **Un cuaternión unitario representa un giro de 90° alrededor de $z$. ¿Cuánto vale?**
  Respuesta: $(\cos 45°,\ 0,\ 0,\ \sin 45°) = (0{,}707;\ 0;\ 0;\ 0{,}707)$ en orden $(w, x, y, z)$.
- **¿Por qué $q$ y $-q$ representan la misma rotación?**
  Respuesta: Porque $(-q)\,p\,(-q)^* = q\,p\,q^*$: el signo se cancela. Sumar 360° al ángulo cambia el signo de $q$ ($\cos\frac{360°}{2} = -1$) y no cambia el giro.
- **¿Qué publica `map → odom` y por qué `odom → base_link` no se corrige con saltos?**
  Respuesta: `map → odom` la publica la localización y absorbe la deriva; `odom → base_link` es continua para que el control de las ruedas no reciba tirones, aunque acumule error.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una rotación intrínseca y una extrínseca, y cómo se relacionan las convenciones ZYX y XYZ?
   Pista: busca «intrinsic vs extrinsic rotations Euler angles».
2. ¿Qué son los grupos SO(3) y SE(3) y por qué se dice que las rotaciones forman un grupo?
   Pista: busca «SO(3) SE(3) rigid body transformations».
3. ¿Qué es el error de normalización de un cuaternión y cómo se corrige tras integrar un giróscopo?
   Pista: busca «quaternion drift renormalization».
4. ¿Cómo se propone y quién aprueba una REP de ROS?
   Pista: busca «REP 1 ROS Enhancement Proposal process».
5. ¿Qué son los cuaterniones duales y para qué se usan además de las rotaciones?
   Pista: busca «dual quaternions rigid transformation».

## Para saber más

### Para saber más

- [Lynch y Park, Modern Robotics (2017), cap. 3, «Rigid-Body Motions»](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · rotaciones, el grupo SO(3) y el vector de rotación, gratis
- [Slerp, en Wikipedia](https://en.wikipedia.org/wiki/Slerp) · la interpolación esférica; el artículo original es Shoemake, «Animating Rotation with Quaternion Curves», SIGGRAPH 1985, en inglés
- [REP 103: unidades y convenciones de coordenadas de ROS](https://www.ros.org/reps/rep-0103.html) · x adelante, y a la izquierda, z arriba
- [REP 105: marcos de referencia de un robot móvil](https://www.ros.org/reps/rep-0105.html) · map, odom, base_link
- [Documentación de la clase Rotation de SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.html) · todas las conversiones de la práctica
- [Visualizing quaternions, de 3Blue1Brown y Ben Eater](https://eater.net/quaternions) · explicación interactiva, en inglés
