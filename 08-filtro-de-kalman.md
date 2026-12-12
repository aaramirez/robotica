---
titulo: "Estimación bayesiana y el filtro de Kalman"
curso: "Robótica"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/robotica/08-filtro-de-kalman.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estimación bayesiana y el filtro de Kalman

*El controlador del capítulo anterior daba por hecho que la aspiradora sabe dónde está. No lo sabe: sus ruedas patinan, su odometría acumula error y su lidar tiene ruido. Este capítulo le quita esa suposición. Parte de la idea de que la posición es una creencia (una distribución de probabilidad sobre las poses posibles), deduce el filtro de Bayes con sus dos pasos, predecir con el movimiento y corregir con la medición, lo aplica a un pasillo con un histograma, deduce con números el filtro de Kalman y su ganancia, lo extiende a robots no lineales (EKF y UKF) y termina localizando la aspiradora en la casa con odometría y cuatro balizas de posición conocida.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/08-filtro-de-kalman.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: hasta ahora la aspiradora tiene cuerpo, sensores y un controlador. Este capítulo le agrega **un filtro que estima su posición**: en vez de un número que la odometría acumula y envenena, una creencia que se achica cada vez que mide algo conocido del mundo. Parte de lo que ya sabes de la odometría ([capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html)) y de los modelos de los sensores ([capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html)). El filtro de partículas, que representa la creencia con muestras, es el [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html), y el mapa se construye en el [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html).

## La creencia: una distribución sobre las poses posibles

> **Imagínalo así.** Despiertas en una casa oscura que no reconoces. No sabes dónde estás, pero no estás en blanco: tocas una pared, hay una puerta a tu derecha, el piso cruje. Con cada pista, unas habitaciones se vuelven más probables y otras se descartan. Si caminas tres pasos «hacia adelante» sin ver, tu certeza se difumina un poco: caminaste a ciegas. **Saber dónde estás es, en realidad, tener una creencia: una forma de repartir tu confianza entre todos los lugares posibles.**

Una aspiradora que se cree en un lugar exacto está equivocada casi con seguridad. Lo honesto es una **creencia** (*belief*): una distribución de probabilidad sobre las poses $x = (x, y, \theta)$ posibles, dado todo lo que ha medido ($z_{1:t}$) y todo lo que ha mandado ($u_{1:t}$):

$$
\mathrm{bel}(x_t) = p(x_t \mid z_{1:t},\, u_{1:t})
$$

Esta es la idea que separa la robótica de los programas que mueven un punto: **la posición es un objeto probabilístico, no un dato**. La creencia puede tener formas distintas, y de la forma depende el algoritmo:

- un **histograma** (*histogram*): una probabilidad por cada celda de una rejilla. Representa cualquier forma, incluso varios picos, a costa de memoria (este capítulo, en un pasillo);
- una **gaussiana** (*Gaussian*): solo una media y una **covarianza** (*covariance*: la matriz que dice cuánto se dispersa cada variable y cómo varían juntas). Barata y precisa, pero con una sola hipótesis (el filtro de Kalman);
- un conjunto de **partículas** (*particles*): muchas poses de muestra cuya densidad dice dónde es probable estar (el [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html)).

*Diagrama: **Una creencia, tres representaciones.** El histograma guarda los dos picos, frente a las puertas 1 y 2; las partículas los guardan por su densidad; la gaussiana solo sabe una media y una desviación, y promedia los dos picos en un punto entre las puertas, donde no hay nada.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-1))

Hay una suposición que hace manejable el problema: la **suposición de Markov** (*Markov assumption*). Dada la pose actual, el pasado no agrega información sobre el futuro: la posición de hoy resume todo lo que importa de ayer. Es falsa en detalle (un motor que se calienta tiene memoria), pero es lo bastante cierta para que funcione, y de ella sale un algoritmo recursivo: la creencia de ahora se calcula con la de hace un instante y solo la última orden y la última medición.

## El filtro de Bayes: predecir con el movimiento, corregir con la medición

El **filtro de Bayes** (*Bayes filter*) tiene dos pasos que se repiten en cada ciclo de 0,05 s.

**Predecir** (*predict*). La aspiradora avanzó según la odometría $u_t$. Si estaba en $x_{t-1}$, el movimiento la deja en una distribución $p(x_t \mid x_{t-1}, u_t)$ (el **modelo de movimiento**, *motion model*: el mismo uniciclo del capítulo 3, pero con ruido). Como no sabe en cuál $x_{t-1}$ estaba, mezcla todas las posibilidades ponderadas por su creencia:

$$
\begin{aligned}\overline{\mathrm{bel}}(x_t) = \int\; & p(x_t \mid x_{t-1}, u_t)\\ & \cdot\,\mathrm{bel}(x_{t-1})\,dx_{t-1}\end{aligned}
$$

**Corregir** (*correct* o *update*). El sensor entregó $z_t$. El **modelo del sensor** (*measurement model*) $p(z_t \mid x_t)$ dice qué tan probable es esa lectura si la aspiradora estuviera en $x_t$ (es el modelo de haz del [capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html)). Se multiplica y se normaliza:

$$
\mathrm{bel}(x_t) = \eta\; p(z_t \mid x_t)\;\overline{\mathrm{bel}}(x_t)
$$

con $\eta$ la constante que hace que la creencia sume 1. **Predecir agranda la incertidumbre** (se mezcla y se difumina) y **medir la achica** (se descarta lo incompatible con la lectura): ese vaivén es el ciclo de todo filtro bayesiano.

*Diagrama: **El ciclo del filtro de Bayes.** La creencia anterior se predice con el control (lo que la odometría dice que avanzó), lo cual la ensancha; luego se corrige con la medición (lo que el sensor vio), lo cual la angosta. La creencia nueva es la entrada del ciclo siguiente.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-2))

**De dónde salen las dos fórmulas.** Parte de la definición, $\mathrm{bel}(x_t) = p(x_t \mid z_{1:t}, u_{1:t})$, y aplica la regla de Bayes sobre la última medición $z_t$:

$$
\begin{aligned}p(x_t \mid z_{1:t}, u_{1:t}) = \eta\; & p(z_t \mid x_t, z_{1:t-1}, u_{1:t})\\ & \cdot\, p(x_t \mid z_{1:t-1}, u_{1:t})\end{aligned}
$$

Por la suposición de Markov, dada la pose actual la lectura no depende del pasado:

$$
p(z_t \mid x_t, z_{1:t-1}, u_{1:t}) = p(z_t \mid x_t)
$$

El segundo factor es la predicción, y se despeja con el teorema de la probabilidad total, sumando (integrando) sobre la pose anterior:

$$
\begin{aligned}p(x_t \mid z_{1:t-1}, u_{1:t}) = \int\; & p(x_t \mid x_{t-1}, z_{1:t-1}, u_{1:t})\\ & \cdot\, p(x_{t-1} \mid z_{1:t-1}, u_{1:t})\,dx_{t-1}\end{aligned}
$$

De nuevo por Markov,

$$
p(x_t \mid x_{t-1}, \dots) = p(x_t \mid x_{t-1}, u_t)
$$

y la última orden $u_t$ no puede haber influido en dónde estaba en $t-1$, así que $p(x_{t-1} \mid z_{1:t-1}, u_{1:t}) = \mathrm{bel}(x_{t-1})$. Eso son las dos ecuaciones de arriba. **Todo lo que viene en el capítulo (histograma, Kalman, EKF, partículas) es una forma de calcular esas dos integrales** cuando no se pueden hacer a mano.

## El filtro de histograma en un pasillo de una dimensión

Para ver el filtro con las manos, un mundo de una dimensión: un **pasillo** de 10 m dividido en **100 celdas de 10 cm**, con tres puertas centradas en 1,5, 4,0 y 7,5 m, de 0,8 m de ancho cada una (24 celdas de puerta y 76 de pared). La aspiradora tiene un solo sensor, que dice «puerta» o «pared» y acierta el 90 % de las veces, y un avance con ruido. No sabe dónde empezó: la creencia es **uniforme**, 1 % por celda. Cada paso es:

- **Medir.** Para cada celda se multiplica su probabilidad por $0{,}9$ si el mapa coincide con lo que dijo el sensor y por $0{,}1$ si no, y se normaliza.
- **Avanzar.** La creencia se desplaza lo que dice la odometría y se ensancha con un núcleo gaussiano, porque el avance no es exacto. Lo que sale del pasillo se descarta.

Con los números del ejemplo, y el sensor diciendo «puerta»: una celda de puerta pasa a $0{,}9 \times 0{,}01 = 0{,}009$ y una de pared a $0{,}1 \times 0{,}01 = 0{,}001$. La suma es $24 \times 0{,}009 + 76 \times 0{,}001 = 0{,}292$. Normalizando, cada celda de puerta vale $0{,}0308$ y cada una de pared $0{,}0034$: la probabilidad de estar frente a *alguna* puerta sube de 24 % a **74 %**, pero sigue repartida entre las tres. Tras avanzar 2,5 m (de la puerta 1 a la 2) y ver otra puerta, la puerta 2 concentra el **68 %** (la puerta 1 ya no es posible: habría que haber partido 2,5 m antes del inicio del pasillo). Tras avanzar 3,5 m y ver una tercera, la puerta 3 tiene el **96 %**. Tres lecturas de un sensor que se equivoca una de cada diez veces bastan para saber dónde estás, porque **las hipótesis incompatibles se van descartando**.

*Diagrama: **El histograma en cuatro instantes.** Arriba la creencia uniforme; abajo, tras ver una puerta, avanzar 2,5 m y ver otra, y avanzar 3,5 m y ver otra. La barra naranja es la celda más probable. Las bandas azules son las puertas.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-3))

> **Laboratorio interactivo: Pasillo de una dimensión: mueve al robot, mide puertas y mira la creencia concentrarse**
>
> El robot empieza en la puerta 1 sin saber dónde está. Con «Avanzar» y «Medir» ejecutas los dos pasos del filtro uno por uno y ves la creencia ensancharse al predecir y angostarse al corregir; «Recorrer solo» alterna los dos hasta llegar al final. Prueba: (1) mide tres veces seguidas sin avanzar y mira que la creencia se concentra en las puertas pero no distingue cuál; (2) baja el acierto del sensor a 0,6 y mira cuánto cuesta decidir; (3) sube el error del avance al 30 % y avanza tres veces sin medir: la creencia se esparce; (4) empieza «Contra la pared del fondo» y mira cómo se rompe la simetría con las distancias entre puertas (2,5 y 3,5 m). La semilla es fija (42).
>
> Se usa en la página: https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-lab-1

El histograma es el filtro más simple y no supone nada sobre la forma de la creencia, pero **su costo crece con la dimensión**. El pasillo tiene 100 celdas. Para localizar la aspiradora en la casa hay que repartir las poses $(x, y, \theta)$: 80 × 60 celdas de 10 cm y, con 5° de resolución en $\theta$, 72 ángulos: **345.600 celdas**, que hay que actualizar y convolucionar en cada ciclo. Con una resolución más fina se vuelve inmanejable. Por eso existen los dos filtros que siguen: uno que usa una gaussiana (dos números por dimensión) y otro que usa muestras.

## El filtro de Kalman: gaussianas que se mueven y se multiplican

**El filtro de Kalman** (*Kalman filter*; Rudolf Kalman, 1960) es el filtro de Bayes cuando la creencia es una gaussiana, el movimiento es lineal y los ruidos son gaussianos. Con esas tres condiciones las dos integrales tienen solución exacta y la creencia sigue siendo gaussiana tras cada paso: basta guardar una media $\mu$ y una covarianza $\Sigma$.

Primero en una dimensión, con una posición $x$ en metros. La creencia es $\mathcal N(\mu, \sigma^2)$.

**Predecir.** Si la aspiradora avanza $u$ y el avance tiene ruido gaussiano de varianza $\sigma_u^2$, la nueva posición es la suma de dos variables gaussianas independientes: las medias se suman y las varianzas también.

$$
\bar\mu = \mu + u,\qquad \bar\sigma^2 = \sigma^2 + \sigma_u^2
$$

La incertidumbre **crece** en cada predicción.

**Corregir.** El sensor entrega $z$ con varianza $\sigma_z^2$. La **verosimilitud** (*likelihood*: qué tan probable es la lectura para cada posición posible) es una gaussiana en $x$ centrada en $z$, y la regla de Bayes multiplica las dos gaussianas:

$$
\mathcal N(x;\bar\mu,\bar\sigma^2)\cdot\mathcal N(x;z,\sigma_z^2) \;\propto\; \exp\!\Big(-\tfrac{(x-\bar\mu)^2}{2\bar\sigma^2}-\tfrac{(x-z)^2}{2\sigma_z^2}\Big)
$$

El exponente es un polinomio de segundo grado en $x$, así que el producto es otra gaussiana. Al completar el cuadrado, el coeficiente de $x^2$ da la precisión (inversa de la varianza) y el de $x$ da la media:

$$
\frac1{\sigma^2} = \frac1{\bar\sigma^2} + \frac1{\sigma_z^2},\qquad \mu = \sigma^2\Big(\frac{\bar\mu}{\bar\sigma^2} + \frac{z}{\sigma_z^2}\Big)
$$

Con la **ganancia de Kalman**

$$
K = \frac{\bar\sigma^2}{\bar\sigma^2 + \sigma_z^2}
$$

queda en la forma que se usa:

$$
\mu = \bar\mu + K\,(z - \bar\mu),\qquad \sigma^2 = (1 - K)\,\bar\sigma^2
$$

**La precisión se suma**: la creencia corregida siempre es más angosta que la predicción y que la medición. Un ejemplo con números: la aspiradora cree estar en $\bar\mu = 100$ m con $\bar\sigma = 4$ m (varianza 16) y un sensor dice $z = 103{,}5$ m con $\sigma_z = 1{,}5$ m (varianza 2,25). $K = 16/18{,}25 = 0{,}877$,

$$
\mu = 100 + 0{,}877 \times 3{,}5 = 103{,}07\ \text{m}
$$

y $\sigma^2 = 0{,}123 \times 16 = 1{,}97$, o sea $\sigma = 1{,}40$ m: más angosta que 4,00 y que 1,50.

*Diagrama: **Kalman en una dimensión.** A la izquierda, la fusión: la predicción (gris, σ = 4), la medición (azul, σ = 1,5) y la creencia corregida (naranja, σ = 1,40), más cerca de la medición porque es más confiable. A la derecha, la desviación de la creencia en 30 pasos: crece en cada predicción y baja en cada corrección (puntos azules), un diente de sierra que se estabiliza.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-4))

Con varias dimensiones (la pose $(x, y, \theta)$, o la posición con la velocidad) la media es un vector y la covarianza una matriz, y las mismas ideas toman esta forma. El modelo es lineal con ruido gaussiano, $x_t = A x_{t-1} + B u_t + \varepsilon_t$ con $\varepsilon_t \sim \mathcal N(0, R)$ y $z_t = C x_t + \delta_t$ con $\delta_t \sim \mathcal N(0, Q)$. El filtro de Kalman es:

$$
\begin{aligned}
&\text{Predecir:} && \bar\mu = A\mu + B u, && \bar\Sigma = A \Sigma A^\top + R\\
&\text{Corregir:} && K = \bar\Sigma C^\top (C \bar\Sigma C^\top + Q)^{-1}, && \mu_{\text{nuevo}} = \bar\mu + K(z - C\bar\mu),\quad \Sigma_{\text{nuevo}} = (I - KC)\bar\Sigma
\end{aligned}
$$

La diferencia $\nu = z - C\bar\mu$ se llama **innovación** (*innovation*): cuánto se sorprende el filtro con la lectura. La predicción de la covarianza sale de que, para una transformación lineal, $\mathrm{Cov}(Ax) = A\,\mathrm{Cov}(x)\,A^\top$, y los ruidos independientes suman sus covarianzas. La corrección es la versión matricial de lo que se hizo en una dimensión. El filtro de Kalman sirve también para seguir objetos en una imagen: el [capítulo 10 de Visión por computador](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html) lo usa con un modelo de velocidad constante, y aquí está su deducción.

## La ganancia de Kalman: cuánto creerle al sensor

La ganancia es lo que pesa, en cada ciclo, la medición contra la predicción. De la fórmula $\mu = (1 - K)\,\bar\mu + K\,z$ se lee que $\mu$ es un promedio ponderado entre lo que el filtro esperaba y lo que el sensor dijo. **$K$ es un número entre 0 y 1 que decide a quién creer**:

| $\sigma_z$ (m) | $K = 16/(16 + \sigma_z^2)$ | Qué hace el filtro |
|---|---|---|
| 0,5 | 0,985 | casi ignora su predicción y copia al sensor |
| 1,5 | 0,877 | confía mucho en el sensor |
| 4,0 | 0,500 | pesa los dos por igual |
| 10,0 | 0,138 | casi ignora al sensor: confía en su movimiento |

Con un sensor perfecto ($\sigma_z \to 0$) la ganancia es 1; con un sensor inútil ($\sigma_z \to \infty$) es 0. Y la ganancia **no es constante**: depende de cuánta incertidumbre acumuló la predicción. Después de mucho avance a ciegas, $\bar\sigma^2$ es grande y $K$ sube; justo después de una medición, $\bar\sigma^2$ es chica y $K$ baja.

Esa fórmula no es una receta: es la que **minimiza la varianza del error**. Con $K$ cualquiera, la covarianza posterior es $P(K) = (I - KC)\bar\Sigma(I - KC)^\top + K Q K^\top$. Se deriva la traza (la suma de las varianzas) respecto de $K$ y se iguala a cero:

$$
-2\,\bar\Sigma C^\top + 2K\,(C\bar\Sigma C^\top + Q) = 0
$$

de donde sale

$$
K = \bar\Sigma C^\top (C\bar\Sigma C^\top + Q)^{-1}
$$

Ninguna otra ganancia deja la estimación más precisa.

Un aviso práctico: $R$ y $Q$ son datos del problema que **hay que acertar**. Si $Q$ es mucho menor que el ruido real del sensor, el filtro se cree más preciso de lo que es y casi no corrige con las siguientes lecturas: queda **sobreconfiado** y se aleja de la realidad con una elipse diminuta. En el laboratorio de más abajo lo verás con el sesgo del giro, que el filtro no modela.

## El filtro de Kalman extendido (EKF) y el *unscented* (UKF)

La aspiradora no es lineal. Su movimiento incluye senos y cosenos del rumbo, $x' = x + v\Delta t\cos\theta$, y la medición de una **baliza** (*beacon* o *landmark*: un punto de posición conocida que el robot puede medir), distancia y rumbo, incluye raíces y arcotangentes. Una gaussiana que atraviesa una función no lineal deja de ser gaussiana: el abanico de poses posibles tras avanzar 2 m con 12° de incertidumbre de rumbo es un **arco en forma de plátano**, no un óvalo.

*Diagrama: **El plátano de la odometría.** Con 12° de desviación en el rumbo, las 400 posiciones posibles tras avanzar 2 m forman un arco. El óvalo naranja es la gaussiana que lo aproxima: es lo que el filtro extendido calcula cuando el rumbo es poco incierto.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-5))

El **filtro de Kalman extendido** (*extended Kalman filter*, EKF) aplica la solución lineal a una **linealización** local: reemplaza la función no lineal por su recta tangente (en varias dimensiones, el **jacobiano**, la matriz de derivadas parciales, que ya apareció en el [capítulo 4](https://aaramirez.github.io/robotica/04-cinematica-inversa.html)) calculada en la media actual. Con un movimiento $x_t = g(x_{t-1}, u_t)$ y una medición $z_t = h(x_t)$:

$$
\begin{aligned}
&\text{Predecir:} && \bar\mu = g(\mu, u),\quad \bar\Sigma = G\,\Sigma\,G^\top + V M V^\top, && G = \tfrac{\partial g}{\partial x},\ V = \tfrac{\partial g}{\partial u}\\
&\text{Corregir:} && K = \bar\Sigma H^\top (H \bar\Sigma H^\top + Q)^{-1}, && \mu = \bar\mu + K\,(z - h(\bar\mu)),\quad \Sigma = (I - KH)\bar\Sigma, \quad H = \tfrac{\partial h}{\partial x}
\end{aligned}
$$

Los jacobianos $G$ y $H$ juegan el papel de $A$ y $C$; $M$ es la covarianza del ruido del control (aquí, de $v$ y de $\omega$) y $V M V^\top$ lo traslada al espacio de la pose. Para la aspiradora, con estado $(x, y, \theta)$ y el control $u = (v, \omega)$ de la odometría, el avance con el rumbo a medio paso es

$$
g = \begin{pmatrix} x + v\Delta t\cos(\theta + \omega\Delta t/2)\\ y + v\Delta t\sin(\theta + \omega\Delta t/2)\\ \theta + \omega\Delta t \end{pmatrix},\quad G = \begin{pmatrix} 1 & 0 & -v\Delta t\sin\theta_m\\ 0 & 1 & v\Delta t\cos\theta_m\\ 0 & 0 & 1 \end{pmatrix}
$$

con $\theta_m = \theta + \omega\Delta t/2$. La medición de una baliza en $(b_x, b_y)$ es la distancia y el rumbo relativo, con $d_x = b_x - x$, $d_y = b_y - y$ y $q = d_x^2 + d_y^2$:

$$
h = \begin{pmatrix}\sqrt q\\ \operatorname{atan2}(d_y, d_x) - \theta\end{pmatrix},\qquad H = \begin{pmatrix} -d_x/\sqrt q & -d_y/\sqrt q & 0\\ d_y/q & -d_x/q & -1 \end{pmatrix}
$$

Un detalle que rompe filtros en la práctica: **los ángulos se restan módulo 2π**. La innovación del rumbo debe normalizarse a $(-\pi, \pi]$ antes de multiplicarla por $K$; si no, una lectura de 179° contra una predicción de −179° da una innovación de 358° en vez de 2°.

*Diagrama: **El ciclo del EKF con sus jacobianos.** Arriba, predecir: mover la media con el modelo, calcular $G$ y $V$ en esa media y ensanchar la covarianza. Abajo, corregir: calcular $H$ en la predicción, la ganancia y la corrección. Las flechas siguen el orden 1 a 6, y la creencia nueva vuelve al paso 1.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-7))

El EKF funciona bien cuando la no linealidad es suave comparada con la incertidumbre (como un rumbo conocido a unos grados) y falla cuando la linealización se hace lejos de la verdad. La alternativa es el filtro de Kalman **unscented** (*unscented Kalman filter*, UKF; Julier y Uhlmann, 1997): en vez de derivar, escoge con regla fija $2n+1$ puntos (los **puntos sigma**, *sigma points*; 7 para la pose de tres componentes) a lo largo de los ejes de la covarianza, los pasa por la función no lineal tal cual y recompone la media y la covarianza con pesos. No necesita jacobianos (no hay derivadas que escribir ni que equivocar) y captura mejor las no linealidades fuertes, con un costo parecido.

En ROS 2, el paquete `robot_localization` trae un `ekf_node` y un `ukf_node` que fusionan odometría de las ruedas, IMU (*inertial measurement unit*, unidad de medición inercial: giróscopo y acelerómetro) y otras fuentes con exactamente estas ecuaciones. Los pilotos automáticos de drones de código abierto, como PX4 y ArduPilot (dos programas de piloto automático para drones, aviones y vehículos), estiman la orientación, la velocidad y la posición con un EKF (sus versiones se llaman EKF2 y EKF3).

## Localizar la aspiradora con odometría y balizas conocidas

Ahora todo junto. La casa del curso tiene **cuatro balizas** en las esquinas, de posición conocida: B1 $(0{,}1;\ 5{,}9)$, B2 $(4{,}9;\ 0{,}1)$, B3 $(7{,}9;\ 5{,}9)$ y B4 $(7{,}9;\ 0{,}1)$. Cada una se identifica a sí misma (el filtro sabe cuál es cuál), y la aspiradora mide a cada baliza que ve su distancia, con $\sigma_r = 0{,}05$ m, y su rumbo relativo, con $\sigma_\varphi = 2^\circ$. «Ve» significa que no hay una pared ni un mueble de por medio: la baliza B3 de la cocina no se ve desde el dormitorio.

El recorrido es un lazo de 21,9 m por la sala, el dormitorio y la cocina, que la aspiradora sigue con la persecución pura del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html). Su odometría tiene ruido ($\sigma_v = 0{,}02$ m/s, $\sigma_\omega = 0{,}05$ rad/s) **y un sesgo** de 0,01 rad/s en el giro (0,57°/s: una rueda un poco más grande que la otra). Cada segundo el filtro corrige con las balizas visibles. Los resultados de la práctica, en 107 s de recorrido, con el **error RMS** (*root mean square*, raíz del promedio de los errores al cuadrado: un solo número para el error típico):

|  | Error RMS | Error máximo | Error al final |
|---|---|---|---|
| Odometría sola | 1,45 m | 3,53 m | 3,53 m |
| EKF con balizas cada 1 s | 0,15 m | 0,42 m | 0,01 m |

*Diagrama: **El EKF en la casa.** Línea azul: el camino real. Gris punteado: la estimación con solo la odometría, que termina a 3,5 m del punto de partida real. Naranja: el EKF con las balizas, que nunca se aleja más de 42 cm y termina a 1 cm. Los triángulos son las balizas B1 a B4.* ([ver el diagrama](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-diagrama-6))

La odometría sola es un lazo abierto sobre la pose: un sesgo de apenas 0,57°/s la desvía varios metros. Las balizas cierran el lazo. Nota que el EKF **no sabe nada del sesgo**: lo trata como más ruido, y las medidas lo corrigen antes de que crezca. Sin medidas (el control «Medir cada» en «nunca» del laboratorio) el filtro termina con una incertidumbre de 0,46 m declarada contra un error real de 3,5 m: es **inconsistente**, creyó saber más de lo que sabía. Como medida de consistencia se dibuja la **elipse de incertidumbre**: los puntos donde la gaussiana vale lo mismo, un óvalo cuya forma sale de los **valores propios** (*eigenvalues*: cuánto se estira la gaussiana a lo largo de cada uno de sus ejes principales) de la covarianza $2\times 2$ de la posición. La del 95 % tiene semiejes $\sqrt{5{,}991\,\lambda_i}$, con $5{,}991$ el cuantil del 95 % de una chi cuadrada de dos grados de libertad.

> **Laboratorio interactivo: Kalman en vivo: cambia el ruido del movimiento y del sensor y mira la elipse crecer y encogerse**
>
> La aspiradora recorre el lazo. Mira tres cosas a la vez: el camino real (azul), la odometría sola (gris) y la estimación del filtro (naranja) con su elipse de incertidumbre del 95 %. Pruebas guiadas: (1) pon «Medir las balizas cada» en «nunca» y mira la odometría derivar mientras la elipse crece pero se queda corta; (2) con medidas cada 1 s, sube el ruido del avance y del giro: la elipse engorda entre una medida y otra; (3) sube el ruido de la distancia a 30 cm: las medidas dejan de corregir tanto (la ganancia baja); (4) pon el sesgo del giro en 0,03 rad/s y mide cada 5 s para ver el filtro sufrir. Pulsa «Iniciar» para ver el recorrido; la semilla es fija (42).
>
> Se usa en la página: https://aaramirez.github.io/robotica/08-filtro-de-kalman.html#08-lab-2

### Práctica (en la terminal): Filtro de histograma, Kalman en una dimensión y EKF con balizas en la casa

Necesitas la carpeta `robotica` con el entorno activado y los scripts `casa.py` ([capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html)) y `pid.py` ([capítulo 7](https://aaramirez.github.io/robotica/07-control.html)). Solo usa NumPy y Matplotlib.

1. Guarda este script como `kalman.py`:

```
"""kalman.py: del filtro de Bayes en un pasillo al filtro de Kalman extendido en la casa del curso.

Uso:
    python kalman.py            las tres partes, e imprime las cifras del capítulo 8
    python kalman.py --png      además guarda kalman.png (la ruta, la odometría sola y el filtro)
Necesita casa.py y pid.py (capítulos 1 y 7) en la misma carpeta.
"""
import math
import sys

import numpy as np

from casa import CASA, ROBOT, lidar, mover, segmentos
from pid import persecucion_pura

DT = 1 / ROBOT["hz_control"]

# ---------------------------------------------------------------- 1. filtro de histograma en el pasillo
PUERTAS = (1.5, 4.0, 7.5)   # centros, en metros; cada puerta mide 0,8 m de ancho
CELDAS = 100                # pasillo de 10 m en celdas de 10 cm

def mapa_pasillo():
    centros = (np.arange(CELDAS) + 0.5) * 0.1
    return np.array([any(abs(c - p) <= 0.4 for p in PUERTAS) for c in centros])

def medir_histograma(creencia, ve_puerta, acierto=0.9):
    """Corrección de Bayes: multiplica por la verosimilitud y normaliza."""
    es_puerta = mapa_pasillo()
    verosimilitud = np.where(es_puerta == ve_puerta, acierto, 1 - acierto)
    post = creencia * verosimilitud
    return post / post.sum()

def mover_histograma(creencia, celdas, sigma_celdas):
    """Predicción: desplaza la creencia y la ensancha con un núcleo gaussiano. Lo que sale del pasillo se descarta."""
    k = np.arange(-15, 16)
    nucleo = np.exp(-0.5 * (k / sigma_celdas) ** 2)
    nucleo /= nucleo.sum()
    out = np.zeros(CELDAS)
    for j in range(CELDAS):
        for kk, p in zip(k, nucleo):
            d = j + celdas + kk
            if 0 <= d < CELDAS:
                out[d] += creencia[j] * p
    return out / out.sum()

def parte_pasillo():
    es_puerta = mapa_pasillo()
    print(f"Pasillo: {CELDAS} celdas, {int(es_puerta.sum())} de puerta y {int((~es_puerta).sum())} de pared")
    b = np.full(CELDAS, 1 / CELDAS)
    b = medir_histograma(b, True)
    print(f"1. Ve una puerta: P(frente a una puerta) = {b[es_puerta].sum():.3f}; "
          f"celda de puerta {b[es_puerta][0]:.4f}, celda de pared {b[~es_puerta][0]:.4f}")
    for paso, (metros, nombre) in enumerate(((2.5, "puerta 2"), (3.5, "puerta 3")), start=2):
        b = mover_histograma(b, round(metros * 10), 2.0)
        b = medir_histograma(b, True)
        reales = [(1.5, 4.0, 7.5)[j] for j in range(3)]
        cerca = [b[(np.abs((np.arange(CELDAS) + 0.5) * 0.1 - c) <= 0.4)].sum() for c in reales]
        mejor = int(b.argmax())
        print(f"{paso}. Avanza {metros} m y ve otra puerta: celda más probable {mejor} (x = {(mejor + 0.5) * 0.1:.2f} m, "
              f"{b[mejor]:.3f}); masa en la puerta 1 / 2 / 3 = {cerca[0]:.3f} / {cerca[1]:.3f} / {cerca[2]:.3f}")
    return b

# ---------------------------------------------------------------- 2. Kalman en una dimensión
def kalman_1d():
    mu, var = 100.0, 4.0 ** 2           # creencia: 100 m con σ = 4 m
    z, var_z = 103.5, 1.5 ** 2          # medición ruidosa
    k = var / (var + var_z)
    mu2, var2 = mu + k * (z - mu), (1 - k) * var
    print(f"Kalman 1D: K = {k:.3f}; nueva media {mu2:.2f} m, nueva σ = {math.sqrt(var2):.2f} m (antes 4,00 y 1,50)")

# ---------------------------------------------------------------- 3. EKF en la casa con las cuatro balizas
RUTA = [(0.5, 0.3), (1.2, 0.7), (4.3, 0.7), (4.3, 1.3), (5.9, 1.3), (5.9, 1.7), (4.6, 1.7), (4.6, 4.3),
        (6.4, 4.3), (6.4, 4.7), (4.6, 4.7), (4.0, 4.0), (1.0, 3.8), (0.5, 0.8), (0.5, 0.3)]
V_RUTA = 0.2

def angulo(a):
    return math.atan2(math.sin(a), math.cos(a))

def ve_baliza(pose, b, segs):
    """Hay línea de vista si el primer obstáculo está más lejos que la baliza (se usa el lidar sin ruido)."""
    ang = math.atan2(b[1] - pose[1], b[0] - pose[0])
    dx, dy = math.cos(ang), math.sin(ang)
    x1, y1, x2, y2 = (segs[:, k] for k in range(4))
    ex, ey = x2 - x1, y2 - y1
    den = dx * ey - dy * ex
    with np.errstate(divide="ignore", invalid="ignore"):
        t = ((x1 - pose[0]) * ey - (y1 - pose[1]) * ex) / den
        u = ((x1 - pose[0]) * dy - (y1 - pose[1]) * dx) / den
    ok = (np.abs(den) > 1e-12) & (t > 1e-9) & (u >= 0) & (u <= 1)
    primero = np.where(ok, t, np.inf).min()
    return primero > math.hypot(b[0] - pose[0], b[1] - pose[1]) - 0.05

def ekf(sv=0.02, sw=0.05, sesgo=0.01, sr=0.05, sf=math.radians(2), cada=1.0, semilla=42, anticipacion=0.4):
    """Recorre el lazo con odometría ruidosa y, cada 'cada' segundos, mide las balizas visibles."""
    rng = np.random.default_rng(semilla)
    segs = segmentos()
    verdad = (0.5, 0.3, math.pi / 2)
    est = np.array(verdad)
    odo = verdad
    S = np.eye(3) * 1e-4
    w_real, i, t = 0.0, 0, 0.0
    err_odo, err_ekf, sigma = [], [], []
    camino = {"verdad": [], "odo": [], "ekf": []}
    while t < 400:
        _, w, i, _ = persecucion_pura(verdad, RUTA, i, anticipacion)
        w_real += (w - w_real) * DT / 0.3
        verdad = mover(verdad, V_RUTA, w_real, DT)
        vm = V_RUTA + rng.normal(0, sv)                 # lo que miden los codificadores: verdad + ruido
        wm = w_real + sesgo + rng.normal(0, sw)
        odo = mover(odo, vm, wm, DT)
        # predicción
        th = est[2]
        thm = th + wm * DT / 2
        est = np.array([est[0] + vm * DT * math.cos(thm), est[1] + vm * DT * math.sin(thm), angulo(th + wm * DT)])
        G = np.array([[1, 0, -vm * DT * math.sin(thm)], [0, 1, vm * DT * math.cos(thm)], [0, 0, 1]])
        Vm = np.array([[DT * math.cos(thm), -vm * DT ** 2 / 2 * math.sin(thm)],
                       [DT * math.sin(thm), vm * DT ** 2 / 2 * math.cos(thm)], [0, DT]])
        S = G @ S @ G.T + Vm @ np.diag([sv ** 2, sw ** 2]) @ Vm.T
        # corrección
        if cada > 0 and round(t / DT) % round(cada / DT) == 0:
            for b in CASA["balizas"]:
                if not ve_baliza(verdad, b, segs):
                    continue
                z = np.array([math.hypot(b[0] - verdad[0], b[1] - verdad[1]) + rng.normal(0, sr),
                              angulo(math.atan2(b[1] - verdad[1], b[0] - verdad[0]) - verdad[2] + rng.normal(0, sf))])
                dx, dy = b[0] - est[0], b[1] - est[1]
                q = dx * dx + dy * dy
                r = math.sqrt(q)
                h = np.array([r, angulo(math.atan2(dy, dx) - est[2])])
                H = np.array([[-dx / r, -dy / r, 0], [dy / q, -dx / q, -1]])
                Sz = H @ S @ H.T + np.diag([sr ** 2, sf ** 2])
                K = S @ H.T @ np.linalg.inv(Sz)
                inn = z - h
                inn[1] = angulo(inn[1])
                est = est + K @ inn
                est[2] = angulo(est[2])
                S = (np.eye(3) - K @ H) @ S
        err_odo.append(math.hypot(odo[0] - verdad[0], odo[1] - verdad[1]))
        err_ekf.append(math.hypot(est[0] - verdad[0], est[1] - verdad[1]))
        sigma.append(math.sqrt(S[0, 0] + S[1, 1]))
        camino["verdad"].append(verdad[:2])
        camino["odo"].append(odo[:2])
        camino["ekf"].append(tuple(est[:2]))
        t += DT
        if i >= len(RUTA) - 2 and math.hypot(verdad[0] - RUTA[-1][0], verdad[1] - RUTA[-1][1]) < 0.1:
            break
    rms = lambda a: math.sqrt(float(np.mean(np.square(a))))
    return dict(t=t, rms_odo=rms(err_odo), rms_ekf=rms(err_ekf), fin_odo=err_odo[-1], fin_ekf=err_ekf[-1],
                max_odo=max(err_odo), max_ekf=max(err_ekf), sigma_fin=sigma[-1], camino=camino)

def parte_ekf(png=False):
    for cada, etiqueta in ((0, "solo odometría"), (1.0, "EKF con balizas cada 1 s")):
        r = ekf(cada=cada)
        print(f"{etiqueta:26s}: error RMS {r['rms_ekf']:.2f} m, máximo {r['max_ekf']:.2f} m, al final {r['fin_ekf']:.2f} m"
              f" (σ de posición del filtro al final: {r['sigma_fin']:.2f} m); lazo de {r['t']:.0f} s")
    if png:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        from casa import dibujar
        r = ekf(cada=1.0)
        fig, ax = plt.subplots(figsize=(8, 6))
        dibujar(ax)
        for nombre, color, estilo in (("verdad", "C0", "-"), ("odo", "gray", "--"), ("ekf", "C1", "-")):
            c = np.array(r["camino"][nombre])
            ax.plot(c[:, 0], c[:, 1], color=color, ls=estilo, lw=1.5, label=nombre)
        ax.scatter(*np.array(CASA["balizas"]).T, marker="^", color="k", zorder=5, label="balizas")
        ax.legend(loc="upper center", ncol=4, fontsize=8)
        fig.savefig("kalman.png", dpi=100, bbox_inches="tight")
        print("Listo: kalman.png")

if __name__ == "__main__":
    print("== 1. Filtro de histograma en el pasillo ==")
    parte_pasillo()
    print("== 2. Kalman en una dimensión ==")
    kalman_1d()
    print("== 3. EKF en la casa ==")
    parte_ekf("--png" in sys.argv)
```

2. Con el entorno activado, ejecútalo. Imprime las cifras del capítulo y guarda `kalman.png`:

```
python kalman.py --png
```

3. Cambia en la definición de `ekf()` el valor por omisión de `sesgo` a `0.02` o el de `sr` a `0.3`, o en `parte_ekf` el `1.0` por `3.0` (medir cada 3 s), y vuelve a ejecutar. Después abre `kalman.png`.

**Qué observar:** el pasillo imprime «74 % frente a una puerta» tras la primera lectura, 68 % en la puerta 2 tras la segunda y 96 % en la puerta 3 tras la tercera. El Kalman de una dimensión da $K = 0{,}877$, media 103,07 m y $\sigma$ = 1,40 m. En la casa, la odometría sola termina a 3,53 m de la verdad y el EKF a 0,01 m, con un error RMS de 1,45 m contra 0,15 m. Al bajar la frecuencia de medida o subir el ruido de las balizas, el error del EKF sube pero sigue lejos de la odometría sola. En `kalman.png` la línea naranja pegada a la azul y la gris que se aleja son la figura del capítulo.

> **Un caso real.** **Localizar un robot de bodega con reflectores.** Un operador logístico de la región mueve carros autónomos por una bodega con estanterías idénticas. En las columnas hay reflectores en posiciones medidas, y cada carro lleva un lidar que los reconoce y mide su distancia y su rumbo. Es la misma aspiradora con balizas: entre un reflector y otro, el carro avanza con la odometría de sus ruedas y su incertidumbre crece; cada vez que ve un reflector, un filtro de Kalman extendido la reduce a pocos centímetros. Cuando una estantería tapa los reflectores durante un buen tramo, la elipse se estira y el sistema reduce la velocidad hasta volver a ver uno.

## La idea clave

**Predecir agranda la incertidumbre y medir la achica: el ciclo de todo filtro bayesiano.** La posición del robot es una **creencia**, una distribución sobre las poses posibles. El filtro de Bayes la actualiza en dos pasos: **predecir** con el movimiento (una integral que mezcla y difumina) y **corregir** con la medición (una multiplicación por la verosimilitud, normalizada). El histograma lo calcula celda por celda y su costo crece con la dimensión; el filtro de Kalman lo resuelve en forma cerrada cuando todo es gaussiano y lineal, y su **ganancia** $K = \bar\Sigma C^\top(C\bar\Sigma C^\top + Q)^{-1}$ decide cuánto creerle al sensor frente a la predicción. El EKF y el UKF lo extienden a robots no lineales. Y si la creencia tiene varios picos que una gaussiana no puede representar, hace falta guardar muestras: el [filtro de partículas](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html).

## Pruébate

### Pruébate

- **¿Por qué la creencia de la aspiradora sobre su posición no puede ser un solo número?**
  Respuesta: Porque la odometría acumula error y el sensor tiene ruido: lo honesto es repartir la confianza entre las poses posibles, es decir una distribución de probabilidad, la creencia $p(x_t \mid z_{1:t}, u_{1:t})$.
- **En el pasillo, la aspiradora está en la creencia uniforme (1 % por celda) y el sensor dice «puerta» con un 90 % de acierto. ¿Qué probabilidad tiene cada celda de puerta y cada celda de pared después de la medida?**
  Respuesta: Una celda de puerta pasa a $0{,}9 \times 0{,}01 = 0{,}009$ y una de pared a $0{,}1 \times 0{,}01 = 0{,}001$. Con 24 y 76 celdas, la suma es 0,292: puerta $0{,}0308$ y pared $0{,}0034$. La probabilidad de estar frente a una puerta es 74 %.
- **Una creencia tiene $\sigma = 0{,}5$ m y la aspiradora avanza con un ruido de $\sigma_u = 0{,}3$ m. ¿Cuánto vale $\sigma$ tras predecir y qué le pasó a la incertidumbre?**
  Respuesta: $\bar\sigma^2 = 0{,}25 + 0{,}09 = 0{,}34$ y $\bar\sigma = 0{,}583$ m: creció, porque las varianzas de variables independientes se suman.
- **Con $\bar\sigma = 3$ m y $\sigma_z = 1$ m, ¿cuánto vale la ganancia de Kalman y cómo queda la nueva media si $\bar\mu = 10$ m y $z = 11$ m?**
  Respuesta: $K = 9/(9+1) = 0{,}9$ y $\mu = 10 + 0{,}9 \times 1 = 10{,}9$ m, con $\sigma^2 = 0{,}1 \times 9 = 0{,}9$, o sea $\sigma = 0{,}95$ m.
- **¿Qué pasa con la ganancia si el sensor se vuelve muy ruidoso, $\sigma_z \to \infty$? ¿Y si es perfecto?**
  Respuesta: Si es muy ruidoso $K \to 0$ y el filtro ignora la medida y confía en su predicción. Si es perfecto, $K \to 1$ y el filtro copia la lectura.
- **¿Por qué hace falta el EKF para localizar con una baliza y no basta el filtro de Kalman lineal?**
  Respuesta: Porque la distancia y el rumbo a una baliza son funciones no lineales de la pose (raíz cuadrada y arcotangente) y el movimiento tiene senos y cosenos del rumbo. El EKF las linealiza con jacobianos en la media actual.
- **Un histograma de $(x, y, \theta)$ con celdas de 10 cm y 5° para la casa de 8 × 6 m, ¿cuántas celdas tiene?**
  Respuesta: $80 \times 60 \times 72 = 345.600$ celdas; con 1° serían 1.728.000. El costo crece con la dimensión y por eso se usan gaussianas o partículas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Mahalanobis y cómo se usa en la «compuerta de validación» (*validation gate*) para decidir si una medición es compatible con la predicción de un filtro?
2. ¿Qué es un filtro de Kalman de raíz cuadrada (con factorización de Cholesky o UD) y por qué mantiene la covarianza simétrica y definida positiva cuando el computador redondea?
   Pista: busca «square-root Kalman filter Cholesky UD factorization».
3. ¿Qué es el suavizador de Rauch-Tung-Striebel y en qué se diferencia de un filtro: qué información usa y cuándo se puede aplicar?
4. ¿Qué es la observabilidad de un sistema y por qué, con solo la odometría y una baliza de la que se mide únicamente la distancia, la orientación del robot puede quedar sin estimar?
5. ¿Qué es el filtro de información (*information filter*), la forma de Kalman con la inversa de la covarianza, y por qué se usa en SLAM con muchos robots?
6. ¿Qué relación hay entre el filtro de Kalman y la estimación por mínimos cuadrados, y por qué el filtro es un mínimos cuadrados recursivo?

## Para saber más

### Para saber más

- [Thrun, Burgard y Fox, Probabilistic Robotics (2005)](http://robots.stanford.edu/probabilistic-robotics/) · el libro de referencia de la localización con filtros (los capítulos 2, 3 y 7), en inglés
- [Filtro de Kalman, Wikipedia](https://es.wikipedia.org/wiki/Filtro_de_Kalman) · el filtro de Kalman (1960) y sus variantes, en español
- [kalmanfilter.net](https://www.kalmanfilter.net/) · un curso en línea con el filtro paso a paso y ejemplos numéricos, en inglés
- [Labbe, Kalman and Bayesian Filters in Python](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · un libro interactivo y gratis con el EKF y el UKF, en inglés
- [Documentación del paquete robot_localization de ROS 2](https://docs.ros.org/en/humble/p/robot_localization/) · el EKF y el UKF para fusionar odometría e IMU, en inglés
- [Seguimiento de objetos, en Visión por computador](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html) · el mismo filtro para seguir objetos en una imagen
- [Temario de Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html) · la regla de Bayes y las distribuciones gaussianas
