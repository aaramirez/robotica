---
titulo: "Dinámica: fuerzas, pares y simulación"
curso: "Robótica"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/robotica/05-dinamica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dinámica: fuerzas, pares y simulación

*Hasta ahora el robot era pura geometría: se le daban ángulos o velocidades y él los cumplía. Un robot real tiene masa, y para cambiar de velocidad hay que empujar. Este capítulo escribe las ecuaciones que relacionan los pares de los motores con el movimiento. Parte del péndulo, el robot más simple, deduce sus ecuaciones con Euler-Lagrange, las generaliza a la forma M(q) q̈ + C(q, q̇) q̇ + g(q) = τ para el brazo de dos eslabones, calcula lo mismo con la recursión de Newton-Euler y compara tres integradores (Euler, Euler semiimplícito y Runge-Kutta) para saber cuándo una simulación miente. Termina con lo que hace un simulador físico real y la brecha que queda con el robot de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/05-dinamica.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo le agrega a la aspiradora (y al brazo) algo que la geometría no tenía: **masa**. Una aspiradora no pasa de 0 a 0,30 m/s en un instante: sus motores empujan, y cuánto tardan depende de lo que pesa. Aquí se plantea el problema con el robot más simple, un péndulo, y con el brazo planar de los capítulos [3](https://aaramirez.github.io/robotica/03-cinematica-directa.html) y [4](https://aaramirez.github.io/robotica/04-cinematica-inversa.html). El control del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html) usa estas ecuaciones, y la simulación de los laboratorios del curso es una integración de ellas.

## Cinemática frente a dinámica: posiciones o fuerzas

> **Imagínalo así.** Empujar un carrito de supermercado vacío o lleno de botellas: la **cinemática** describe el camino que sigue (una recta, una curva) y la **dinámica** describe cuánto hay que empujar para que lo siga. Con el carrito vacío un empujón suave basta; con el lleno, el mismo empujón apenas lo mueve y frenar cuesta el doble. La geometría del camino es la misma, la fuerza no.

La **cinemática** (*kinematics*) relaciona posiciones y velocidades y no pregunta por qué se mueve nada: es la del capítulo 3 (de los ángulos a la pose) y la del 4 (de la pose a los ángulos). La **dinámica** (*dynamics*) relaciona esas posiciones con las **fuerzas y pares** (*torques*) que las producen. Tiene dos preguntas, una en cada sentido:

- **Dinámica directa** (*forward dynamics*): dados los pares $\tau$ que aplican los motores, ¿cómo se mueve el robot? Es lo que se resuelve en una **simulación**: se calcula la aceleración y se integra en el tiempo.
- **Dinámica inversa** (*inverse dynamics*): dado el movimiento que se quiere, $q(t)$, $\dot q(t)$ y $\ddot q(t)$, ¿qué pares hay que aplicar? Es lo que usa un **controlador** para anticipar el esfuerzo.

Para qué sirve saber esto en un robot que ya anda con un PID (*proportional-integral-derivative*, control proporcional-integral-derivativo): un brazo que se mueve despacio puede ignorar la dinámica (el PID absorbe el error), pero uno que se mueve rápido, o que carga cosas pesadas, necesita compensar los efectos de su propia inercia, la gravedad y la interacción entre articulaciones. Un robot móvil no va a poder frenar en cualquier distancia ni acelerar a cualquier ritmo: la dinámica es el límite.

## Masa, inercia y el péndulo como robot de un eslabón

> **Imagínalo así.** Una puerta que gira sobre sus bisagras: empujarla cerca de la bisagra cuesta mucho, empujarla en el borde cuesta poco. No es solo cuánto pesa la puerta sino **cómo** está repartido ese peso respecto del eje: lo lejano cuenta más. Para el giro, la «masa» que importa es el **momento de inercia** (*moment of inertia*), y crece con el cuadrado de la distancia.

El péndulo es el robot de un eslabón más simple: una masa $m$ en el extremo de una barra de largo $l$ (sin peso), que gira sobre un pivote y a la que un motor puede aplicar un par $\tau$. Se mide el ángulo $\theta$ desde la vertical hacia abajo. La masa se mueve en una circunferencia de radio $l$; su **momento de inercia** respecto del pivote es $I = m l^2$. La gravedad, $m g$ hacia abajo, se reparte en dos: una componente a lo largo de la barra (la tensa y no mueve nada) y otra perpendicular, $m g \sin\theta$, que tira de la masa hacia la vertical. El equivalente rotacional de $F = ma$ es $\tau_{\text{total}} = I\ddot\theta$, y el par de la gravedad respecto del pivote es $-m g l \sin\theta$. Entonces:

$$
m l^2\,\ddot\theta + m g l \sin\theta = \tau
$$

Con $m$ = 1 kg, $l$ = 1 m y $g$ = 9,81 m/s², sin motor ($\tau = 0$), la ecuación es **no lineal** por el $\sin\theta$. Para ángulos chicos, $\sin\theta \approx \theta$ y queda $\ddot\theta = -(g/l)\,\theta$, un **oscilador armónico** (*harmonic oscillator*: lo que se mueve de un lado a otro como un resorte) de frecuencia $\omega_0 = \sqrt{g/l}$ = 3,13 rad/s y periodo

$$
T_0 = 2\pi\sqrt{\frac{l}{g}} = 2\pi\sqrt{\frac{1}{9{,}81}} = 2{,}006\ \text{s}
$$

No depende de la masa: una masa mayor pesa más pero también cuesta más acelerar, y se cancelan. Para ángulos grandes no se cumple y el periodo crece: soltado desde 60° es de 2,15 s, desde 90°, 2,37 s, y desde 120°, 2,75 s (esas cifras salen de integrar la ecuación completa, sin la aproximación). Es la primera lección de la dinámica de robots: la linealización funciona cerca de un punto, y fuera de él, no.

*Diagrama: **El péndulo como robot de un eslabón.** Masa de 1 kg en una barra de 1 m, ángulo $\theta$ desde la vertical. El peso $mg$ se descompone en una parte que tensa la barra y otra, $mg\sin\theta$, que tira hacia la vertical. A la derecha, la ecuación, el periodo de 2,006 s para ángulos chicos y cómo crece con la amplitud.* ([ver el diagrama](https://aaramirez.github.io/robotica/05-dinamica.html#05-diagrama-1))

## Las ecuaciones de Euler-Lagrange

Deducir las ecuaciones con fuerzas funciona con un péndulo y se enreda con dos eslabones, donde cada pieza empuja a la otra. El método de **Lagrange** (*Lagrangian mechanics*) evita las fuerzas internas y trabaja solo con dos **energías**, y funciona con las coordenadas que uno elija (los ángulos de las articulaciones). Se define el **lagrangiano** como la energía cinética menos la potencial, $\mathcal{L} = T - V$, y las ecuaciones de **Euler-Lagrange** (*Euler-Lagrange equations*) son, para cada coordenada $q_i$:

$$
\frac{d}{dt}\frac{\partial \mathcal{L}}{\partial \dot q_i} - \frac{\partial \mathcal{L}}{\partial q_i} = \tau_i
$$

Aplicadas al péndulo, con $T = \tfrac12 m l^2\dot\theta^2$ y $V = -m g l\cos\theta$ (con el cero en el pivote):

$$
\frac{\partial \mathcal{L}}{\partial\dot\theta} = m l^2\dot\theta \;\Rightarrow\; \frac{d}{dt}(m l^2\dot\theta) = m l^2\ddot\theta, \qquad \frac{\partial \mathcal{L}}{\partial\theta} = -m g l \sin\theta \;\Rightarrow\; m l^2\ddot\theta + m g l\sin\theta = \tau
$$

La misma ecuación, sin dibujar una sola fuerza. La ventaja se ve con **dos eslabones**, el brazo del capítulo 4 en un plano vertical (la gravedad actúa en $-y$), con una masa puntual $m_1$ en el extremo del primero y $m_2$ en el del segundo, y ángulos relativos. La posición de la segunda masa es la de la cinemática directa, y su velocidad al cuadrado,

$$
v_2^2 = l_1^2\dot q_1^2 + l_2^2(\dot q_1 + \dot q_2)^2 + 2 l_1 l_2\cos q_2\;\dot q_1(\dot q_1 + \dot q_2)
$$

da la energía cinética total $T = \tfrac12 m_1 l_1^2\dot q_1^2 + \tfrac12 m_2 v_2^2$. La potencial es $V = (m_1 + m_2)\,g\,l_1\sin q_1 + m_2\,g\,l_2\sin(q_1+q_2)$. Al derivar según la receta, el resultado se ordena en una forma que sirve para todos los robots.

## La forma M(q)q̈ + C(q, q̇)q̇ + g(q) = τ

Para **cualquier** robot articulado (un brazo, un humanoide, una pierna) las ecuaciones de Euler-Lagrange tienen la misma estructura:

$$
M(q)\,\ddot q + C(q,\dot q)\,\dot q + g(q) = \tau
$$

- $M(q)$ es la **matriz de masa** o de inercia (*mass matrix*): simétrica, definida positiva y **depende de la postura**. Dice cuánto cuesta acelerar cada articulación, incluida la influencia de las demás.
- $C(q,\dot q)\,\dot q$ reúne los términos de **Coriolis y centrífugos** (*Coriolis and centrifugal terms*): fuerzas que aparecen porque otras partes giran. Son cuadráticos en la velocidad: despreciables despacio y grandes rápido.
- $g(q)$ es el **vector de gravedad** (*gravity vector*): los pares que sostienen el robot quieto.
- $\tau$ son los pares de los motores: lo único que el robot puede elegir.

Para el brazo de dos eslabones, con $h = -m_2 l_1 l_2\sin q_2$:

$$
M = \begin{pmatrix} (m_1 + m_2) l_1^2 + m_2 l_2^2 + 2 m_2 l_1 l_2\cos q_2 & m_2 l_2^2 + m_2 l_1 l_2\cos q_2 \\ m_2 l_2^2 + m_2 l_1 l_2\cos q_2 & m_2 l_2^2 \end{pmatrix}, \quad C = \begin{pmatrix} h\dot q_2 & h(\dot q_1 + \dot q_2) \\ -h\dot q_1 & 0 \end{pmatrix}
$$

$$
g = \begin{pmatrix} (m_1 + m_2)\,g\,l_1\cos q_1 + m_2\,g\,l_2\cos(q_1 + q_2) \\ m_2\,g\,l_2\cos(q_1 + q_2) \end{pmatrix}
$$

Se lee con números. Con dos masas de 1 kg y dos eslabones de 1 m, **quieto y horizontal** ($q_1 = q_2 = 0$), $\dot q = \ddot q = 0$ y solo cuenta la gravedad: $\tau_1 = 3 \cdot 9{,}81 = 29{,}43$ N·m y $\tau_2 = 9{,}81$ N·m. El motor del hombro carga con el brazo entero, tres veces lo que el del codo, aunque sostengan lo mismo. Con el brazo plegado, el hombro sostendría mucho menos. Y con $M$: la inercia del hombro es 5 kg·m² con el brazo estirado ($q_2 = 0$, $M_{11} = 2 + 1 + 2 = 5$) y 3 kg·m² con el codo a 90° ($M_{11} = 2 + 1 + 0 = 3$): el brazo estirado cuesta casi el doble de acelerar.

*Diagrama: **La ecuación de movimiento y sus dos usos.** A la izquierda, los términos de $M(q)\ddot q + C(q,\dot q)\dot q + g(q) = \tau$ con su significado. A la derecha, la dinámica directa (de los pares a la aceleración y, integrando dos veces, al movimiento) y la dinámica inversa (de la trayectoria deseada a los pares, sin integrar nada).* ([ver el diagrama](https://aaramirez.github.io/robotica/05-dinamica.html#05-diagrama-2))

De esa ecuación salen los dos usos. **Dinámica directa**: se despeja la aceleración, $\ddot q = M^{-1}\big(\tau - C\dot q - g\big)$, y se integra. **Dinámica inversa**: se evalúa el lado izquierdo con la trayectoria deseada y sale el par: es el **control por par calculado** (*computed torque control*), que cancela la dinámica y deja un sistema que el PID del capítulo 7 controla bien. Además, en la forma $M\ddot q + C\dot q + g = \tau$ hay una propiedad sutil que usan las demostraciones de estabilidad: $\dot M - 2C$ es antisimétrica, lo que equivale a decir que el robot sin motores no crea energía: la que no se disipa, se conserva.

> **Laboratorio interactivo: Péndulo doble: mueve masas y largos y mira el caos aparecer**
>
> Es el brazo de dos eslabones de arriba, en un plano vertical, integrado con Runge-Kutta de cuarto orden y $\Delta t$ = 0,01 s. Se simulan **dos** péndulos a la vez: el azul y un gemelo naranja cuyo $q_1$ inicial difiere en 0,001 rad (0,06°). La gráfica de la derecha mide la distancia entre los dos en escala logarítmica. Con los valores de partida (dos masas de 1 kg, dos brazos de 1 m, $q_1$ = 0° y $q_2$ = −90°, es decir, el primero horizontal y el segundo colgando) pulsa «Iniciar»: durante unos segundos los dos péndulos se confunden, y la distancia sube sin parar hasta pasar de 1 rad a los 23,4 s; después ya no tienen nada que ver. Es el **caos determinista** (*deterministic chaos*): las ecuaciones son exactas y no tienen azar, pero una diferencia mínima se multiplica sin límite. La energía total, en cambio, se conserva: a los 40 s ha cambiado 0,007 %, y esa es la medida de que el integrador es bueno. Con «Otra semilla» salen ángulos al azar: la primera pulsación da $q_1$ = 35° y $q_2$ = −20°, y se separan a los 5,7 s; la segunda, 125° y 60°, a los 8,3 s. Mueve las masas: con $m_1$ = 3 kg y $m_2$ = 0,5 kg el primer cruce de 1 rad llega a los 9 s. Y no todo se vuelve caótico: con el brazo colgando casi quieto ($q_1$ = −85°, $q_2$ = 5°) los gemelos se mantienen a 0,0005 rad aun pasados 60 s. Con $m_1$ = 0,2 kg y $m_2$ = 3 kg la energía baja 33 % en 60 s: a $\Delta t$ = 0,01 s el integrador ya no es suficiente, que es el tema de la sección siguiente.
>
> Se usa en la página: https://aaramirez.github.io/robotica/05-dinamica.html#05-lab-1

## Newton-Euler recursivo

Lagrange da una fórmula elegante y cómoda para el análisis, pero para calcular los pares de un robot de 6 u 8 articulaciones, en tiempo real, hay un camino más barato: la **formulación de Newton-Euler recursiva** (*recursive Newton-Euler*; la de Luh, Walker y Paul, 1980). En lugar de escribir $M$, $C$ y $g$ y multiplicarlos, se aplican **las leyes de Newton y de Euler a cada eslabón**, pasando información de eslabón en eslabón, en dos barridas:

1. **Hacia afuera**, de la base a la punta: la velocidad angular, la aceleración angular y la aceleración lineal de cada eslabón se calculan a partir de las del anterior y de $\dot q$, $\ddot q$. La **gravedad** entra como un truco elegante: se supone que la base **acelera hacia arriba** con $a_0 = g$ y así cada masa «siente» su peso sin ningún término extra.
2. **Hacia adentro**, de la punta a la base: la fuerza que necesita cada masa es $F_i = m_i a_i$, y la fuerza y el par que cada articulación tiene que transmitir al eslabón anterior se acumulan en el camino de vuelta. El par de la articulación es la componente del par acumulado a lo largo de su eje.

Para el brazo de dos eslabones con masas en los extremos, y con $r_1$ y $r_2$ los vectores de cada eslabón, el movimiento plano se escribe así (con $\alpha \times r$ el giro y $-\omega^2 r$ la aceleración centrípeta):

$$
a_1 = a_0 + \alpha_1 \times r_1 - \omega_1^2 r_1, \qquad a_2 = a_1 + \alpha_2 \times r_2 - \omega_2^2 r_2
$$

$$
\tau_2 = r_2 \times m_2 a_2, \qquad \tau_1 = \tau_2 + r_1 \times m_2 a_2 + r_1 \times m_1 a_1
$$

con $\omega_1 = \dot q_1$, $\alpha_1 = \ddot q_1$, $\omega_2 = \dot q_1 + \dot q_2$ y $\alpha_2 = \ddot q_1 + \ddot q_2$. El costo crece **linealmente** con el número de eslabones, $O(n)$, y no hay ninguna matriz que invertir. Las dos formulaciones dan **exactamente los mismos pares**, porque describen la misma física: la práctica de abajo los calcula de las dos maneras para mil estados al azar y la mayor diferencia es de 10⁻¹⁴ N·m (el error de redondeo del computador). En la práctica, las bibliotecas de robótica usan Newton-Euler y variantes (como el algoritmo del cuerpo articulado de Roy Featherstone) para la dinámica inversa y directa de muchos eslabones.

*Diagrama: **Newton-Euler en dos barridas.** Arriba, hacia afuera: de la base (que «acelera» a $g$ hacia arriba) a la punta, se propagan velocidad y aceleración de cada eslabón. Abajo, hacia adentro: de la punta a la base, cada eslabón transmite la fuerza $F = ma$ y el par que acumula, hasta que se obtienen los pares de las articulaciones.* ([ver el diagrama](https://aaramirez.github.io/robotica/05-dinamica.html#05-diagrama-3))

## Integrar en el tiempo: Euler, Euler semiimplícito y Runge-Kutta

> **Imagínalo así.** Conduces de noche con los faros apagados y solo miras el velocímetro cada segundo: calculas dónde estás sumando «velocidad por un segundo». Si el camino es recto y la velocidad constante, aciertas. Si hay curvas, cada segundo acumulas un pequeño error y ese error se acumula. Mirar el velocímetro más a menudo (un paso de tiempo más corto) o usar un cálculo más inteligente que tome en cuenta la curva que viene son las dos formas de mejorar.

Para simular hay que resolver $\dot s = f(s)$, con el estado $s = (q, \dot q)$ y $f$ dada por la dinámica directa. El **paso de tiempo** $\Delta t$ (por omisión 0,01 s en el curso) es lo que se avanza cada vez. Tres **integradores** (*integrators*) clásicos, con el péndulo $\dot\theta = \omega$, $\dot\omega = -(g/l)\sin\theta$:

**Euler explícito** (*explicit Euler*): avanza con la pendiente del inicio del paso.

$$
\theta_{k+1} = \theta_k + \Delta t\,\omega_k, \qquad \omega_{k+1} = \omega_k + \Delta t\,\big(-(g/l)\sin\theta_k\big)
$$

Es lo primero que uno escribe, y lo peor: para un oscilador **siempre gana energía**. Para $\ddot\theta = -\omega_0^2\theta$, cada paso multiplica la amplitud por $\sqrt{1 + \omega_0^2\Delta t^2} > 1$, sin importar cuán pequeño sea $\Delta t$: el error por paso es $O(\Delta t^2)$ y el global, $O(\Delta t)$, pero lo grave es que es **sistemático** y siempre del mismo signo.

**Euler semiimplícito** (*semi-implicit* o *symplectic Euler*): un cambio mínimo, actualizar primero la velocidad y calcular la posición con la velocidad **nueva**.

$$
\omega_{k+1} = \omega_k + \Delta t\,\big(-(g/l)\sin\theta_k\big), \qquad \theta_{k+1} = \theta_k + \Delta t\,\omega_{k+1}
$$

Cuesta lo mismo y no gana energía: la **conserva en promedio** (es simpléctico: preserva el área en el **plano de fase** (*phase plane*), el gráfico de la posición contra la velocidad) y el error oscila alrededor del valor correcto en lugar de crecer. Es el integrador por omisión de muchos motores de juegos y de simulación.

**Runge-Kutta de cuarto orden** (RK4, *fourth-order Runge-Kutta*; Runge, 1895, y Kutta, 1901): evalúa la pendiente cuatro veces dentro del paso y las promedia con pesos 1, 2, 2 y 1:

$$
s_{k+1} = s_k + \frac{\Delta t}{6}\,\big(k_1 + 2k_2 + 2k_3 + k_4\big), \quad k_1 = f(s_k),\ k_2 = f\!\big(s_k + \tfrac{\Delta t}{2}k_1\big),\ k_3 = f\!\big(s_k + \tfrac{\Delta t}{2}k_2\big),\ k_4 = f(s_k + \Delta t\,k_3)
$$

Su error global es $O(\Delta t^4)$: dividir el paso entre 10 baja el error unas 10.000 veces, a cambio de cuatro evaluaciones de la dinámica por paso. (Runge-Kutta y los métodos numéricos en general están a fondo en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html); la animación de personajes usa los mismos integradores, en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/13-animacion-y-fisica.html).)

Para ver la diferencia con números: el péndulo de 1 kg y 1 m, soltado desde 90° (energía inicial $m g l$ = 9,81 J) y simulado 10 s. Con $\Delta t$ = 0,01 s, Euler termina con **+70,2 %** de energía (lleva el péndulo hacia un balanceo mucho más amplio), el semiimplícito con −0,6 % (su peor desviación en todo el recorrido: 1,4 %) y RK4 con una desviación menor que 0,001 %. Con $\Delta t$ = 0,1 s, Euler llega a +473 % (el péndulo da vueltas completas), el semiimplícito sigue acotado (−2,2 %, con un máximo de 15 %) y RK4 pierde 0,1 %. Con $\Delta t$ = 0,2 s, Euler +860 %, semiimplícito +3,3 % y RK4 −2,0 %.

*Diagrama: **El plano de fase de un oscilador con tres integradores** ($\Delta t$ = 0,5 para que se note). Euler explícito sale en espiral (cada paso multiplica la energía por 1,25), el semiimplícito recorre una elipse cerrada y RK4 casi coincide con la circunferencia exacta.* ([ver el diagrama](https://aaramirez.github.io/robotica/05-dinamica.html#05-diagrama-4))

**¿Y el paso?** Hay un límite de **estabilidad**: cuando $\Delta t$ es demasiado grande para la dinámica más rápida del sistema, hasta RK4 falla. Con $\Delta t$ = 0,5 s (un cuarto del periodo de 2 s), RK4 pierde 87,5 % de la energía (se **disipa** de más) y el semiimplícito, 81 %; Euler explícito oscila entre ganar y perder. Un sistema con partes muy rápidas junto a partes lentas (un resorte duro, un contacto) se llama **rígido** (*stiff*) y obliga a pasos diminutos o a métodos implícitos. Dos reglas de uso: un robot que se simula para entrenar políticas (**aprendizaje por refuerzo**, *reinforcement learning*: el robot aprende probando y recibiendo premios) elige un paso fijo y un integrador barato y estable (el semiimplícito, o un implícito); uno que se simula para comparar con un experimento elige RK4 o uno adaptativo.

> **Laboratorio interactivo: Integradores: el mismo péndulo con Euler y con Runge-Kutta y el paso de tiempo que lo hace explotar**
>
> Tres péndulos idénticos (1 kg, 1 m) se sueltan a la vez y se integran con los tres métodos. Debajo, el plano de fase (ángulo y velocidad: la curva correcta es cerrada) y la energía dividida por la inicial (debería quedarse en 1). El deslizador elige el paso de 0,001 a 0,5 s. Con la gráfica ya completa, pulsa «Iniciar» para ver el movimiento y cómo se van separando. Con Δt = 0,01 s y 90° (valores de partida) las tres curvas casi se tocan al principio y Euler termina con +70,2 %, el semiimplícito con −0,6 % y RK4 con 0,0 %. Sube a 0,05 s: Euler +262 % (da vueltas completas), semiimplícito −2,0 % (pico de 7,2 %), RK4 sin cambio visible. A 0,2 s Euler llega a +860 %, y a 0,5 s RK4 y el semiimplícito pierden casi toda la energía (−87,5 % y −80,9 %) y el péndulo se «detiene»: el paso ya no resuelve la dinámica. Suelta desde 150°, casi en la vertical: con 0,01 s Euler ya gana 22 % y da vueltas, el semiimplícito +1,1 %.
>
> Se usa en la página: https://aaramirez.github.io/robotica/05-dinamica.html#05-lab-2

### Práctica (en la terminal): Compara tres integradores y comprueba que Lagrange y Newton-Euler dan los mismos pares

Necesitas la carpeta `robotica` con el entorno activado (`pip install numpy matplotlib`, [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html)).

1. Guarda este script como `pendulo.py`:

```
"""pendulo.py: el péndulo de 1 kg y 1 m con tres integradores, y la dinámica inversa del brazo de 2 eslabones
calculada por Euler-Lagrange y por Newton-Euler.

Uso:  python pendulo.py     imprime las cifras y guarda pendulo.png
"""
import numpy as np

G = 9.81                    # m/s²
M_, L_ = 1.0, 1.0           # masa (kg) y largo (m) del péndulo
TH0 = np.pi / 2             # de dónde se suelta (rad): 90°

def f(estado):
    """Derivada del estado (theta, omega) del péndulo: theta'' = -(g/l) sin(theta)."""
    th, w = estado
    return np.array([w, -(G / L_) * np.sin(th)])

def euler(estado, dt):
    return estado + dt * f(estado)

def semiimplicito(estado, dt):
    th, w = estado
    w = w + dt * f(estado)[1]            # primero la velocidad
    th = th + dt * w                     # y la posición con la velocidad NUEVA
    return np.array([th, w])

def rk4(estado, dt):
    k1 = f(estado)
    k2 = f(estado + dt / 2 * k1)
    k3 = f(estado + dt / 2 * k2)
    k4 = f(estado + dt * k3)
    return estado + dt / 6 * (k1 + 2 * k2 + 2 * k3 + k4)

def energia(estado):
    th, w = estado
    return 0.5 * M_ * L_ ** 2 * w ** 2 + M_ * G * L_ * (1 - np.cos(th))      # cinética + potencial (J)

def simular(paso, dt, t_final=10.0, th0=TH0):
    estado = np.array([th0, 0.0])
    historia = [energia(estado)]
    for _ in range(round(t_final / dt)):
        estado = paso(estado, dt)
        historia.append(energia(estado))
    return np.array(historia)

# ---------- brazo de 2 eslabones con masas puntuales en los extremos, ángulos relativos ----------
P = dict(m1=1.0, m2=1.0, l1=1.0, l2=1.0)

def lagrange_tau(q, qd, qdd, p=P):
    """tau = M(q) qdd + C(q, qd) qd + g(q)  (la forma M q'' + C q' + g = tau)."""
    c2, s2 = np.cos(q[1]), np.sin(q[1])
    a = p["m2"] * p["l1"] * p["l2"] * c2
    M = np.array([[(p["m1"] + p["m2"]) * p["l1"] ** 2 + p["m2"] * p["l2"] ** 2 + 2 * a, p["m2"] * p["l2"] ** 2 + a],
                  [p["m2"] * p["l2"] ** 2 + a, p["m2"] * p["l2"] ** 2]])
    h = -p["m2"] * p["l1"] * p["l2"] * s2
    C = np.array([[h * qd[1], h * (qd[0] + qd[1])], [-h * qd[0], 0.0]])
    g = np.array([(p["m1"] + p["m2"]) * G * p["l1"] * np.cos(q[0]) + p["m2"] * G * p["l2"] * np.cos(q[0] + q[1]),
                  p["m2"] * G * p["l2"] * np.cos(q[0] + q[1])])
    return M @ qdd + C @ qd + g

def newton_euler_tau(q, qd, qdd, p=P):
    """El mismo par por la recursión de Newton-Euler: aceleraciones hacia afuera, fuerzas y pares hacia adentro.
    La gravedad entra como una aceleración g hacia arriba de la base."""
    def giro(alfa, w, r):                # alfa x r - w² r  (movimiento plano)
        return alfa * np.array([-r[1], r[0]]) - w ** 2 * r

    def cruz(r, F):
        return r[0] * F[1] - r[1] * F[0]

    th1, th12 = q[0], q[0] + q[1]
    w1, w12 = qd[0], qd[0] + qd[1]
    al1, al12 = qdd[0], qdd[0] + qdd[1]
    r1 = p["l1"] * np.array([np.cos(th1), np.sin(th1)])         # de la articulación 1 a la masa 1
    r2 = p["l2"] * np.array([np.cos(th12), np.sin(th12)])       # de la articulación 2 a la masa 2
    a0 = np.array([0.0, G])
    # hacia afuera
    a1 = a0 + giro(al1, w1, r1)
    a2 = a1 + giro(al12, w12, r2)
    # hacia adentro
    F2 = p["m2"] * a2
    F1 = p["m1"] * a1
    tau2 = cruz(r2, F2)
    tau1 = tau2 + cruz(r1, F2) + cruz(r1, F1)
    return np.array([tau1, tau2])

if __name__ == "__main__":
    print("Periodo para ángulos chicos: 2 pi sqrt(l/g) = %.3f s" % (2 * np.pi * np.sqrt(L_ / G)))
    E0 = energia(np.array([TH0, 0.0]))
    print("Péndulo soltado a %.0f°, energía inicial %.2f J, 10 s de simulación" % (np.degrees(TH0), E0))
    for dt in (0.01, 0.1, 0.2, 0.5):
        fila = []
        for nombre, paso in (("Euler", euler), ("semiimplícito", semiimplicito), ("RK4", rk4)):
            h = simular(paso, dt)
            fila.append("%s %+.1f %%" % (nombre, 100 * (h[-1] / E0 - 1)))
        print("dt = %.2f s: energía final respecto de la inicial: %s" % (dt, "; ".join(fila)))

    print("Dinámica inversa del brazo de 2 eslabones (masas de 1 kg, eslabones de 1 m)")
    q, qd, qdd = np.array([0.0, 0.0]), np.zeros(2), np.zeros(2)
    print("  quieto y horizontal: tau =", lagrange_tau(q, qd, qdd).round(2), "N m")
    rng = np.random.default_rng(42)
    peor = 0.0
    for _ in range(1000):
        q, qd, qdd = rng.uniform(-3, 3, 2), rng.uniform(-2, 2, 2), rng.uniform(-4, 4, 2)
        peor = max(peor, np.abs(lagrange_tau(q, qd, qdd) - newton_euler_tau(q, qd, qdd)).max())
    print("  1000 estados al azar: la mayor diferencia entre Lagrange y Newton-Euler es %.1e N m" % peor)

    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    fig, ax = plt.subplots(figsize=(7, 4))
    t = np.arange(0, 10 + 1e-9, 0.01)
    for nombre, paso in (("Euler", euler), ("semiimplícito", semiimplicito), ("RK4", rk4)):
        ax.plot(t, simular(paso, 0.01), label=nombre)
    ax.set_xlabel("tiempo (s)")
    ax.set_ylabel("energía (J)")
    ax.legend()
    fig.savefig("pendulo.png", dpi=100, bbox_inches="tight")
    print("Listo: pendulo.png")
```

2. Con el entorno activado, ejecútalo:

```
python pendulo.py
```

3. Abre `pendulo.png`. Después cambia `TH0 = np.pi / 2` por `TH0 = np.radians(150)` y vuelve a ejecutar.

**Qué observar:** el periodo para ángulos chicos sale 2,006 s. Soltado a 90° (energía de 9,81 J), con Δt = 0,01 s, la energía final respecto de la inicial es **+70,2 % para Euler, −0,6 % para el semiimplícito y −0,0 % para RK4**; con Δt = 0,1 s, +473,5 %, −2,2 % y −0,1 %; con 0,2 s, +860,4 %, +3,3 % y −2,0 %. En `pendulo.png` la energía de Euler sube como una escalera, la del semiimplícito oscila alrededor del valor inicial y la de RK4 es una recta. En la dinámica inversa, el brazo de 1 kg y 1 m quieto y horizontal pide `[29.43 9.81]` N·m, y en 1.000 estados al azar la mayor diferencia entre Lagrange y Newton-Euler es del orden de 10⁻¹⁴ N·m. Con 0,5 s los tres fallan: Euler termina en −23,0 % tras un máximo enorme, el semiimplícito en −80,9 % y RK4 en −87,5 %: simulaciones que no explotan pero son falsas. Con `TH0 = np.radians(150)` (18,31 J) y Δt = 0,01 s, Euler termina con +22,3 % (el péndulo da vueltas completas), el semiimplícito con +1,1 % y RK4 con 0,0 %.

## Simuladores físicos: contacto, fricción y la brecha con la realidad

Todo lo anterior supone un robot libre en el aire, sin choques. El robot real **toca cosas**: pisa, agarra, empuja una silla. Un **simulador físico** (*physics engine*) resuelve la dinámica del robot y además los **contactos**: detecta qué cuerpos se tocan y calcula las fuerzas para que no se atraviesen. Hay dos maneras de hacerlo:

- **Penalización** (*penalty*): cuando dos cuerpos se penetran, se pone un resorte con amortiguador que los empuja a separarse. Es simple, pero exige resortes muy duros (y entonces un paso muy chico: el problema rígido de antes) o deja ver cuerpos hundidos.
- **Restricciones** (*constraint-based*): se plantea el contacto como una condición («la distancia no puede ser negativa; la fuerza no puede tirar») y se resuelve junto con la dinámica, con un problema de optimización o de complementariedad en cada paso. Es lo que hacen Bullet, ODE (*Open Dynamics Engine*), DART (*Dynamic Animation and Robotics Toolkit*) o MuJoCo, cada uno con su variante.

La **fricción** es lo difícil. El modelo de Coulomb dice que la fuerza de fricción no supera $\mu$ veces la fuerza normal, y que en cuanto se supera el cuerpo desliza: una función con un **quiebre** (adhiere o desliza) que a los integradores les cuesta. Los simuladores la aproximan (pirámides de fricción, suavizado) y su elección cambia el comportamiento: una aspiradora que gira en el sitio sobre alfombra o sobre madera necesita fricciones muy distintas.

Entre los motores usados en robótica están **MuJoCo** (Todorov, Erez y Tassa, 2012; hoy de código abierto), **PyBullet** (basado en Bullet), **Gazebo**, que integra varios motores, **Drake** y **Isaac Sim**. Todos se usan para probar controladores sin romper hardware y para entrenar políticas de aprendizaje por refuerzo, con millones de pasos que serían imposibles en un robot real.

La **brecha entre la simulación y la realidad** (*sim-to-real gap*) es lo que separa lo simulado de lo medido: fricciones mal conocidas, holguras de los engranajes, motores con límite de corriente y dinámica eléctrica propia, latencias de comunicación, ruido de los sensores, cables que tiran. Una política que funciona perfecta en la simulación puede fallar en el robot por una diferencia de unos puntos de fricción. Dos estrategias de la práctica moderna son **identificar** los parámetros reales midiendo (masas, fricciones) y **aleatorizar** el dominio durante el entrenamiento (cambiar masas y fricciones en cada episodio, para que lo aprendido sea robusto); este último tema está en [Aprendizaje por refuerzo](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html).

> **En la práctica.** **Dónde vive esto hoy.** Cada controlador de un brazo comercial calcula la dinámica inversa de su propio modelo en cada ciclo de control, con algoritmos de Newton-Euler y bibliotecas de código abierto como **Pinocchio** o la dinámica de **Drake**. Los simuladores de las plataformas de entrenamiento (MuJoCo, Isaac Sim) corren miles de robots en paralelo en una tarjeta gráfica para aprender a caminar o agarrar. En ROS 2 (*Robot Operating System*), el simulador Gazebo recibe la descripción del robot (masas, inercias, fricciones) en un archivo URDF (*Unified Robot Description Format*, formato unificado de descripción de robots: un texto con sus eslabones, articulaciones y masas) o SDF (*Simulation Description Format*, formato de descripción para simulación, que además describe el mundo) y aplica la dinámica directa a cada paso; el [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html) muestra cómo se conecta. Y los **gemelos digitales** (*digital twins*, réplicas virtuales de una máquina o planta que se mantienen al día con sus datos) de una planta industrial son, al fondo, esta misma ecuación escrita para cientos de piezas.

## La idea clave

La **dinámica** relaciona los pares de los motores con el movimiento. Para un robot articulado toma siempre la forma $M(q)\ddot q + C(q,\dot q)\dot q + g(q) = \tau$: inercia que depende de la postura, fuerzas que aparecen al girar y gravedad. Se obtiene con **Euler-Lagrange** (energía cinética menos potencial, derivada según la receta) o con **Newton-Euler recursivo** (dos barridas, $O(n)$), y las dos dan los mismos pares. De ella salen la **dinámica directa** (de pares a movimiento: se integra para simular) y la **inversa** (de movimiento a pares: se evalúa para controlar). Simular exige **integrar**: Euler explícito gana energía siempre, el semiimplícito la conserva en promedio y Runge-Kutta 4 es mucho más exacto por paso, y todos fallan si el paso es demasiado grande para la dinámica más rápida. Un simulador agrega contacto y fricción, y la brecha con la realidad nunca desaparece. Para controlar fuerzas hay que modelar la dinámica, y para simularla hay que integrar con cuidado.

## Pruébate

### Pruébate

- **¿Cuánto vale el periodo de un péndulo de 0,5 m para ángulos chicos?**
  Respuesta: $T = 2\pi\sqrt{0{,}5/9{,}81} = 1{,}418$ s (más corto que los 2,006 s del péndulo de 1 m: el periodo crece con la raíz del largo y no depende de la masa).
- **¿Por qué la ecuación $m l^2\ddot\theta + m g l\sin\theta = \tau$ no cambia si el péndulo es de 1 kg o de 5 kg, cuando se mira el movimiento libre?**
  Respuesta: Porque en el movimiento libre ($\tau = 0$) la masa aparece en los dos términos y se cancela: $\ddot\theta = -(g/l)\sin\theta$. Con motor sí importa: el par necesario para sostenerlo crece con $m$.
- **Con dos masas de 1 kg y eslabones de 1 m, ¿qué par debe hacer el hombro para sostener el brazo quieto y horizontal?**
  Respuesta: $\tau_1 = (m_1 + m_2)\,g\,l_1 + m_2\,g\,l_2 = 3 \cdot 9{,}81 = 29{,}43$ N·m. El codo solo sostiene la segunda masa: 9,81 N·m.
- **¿Por qué Euler explícito «inventa» energía en un oscilador y el semiimplícito no?**
  Respuesta: Cada paso del explícito multiplica la amplitud por $\sqrt{1 + \omega_0^2\Delta t^2} > 1$. El semiimplícito usa la velocidad nueva para la posición, lo que hace que el paso conserve el área en el plano de fase (es simpléctico): la energía oscila en vez de crecer.
- **Una simulación de un brazo da resultados distintos al reducir el paso de 0,01 a 0,001 s. ¿Qué indica?**
  Respuesta: Que con 0,01 s el integrador no resolvía bien la dinámica (error de integración o un sistema rígido). Si los resultados no cambian al seguir reduciendo el paso, ya se resolvió; si cambian, la simulación todavía depende del paso.
- **¿Para qué se usa la dinámica inversa en un controlador?**
  Respuesta: Para calcular de antemano el par que cancela la inercia, la gravedad y el acople entre articulaciones (control por par calculado), de modo que el lazo de control solo corrige el error que queda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El integrador semiimplícito no conserva la energía exacta, sino una «energía sombra» ligeramente distinta. ¿Qué es esa energía sombra y por qué explica que el error oscile en vez de crecer?
   Pista: busca «shadow Hamiltonian backward error analysis».
2. ¿Qué es la matriz de inercia de un cuerpo rígido y cómo se calcula el momento de inercia de una barra, un disco o una esfera?
3. ¿Qué es el algoritmo del cuerpo articulado (*articulated body algorithm*) de Featherstone y por qué calcula la dinámica directa en tiempo lineal?
   Pista: busca «Featherstone articulated body algorithm».
4. ¿Qué es un método implícito de integración (como Euler implícito) y por qué estabiliza los sistemas rígidos?
5. ¿Cómo modelan los simuladores el contacto con complementariedad lineal (LCP, *linear complementarity problem*) y por qué la fricción de Coulomb lo hace difícil?
6. ¿Cómo se identifican los parámetros de un robot real (masas, fricciones, inercias) a partir de datos medidos, y qué movimientos hay que hacerle ejecutar para que la identificación sea buena?
   Pista: busca «robot dynamics parameter identification excitation trajectories».

## Para saber más

### Para saber más

- [Lynch y Park, Modern Robotics, cap. 8 «Dynamics of Open Chains»](http://hades.mech.northwestern.edu/index.php/Modern_Robotics) · Lagrange y Newton-Euler con la notación de cuerpos rígidos, en inglés
- [Siciliano, Sciavicco, Villani y Oriolo, Robotics: Modelling, Planning and Control](https://link.springer.com/book/10.1007/978-1-84628-642-1) · la dinámica de manipuladores paso a paso, en inglés
- [Featherstone, Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-0-387-74315-8) · los algoritmos de Newton-Euler y del cuerpo articulado, en inglés
- [Documentación de MuJoCo](https://mujoco.readthedocs.io/) · un simulador de contacto usado en robótica y aprendizaje, con explicaciones de sus modelos, en inglés
- [Documentación de PyBullet](https://pybullet.org/) · otro simulador físico de uso libre, en inglés
- [MuJoCo, sitio oficial](https://mujoco.org/) · el motor de Todorov, Erez y Tassa (2012) y su historia, en inglés
