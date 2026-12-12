---
titulo: "Control: del lazo abierto al PID"
curso: "Robótica"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/robotica/07-control.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Control: del lazo abierto al PID

*Hasta aquí la aspiradora sabe describir dónde está su cuerpo, cómo se mueven sus ruedas y qué mide su lidar. Este capítulo le agrega lo que le faltaba para obedecer: un controlador. Parte de la diferencia entre mandar una orden y comprobar que se cumplió, construye el controlador PID término por término con la aspiradora siguiendo una pared a 0,30 m, mide la respuesta con tres números (sobrepaso, tiempo de establecimiento y error final), sintoniza con el método de Ziegler-Nichols y a mano, muestra por qué una integral puede acumular de más (*windup*), resume la estabilidad en una línea con los polos del lazo y termina con dos formas de seguir una trayectoria: la persecución pura (*pure pursuit*) y el controlador de Stanley.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/07-control.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: la aspiradora ya tiene cuerpo, ruedas y un lidar. Ahora recibe un **controlador** que convierte «quiero estar a 0,30 m de la pared» y «quiero llegar a la cocina» en órdenes de velocidad angular, veinte veces por segundo. Lo que mide ese controlador es lo que vimos en el [capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html), y lo que hace con sus órdenes depende de las ruedas del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html).

## Lazo abierto y lazo cerrado

> **Imagínalo así.** Llenas una tina con la llave. Si cuentas «la llave da un litro por minuto, así que con diez minutos tengo diez litros» y te vas, estás en **lazo abierto**: confías en tu modelo y no miras. Si te quedas mirando el nivel y cierras la llave cuando llega a la marca, estás en **lazo cerrado**: mides, comparas con lo que querías y corriges. El segundo método sobrevive a una llave que gotea, a un desagüe mal tapado y a una cuenta mal hecha. El primero no.

Un **lazo abierto** (*open loop*) calcula las órdenes una vez, a partir de un modelo, y las ejecuta sin mirar el resultado. Un **lazo cerrado** (*closed loop*, o de **realimentación**, *feedback*) mide la salida, la compara con la **referencia** (lo deseado) y usa la diferencia, el **error**, para decidir la orden siguiente.

Para la aspiradora, «avanza a 0,2 m/s con ω = 0» en lazo abierto la deja recta solo si las dos ruedas giran exactamente igual. Con una rueda un poco más floja se curva hacia un lado, y con unos metros de avance ya está contra la pared. En lazo cerrado, el lidar mide la distancia a la pared, un restador la compara con 0,30 m y el controlador corrige ω según el error. La odometría del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html) acumulaba error porque era un lazo abierto sobre la pose; aquí el lazo se cierra con una medición externa.

*Diagrama: **Lazo abierto y lazo cerrado.** Arriba, la orden entra al robot y nada compara la pose resultante con la deseada: si una rueda patina, el error se queda. Abajo, el lidar mide la distancia a la pared, el restador la compara con 0,30 m y el controlador PID corrige ω según el error.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-1))

Cerrar el lazo no es gratis. Introduce un riesgo que el lazo abierto no tiene: si el controlador corrige demasiado, tarde o con ruido, **el propio lazo puede oscilar o volverse inestable**. Casi todo lo que sigue es cómo corregir lo justo.

El problema de la aspiradora es el siguiente. Va hacia +x a **v = 0,2 m/s constante** con la pared sur de la sala a su derecha (la que va de la base hasta el muro de x = 5 m). El lidar mide la distancia $d$ por el rayo que sale a −90°; con el rumbo $\theta$ que da el giróscopo, la distancia perpendicular es $D = d\cos\theta$. El **error** es $e = D - 0{,}30$ m, positivo si está muy lejos de la pared. El controlador solo puede mandar la velocidad angular $\omega$ (saturada en ±2 rad/s), con un ciclo de 20 Hz ($\Delta t = 0{,}05$ s). (Una simplificación: el lidar real del curso da 5 barridos por segundo, así que un PID a 20 Hz reutilizaría el mismo barrido durante 4 ciclos; el simulador lee el rayo de −90° en cada ciclo, como si el lidar fuera más rápido.) Si $e > 0$ debe girar hacia la pared, a la derecha, es decir con $\omega < 0$: de ahí el signo menos en todas las fórmulas.

## Proporcional, integral y derivativo: qué corrige cada término

> **Imagínalo así.** Manejas por una calle estrecha y te desvías hacia la derecha. El **proporcional** es girar el volante *en proporción* a cuánto te desviaste: poco desvío, poco giro. El **derivativo** es mirar *qué tan rápido* te estás desviando: si te vas rápido, frenas el volante antes de pasarte al otro lado. El **integral** es recordar que llevas diez segundos con el auto jalando a la derecha, aunque ahora estés casi en el centro, y compensar de una vez ese defecto permanente.

El controlador **PID** (*proportional-integral-derivative*, proporcional-integral-derivativo) suma tres correcciones sobre el mismo error $e(t)$:

$$
u(t) = -\Big(K_p\, e(t) + K_i \int_0^t e(\tau)\,d\tau + K_d\, \frac{de}{dt}\Big),\qquad \omega = \operatorname{sat}_{\pm 2}(u)
$$

- **$K_p$ (proporcional)** corrige *lo que falta ahora*: la orden es proporcional al error. Con $K_p = 4$ rad/s por metro y un error de 0,15 m, $\omega = -0{,}6$ rad/s. Una $K_p$ alta reacciona rápido pero tiende a pasarse de la meta; una baja es lenta.
- **$K_i$ (integral)** corrige *lo que se arrastra*: suma el error en el tiempo, de modo que un error pequeño pero persistente termina generando una orden grande. Es lo que elimina el error final cuando algo empuja siempre al robot hacia un lado (una rueda floja, una pendiente, una carga).
- **$K_d$ (derivativo)** corrige *lo que viene*: mide qué tan rápido cambia el error y frena antes de pasarse. Es el amortiguador. Su costo: derivar amplifica el ruido, porque el ruido cambia muy rápido.

En un computador el tiempo es discreto, con $\Delta t = 0{,}05$ s. La integral se aproxima con una suma y la derivada con una diferencia:

$$
I_k = I_{k-1} + e_k\,\Delta t,\qquad \dot e_k \approx \frac{e_k - e_{k-1}}{\Delta t}
$$

La derivada de una medición con 2 cm de ruido es muy nerviosa: dos lecturas seguidas pueden diferir 3 cm, y $0{,}03/0{,}05 = 0{,}6$ m/s de «velocidad del error» que no existe. Por eso el laboratorio y la práctica pasan la derivada por un **filtro de primer orden** (*low-pass filter*), $\dot e^{f}_k = \dot e^{f}_{k-1} + 0{,}2\,(\dot e_k - \dot e^{f}_{k-1})$, una media móvil exponencial que suaviza sin retrasar demasiado.

*Diagrama: **El PID en bloques.** Las tres ramas leen el mismo error, se suman, se saturan en ±2 rad/s y la orden ω va a las ruedas. Como la aspiradora tiene la pared a la derecha, la salida lleva un signo menos: un error positivo (lejos de la pared) produce un giro a la derecha.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-2))

Una observación que explica por qué este problema necesita el derivativo. Con ángulos chicos, $\dot y = v\sin\theta \approx v\theta$ y $\dot\theta = \omega$, de modo que $\ddot y = v\,\omega$: **el robot ya integra dos veces lo que le ordenas**, un **doble integrador** (*double integrator*). Una orden proporcional al error sobre un doble integrador es como un resorte sin fricción: oscila para siempre. Sin $K_d$, la aspiradora de este capítulo oscila alrededor de la pared sin apagarse, y con un escalón grande se estrella contra ella.

> **Laboratorio interactivo: Sintoniza el PID de la aspiradora: sigue la pared y mira la respuesta al escalón**
>
> La aspiradora arranca a 0,60 m de la pared sur de la sala (un escalón de 0,30 m respecto de los 0,30 m deseados) y avanza a 0,2 m/s hasta el muro de x = 5 m, 21,5 s después. Con los deslizadores mueve $K_p$, $K_i$ y $K_d$ y mira la distancia real a la pared y la orden ω. Pruebas guiadas: (1) con $K_d$ = 0 mira cómo el robot oscila y, si el escalón es grande, choca; (2) con $K_p$ = 4 y $K_d$ = 6 ves una respuesta amortiguada; (3) sube el ruido del lidar a 5 cm con $K_d$ alto y mira la orden volverse nerviosa; (4) pon una rueda floja (sesgo 0,15 rad/s) con $K_i$ = 0 y luego con $K_i$ = 0,5. La semilla del ruido es fija (42) para que veas lo mismo que cualquiera; «Otra semilla del ruido» cambia solo el ruido.
>
> Se usa en la página: https://aaramirez.github.io/robotica/07-control.html#07-lab-1

## Sobrepaso, tiempo de establecimiento y error en estado estacionario

Para comparar dos sintonías hace falta medir su **respuesta al escalón** (*step response*): se cambia de golpe la referencia (o, aquí, el punto de partida) y se mira cómo llega el sistema a la nueva meta. Tres números la resumen:

- **Sobrepaso** (*overshoot*): cuánto se pasa de la meta, como porcentaje del escalón. En la aspiradora, si arranca a 0,60 m y la meta es 0,30 m, un sobrepaso del 10 % significa que llega a 0,27 m de la pared antes de volver.
- **Tiempo de establecimiento** (*settling time*): desde qué instante la salida se queda dentro de una banda alrededor de la meta, por lo común ±2 % o ±5 %. Aquí, ±5 % del escalón, o sea ±1,5 cm.
- **Error en estado estacionario** (*steady-state error*): lo que falta cuando todo se calmó.

*Diagrama: **La respuesta al escalón y sus tres números.** La curva azul (Kp = 4, Kd = 6) baja con un sobrepaso de unos 3 % y se asienta en unos 3 s; la naranja es el mismo PID con una rueda floja, sin integral: se asienta a unos 4 cm de la meta, el error en estado estacionario.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-3))

Con $K_p = 4$, $K_i = 0$ y $K_d = 6$, el simulador de la práctica da un sobrepaso de 2,8 %, un tiempo de establecimiento de 3,0 s y un error final de 0,4 cm. Sube $K_p$ y la respuesta se vuelve más rápida y más nerviosa; sube $K_d$ y se amortigua, hasta que el ruido del lidar empieza a mandar. Sube $K_i$ y desaparece el error final, a cambio de más sobrepaso. **No existe una sintonía mejor en todo: es un compromiso** entre rapidez, suavidad, precisión y sensibilidad al ruido.

El error estacionario de una orden proporcional se puede calcular. Si una rueda floja agrega un sesgo constante $b$ al giro real, $\omega_{real} = \omega + b$, y todo se calma, entonces $\ddot e = 0$ y $\dot e = 0$ y por tanto $0 = -K_p e_{ss} + b$, es decir $e_{ss} = b/K_p$. Con $b = 0{,}15$ rad/s y $K_p = 4$, $e_{ss} = 3{,}75$ cm, que es lo que muestra la curva naranja. Con integral, $e_{ss}$ tiende a cero: mientras $e \neq 0$ la integral sigue creciendo y empujando.

## Sintonía de Ziegler-Nichols y sintonía a mano

**Sintonizar** es escoger $K_p$, $K_i$, $K_d$. Hay dos caminos.

El primero es **a mano**, siguiendo el orden que la práctica enseña: pon $K_i = K_d = 0$ y sube $K_p$ hasta que la respuesta sea rápida pero algo oscilatoria; sube $K_d$ hasta amortiguar; agrega $K_i$ solo si queda un error final, poco a poco. En el laboratorio, los valores de partida ($K_p = 4$, $K_d = 6$) salen del modelo $\ddot e + vK_d\dot e + vK_p e = 0$ de más abajo: se buscan una **frecuencia natural** (*natural frequency*) $\omega_n = \sqrt{vK_p}$ y un **amortiguamiento** (*damping ratio*) $\zeta = vK_d / (2\omega_n)$ cercano a 0,7.

El segundo es el método de **Ziegler y Nichols** (John Ziegler y Nathaniel Nichols, 1942), la receta clásica para cuando no se tiene un modelo. Se pone el controlador en proporcional puro y se sube $K_p$ hasta que la salida oscile sin crecer ni apagarse. Esa ganancia es la **ganancia crítica** $K_u$ (*ultimate gain*) y el periodo de la oscilación es $T_u$. El PID se calcula con una tabla:

$$
K_p = 0{,}6\,K_u,\qquad K_i = \frac{K_p}{T_i} = \frac{1{,}2\,K_u}{T_u},\qquad K_d = K_p\,T_d = 0{,}075\,K_u\,T_u,\qquad T_i = \frac{T_u}{2},\ T_d = \frac{T_u}{8}
$$

La aspiradora de la pared no sirve para mostrarlo, porque su doble integrador oscila con *cualquier* $K_p$ y no tiene una ganancia crítica. Sí sirve el **lazo de velocidad de una rueda**: un motor responde como un sistema de primer orden con constante de tiempo de 0,3 s, y la orden tarda tres ciclos (0,15 s) en llegar. La práctica lo simula: la oscilación sostenida aparece con $K_u = 3{,}09$ y $T_u = 0{,}59$ s, y la tabla da $K_p = 1{,}85$, $K_i = 6{,}28$, $K_d = 0{,}137$. Esa sintonía asienta en 1,7 s, pero con un **sobrepaso del 44 %**: Ziegler y Nichols buscaban una respuesta que decae a un cuarto de amplitud por ciclo, lo cual es agresivo para casi cualquier robot. Con $K_p$ y $K_i$ a la mitad, el sobrepaso baja al 7 % y se asienta en 1,4 s. Moraleja: la tabla da un **punto de partida**, y la sintonía fina es a mano.

*Diagrama: **La receta de Ziegler-Nichols.** Se lee de izquierda a derecha y, en la segunda fila, otra vez de izquierda a derecha. Se sube $K_p$ hasta la oscilación sostenida (si todavía no oscila, vuelve al paso 2), se anotan $K_u$ y $T_u$, la tabla da el PID y el último paso lo ajusta a mano: es el camino del ejemplo de la rueda, con sus cifras.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-7))

## Saturación e *integral windup*

Los motores tienen un límite: la aspiradora no puede girar a más de 2 rad/s por mucho que el controlador lo pida. Esa **saturación** (*saturation*) rompe la suposición de que la orden $u$ se ejecuta tal cual. Y tiene una consecuencia sutil en el término integral.

Si la salida está saturada, el robot ya está dando todo lo que puede, pero el error sigue siendo grande y la integral **sigue acumulándolo**: $I$ crece a un valor enorme que no corresponde a nada real. Cuando por fin el robot se acerca a la meta y el error cambia de signo, esa integral acumulada tiene que «descargarse», y mientras tanto empuja al robot a pasarse. Es el **windup** de la integral (*integral windup*), por el resorte que se «enrolla» de más.

*Diagrama: **Integral windup.** El mismo PID (Kp = 10, Ki = 1, Kd = 10) desde 0,80 m de la pared. La banda naranja arriba marca los instantes con ω saturada. La curva naranja deja la integral siempre activa y se pasa unos 20 % del escalón; la azul no integra mientras la salida está saturada (*anti-windup* por *clamping*) y se pasa unos 10 %.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-4))

La defensa más simple es el **anti-windup por recorte** (*clamping*): si la salida está saturada, no se suma el error a la integral (el laboratorio lo activa con la casilla). Existen otras, como recalcular la integral hacia atrás para que la salida deje de saturarse (*back-calculation*), pero la idea es la misma: **el controlador debe saber que su orden no se está cumpliendo**. En el laboratorio, pon el escalón en 0,5 m, $K_p$ = 10, $K_i$ = 1, $K_d$ = 10 y activa y desactiva la casilla de anti-windup.

## Estabilidad en una línea: polos y la función de transferencia

Un sistema es **estable** (*stable*) si, tras una perturbación chica, vuelve a su equilibrio en vez de alejarse. Con la aspiradora lo puedes ver en una línea. Partimos de las ecuaciones linealizadas, $\ddot y = v\omega$ con $\omega = -(K_p e + K_d\dot e)$ y $e = y - y^*$ (la referencia $y^*$ es constante, así que $\ddot e = \ddot y$):

$$
\ddot e + v K_d\,\dot e + v K_p\,e = 0
$$

Es la ecuación de un resorte con amortiguador. Para estudiarla se usa la **transformada de Laplace** (*Laplace transform*), que convierte derivadas en multiplicaciones por $s$ ($\dot e \to sE$, $\ddot e \to s^2 E$) y la ecuación diferencial en una ecuación algebraica:

$$
\big(s^2 + vK_d\, s + vK_p\big)\,E(s) = 0
$$

El polinomio entre paréntesis es el **polinomio característico** y sus raíces son los **polos** (*poles*) del lazo. Cada polo $s = \sigma + j\Omega$ aporta un término $e^{\sigma t}\,(\cos\Omega t, \sin\Omega t)$ a la respuesta: crece si $\sigma > 0$, se apaga si $\sigma < 0$ y oscila a frecuencia $\Omega$ si es complejo. La regla: **todos los polos con parte real negativa (semiplano izquierdo) significa estable**. Con $v = 0{,}2$ y $K_p = 4$:

| $K_d$ | Polinomio | Polos | Respuesta |
|---|---|---|---|
| 0 | $s^2 + 0{,}8$ | $\pm 0{,}89\,j$ | oscila sin apagarse (justo en el límite) |
| 6 | $s^2 + 1{,}2s + 0{,}8$ | $-0{,}6 \pm 0{,}66\,j$ | oscila y se apaga ($\zeta = 0{,}67$) |
| 12 | $s^2 + 2{,}4s + 0{,}8$ | $-2$ y $-0{,}4$ | sin oscilar (**sobreamortiguado**, *overdamped*) |

*Diagrama: **Los polos del lazo.** Cada equis es un polo para un valor de Kd con Kp = 4 y v = 0,2 m/s. Sobre el eje imaginario (Kd = 0) el lazo oscila sin apagarse; a la izquierda se apaga, y con dos polos reales no hay oscilación. A la derecha del eje, la respuesta crecería.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-5))

El sobrepaso de un sistema de segundo orden con $\zeta = 0{,}67$ es $e^{-\pi\zeta/\sqrt{1-\zeta^2}} \approx 5{,}9\,\%$ en la teoría lineal; el simulador da entre 3 y 4,5 % (según el ruido del lidar) porque filtra la derivada y usa senos de verdad en vez de ángulos chicos. La **función de transferencia** (*transfer function*) es el cociente $G(s) = Y(s)/U(s)$ de las transformadas de salida y entrada: aquí la planta es $G(s) = v/s^2$, el doble integrador, y el controlador es $C(s) = K_p + K_d s$. El lazo cerrado tiene como denominador $1 + C(s)G(s)$, de donde sale el mismo polinomio de arriba. Para sistemas con más piezas (la dinámica del [capítulo 5](https://aaramirez.github.io/robotica/05-dinamica.html), los retardos y las constantes de tiempo de los motores) se usan los mismos conceptos con polinomios más largos; las herramientas completas están en el [temario de Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

Los retardos son la causa más frecuente de inestabilidad real: si la orden llega tarde, el controlador corrige lo que ya cambió. En el lazo de la rueda de la sección anterior, un retardo de 0,15 s es lo que permite que exista una ganancia crítica.

## Seguir una trayectoria: persecución pura (*pure pursuit*) y el controlador de Stanley

Mantener una distancia es una meta; llevar a la aspiradora de la base a la cocina por la ruta que dibujó el planificador es otra. Ahora la referencia es un **camino**: una lista de puntos por los que hay que pasar. Sin planificador todavía (el [capítulo 11](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html) lo calcula), usaremos esta ruta a mano por la sala, la puerta de la cocina y el mesón: base $(0{,}5;\ 0{,}3)$, $(1{,}4;\ 0{,}9)$, $(1{,}4;\ 3{,}3)$, $(4{,}3;\ 3{,}3)$, $(4{,}3;\ 4{,}5)$ y la cocina $(6{,}5;\ 4{,}5)$. Mide 9,78 m.

> **Imagínalo así.** Vas en bicicleta siguiendo un sendero y miras un punto del sendero unos metros adelante, no el que tienes bajo la rueda. Diriges hacia ese punto: si está a la izquierda, giras a la izquierda. Si miras muy cerca, corriges cada pequeño desvío y vas nervioso; si miras muy lejos, cortas las curvas.

La **persecución pura** (*pure pursuit*, Craig Coulter, Carnegie Mellon, 1992) hace exactamente eso. En cada ciclo:

1. Busca el punto de la ruta más cercano a la aspiradora.
2. Avanza sobre la ruta una **distancia de anticipación** (*lookahead distance*) $L$ y marca ese **punto objetivo**.
3. Calcula el ángulo $\alpha$ entre el rumbo del robot y la línea hacia el objetivo, y traza el **arco de círculo** que parte del robot y llega al objetivo.

Ese arco tiene curvatura $\kappa = 2\sin\alpha / L$. Se deduce de que el robot está en la cuerda de longitud $L$ de un círculo de radio $R$ y que la cuerda forma con la tangente el ángulo $\alpha$: $L = 2R\sin\alpha$, así que $\kappa = 1/R = 2\sin\alpha / L$. La aspiradora es un **uniciclo** (*unicycle*: un modelo de robot que solo avanza y gira; la velocidad angular es $\omega = v\kappa$), de modo que:

$$
\omega = \frac{2\,v\,\sin\alpha}{L}
$$

*Diagrama: **Persecución pura.** La aspiradora escoge sobre la ruta el punto a distancia $L$ y traza el arco de círculo que lo alcanza. Una $L$ chica pega el robot a la ruta pero lo hace oscilar; una $L$ grande suaviza y corta las esquinas.* ([ver el diagrama](https://aaramirez.github.io/robotica/07-control.html#07-diagrama-6))

Con $L = 0{,}4$ m, $v = 0{,}2$ m/s y $\alpha = 30^\circ$, $\kappa = 2\sin 30^\circ / 0{,}4 = 2{,}5$ m⁻¹ y $\omega = 0{,}5$ rad/s. El único parámetro, $L$, es un compromiso. En la casa, con motores de constante de tiempo 0,3 s, la práctica da: con $L = 0{,}1$ m el desvío máximo de la ruta es de 7,6 cm pero tarda 49,5 s; con $L = 0{,}4$ m es de 15 cm y tarda 47,7 s; con $L = 1{,}5$ m es de 61 cm y llega en 40,4 s, porque corta todas las esquinas. Una regla práctica es escoger $L$ proporcional a la velocidad (un poco más de $L$ cuanto más rápido).

> **Laboratorio interactivo: Persecución pura: cambia la distancia de anticipación y mira al robot cortar curvas u oscilar**
>
> La aspiradora sigue la ruta verde de la base a la cocina. Mueve la distancia de anticipación $L$ (por omisión 0,4 m), la velocidad y la constante de tiempo de los motores, y mira el desvío máximo respecto de la ruta y la holgura mínima con las paredes y los muebles. Pruebas guiadas: (1) $L$ = 1,5 m: el robot corta las esquinas; (2) $L$ = 0,1 m con velocidad 0,3 m/s y constante de tiempo 0,6 s: el robot serpentea; (3) pon la constante de tiempo en 0,05 s y mira cuánto mejora $L$ chica; (4) mira la holgura mínima con $L$ = 1,5 m: es lo que le queda a la aspiradora antes de rozar una pared o el marco de la puerta.
>
> Se usa en la página: https://aaramirez.github.io/robotica/07-control.html#07-lab-2

El **controlador de Stanley** (*Stanley controller*) viene de un auto, no de una aspiradora: es el que usó el vehículo ganador del DARPA (*Defense Advanced Research Projects Agency*, la agencia de investigación de defensa de EE. UU.) Grand Challenge de 2005 (Thrun y colaboradores, Stanford). Pensado para un vehículo con dirección en las ruedas delanteras, mide dos errores respecto del segmento de camino más cercano al **eje delantero**: el error de rumbo $\psi$ y el error lateral $e$ (distancia perpendicular al camino). El ángulo de dirección es

$$
\delta = \psi + \arctan\!\left(\frac{k\,e}{v}\right)
$$

El primer término alinea el vehículo con el camino y el segundo lo acerca, con más fuerza cuanto mayor el error lateral y menor la velocidad (el arco tangente limita el giro a ±90°). A diferencia de la persecución pura, no necesita escoger una distancia de anticipación, y con $e = 0$ y $\psi = 0$ la orden se anula; la constante $k$ juega un papel parecido al de $K_p$. Para una aspiradora de tracción diferencial, que puede girar en el sitio, la persecución pura es suficiente. Para un auto o un tractor, con dirección en el eje delantero, o un robot que lleva remolque, se prefiere Stanley o un controlador predictivo (MPC, *model predictive control*); es lo mismo conceptualmente, un lazo que corrige un error lateral y uno de rumbo.

### Práctica (en la terminal): Simula el PID de la pared, sintoniza con Ziegler-Nichols y persigue la ruta de la cocina

Necesitas la carpeta `robotica` con el entorno virtual activado y `casa.py` del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html) en ella. Solo usa NumPy y Matplotlib.

1. Guarda este script como `pid.py`:

```
"""pid.py: el PID de la aspiradora sigue la pared sur de la sala, y la persecución pura la lleva a la cocina.

Uso:
    python pid.py                          Kp = 4, Ki = 0, Kd = 6: respuesta al escalón y pid.png
    python pid.py --kp 4 --ki 0 --kd 0     solo proporcional
    python pid.py --kp 4 --ki 0.5 --kd 6 --sesgo 0.15
    python pid.py --persecucion --L 0.4    persecución pura de la base a la cocina
Usa la casa de casa.py (la del capítulo 1): from casa import CASA, ROBOT, segmentos, lidar, mover
"""
import argparse
import math

import numpy as np

from casa import ROBOT, lidar, mover, segmentos

DT = 1 / ROBOT["hz_control"]  # 0,05 s
V = 0.2                       # m/s, constante
REF = 0.30                    # distancia deseada a la pared, del centro del robot
W_MAX = ROBOT["w_max"]        # 2 rad/s

def seguir_pared(kp, ki, kd, escalon=0.30, sesgo=0.0, anti=False, ruido=0.02, semilla=42, t_fin=21.5):
    """Sigue la pared sur (y = 0) con la pared a la derecha. Devuelve el tiempo, la distancia real y la salida w."""
    rng = np.random.default_rng(semilla)
    segs = segmentos()
    pose = (0.4, REF + escalon, 0.0)
    integral, e_ant, de = 0.0, None, 0.0
    t_, y_, w_ = [], [], []
    for k in range(round(t_fin / DT) + 1):
        x, y, th = pose
        # el lidar mide a la derecha (-90 grados); con el rumbo del giróscopo se proyecta a la perpendicular
        barrido = lidar(pose, segs)
        d = (barrido[270] + rng.normal(0, ruido)) * math.cos(th)
        e = d - REF
        if e_ant is not None:
            de += 0.2 * ((e - e_ant) / DT - de)        # derivada filtrada
        e_ant = e
        u = -(kp * e + ki * integral + kd * de)
        w = max(-W_MAX, min(W_MAX, u))
        if not (anti and w != u):                       # anti-windup: no integrar saturado
            integral += e * DT
        t_.append(k * DT)
        y_.append(y)
        w_.append(w)
        if y < ROBOT["radio"]:                          # el parachoques toca la pared: se acabó
            print(f"La aspiradora choca con la pared a los {k * DT:.1f} s")
            break
        pose = mover(pose, V, w + sesgo, DT)
    return np.array(t_), np.array(y_), np.array(w_)

def metricas(t, y, escalon=0.30):
    """Sobrepaso (%), tiempo de establecimiento al 5 % (s) y error final (cm)."""
    sobrepaso = 100 * max(0.0, REF - y.min()) / escalon
    fuera = np.nonzero(np.abs(y - REF) > 0.05 * escalon)[0]
    t_est = t[fuera[-1] + 1] if len(fuera) and fuera[-1] + 1 < len(t) else (t[-1] if len(fuera) else 0.0)
    ess = 100 * (y[-40:].mean() - REF)
    return sobrepaso, t_est, ess

def persecucion_pura(pose, ruta, i, anticipacion, ciclica=False):
    """Una orden de persecución pura. ruta: lista de puntos (en un lazo, el último es el primero); i: tramo actual.
    Devuelve (v, w, i, desvío): la velocidad fija, la velocidad angular, el tramo y la distancia a la ruta."""
    x, y, th = pose
    n = len(ruta) - 1                                   # número de tramos
    mejor = (1e9, i, 0.0)
    for k in range(8):
        j = i + k
        if j >= n:
            if not ciclica:
                break
            j -= n
        (x1, y1), (x2, y2) = ruta[j], ruta[j + 1]
        ex, ey = x2 - x1, y2 - y1
        t = max(0.0, min(1.0, ((x - x1) * ex + (y - y1) * ey) / (ex * ex + ey * ey)))
        d = math.hypot(x - x1 - t * ex, y - y1 - t * ey)
        if d < mejor[0] - 1e-9:
            mejor = (d, j, t)
    desvio, i, t = mejor
    px = ruta[i][0] + t * (ruta[i + 1][0] - ruta[i][0])
    py = ruta[i][1] + t * (ruta[i + 1][1] - ruta[i][1])
    resta, j = anticipacion, i                          # avanza 'anticipacion' metros sobre la ruta
    while True:
        sx, sy = ruta[j + 1]
        tramo = math.hypot(sx - px, sy - py)
        if tramo >= resta:
            gx, gy = px + resta / tramo * (sx - px), py + resta / tramo * (sy - py)
            break
        resta -= tramo
        px, py, j = sx, sy, j + 1
        if j >= n:
            if not ciclica:
                gx, gy = px, py
                break
            j = 0
    ang = math.atan2(gy - y, gx - x) - th
    alfa = math.atan2(math.sin(ang), math.cos(ang))
    curvatura = 2 * math.sin(alfa) / anticipacion
    return V, max(-W_MAX, min(W_MAX, V * curvatura)), i, desvio

# ---------------------------------------------------------------- Ziegler-Nichols sobre el lazo de velocidad de una rueda
TAU_MOTOR, RETARDO = 0.3, 3          # el motor es un retardo de primer orden (0,3 s) y la orden tarda 3 ciclos (0,15 s)

def lazo_rueda(kp, ki=0.0, kd=0.0, t_fin=40.0, ref=1.0):
    """Velocidad de una rueda (m/s) con un PID sobre un motor de primer orden con retardo. Devuelve y(t)."""
    wr, integral, e_ant = 0.0, 0.0, None
    cola = [0.0] * RETARDO
    y = []
    for _ in range(round(t_fin / DT)):
        e = ref - wr
        integral += e * DT
        de = 0.0 if e_ant is None else (e - e_ant) / DT
        e_ant = e
        cola.append(kp * e + ki * integral + kd * de)
        wr += (cola.pop(0) - wr) * DT / TAU_MOTOR
        y.append(wr)
    return np.array(y)

def ziegler_nichols():
    """Método de la oscilación sostenida: sube Kp hasta que la rueda oscile sin apagarse (Ku, periodo Tu)."""
    def sostenida(kp):
        e = lazo_rueda(kp, t_fin=60) - 1.0
        return np.ptp(e[1000:1200]) >= np.ptp(e[800:1000]) * 0.9999 and np.ptp(e[1000:1200]) > 1e-9
    lo, hi = 0.5, 50.0
    for _ in range(40):
        mid = (lo + hi) / 2
        lo, hi = (lo, mid) if sostenida(mid) else (mid, hi)
    ku = (lo + hi) / 2
    e = lazo_rueda(ku, t_fin=40) - 1.0
    cruces = [k * DT for k in range(1, len(e)) if e[k - 1] > 0 >= e[k]]
    tu = float(np.mean(np.diff(cruces[-6:])))
    return ku, tu

def evaluar_rueda(kp, ki, kd):
    y = lazo_rueda(kp, ki, kd, t_fin=10)
    fuera = np.nonzero(np.abs(y - 1) > 0.05)[0]
    return 100 * (y.max() - 1), (fuera[-1] + 1) * DT

RUTA_COCINA = [(0.5, 0.3), (1.4, 0.9), (1.4, 3.3), (4.3, 3.3), (4.3, 4.5), (6.5, 4.5)]

def ir_a_la_cocina(anticipacion=0.4, tau=0.3):
    """Persecución pura de la base a la cocina; tau es el retardo de los motores (s)."""
    pose, w_real, i = (0.5, 0.3, math.pi / 2), 0.0, 0
    desvios, t = [], 0.0
    while t < 200:
        v, w, i, d = persecucion_pura(pose, RUTA_COCINA, i, anticipacion)
        w_real += (w - w_real) * DT / tau
        pose = mover(pose, v, w_real, DT)
        desvios.append(d)
        t += DT
        if math.hypot(pose[0] - 6.5, pose[1] - 4.5) < 0.1:
            break
    return t, max(desvios), float(np.mean(desvios))

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--kp", type=float, default=4.0)
    ap.add_argument("--ki", type=float, default=0.0)
    ap.add_argument("--kd", type=float, default=6.0)
    ap.add_argument("--escalon", type=float, default=0.30)
    ap.add_argument("--sesgo", type=float, default=0.0, help="rueda floja: rad/s extra en el giro real")
    ap.add_argument("--anti", action="store_true", help="anti-windup")
    ap.add_argument("--persecucion", action="store_true")
    ap.add_argument("--zn", action="store_true", help="sintonía de Ziegler-Nichols del lazo de velocidad de una rueda")
    ap.add_argument("--L", type=float, default=0.4, help="distancia de anticipación (m)")
    a = ap.parse_args()
    if a.zn:
        ku, tu = ziegler_nichols()
        print(f"Oscilación sostenida: Ku = {ku:.2f}, Tu = {tu:.2f} s")
        kp, ki, kd = 0.6 * ku, 1.2 * ku / tu, 0.075 * ku * tu
        so, te = evaluar_rueda(kp, ki, kd)
        print(f"Ziegler-Nichols (PID): Kp = {kp:.2f}, Ki = {ki:.2f}, Kd = {kd:.3f} -> sobrepaso {so:.0f} %, se asienta en {te:.1f} s")
        so, te = evaluar_rueda(kp / 2, ki / 2, kd)
        print(f"A mano (Kp y Ki a la mitad):   Kp = {kp / 2:.2f}, Ki = {ki / 2:.2f}, Kd = {kd:.3f} -> sobrepaso {so:.0f} %, se asienta en {te:.1f} s")
    elif a.persecucion:
        t, dmax, dmed = ir_a_la_cocina(a.L)
        print(f"Persecución pura con L = {a.L:.2f} m: llega a la cocina en {t:.1f} s; "
              f"desvío máximo de la ruta {dmax:.3f} m y medio {dmed:.3f} m")
    else:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        t, y, w = seguir_pared(a.kp, a.ki, a.kd, escalon=a.escalon, sesgo=a.sesgo, anti=a.anti)
        so, te, ess = metricas(t, y, a.escalon)
        print(f"PID Kp={a.kp:g} Ki={a.ki:g} Kd={a.kd:g}: sobrepaso {so:.1f} %, "
              f"tiempo de establecimiento {te:.1f} s, error final {ess:.1f} cm, "
              f"{int((np.abs(w) >= W_MAX - 1e-9).sum())} ciclos saturados")
        fig, ax = plt.subplots(2, 1, figsize=(8, 6), sharex=True)
        ax[0].plot(t, y, label="distancia a la pared")
        ax[0].axhline(REF, color="k", ls="--", label="deseada 0,30 m")
        ax[0].axhspan(REF - 0.015, REF + 0.015, color="g", alpha=0.15, label="banda del 5 %")
        ax[0].set_ylabel("m")
        ax[0].legend()
        ax[1].plot(t, w, color="C3")
        ax[1].set_ylabel("ω (rad/s)")
        ax[1].set_xlabel("t (s)")
        fig.savefig("pid.png", dpi=100, bbox_inches="tight")
        print("Listo: pid.png")
```

2. Con el entorno activado, ejecuta la sintonía de partida y mira la figura `pid.png`:

```
python pid.py
```

3. Prueba variantes, una por vez, y compara lo que imprime:

```
python pid.py --kp 4 --ki 0 --kd 0 --escalon 0.1
python pid.py --kp 4 --ki 0 --kd 6 --sesgo 0.15
python pid.py --kp 4 --ki 0.5 --kd 6 --sesgo 0.15
python pid.py --kp 10 --ki 1 --kd 10 --escalon 0.5
python pid.py --kp 10 --ki 1 --kd 10 --escalon 0.5 --anti
```

4. Sintoniza con Ziegler-Nichols el lazo de velocidad de una rueda, y persigue la ruta de la base a la cocina con tres distancias de anticipación:

```
python pid.py --zn
python pid.py --persecucion --L 0.1
python pid.py --persecucion --L 0.4
python pid.py --persecucion --L 1.5
```

**Qué observar:** el caso base imprime un sobrepaso de 2,8 %, un tiempo de establecimiento de 3,0 s y un error final de 0,4 cm. Sin derivativo (`--kd 0`), con un escalón de 0,10 m, la aspiradora oscila cada vez más y choca con la pared a los 17,5 s. Con la rueda floja y sin integral el error final es de unos 4 cm, y con `--ki 0.5` desaparece (a costa de un sobrepaso de 8,8 %). Con `--kp 10 --ki 1 --kd 10 --escalon 0.5` el sobrepaso es de unos 20 % del escalón sin protección y de unos 10 % con `--anti` (el valor exacto es 19,6 % y 10,3 %; cambia un poco con la semilla del ruido). `--zn` imprime $K_u$ = 3,09, $T_u$ = 0,59 s y la sintonía de tabla, con un sobrepaso de 44 % (la «a mano» baja a 7 %). La persecución pura da 49,5 s y 7,6 cm de desvío con $L$ = 0,1 m, 47,7 s y 15 cm con 0,4 m, y 40,4 s y 61 cm con 1,5 m.

> **Un caso real.** **El PID es la capa de abajo de casi todo robot.** Un fabricante de robots de bodega de la región mueve cada rueda con un PID de velocidad que corre en el microcontrolador del motor, muchas veces por segundo, y sobre él ejecuta el seguimiento de la ruta que le entrega el planificador. Cuando el robot «se desvía», rara vez falla el algoritmo de arriba: lo común es una ganancia mal sintonizada, un motor que satura o una integral enrollada. El técnico de campo abre el registro de la respuesta al escalón, como la figura de este capítulo, y ajusta tres números.

> **En la práctica.** **Dónde vive esto hoy.** En ROS 2 (*Robot Operating System 2*), la biblioteca `control_toolbox` trae una clase PID con límites y anti-windup, que usan los controladores de `ros2_control` para mover motores. La pila de navegación Nav2 ofrece como controladores de trayectoria, entre otros, una versión de la persecución pura con velocidad regulada (*Regulated Pure Pursuit*), una ventana dinámica (DWB, *Dynamic Window B*, variante de la *dynamic window approach*) y un controlador predictivo por integrales de camino (MPPI, *model predictive path integral*). Todos hacen en el fondo lo de este capítulo: leer un error y mandar una velocidad. El [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html) los conecta con el resto del sistema. Y cuando el modelo es demasiado complicado para escribir un controlador a mano, se puede **aprender el control** a partir de recompensas, tema de [Aprendizaje por refuerzo](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html).

## La idea clave

**Medir el error y corregirlo sin parar: la realimentación vuelve robusto a un sistema imperfecto.** El PID suma una corrección proporcional al error (lo que falta), una a su integral (lo que se arrastra) y una a su derivada (lo que viene). Se juzga por su respuesta al escalón (sobrepaso, tiempo de establecimiento, error final), se sintoniza con un método de partida y con ajuste a mano, necesita cuidado con la saturación (*windup*) y es estable cuando los polos del lazo están a la izquierda. Para seguir una ruta, la persecución pura apunta a un punto a distancia $L$ por un arco de curvatura $2\sin\alpha/L$. La incertidumbre sigue ahí: el controlador supone que sabe su posición, y el [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) empieza a quitarle esa suposición.

## Pruébate

### Pruébate

- **¿Qué diferencia un lazo abierto de uno cerrado, y por qué «avanza a 0,2 m/s con ω = 0» no mantiene a la aspiradora recta?**
  Respuesta: El abierto ejecuta las órdenes sin mirar el resultado; el cerrado mide, compara con la referencia y corrige. Una rueda un poco más floja que la otra la hace curvar y nada lo corrige. Con el lidar y un PID el error se mide y se corrige.
- **Con $K_p = 4$ rad/s por metro, ¿qué ω manda un PID proporcional si la aspiradora está a 0,45 m de la pared y la meta es 0,30 m?**
  Respuesta: $e = 0{,}15$ m, así que $\omega = -4 \cdot 0{,}15 = -0{,}6$ rad/s: gira a la derecha, hacia la pared, a 0,6 rad/s (34° por segundo).
- **Con $v = 0{,}2$ m/s y $K_p = 4$, ¿cuánto vale la frecuencia natural $\omega_n$ y qué $K_d$ da $\zeta = 1$?**
  Respuesta: $\omega_n = \sqrt{vK_p} = \sqrt{0{,}8} = 0{,}894$ rad/s. De $\zeta = vK_d/(2\omega_n) = 1$ sale $K_d = 2\omega_n/v = 8{,}9$.
- **Una rueda floja suma 0,10 rad/s al giro real y el controlador es proporcional con $K_p = 4$. ¿Cuánto vale el error final y cómo se elimina?**
  Respuesta: $e_{ss} = b/K_p = 0{,}10/4 = 0{,}025$ m, es decir 2,5 cm. Con un término integral: la integral sigue creciendo mientras haya error y termina cancelando el sesgo.
- **Una prueba de Ziegler-Nichols da $K_u = 3{,}09$ y $T_u = 0{,}59$ s. ¿Qué $K_p$ y $K_i$ propone la tabla del PID, y por qué conviene bajarlos?**
  Respuesta: $K_p = 0{,}6 \cdot 3{,}09 = 1{,}85$ y $K_i = 1{,}2 \cdot 3{,}09/0{,}59 = 6{,}28$. La tabla busca una respuesta que decae a un cuarto por ciclo, con un sobrepaso del 44 %; para un robot se bajan a la mitad (sobrepaso de 7 %).
- **¿Qué es el windup y cómo lo evita un anti-windup por recorte?**
  Respuesta: Es la integral que sigue acumulando error mientras la salida está saturada, y después empuja de más. El recorte deja de sumar el error a la integral mientras la orden esté saturada.
- **Con $L = 0{,}4$ m, $v = 0{,}2$ m/s y $\alpha = 30^\circ$, ¿cuánto vale ω en persecución pura?**
  Respuesta: $\omega = 2v\sin\alpha/L = 2 \cdot 0{,}2 \cdot 0{,}5/0{,}4 = 0{,}5$ rad/s.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el controlador predictivo basado en modelo (MPC) y por qué se usa cuando hay límites en la velocidad y en la aceleración que un PID no sabe respetar?
2. ¿Qué es el criterio de estabilidad de Routh-Hurwitz y cómo permite saber si todas las raíces de un polinomio están a la izquierda sin calcularlas?
3. ¿Qué es el margen de fase y de ganancia de un lazo, y qué dicen sobre qué tan cerca de la inestabilidad está un sistema con retardos?
4. Cuando se cambia de golpe la referencia, derivar el error da un pico enorme en la orden (*derivative kick*). ¿Cómo se evita derivando solo la medición, y qué pierde el controlador al hacerlo?
   Pista: busca «PID derivative on measurement derivative kick».
5. ¿Qué es un controlador de dos grados de libertad y por qué un prefiltro de la referencia suaviza el escalón sin tocar el rechazo de perturbaciones?
6. ¿Qué ventaja tiene la transformación bilineal de Tustin sobre Euler al convertir un controlador continuo en uno discreto, y cómo cambia la región de estabilidad del plano $s$ al plano $z$?
   Pista: busca «Tustin bilinear transform discretization PID».

## Para saber más

### Para saber más

- [Åström y Murray, Feedback Systems: An Introduction for Scientists and Engineers](https://fbswiki.org/wiki/index.php/Main_Page) · el libro de realimentación, gratis, en inglés
- [Lynch y Park, Modern Robotics](https://modernrobotics.org/) · el control de robots (capítulos 11 y 13) desde la velocidad de una articulación hasta la fuerza, gratis, en inglés
- [Coulter, «Implementation of the Pure Pursuit Path Tracking Algorithm» (1992)](https://www.ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf) · el informe técnico original de la persecución pura, en inglés
- [Snider, «Automatic Steering Methods for Autonomous Automobile Path Tracking» (2009, CMU-RI-TR-09-08)](https://www.ri.cmu.edu/pub_files/2009/2/Automatic_Steering_Methods_for_Autonomous_Automobile_Path_Tracking.pdf) · informe técnico que compara la persecución pura, Stanley y otros métodos de seguimiento, en inglés
- [Documentación de Nav2](https://docs.nav2.org/) · la pila de navegación de ROS 2, donde la persecución pura es un controlador más, en inglés
- [«Understanding PID Control» (YouTube, canal de MATLAB, serie de Brian Douglas)](https://www.youtube.com/playlist?list=PLn8PRpmsu08pQBgjxYFXSsODEF3Jqmm-y) · una serie visual de control, en inglés
- [Temario de Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html) · la herramienta matemática de los polos y de Laplace
