---
titulo: "Cinemática inversa y el jacobiano"
curso: "Robótica"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/robotica/04-cinematica-inversa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cinemática inversa y el jacobiano

*En el capítulo anterior el brazo recibía ángulos y entregaba la posición de su punta. Aquí se invierte la pregunta, que es la que importa cuando se quiere agarrar algo: dónde está la taza y qué ángulos necesita cada articulación. El problema puede no tener solución, tener dos o tener infinitas. Este capítulo resuelve el brazo de dos eslabones con la ley de cosenos, deduce el jacobiano que convierte velocidades de las articulaciones en velocidades de la punta, muestra dónde ese jacobiano se vuelve singular y por qué el brazo pierde movilidad allí, y termina con los métodos numéricos que usan los robots reales: Newton-Raphson, la pseudoinversa, los mínimos cuadrados amortiguados y el uso de los grados de libertad que sobran.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/04-cinematica-inversa.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo es del brazo planar, no de la aspiradora: sus ruedas no tienen un problema inverso de este tipo (se le pide una velocidad y las ruedas se deducen en una línea, como se vio en el [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html)). Lo que sí le deja a la aspiradora es una idea, la de **linealizar** un modelo con un jacobiano, que volverá en el filtro de Kalman extendido del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y en el control de los capítulos siguientes. Parte de lo que dejó el capítulo anterior: la función que lleva los ángulos $q$ a la posición de la punta, $x = f(q)$.

## El problema inverso: ninguna, una o muchas soluciones

> **Imagínalo así.** Piensa en tu propio brazo. Si te pido que pongas la mano sobre una taza, no piensas en los ángulos del hombro y del codo: miras la taza y el brazo «se acomoda». Pero el brazo podría llegar a la misma taza con el codo hacia arriba o hacia abajo, y si la taza está más lejos de lo que alcanzas, ninguna postura sirve. La cinemática directa es la pregunta fácil («si pongo el codo así, ¿dónde queda la mano?»); la inversa es la pregunta útil, y tiene tres tipos de respuesta.

La **cinemática directa** (*forward kinematics*) es una función: dados los ángulos $q$, hay exactamente una posición $x = f(q)$. La **cinemática inversa** (*inverse kinematics*, IK) es la pregunta contraria, $q = f^{-1}(x)$, y aquí la inversa **no es una función**, porque $f$ no es inyectiva ni sobreyectiva. Para el brazo de dos eslabones del curso, de $l_1$ = 0,4 m y $l_2$ = 0,3 m con ángulos relativos, hay cuatro casos:

- **Ninguna solución.** El **espacio de trabajo** (*workspace*) del brazo es un anillo entre $|l_1 - l_2| = 0{,}1$ m y $l_1 + l_2 = 0{,}7$ m alrededor del hombro. Un objetivo en (0,8; 0,2) m está a 0,825 m: fuera del alcance. Uno a 5 cm del hombro, dentro del hueco, tampoco se alcanza.
- **Una solución.** Justo en el borde: el brazo estirado ($q_2 = 0°$) o plegado ($q_2 = 180°$). Las dos soluciones de abajo se funden.
- **Dos soluciones.** Cualquier punto del interior del anillo: **codo abajo** (*elbow down*) y **codo arriba** (*elbow up*).
- **Infinitas.** Cuando el brazo tiene más articulaciones que las que la tarea necesita, como un brazo de 3 eslabones que solo debe poner la punta en un punto: sobra un grado de libertad. Se verá en la última sección.

*Diagrama: **Ninguna, una, dos o infinitas.** A la izquierda, el espacio de trabajo del brazo de 2 eslabones (anillo punteado entre 0,1 y 0,7 m) y dos posturas que alcanzan el mismo objetivo en (0,5; 0,3) m: codo abajo (azul, $q_1$ = 2,48° y $q_2$ = 67,98°) y codo arriba (naranja, $q_1$ = 59,45° y $q_2$ = −67,98°). La cruz gris, en (0,8; 0,2) m, queda fuera del alcance. A la derecha, los cuatro casos.* ([ver el diagrama](https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-diagrama-1))

Un detalle de lenguaje que importa en la práctica: «tiene solución» depende de qué se pida. Si solo se pide la **posición** de la punta en el plano (dos números) y el brazo tiene dos articulaciones, el problema es cuadrado y las soluciones son aisladas. Si además se pidiera la **orientación** de la última pieza, el brazo de dos eslabones ya no alcanzaría casi ningún objetivo: harían falta tres articulaciones, que es el brazo de 3 eslabones del capítulo anterior.

## Solución analítica del brazo de dos eslabones: codo arriba y codo abajo

El brazo de dos eslabones tiene una solución **analítica** (*closed form*): una fórmula, sin iterar. Se deduce con un triángulo. Sea $(x, y)$ el objetivo y $r = \sqrt{x^2 + y^2}$ su distancia al hombro. El hombro, el codo y la punta forman un triángulo de lados $l_1$, $l_2$ y $r$. Según la **ley de cosenos** (*law of cosines*), con el ángulo interior en el codo igual a $180° - q_2$:

$$
r^2 = l_1^2 + l_2^2 - 2 l_1 l_2 \cos(180° - q_2) = l_1^2 + l_2^2 + 2 l_1 l_2 \cos q_2
$$

Con $r^2 = x^2 + y^2$ se despeja el coseno del segundo ángulo:

$$
\cos q_2 = \frac{x^2 + y^2 - l_1^2 - l_2^2}{2\, l_1 l_2}
$$

Aquí aparece la condición de existencia: si ese cociente queda fuera de $[-1, 1]$, el objetivo no se alcanza. Si está dentro, hay dos ángulos con el mismo coseno, $q_2 = \pm\arccos(\cdot)$: el signo **positivo** dobla el codo hacia abajo (en el sentido antihorario del marco del curso) y el negativo, hacia arriba.

Con $q_2$ conocido, el primer ángulo es el del objetivo menos el que el segundo eslabón aporta a la dirección de la punta respecto del primero:

$$
q_1 = \operatorname{atan2}(y, x) - \operatorname{atan2}\!\big(l_2 \sin q_2,\; l_1 + l_2 \cos q_2\big)
$$

Se usa `atan2` (el arcotangente de dos argumentos, que conserva el cuadrante) y no `atan(y/x)`, que se rompe cuando $x = 0$ y confunde los cuadrantes. Con los números del curso, objetivo (0,5; 0,3) m:

$$
\cos q_2 = \frac{0{,}34 - 0{,}16 - 0{,}09}{0{,}24} = 0{,}375 \quad\Rightarrow\quad q_2 = \pm 67{,}98°
$$

$$
q_1^{\text{abajo}} = 30{,}96° - \operatorname{atan2}(0{,}278;\ 0{,}5125) = 30{,}96° - 28{,}49° = 2{,}48°, \qquad q_1^{\text{arriba}} = 30{,}96° + 28{,}49° = 59{,}45°
$$

*Diagrama: **La ley de cosenos del brazo.** Los dos eslabones y la línea del hombro al objetivo forman un triángulo (l₁ = 0,4 m, l₂ = 0,3 m, r = 0,583 m). A la derecha, los seis pasos: ley de cosenos, despeje de $\cos q_2$, el valor 0,375, los dos signos de $q_2$, la fórmula de $q_1$ y el resultado de 2,48° para el codo abajo.* ([ver el diagrama](https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-diagrama-2))

Se comprueba pasando los ángulos por la cinemática directa del capítulo anterior: $0{,}4\cos 2{,}48° + 0{,}3 \cos 70{,}46° = 0{,}5$ y $0{,}4 \sin 2{,}48° + 0{,}3 \sin 70{,}46° = 0{,}3$, como debe ser.

**¿Cuál de las dos?** Las matemáticas no dicen: lo decide el contexto. Un brazo que trabaja sobre una mesa suele preferir un codo para no chocar con la mesa; un robot que se mueve de una postura a otra suele elegir la solución **más cercana** a la actual, para no dar un giro enorme de un cuadro al siguiente. Los límites mecánicos de cada articulación también descartan soluciones: si $q_2$ solo puede ir de 0° a 150°, solo existe el codo abajo.

**¿Hay fórmula para todos?** Para brazos de 6 articulaciones con los tres ejes de la muñeca que se cortan en un punto (casi todos los industriales), hay una solución analítica descubierta por Donald Pieper en su tesis de 1968, con hasta ocho posturas posibles para el mismo objetivo. Para brazos más raros, o con más articulaciones, no hay: toca iterar.

## El jacobiano: de velocidades articulares a velocidades de la punta

> **Imagínalo así.** Imagina un tablero con dos perillas que mueven un lápiz sobre una hoja. Con las perillas en cierta posición, girar la primera mueve el lápiz hacia un lado y girar la segunda lo mueve hacia otro. Esa tabla de «por cada vuelta de cada perilla, el lápiz se mueve así» depende de dónde estén las perillas: en otra posición, la misma vuelta mueve el lápiz hacia otra parte. Esa tabla es el jacobiano.

Las posiciones se relacionan de forma **no lineal** (hay senos y cosenos), pero las **velocidades** se relacionan de forma lineal. Si la punta está en $x = f(q)$ y las articulaciones se mueven, la regla de la cadena da

$$
\dot x = \frac{\partial f}{\partial q}\,\dot q = J(q)\,\dot q
$$

La matriz $J(q)$ es el **jacobiano** (*Jacobian*, por Carl Jacobi): su columna $j$ dice cómo se mueve la punta por cada radián por segundo de la articulación $j$. Para el brazo de dos eslabones, se deriva la punta,

$$
x = l_1 \cos q_1 + l_2 \cos(q_1 + q_2), \qquad y = l_1 \sin q_1 + l_2 \sin(q_1 + q_2)
$$

respecto de $q_1$ y de $q_2$:

$$
J(q) = \begin{pmatrix} -l_1 \sin q_1 - l_2 \sin(q_1 + q_2) & -l_2 \sin(q_1 + q_2) \\ l_1 \cos q_1 + l_2 \cos(q_1 + q_2) & l_2 \cos(q_1 + q_2) \end{pmatrix}
$$

La lectura geométrica es la clave de las dos columnas: la **segunda** columna es lo que haría la punta si solo girara el codo, un giro alrededor del codo, perpendicular al segundo eslabón y de tamaño $l_2$; la **primera** es el giro alrededor del hombro, perpendicular a la línea del hombro a la punta y de tamaño $r$ (en el brazo de dos eslabones, el giro del hombro mueve toda la cadena, y por eso suma los dos términos).

Con $q_1$ = 30° y $q_2$ = 60° se obtiene una matriz con números limpios, porque $\sin 90° = 1$:

$$
J = \begin{pmatrix} -0{,}5 & -0{,}3 \\ 0{,}346 & 0 \end{pmatrix}\ \text{m}, \qquad \dot q = \begin{pmatrix} 1 \\ 0{,}5 \end{pmatrix}\ \text{rad/s} \;\Rightarrow\; \dot x = J\dot q = \begin{pmatrix} -0{,}65 \\ 0{,}346 \end{pmatrix}\ \text{m/s}
$$

La punta sube y se va hacia la izquierda. Tiene dos usos: de ida (dados los ángulos y las velocidades, la velocidad de la punta) y de vuelta, que es lo que interesa: dada la velocidad que se **quiere** en la punta, qué velocidades pedir a las articulaciones, $\dot q = J^{-1}\dot x$. Esa idea, **control de movimiento resuelto** (*resolved motion rate control*), la propuso Daniel Whitney en 1969. Tiene además un uso en la otra dirección: por el principio de los trabajos virtuales, los pares $\tau$ que producen una fuerza $F$ en la punta son $\tau = J^\top F$.

*Diagrama: **El jacobiano transforma un círculo en una elipse.** Cuadro izquierdo: todas las velocidades articulares de módulo 1 rad/s forman un círculo. Cuadro derecho: la punta, con $q_1$ = 30° y $q_2$ = 60°, alcanza velocidades que llenan una elipse de semiejes 0,660 y 0,158 m/s. Abajo, la forma general de J y sus números.* ([ver el diagrama](https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-diagrama-3))

La forma de esa elipse, que depende de la postura, es el tema de la sección siguiente. Para el brazo de dos eslabones el determinante sale limpio:

$$
\det J = \big(-l_1 \sin q_1 - l_2 \sin q_{12}\big)\, l_2 \cos q_{12} - \big(-l_2 \sin q_{12}\big)\big(l_1 \cos q_1 + l_2 \cos q_{12}\big) = l_1 l_2 \big(\sin q_{12} \cos q_1 - \cos q_{12} \sin q_1\big) = l_1 l_2 \sin q_2
$$

con $q_{12} = q_1 + q_2$. No depende de $q_1$: **girar todo el brazo alrededor del hombro no cambia su capacidad de moverse**, solo su orientación.

## Singularidades y manipulabilidad

Una **singularidad** (*singularity*) es una postura donde $\det J = 0$ y el jacobiano no se puede invertir. En el brazo de dos eslabones ocurre cuando $\sin q_2 = 0$, es decir, con $q_2 = 0°$ (estirado) o $q_2 = 180°$ (plegado). Lo que pasa es muy visual: con el brazo totalmente estirado, **ninguna combinación de velocidades articulares** mueve la punta a lo largo del brazo, porque ambos eslabones apuntan en la misma dirección y todo giro la mueve de lado. La punta pierde un grado de libertad de velocidad, no de posición: sigue alcanzando muchos puntos, pero no puede salir de esa postura en esa dirección.

Qué tan cerca se está de una singularidad se mide con la **elipse de manipulabilidad** (*manipulability ellipse*, Yoshikawa, 1985), que es la imagen del círculo de velocidades articulares de módulo 1. Sus semiejes son los **valores singulares** (*singular values*) $\sigma_1 \ge \sigma_2$ de $J$ (la descomposición en valores singulares, SVD por *singular value decomposition*, está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)) y sus direcciones, los vectores singulares izquierdos. La **medida de manipulabilidad** es el área de esa elipse, salvo $\pi$:

$$
w(q) = \sqrt{\det(J J^\top)} = \sigma_1 \sigma_2 = |\det J| = l_1 l_2 |\sin q_2|
$$

Con los eslabones del curso, $w$ vale como máximo 0,12 m² cuando $q_2 = \pm 90°$ y cae a cero hacia los extremos. Con el mismo $q_1$ = 30° y distintos $q_2$:

| $q_2$ | $\sigma_1$ (m/s por rad/s) | $\sigma_2$ | $w = \sigma_1\sigma_2$ | cociente $\sigma_1/\sigma_2$ |
|---|---|---|---|---|
| 90° | 0,539 | 0,223 | 0,120 | 2,4 |
| 60° | 0,660 | 0,158 | 0,104 | 4,2 |
| 20° | 0,750 | 0,055 | 0,041 | 13,6 |
| 0° | 0,762 | 0 | 0 | infinito |

Cuando $\sigma_2$ cae, la elipse se aplasta en una raya: en esa dirección, la punta se mueve muy poco por mucha velocidad articular que se pida. Y al revés, para **invertir** el jacobiano hay que dividir por $\sigma_2$: pedirle a la punta 1 cm/s en la dirección débil cuesta $1/\sigma_2$ rad/s de las articulaciones, que se dispara cerca de una singularidad. A los $q_2$ = 3° del ejemplo del final del capítulo, una orden de 5 cm exige velocidades articulares enormes. En un robot real los motores tienen un límite, y por eso las singularidades se **evitan** al planear trayectorias.

*Diagrama: **De una postura cómoda a una singularidad.** Con $q_1$ = 30° fijo, la elipse de manipulabilidad (naranja) se achata a medida que $q_2$ baja de 90° a 20° y se reduce a un segmento a 0° (brazo estirado) y a 180° (plegado). La manipulabilidad $w$ pasa de 0,120 a 0,041 y a 0.* ([ver el diagrama](https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-diagrama-4))

La **elipse de fuerzas** (*force ellipsoid*) es la dual, y se obtiene con la misma $J$: sus semiejes son $1/\sigma_i$. Una postura donde la punta se mueve fácil en una dirección es una donde cuesta hacer fuerza en esa misma dirección, y al revés. Es la razón por la que un brazo humano levanta un peso con el codo muy extendido (muy cerca de una singularidad: poca velocidad, mucha fuerza por poco par).

> **Laboratorio interactivo: Elipse de manipulabilidad: mueve el brazo y mira en qué direcciones le cuesta moverse**
>
> El brazo de dos eslabones (0,4 m y 0,3 m) con la elipse de manipulabilidad dibujada en la punta: cada punto es una velocidad que la punta alcanza con velocidades articulares de módulo 1 rad/s. El fondo es el mapa de $w = l_1 l_2 |\sin q_2|$ sobre el espacio de trabajo (más oscuro es más manipulable). Mueve los deslizadores o arrastra la punta; el selector decide el codo que usa la solución analítica al arrastrar. Con la postura cómoda ($q_2$ = 90°) la elipse tiene semiejes 0,539 y 0,223 m/s, la manipulabilidad vale 0,120 y el número de condición 2,4. Con $q_2$ = 60° los valores son 0,660 y 0,158, con $w$ = 0,104 y condición 4,2. Pulsa «Brazo estirado» ($q_2$ = 0°): $\sigma_2$ cae a 0, la elipse es una raya sobre la dirección del brazo y la lectura avisa de la singularidad. Mueve $q_1$ y comprueba que $\sigma_1$, $\sigma_2$ y $w$ **no cambian**: el brazo gira entero y su forma de moverse es la misma, aunque la elipse gire con él. Activa la elipse de fuerzas (verde): es larga justo donde la de velocidades es corta.
>
> Se usa en la página: https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-lab-2

## Solución numérica: Newton-Raphson, pseudoinversa y mínimos cuadrados amortiguados

La solución analítica es un lujo. Un brazo de 7 articulaciones, un humanoide o cualquier robot con una geometría rara no la tienen, y casi siempre hay otras restricciones. La alternativa general es **iterar**: partir de la postura actual $q_0$, ver cuánto falta y corregir con el jacobiano, que es la mejor aproximación lineal en ese punto.

Sea $e = x_d - f(q)$ el error entre el objetivo $x_d$ y la punta actual. Se linealiza: $f(q + \Delta q) \approx f(q) + J\Delta q$. Se pide que esa aproximación caiga justo en el objetivo, $J \Delta q = e$, y se despeja:

$$
\Delta q = J^{-1} e, \qquad q \leftarrow q + \Delta q
$$

Esa es la iteración de **Newton-Raphson** (*Newton-Raphson method*) para resolver $f(q) = x_d$: se repite hasta que $\lVert e \rVert$ sea menor que una tolerancia. Cerca de la solución converge **cuadráticamente**: el error se eleva al cuadrado en cada paso. Para el objetivo (0,5; 0,3) m desde $q$ = (30°, 30°) con los eslabones del curso, los errores son 0,160 m, 0,120, 0,0149, 0,00034 y menos de una millonésima: cuatro iteraciones y se llega a $q$ = (2,48°, 67,98°), la solución codo abajo de antes. Desde otro punto de partida, llegaría a la otra: la postura inicial decide qué solución se encuentra.

Pero hay dos problemas: $J$ puede no ser cuadrada (un brazo de 3 eslabones con una tarea de 2 números tiene una $J$ de 2 × 3) y puede ser singular. Los dos se resuelven con la **pseudoinversa** (*pseudoinverse*, de Moore y Penrose) $J^+$, que existe siempre. Para una $J$ de $m \times n$ con filas independientes ($m \le n$):

$$
J^+ = J^\top \big(J J^\top\big)^{-1}, \qquad \Delta q = J^+ e
$$

Entre todos los $\Delta q$ que cumplen $J \Delta q = e$ (hay infinitos si $n > m$), escoge el **más corto**, el de menor $\lVert \Delta q \rVert$: el movimiento más económico. (La forma general usa la descomposición en valores singulares, $J = U \Sigma V^\top \Rightarrow J^+ = V \Sigma^+ U^\top$, donde $\Sigma^+$ invierte los $\sigma_i$ distintos de cero.)

La pseudoinversa no resuelve del todo la singularidad: cerca de ella, $\sigma_2$ es pequeño y $1/\sigma_2$ enorme. Para una singularidad real hay que ceder algo. Los **mínimos cuadrados amortiguados** (*damped least squares*, DLS; Nakamura y Hanafusa, y Wampler, 1986) piden el paso que minimiza **dos** cosas a la vez: el error que queda y el tamaño del paso,

$$
\min_{\Delta q}\; \lVert J\Delta q - e \rVert^2 + \lambda^2 \lVert \Delta q \rVert^2 \quad\Rightarrow\quad \Delta q = J^\top \big(J J^\top + \lambda^2 I\big)^{-1} e
$$

El parámetro $\lambda$ (el **amortiguamiento**) es el precio de dar pasos grandes. Con $\lambda = 0$ es la pseudoinversa; con $\lambda$ grande, el paso se reduce a $\Delta q \approx J^\top e / \lambda^2$, la **transpuesta del jacobiano**, que no invierte nada y nunca explota, pero avanza despacio. En términos de los valores singulares, cada dirección se escala por $\sigma_i/(\sigma_i^2 + \lambda^2)$ en lugar de $1/\sigma_i$: para $\sigma_i \gg \lambda$ es igual, y para $\sigma_i \to 0$ vale $\sigma_i/\lambda^2 \to 0$, no infinito. El costo: cerca de una singularidad la punta **no llega** del todo al objetivo.

*Diagrama: **El lazo numérico y tres maneras de invertir.** Arriba, el ciclo: error, paso con el jacobiano, actualizar $q$, cinemática directa, repetir. Abajo, comparación en una situación real: $q$ = (20°, 3°) con un objetivo 5 cm más allá del alcance. La transpuesta es lenta pero segura; la pseudoinversa pide 137° y −319° en un paso; la amortiguada con λ = 0,05 pide 3,7° y −8,4°.* ([ver el diagrama](https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-diagrama-5))

Un ejemplo con números (lo reproduce la práctica de abajo): con $q = (20°, 3°)$ el brazo casi estirado, un objetivo 5 cm más allá del alcance, la pseudoinversa pide un paso de 136,85° y −319,06°: a 20 pasos por segundo serían 111 rad/s, más de lo que ningún motor da. Con $\lambda$ = 0,05, el paso es de 3,71° y −8,42°, que la punta aprovecha poco (1,8 mm de 5 cm), pero es seguro. Y con $\lambda$ = 0,02: 19,97° y −46,36° (7,4 mm).

> **Laboratorio interactivo: Arrastra el objetivo y mira al brazo seguirlo con la pseudoinversa, y qué pasa cerca de una singularidad**
>
> En cada cuadro, el brazo da un paso de $\dot q = J^{+}\,k\,e$ (o su versión amortiguada) con el error $e$ entre la cruz verde y su punta, y el motor limita la velocidad articular a 8 rad/s (la gráfica de la derecha muestra la que se **pedía** antes de limitarla, en escala de raíz). Con «Objetivo (0,5; 0,3)» y la pseudoinversa, el brazo llega en 1,0 s con una velocidad pedida máxima de 3 rad/s, y termina en la solución codo arriba (59,5° y −68°) porque así empezó. Con «Cerca del borde (0,69; 0)» llega en 1,2 s (4,7 rad/s de pico) a q₁ = 8,4° y q₂ = −19,6°: la manipulabilidad es 0,040, un tercio de la máxima. Pulsa «Fuera de alcance (0,8; 0,2)»: es la prueba. Con la pseudoinversa, la velocidad pedida llega a 64,5 rad/s, el motor la recorta a 8 y el brazo queda con $q_2$ de unos 3°, al borde de la singularidad, sin llegar nunca (el error mínimo posible es 12,5 cm). Cambia a mínimos cuadrados amortiguados con λ = 0,05: el pico baja a 6,9 rad/s, el brazo se estira en silencio hasta $q_2$ = 0° y se queda a 12,5 cm del objetivo. Sube λ a 0,15 y el brazo llega, pero mucho más lento: a (0,69; 0) tarda 4,9 s en vez de 1,2. Con 3 eslabones y «Objetivo (0,5; 0,3)», el brazo llega con 0,4 rad/s de pico; la casilla del espacio nulo lo deja en otra postura con la misma punta (74°, −84°, −7° en vez de 72°, −76°, −33°).
>
> Se usa en la página: https://aaramirez.github.io/robotica/04-cinematica-inversa.html#04-lab-1

## Redundancia: usar los grados de libertad que sobran

Un brazo es **redundante** (*redundant*) cuando tiene más grados de libertad que los que pide la tarea. El brazo de 3 eslabones del curso, para posicionar la punta (2 números), tiene $n - m = 1$ grado de libertad de sobra; un brazo de 7 articulaciones (el de muchos robots colaborativos) para una tarea de 6 tiene 1. Por eso las soluciones son infinitas, pero hay más: **los grados de libertad sobrantes son útiles**. Permiten esquivar obstáculos con el codo, alejarse de los límites articulares o de las singularidades, o mantener una postura cómoda, todo mientras la punta no se mueve.

El truco es que $J$ tiene un **espacio nulo** (*null space*): movimientos de las articulaciones, $\dot q_N$, tales que $J\dot q_N = 0$ y la punta no se mueve. El **proyector al espacio nulo** es $N = I - J^+ J$, y la solución general de velocidades para la tarea $\dot x$ es

$$
\dot q = J^+ \dot x + (I - J^+ J)\,\dot q_0
$$

El primer término cumple la tarea con el movimiento más corto; el segundo es un movimiento **secundario** cualquiera $\dot q_0$, proyectado para que **no afecte la punta**. Se escoge $\dot q_0$ como la bajada de una función de costo $H(q)$ (por ejemplo, la distancia a una postura cómoda $q^*$): $\dot q_0 = -k\,\nabla H$. Es la idea de Alain Liégeois (1977), y la usan los robots que persiguen varios objetivos con prioridades: el principal (la punta) manda, el secundario usa lo que le sobra.

Con el brazo de 3 eslabones, partiendo de $q$ = (40°, −50°, 30°) con la punta en (0,696; 0,239) m y una postura cómoda $q^*$ = (60°, −60°, 0°), el movimiento en el espacio nulo lo lleva a (42,07°, −46,88°, 2,77°) **sin mover la punta** (error de 10⁻¹⁷ m): el tercer eslabón, el de la muñeca, se endereza hacia 0° y los otros dos se acomodan para compensarlo.

La redundancia también tiene un costo: la pseudoinversa se calcula para una $J$ de $2 \times 3$ y el resultado depende de la trayectoria que siga la punta en el espacio de la tarea: puede acumular movimientos en el espacio nulo que, al volver al punto de partida, no vuelven a la postura original (el movimiento de la punta es cíclico, el de las articulaciones no). Por eso muchos controladores incluyen un término como el anterior.

### Práctica (en la terminal): Resuelve la cinemática inversa del brazo: analítica, numérica y con redundancia

Necesitas la carpeta `robotica` con el entorno activado (`pip install numpy matplotlib`, [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html)). Este script no usa la casa: solo el brazo del curso.

1. Guarda este script como `inversa.py`:

```
"""inversa.py: cinemática inversa del brazo planar del curso (l1 = 0,4 m, l2 = 0,3 m, l3 = 0,1 m).

Uso:  python inversa.py     imprime las soluciones y guarda inversa.png
"""
import numpy as np

L = np.array([0.4, 0.3, 0.1])          # eslabones; el brazo de 2 usa los dos primeros

def directa(q, l=L):
    """Cinemática directa: ángulos relativos -> puntos de las articulaciones y la punta."""
    a = np.cumsum(q)
    pts = np.vstack([[0, 0], np.cumsum(np.c_[l[:len(q)] * np.cos(a), l[:len(q)] * np.sin(a)], axis=0)])
    return pts

def punta(q, l=L):
    return directa(q, l)[-1]

def inversa2(x, y, codo_arriba=False):
    """Solución analítica del brazo de 2 eslabones (ley de cosenos). None si no se alcanza."""
    l1, l2 = L[0], L[1]
    c2 = (x * x + y * y - l1 * l1 - l2 * l2) / (2 * l1 * l2)
    if abs(c2) > 1:
        return None
    q2 = (-1 if codo_arriba else 1) * np.arccos(c2)
    q1 = np.arctan2(y, x) - np.arctan2(l2 * np.sin(q2), l1 + l2 * np.cos(q2))
    return np.array([q1, q2])

def jacobiano(q, l=L):
    """Jacobiano 2 x n de la posición de la punta respecto de los ángulos relativos."""
    n = len(q)
    a = np.cumsum(q)
    J = np.zeros((2, n))
    for j in range(n):                 # la articulación j mueve todo lo que cuelga de ella
        J[0, j] = -np.sum(l[j:n] * np.sin(a[j:n]))
        J[1, j] = np.sum(l[j:n] * np.cos(a[j:n]))
    return J

def manipulabilidad(q, l=L):
    J = jacobiano(q, l)
    return np.sqrt(np.linalg.det(J @ J.T))

def newton(objetivo, q0, l=L, tol=1e-6, maximo=50):
    """Newton-Raphson con la pseudoinversa; devuelve q y las iteraciones usadas."""
    q = np.array(q0, float)
    for it in range(maximo):
        e = objetivo - punta(q, l)
        if np.linalg.norm(e) < tol:
            return q, it
        q = q + np.linalg.pinv(jacobiano(q, l)) @ e
    return q, maximo

def paso_dls(q, e, lam, l=L):
    """Un paso de mínimos cuadrados amortiguados: dq = J^T (J J^T + lam^2 I)^-1 e."""
    J = jacobiano(q, l)
    return J.T @ np.linalg.solve(J @ J.T + lam ** 2 * np.eye(2), e)

def deg(q):
    return np.degrees(q).round(2)

if __name__ == "__main__":
    objetivo = np.array([0.5, 0.3])
    print(f"--- Solución analítica de ({objetivo[0]:.1f}, {objetivo[1]:.1f}) m")
    for nombre, arriba in (("codo abajo", False), ("codo arriba", True)):
        q = inversa2(*objetivo, arriba)
        if q is None:
            print(f"{nombre}: el objetivo no se alcanza")
            continue
        print(f"{nombre}: q1 = {deg(q)[0]:.2f}°, q2 = {deg(q)[1]:.2f}°  -> punta {punta(q[:2]).round(4)}")
    print("Objetivo fuera del alcance (0,8; 0):", inversa2(0.8, 0.0))

    print("--- Jacobiano y determinante")
    for q2 in (90, 45, 10, 0):
        q = np.radians([30, q2])
        J = jacobiano(q[:2])
        print(f"q2 = {q2:3d}°: det J = {np.linalg.det(J):.4f}  (l1 l2 sin q2 = {0.4 * 0.3 * np.sin(q[1]):.4f})  "
              f"w = {manipulabilidad(q[:2]):.4f}  número de condición = {np.linalg.cond(J):.1f}")

    print("--- Newton-Raphson desde q = (30°, 30°)")
    q, it = newton(objetivo, np.radians([30, 30]), L[:2])
    print(f"se detiene en {it} iteraciones con q = {deg(q)} grados y error {np.linalg.norm(objetivo - punta(q[:2])):.1e} m")

    print("--- Cerca de una singularidad: q = (20°, 3°), objetivo 5 cm más lejos en la dirección de la punta")
    q = np.radians([20, 3])
    e = 0.05 * np.array([np.cos(np.radians(23)), np.sin(np.radians(23))])
    print(f"error pedido {e.round(3)}, w = {manipulabilidad(q):.4f}")
    dt = 0.05
    pinv = np.linalg.pinv(jacobiano(q)) @ e
    print(f"pseudoinversa: dq = {deg(pinv)} grados  -> velocidad articular máxima {np.abs(pinv).max() / dt:.1f} rad/s")
    for lam in (0.02, 0.05, 0.1):
        d = paso_dls(q, e, lam)
        print(f"DLS lambda = {lam}: dq = {deg(d)} grados, la punta avanza {np.linalg.norm(jacobiano(q) @ d):.4f} m de {np.linalg.norm(e):.4f}")

    print("--- Redundancia: brazo de 3 eslabones; la punta se queda y el codo busca su postura preferida")
    q = np.radians([40, -50, 30])
    q_pref = np.radians([60, -60, 0])             # postura cómoda: el segundo eslabón no se dobla de más
    meta = punta(q)
    print(f"punta {meta.round(4)}, ángulos iniciales {deg(q)} grados")
    for k in range(300):
        J = jacobiano(q)
        Jp = np.linalg.pinv(J)
        N = np.eye(3) - Jp @ J                   # proyector al espacio nulo
        q = q + 0.05 * (Jp @ (meta - punta(q)) * 10 + N @ (q_pref - q) * 2)
    print(f"punta {punta(q).round(4)} (error {np.linalg.norm(punta(q) - meta):.1e} m), ángulos finales {deg(q)} grados")

    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    from matplotlib.patches import Circle, Ellipse
    fig, ax = plt.subplots(figsize=(6, 6))
    ax.add_patch(Circle((0, 0), 0.7, fill=False, ls="--", color="gray"))
    ax.add_patch(Circle((0, 0), 0.1, fill=False, ls="--", color="gray"))
    for arriba, color in ((False, "#2a6fdb"), (True, "#d1495b")):
        q = inversa2(*objetivo, arriba)
        if q is None:
            continue
        p = directa(q)
        ax.plot(p[:, 0], p[:, 1], "o-", color=color, lw=3, label="codo arriba" if arriba else "codo abajo")
    ax.plot(*objetivo, "k*", ms=14)
    q = np.radians([30, 50])
    p = directa(q)
    ax.plot(p[:, 0], p[:, 1], "o-", color="#555", lw=2)
    U, S, _ = np.linalg.svd(jacobiano(q))
    ax.add_patch(Ellipse(p[-1], 2 * S[0] * 0.3, 2 * S[1] * 0.3, angle=np.degrees(np.arctan2(U[1, 0], U[0, 0])),
                         fill=False, color="#e08a1e", lw=2))
    ax.set_aspect("equal")
    ax.set_xlim(-0.2, 0.8)
    ax.set_ylim(-0.2, 0.8)
    if ax.get_legend_handles_labels()[0]:
        ax.legend()
    ax.set_title("Dos soluciones para la misma punta y una elipse de manipulabilidad")
    fig.savefig("inversa.png", dpi=100, bbox_inches="tight")
    print("Listo: inversa.png")
```

2. Con el entorno activado, ejecútalo:

```
python inversa.py
```

3. Abre `inversa.png`. Cambia el punto de partida de Newton, `np.radians([30, 30])`, por `np.radians([80, -80])` y vuelve a ejecutarlo. Después cambia el objetivo `np.array([0.5, 0.3])` por `np.array([0.6, 0.5])`.

**Qué observar:** para (0,5; 0,3), el script imprime `q1 = 2.48°, q2 = 67.98°` (codo abajo) y `q1 = 59.45°, q2 = -67.98°` (codo arriba), y las dos llevan la punta a `[0.5 0.3]`. El objetivo (0,8; 0) devuelve `None`: está a 0,8 m y el alcance es 0,7. El determinante coincide con $l_1 l_2 \sin q_2$ (0,1200 a 90°, 0,0208 a 10°, 0 a 0°), y el número de condición pasa de 2,4 a infinito. Newton se detiene en 4 iteraciones en `[ 2.48 67.98]` (el codo abajo), y con el punto de partida `[80, -80]` llega, también en 4, a la otra solución, `[ 59.45 -67.98]`. En el ejemplo cerca de la singularidad, la pseudoinversa pide un paso de `[136.85 -319.06]` grados (111,4 rad/s con Δt = 0,05 s) y el amortiguado con λ = 0,05 pide `[3.71 -8.42]` grados. La redundancia deja la punta en `[0.6958 0.2392]` antes y después, mientras los ángulos van de (40°, −50°, 30°) a (42,07°, −46,88°, 2,77°). Con el objetivo (0,6; 0,5), a 0,78 m del hombro, el script imprime «el objetivo no se alcanza» para los dos codos y Newton se detiene sin converger.

> **En la práctica.** **Dónde vive esto hoy.** MoveIt 2, el marco de planificación de manipuladores sobre ROS 2 (*Robot Operating System*, sistema operativo para robots), resuelve la cinemática inversa con un complemento intercambiable: por omisión uno numérico basado en la biblioteca KDL (*Kinematics and Dynamics Library*, biblioteca de cinemática y dinámica de OROCOS; la pseudoinversa del jacobiano que se vio aquí), alternativas como TRAC-IK y, para brazos con muñeca esférica, IKFast, que genera automáticamente el código de la solución analítica de cada robot (a partir del trabajo de Rosen Diankov en OpenRAVE). En animación por computadora y videojuegos se usan variantes baratas (CCD, *cyclic coordinate descent*, y FABRIK, *Forward And Backward Reaching Inverse Kinematics*, cinemática inversa por alcance hacia atrás y hacia adelante) para que un personaje alcance un objeto sin resolver un jacobiano en cada cuadro. Y bibliotecas de dinámica como Pinocchio calculan el jacobiano de cualquier robot descrito en un archivo de texto (URDF, *Unified Robot Description Format*). La [simulación del capítulo 5](https://aaramirez.github.io/robotica/05-dinamica.html) y el [control del capítulo 7](https://aaramirez.github.io/robotica/07-control.html) los usan en cada paso.

## La idea clave

La **cinemática inversa** pregunta qué ángulos ponen la punta donde se quiere, y puede tener ninguna, una o muchas respuestas. En el brazo de dos eslabones la **ley de cosenos** da las dos posturas, codo abajo y codo arriba. Para todo lo demás está el **jacobiano** $J(q)$, la matriz que **linealiza** al robot en cada postura: $\dot x = J\dot q$, con $\det J = l_1 l_2 \sin q_2$ en el brazo del curso. Sus valores singulares son los semiejes de la **elipse de manipulabilidad**, y donde uno se anula hay una **singularidad**. Invertirlo es el paso de cada método numérico: Newton-Raphson con la **pseudoinversa** $J^+ = J^\top(JJ^\top)^{-1}$, los **mínimos cuadrados amortiguados** $J^\top(JJ^\top + \lambda^2 I)^{-1}$ que cambian exactitud por pasos acotados, y el **espacio nulo** $I - J^+J$ para usar los grados de libertad sobrantes. El jacobiano linealiza el robot: invierte velocidades donde no se puede invertir la geometría.

## Pruébate

### Pruébate

- **¿Se alcanza el objetivo (0,6; 0,5) m con el brazo de 0,4 m y 0,3 m? ¿Y el (0,05; 0,05) m?**
  Respuesta: El primero está a $\sqrt{0{,}36 + 0{,}25} = 0{,}781$ m del hombro y el alcance es 0,7 m: no se alcanza. El segundo está a 0,071 m, dentro del hueco de 0,1 m: tampoco.
- **Con $q_2$ = 30°, ¿cuánto vale $\det J$ y qué significa?**
  Respuesta: $l_1 l_2 \sin q_2 = 0{,}12 \cdot 0{,}5 = 0{,}06$ m², la mitad de la máxima (0,12 m² a 90°). El brazo se mueve, pero con una elipse más alargada que en la postura cómoda.
- **¿Por qué la ley de cosenos da dos soluciones y no una?**
  Respuesta: Porque da $\cos q_2$, y hay dos ángulos con el mismo coseno, $+q_2$ y $-q_2$: el codo abajo y el codo arriba, simétricos respecto de la línea del hombro al objetivo.
- **¿Qué hace el término $\lambda^2 I$ en $\Delta q = J^\top(JJ^\top + \lambda^2 I)^{-1}e$ y qué se paga?**
  Respuesta: Evita que $JJ^\top$ sea singular: reemplaza $1/\sigma_i$ por $\sigma_i/(\sigma_i^2 + \lambda^2)$, que nunca crece sin límite. Se paga exactitud: cerca de una singularidad la punta no alcanza todo el error pedido y el seguimiento es más lento.
- **Un brazo de 7 articulaciones debe colocar y orientar su mano en el espacio (6 números). ¿Cuántos grados de libertad sobran y para qué sirven?**
  Respuesta: $7 - 6 = 1$. Sirve para moverse en el espacio nulo de $J$ sin mover la mano: esquivar un obstáculo con el codo, alejarse de un límite articular o de una singularidad.
- **¿Por qué el determinante del brazo de dos eslabones no depende de $q_1$?**
  Respuesta: Porque girar el hombro rota el brazo entero alrededor de la base y no cambia la forma en que sus partes se mueven unas respecto de otras; solo gira la elipse de manipulabilidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las singularidades de muñeca y de hombro en un brazo de 6 ejes y en qué se diferencian de la del brazo plano?
   Pista: busca «wrist singularity shoulder singularity 6-DOF robot arm».
2. ¿Qué es el algoritmo de Levenberg-Marquardt y en qué se parece a los mínimos cuadrados amortiguados que usa la cinemática inversa?
3. ¿Cómo se respetan los límites articulares en la cinemática inversa numérica, por ejemplo con optimización cuadrática?
   Pista: busca «inverse kinematics joint limits quadratic programming».
4. ¿Cómo funciona FABRIK paso a paso (el recorrido hacia atrás y hacia adelante) y por qué no necesita un jacobiano?
   Pista: busca «FABRIK forward and backward reaching inverse kinematics».
5. ¿Qué es el jacobiano geométrico y en qué se diferencia del analítico cuando la tarea incluye la orientación en tres dimensiones?
   Pista: busca «geometric Jacobian vs analytical Jacobian».

## Para saber más

### Para saber más

- [Lynch y Park, Modern Robotics, cap. 6 «Inverse Kinematics»](http://hades.mech.northwestern.edu/index.php/Modern_Robotics) · el libro gratis (PDF y videos) con la cinemática inversa numérica y el jacobiano, en inglés
- [Buss, «Introduction to Inverse Kinematics with Jacobian Transpose, Pseudoinverse and Damped Least Squares methods»](https://www.math.ucsd.edu/~sbuss/ResearchWeb/ikmethods/iksurvey.pdf) · la comparación de los tres métodos con ejemplos, en inglés
- [Siciliano y Khatib (eds.), Springer Handbook of Robotics](https://link.springer.com/book/10.1007/978-3-319-32552-1) · el capítulo de cinemática de la referencia del área, en inglés
- [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python) · la caja de herramientas de Peter Corke, autor de Robotics, Vision and Control, con cinemática inversa en Python, en inglés
- [Documentación de MoveIt 2: cinemática](https://moveit.picknik.ai/main/doc/examples/kinematics_configuration/kinematics_configuration_tutorial.html) · cómo se elige el solucionador de IK en un robot real, en inglés
