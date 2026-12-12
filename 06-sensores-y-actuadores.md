---
titulo: "Sensores y actuadores"
curso: "Robótica"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sensores y actuadores

*Hasta aquí el robot sabía su posición porque se la dábamos, y obedecía sin esfuerzo. En la realidad, todo lo que sabe llega por sensores que se equivocan un poco, y todo lo que hace pasa por motores que tienen sus propias leyes. Este capítulo recorre qué mide cada sensor de la aspiradora (los codificadores de las ruedas, el giróscopo y el acelerómetro, el lidar), cómo se **modela** su error con ruido, sesgo, deriva y valores atípicos, y lo hace con detalle para el lidar con el modelo de haz de cuatro mezclas. Sigue con los motores de corriente continua, los servomotores y los motores paso a paso, y termina fusionando dos sensores imperfectos con el filtro complementario, la primera forma de estimar bien con datos malos que prepara los filtros de Kalman y de partículas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo le da a la aspiradora sus **sentidos y sus músculos**: lo que antes eran el punto y la orden «avanza 0,2 m/s» ahora son un lidar que mide con 2 cm de ruido, un codificador que cuenta 360 pulsos por vuelta y un motor que tarda en responder. Es el puente entre la geometría de la primera parte y el control del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html): el control corrige con lo que el sensor dice, y la estimación de los capítulos [8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html), [9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html) y [10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html) reconstruye el estado a partir de él. El lidar de aquí es el mismo que usarán el filtro de partículas y el mapa de ocupación.

## Sensores propioceptivos: codificadores, IMU y giróscopos

> **Imagínalo así.** Con los ojos cerrados puedes tocarte la nariz: sabes dónde está tu mano porque tus articulaciones te lo dicen, no porque la veas. Eso es **propiocepción**. Tu oído interno, además, te dice si estás inclinado o si giras. Un robot tiene lo mismo: sensores que miden **su propio estado** (cuánto giró una rueda, a qué ritmo gira el cuerpo, hacia dónde cae la gravedad) sin mirar el mundo. Los **exteroceptivos**, que miran el mundo, son los de la sección siguiente.

Los sensores **propioceptivos** (*proprioceptive sensors*) miden el estado interno del robot y se llaman así por la propiocepción de los animales. Tres de ellos tiene la aspiradora:

**Codificador de rueda** (*wheel encoder*). Un disco con ranuras que gira con la rueda y un sensor óptico que cuenta las ranuras que pasan. La aspiradora usa **360 pulsos por vuelta**; con una rueda de 3,5 cm de radio, cada pulso es $2\pi \cdot 0{,}035 / 360 = 0{,}000611$ m de avance, 0,61 mm. A $v_{max}$ = 0,30 m/s la rueda gira a 8,57 rad/s (82 vueltas por minuto) y entrega unos **491 pulsos por segundo**, es decir, unos 24 o 25 pulsos en cada ciclo de control de 0,05 s. Dos canales desfasados un cuarto de periodo (**cuadratura**, *quadrature*) permiten saber el **sentido** del giro y, contando los cuatro flancos, subir la resolución cuatro veces. De los codificadores sale la odometría del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html), con su error acumulado.

**Giróscopo** (*gyroscope*). Mide la **velocidad angular** $\omega$ (en °/s o rad/s) del cuerpo. Los de los teléfonos y las aspiradoras son **MEMS** (*microelectromechanical systems*, sistemas microelectromecánicos): una masa diminuta que vibra y que, al girar el chip, se desvía por la fuerza de Coriolis. Para obtener el **ángulo** hay que integrar: $\theta_k = \theta_{k-1} + \omega_k\,\Delta t$. Su defecto es el **sesgo** (*bias*): una pequeña lectura distinta de cero aun estando quieto. Con un sesgo de ejemplo de 0,5 °/s, la integral acumula 30° en un minuto, sin que el robot se haya movido.

**Acelerómetro** (*accelerometer*). Mide la **fuerza específica**: la aceleración del cuerpo menos la gravedad. Con el robot quieto, solo siente la gravedad, y por eso sirve de **inclinómetro**: el ángulo de inclinación sale de en qué ejes cae el vector $g$, por ejemplo $\theta = \operatorname{atan2}(a_x, a_z)$. No deriva (no integra nada), pero es ruidoso y no distingue una aceleración del robot de la gravedad: si la aspiradora choca o vibra, el ángulo que calcula salta.

Una **IMU** (*inertial measurement unit*, unidad de medición inercial) agrupa un giróscopo y un acelerómetro en tres ejes, a veces con un magnetómetro (la brújula que corrige el rumbo); la del curso entrega datos a 100 Hz. Observa que el giróscopo y el acelerómetro **se complementan**: uno es preciso a corto plazo pero deriva, el otro es ruidoso pero no deriva. La última sección usa esa idea.

## Sensores exteroceptivos: sonar, infrarrojo, lidar y cámaras

Los sensores **exteroceptivos** (*exteroceptive sensors*) miden el mundo. Los más comunes para medir distancias, de menor a mayor calidad:

- **Parachoques** (*bumper*): un interruptor que se cierra al chocar. Es el sensor de último recurso, y el que usa la aspiradora reactiva del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html). Solo informa cuando el choque ya ocurrió.
- **Sonar** (*sonar*, ultrasonido): emite un pulso sonoro y mide cuánto tarda el eco. Con la velocidad del sonido (unos 343 m/s a 20 °C), $d = c\,t/2$: un eco a 2 m tarda 11,7 ms, y a 6 m, 35 ms. Los módulos baratos alcanzan unos 4 m. Su problema es el **cono** ancho (el pulso se abre unos 15° o más, y no se sabe en qué dirección del cono está el obstáculo) y que las superficies lisas inclinadas rebotan el sonido lejos del sensor (reflexión especular) y no devuelven eco.
- **Infrarrojo** (*infrared*, IR): una luz emitida y un sensor que mide dónde cae su reflejo (por **triangulación**). Los módulos típicos van de 10 a 80 cm (el rango del Sharp GP2Y0A21YK0F, uno de los más usados; otros modelos miden más cerca o más lejos). Dependen del color y del brillo de la superficie, y del sol.
- **Lidar** (*light detection and ranging*): un láser con un espejo que gira, o un emisor que gira entero, y mide la distancia en cada dirección. Hay tres técnicas: **tiempo de vuelo** (*time of flight*: cuánto tarda el pulso en volver), **desfase** de una onda modulada y **triangulación** (la de los lidares 2D baratos). Con el lidar 2D de la aspiradora se obtiene un **barrido** (*scan*) de **360 rayos**, uno por grado, **5 barridos por segundo**, con alcance de **0,12 a 6,0 m** y un ruido de **σ = 2 cm**. Falla con el vidrio, que el láser atraviesa, y con los espejos, que lo desvían.
- **Cámara** (*camera*): la más rica y la más cara de interpretar. Es el tema de [Visión por computador](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html); en este curso se trata como un sensor más. Los sensores de profundidad y las cámaras estéreo entregan una distancia por píxel.

*Diagrama: **Quién mide qué en la aspiradora.** A la izquierda, los propioceptivos (codificadores de rueda, giróscopo, acelerómetro y corriente del motor), que miden el estado del propio robot. A la derecha, los exteroceptivos (parachoques, sonar, infrarrojo, lidar y cámara), que miden el entorno. Cada tarjeta dice qué mide y su defecto principal.* ([ver el diagrama](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-diagrama-1))

Ningún sensor sirve para todo. Un buen diseño combina varios: la aspiradora del curso usa los codificadores y el giróscopo para saber cómo se mueve, el lidar para saber dónde están las paredes, y el parachoques de respaldo. Cuánto se le cree a cada uno es el tema del resto del capítulo.

## El modelo de un sensor: ruido, sesgo, deriva y valores atípicos

Un sensor no entrega la verdad: entrega un número relacionado con ella. Un **modelo de sensor** (*sensor model*) es la receta de cómo se relacionan, escrita como una ecuación o una distribución:

$$
z = h(x) + b + n
$$

donde $x$ es el estado del mundo, $h(x)$ lo que mediría un sensor perfecto, $b$ el **sesgo** y $n$ el **ruido**. Los errores típicos se separan por su comportamiento en el tiempo:

- **Ruido** (*noise*): fluctuación aleatoria de cada lectura, sin memoria. Se modela casi siempre como gaussiano de media 0 y desviación $\sigma$. Con el lidar, $\sigma$ = 2 cm significa que el 68 % de las lecturas cae a menos de 2 cm del valor real, el 95 % a menos de 4 cm y el 99 % a menos de 5 cm (en el laboratorio, sin fallas, el 99,7 % de los puntos cae a menos de 5 cm). El ruido se reduce **promediando** lecturas.
- **Sesgo** (*bias*): un error constante, siempre del mismo signo (el 0,5 °/s del giróscopo, una rueda con un radio efectivo 2 % menor que el nominal). **No se promedia a cero**: se **calibra** (se mide con el robot quieto y se resta) o se estima en línea.
- **Deriva** (*drift*): el sesgo no es constante sino que **cambia lentamente** (con la temperatura, con el tiempo), como un paseo aleatorio. Obliga a recalibrar o a corregir con otro sensor.
- **Factor de escala** (*scale factor*): la lectura es una fracción incorrecta de la real ($z = (1 + s)\,y$).
- **Cuantización** (*quantization*): el sensor entrega números discretos; el codificador de la aspiradora no distingue menos de 0,61 mm.
- **Valores atípicos** (*outliers*): lecturas que no tienen nada que ver con el valor real: un reflejo, una interferencia, un vidrio. No siguen la campana: un modelo que solo tiene ruido gaussiano les da una probabilidad casi cero y se «rompe».

Estos errores se **identifican** con experimentos: quieto durante unos minutos se obtienen el sesgo y el ruido (el **análisis de varianza de Allan** (*Allan variance*) separa los distintos tipos de ruido de un giróscopo). Y se **modelan** para usarlos en los filtros, que necesitan saber cuánto confiar en cada lectura.

## El modelo de haz del lidar: impacto, ruido, objeto inesperado y lectura máxima

El ruido gaussiano de $\sigma$ = 2 cm describe el caso feliz. Un rayo real puede acabar de cuatro maneras, y el **modelo de haz** (*beam model*, de Thrun, Burgard y Fox, 2005) las mezcla en una sola distribución de probabilidad. Para un rayo cuya distancia **esperada** (la que mediría un lidar perfecto en la posición supuesta del robot, calculada con el mapa) es $z^*$:

1. **Impacto** (*hit*): el rayo da en lo que debía, con ruido. Una campana centrada en $z^*$, truncada a $[0, z_{max}]$: $p_{hit}(z) = \mathcal{N}(z;\, z^*, \sigma^2)$, con $\sigma$ = 2 cm.
2. **Objeto inesperado** (*short*): algo que no estaba en el mapa (una persona, una silla movida, el gato) cortó el rayo antes. Solo puede dar lecturas **menores** que $z^*$, y es más probable cerca: una exponencial $p_{short}(z) = \eta\,\lambda\,e^{-\lambda z}$ para $0 \le z < z^*$, con $\eta = 1/(1 - e^{-\lambda z^*})$ para que sume 1.
3. **Falla** (*max*): el rayo no regresó (vidrio, superficie negra, un espejo) y el sensor entrega su lectura máxima, 6,0 m. Es una **masa de probabilidad** en $z_{max}$, no una densidad.
4. **Lectura aleatoria** (*random*): cualquier cosa, sin razón: una interferencia de otro lidar, un reflejo. Una distribución uniforme: $p_{rand}(z) = 1/z_{max}$ en $[0, z_{max})$.

La probabilidad de una lectura es la **mezcla ponderada** (los pesos suman 1):

$$
p(z \mid z^*) = z_{hit}\,p_{hit}(z) + z_{short}\,p_{short}(z) + z_{max}\,p_{max}(z) + z_{rand}\,p_{rand}(z)
$$

*Diagrama: **Las cuatro piezas del modelo de haz** para un rayo con $z^*$ = 3 m: impacto (campana angosta), objeto inesperado (exponencial por debajo de $z^*$), falla (masa en 6 m) y lectura aleatoria (plana). Abajo, la mezcla con los pesos de ejemplo (0,90, 0,04, 0,03 y 0,03). La altura del pico de impacto y las demás no están a la misma escala vertical.* ([ver el diagrama](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-diagrama-2))

Con pesos de ejemplo $z_{hit}$ = 0,90, $z_{short}$ = 0,04, $z_{max}$ = 0,03 y $z_{rand}$ = 0,03, para un rayo con $z^*$ = 2,00 m, las densidades salen así (la práctica las imprime): una lectura de **2,00 m**, **17,96** por metro; de **2,04 m**, 2,44; de **2,10 m**, 0,0051 (cinco desviaciones: ya solo cuenta el fondo del azar); de **1,00 m**, 0,022 (un objeto inesperado; unas 800 veces menos probable que el impacto exacto); y de **6,00 m**, una masa de 0,03. Mira la **ventaja de la mezcla**: una lectura rara como 2,10 m valdría solo 0,00007 con la campana sola (cinco desviaciones) y aquí vale 0,005, unas 70 veces más: una lectura mala **no destruye** la hipótesis de que el robot está donde se cree.

Para un barrido completo se supone que los rayos son independientes y se multiplican, o, mejor, se suman los **logaritmos** para no perder precisión:

$$
\log p(\text{barrido} \mid x) = \sum_i \log p(z_i \mid z_i^*(x))
$$

Es lo que hará el filtro de partículas del [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html): cada partícula (una pose supuesta) simula qué leería el lidar desde ahí y se compara con el barrido real. Por eso se usan **36 de los 360 rayos**: la mezcla se evalúa para cada partícula y cada rayo. El modelo de haz tiene un defecto conocido: es muy sensible a la pose (un pequeño movimiento cambia mucho $z^*$ junto a una esquina) y trata los rayos vecinos como independientes. El **modelo de campo de verosimilitud** (*likelihood field model*) del mismo libro es una alternativa más suave que mira la distancia del punto de impacto al obstáculo más cercano.

> **Laboratorio interactivo: El lidar de la aspiradora: cambia el ruido y la tasa de lecturas falsas y mira la nube de puntos sobre la casa**
>
> Cada punto es la lectura de un rayo del lidar de la aspiradora (naranja), dibujado donde el sensor «cree» que está el obstáculo; la lectura máxima, 6 m, no se dibuja. Arrastra la aspiradora por la casa (arrastrando desde el círculo) y mira cómo cambia lo que ve. Debajo, el modelo de haz del rayo de frente con los pesos que corresponden a la tasa de falsas lecturas: la raya vertical marca la lectura actual. Los números usan la semilla 42 y el mismo azar mientras muevas deslizadores, así que los efectos se deben solo a lo que cambias. Desde la base, con σ = 2 cm y 10 % de lecturas falsas, hay 328 puntos dibujados, 32 lecturas máximas (20 son rayos que, por las puertas, no encuentran nada a menos de 6 m aunque no haya fallas) y 37 rayos con una falla inyectada: el 92,7 % de los puntos cae a menos de 5 cm del muro o mueble real. Con las fallas en 0 %, sube a 99,7 %; con σ = 5 cm y 10 % de fallas, baja a 62,7 %, y con σ = 10 cm, a 36,1 %: la nube se «engorda» alrededor de las paredes. Con 30 % de fallas es 75,5 % y se ven puntos sueltos por todo el piso, y con 40 %, 69,9 %. Pasa a 36 rayos: son 32 puntos, uno cada 10°, y con ellos se puede seguir viendo la forma de la sala pero no sus detalles. Con «Iniciar» llegan 5 barridos por segundo, cada uno con ruido nuevo.
>
> Se usa en la página: https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-lab-1

## Motores de corriente continua, servomotores y motores paso a paso

Los **actuadores** (*actuators*) convierten energía en movimiento. Tres tipos de motor eléctrico cubren casi todo lo que se verá en este curso.

**Motor de corriente continua** (*DC motor*, CC). Es el de las ruedas de la aspiradora. Un voltaje $V$ hace circular una corriente $i$ por las bobinas del rotor, y la corriente produce un par proporcional: $\tau = K_t\,i$. A la vez, un rotor que gira genera en las mismas bobinas un voltaje contrario proporcional a su velocidad, la **fuerza contraelectromotriz** (*back EMF*): $e = K_e\,\omega$. Con $R$ la resistencia del bobinado, $J$ la inercia y $b$ el roce:

$$
V = R\,i + K_e\,\omega, \qquad \tau = K_t\,i, \qquad J\,\dot\omega = K_t\,i - b\,\omega - \tau_{carga}
$$

Se lee así: en reposo, la corriente es máxima ($V/R$) y el par de arranque, también ($K_t V / R$); a medida que gira, la fuerza contraelectromotriz **frena** la corriente, hasta que el par apenas basta para vencer el roce. En vacío, la velocidad se estabiliza en $\omega_0 \approx V/K_e$. Con $K_t = K_e$ (en el Sistema Internacional de Unidades, SI, *International System of Units*, son iguales) hay una curva par-velocidad recta que baja de $K_t V/R$ a 0 en $\omega_0$. Con números de ejemplo para un motorreductor de rueda, $K_t = K_e$ = 0,25 V·s/rad, $R$ = 3 Ω y 12 V: velocidad en vacío de 48 rad/s (458 rpm) y par de arranque de 1 N·m. Para que la aspiradora ruede a 0,30 m/s la rueda debe girar a 8,57 rad/s, así que en vacío basta con $V$ = 8,57 × 0,25 = 2,1 V, es decir, el 18 % de la batería.

Ese 18 % no se obtiene con un regulador sino con **PWM** (*pulse width modulation*, modulación por ancho de pulso): se conecta y desconecta el motor miles de veces por segundo y se varía la fracción de tiempo conectado (el **ciclo de trabajo**, *duty cycle*). El motor, con su inercia, solo «ve» el promedio: $V_{prom} = D \cdot V_{bat}$. Con la aspiradora la señal de control que sale del controlador no es una velocidad sino un número entre −1 y 1 que se vuelve un ciclo de trabajo.

*Diagrama: **El motor de corriente continua y los tres tipos de motor.** Arriba, el diagrama de bloques: el voltaje menos la fuerza contraelectromotriz $K_e\omega$ da la corriente por $1/R$, el par es $K_t i$, y el par menos el roce acelera la inercia $1/(Js + b)$ para dar la velocidad $\omega$, que realimenta. Abajo, las tres familias: motor de CC (sin sensor), servomotor (CC más sensor y lazo cerrado dentro de la caja) y motor paso a paso (un paso por pulso, sin realimentación).* ([ver el diagrama](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-diagrama-3))

**Servomotor** (*servo*). Un motor de CC (o de otro tipo) con un sensor de posición y su propio **lazo de control** dentro de la misma caja. No se le manda un voltaje sino una **posición**: en los de afición, un pulso de entre 1 y 2 ms que se repite cada 20 ms (50 Hz), y el eje se coloca en el ángulo correspondiente (típicamente 1,5 ms es el centro). Son la articulación típica de los brazos pequeños y de los robots educativos. Los **servos industriales** y los de los brazos modernos son lo mismo con electrónica mejor, normalmente con control de par y velocidad.

**Motor paso a paso** (*stepper motor*). Gira por **pasos** fijos: cada pulso eléctrico mueve el eje un ángulo constante, típicamente 1,8° (200 pasos por vuelta), o un dieciseisavo de eso con *microstepping*. Se coloca en un ángulo **sin sensor**, contando pulsos (lazo abierto), lo que lo hace barato y preciso, pero con un riesgo: si la carga es muy grande o acelera demasiado, **pierde pasos** y el controlador nunca se entera. Se usan en impresoras 3D y en mecanismos de baja carga.

|  | CC con codificador | Servomotor | Paso a paso |
|---|---|---|---|
| Qué se le manda | voltaje (PWM) | un ángulo | pulsos |
| Posición | la mide el codificador | la mide el servo | se cuenta, sin medir |
| Realimentación | afuera (el robot la cierra) | adentro | ninguna |
| Riesgo | derrapar sin saberlo | exigir más par del que da | perder pasos |
| Ejemplo | ruedas de la aspiradora | brazo pequeño | impresora 3D |

Los motores **sin escobillas** (*brushless*, BLDC) son la versión moderna del de CC: un controlador electrónico hace lo que hacían las escobillas, y dan más par por tamaño y durabilidad. Los usan los drones, los brazos colaborativos y muchas aspiradoras actuales.

## Fusión de sensores: el filtro complementario

> **Imagínalo así.** Caminas en la oscuridad con una linterna que alumbra a ratos y un amigo que te dice «has caminado tres pasos» después de cada paso. Tu amigo no se equivoca de un paso al siguiente, pero con las horas va perdiendo la cuenta; la linterna a veces se apaga, pero cuando enciende te muestra dónde estás de verdad. Si le haces caso a tu amigo para lo inmediato y a la linterna para corregir la cuenta de a poco, aciertas mejor que con cualquiera de los dos. Es el filtro complementario.

**Fusionar** sensores es combinar varias mediciones imperfectas en una estimación mejor que cualquiera. El caso clásico es estimar la **inclinación** del robot con una IMU, y su versión más simple es el **filtro complementario** (*complementary filter*). El giróscopo es preciso a corto plazo pero deriva (su error es de **baja frecuencia**); el acelerómetro es ruidoso pero no deriva (su error es de **alta frecuencia**). Los errores se **complementan**: en las frecuencias altas hay que creerle al giróscopo y en las bajas, al acelerómetro. El filtro, en cada ciclo de $\Delta t$:

$$
\hat\theta_k = \alpha\,\big(\hat\theta_{k-1} + \omega_k\,\Delta t\big) + (1 - \alpha)\,\theta_{acel,k}
$$

Con $\alpha$ cerca de 1 (por omisión 0,98): casi todo el peso va al giróscopo integrado desde la estimación anterior, y el acelerómetro **tira** de la estimación un 2 % cada ciclo, lo justo para cancelar la deriva sin pasarle su ruido. Visto en el dominio de la frecuencia, es un **pasa altos** (*high-pass*: deja pasar los cambios rápidos y frena los lentos) sobre el giróscopo integrado más un **pasa bajos** (*low-pass*: lo contrario) sobre el acelerómetro, con la misma frecuencia de cruce, de modo que sus pesos suman 1 en todas las frecuencias. La **constante de tiempo** es

$$
\tau = \frac{\alpha\,\Delta t}{1 - \alpha} = \frac{0{,}98 \cdot 0{,}01}{0{,}02} = 0{,}49\ \text{s}, \qquad f_c = \frac{1}{2\pi\tau} = 0{,}32\ \text{Hz}
$$

Para movimientos más lentos que ~3 s manda el acelerómetro, y para los más rápidos, el giróscopo. Una consecuencia útil: con un sesgo constante $b$ en el giróscopo, el error en régimen permanente es $\tau b$ = 0,49 s × 0,5 °/s = **0,24°**, en lugar de la deriva sin límite de 30° por minuto.

*Diagrama: **El filtro complementario.** El giróscopo integrado se multiplica por $\alpha$ (pasa altos) y el ángulo del acelerómetro por $1 - \alpha$ (pasa bajos); las dos partes se suman en la estimación, que se realimenta. Abajo, el cruce de las dos respuestas en frecuencia a 0,32 Hz para $\alpha$ = 0,98 y $\Delta t$ = 0,01 s.* ([ver el diagrama](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-diagrama-4))

Un cabeceo de ±10° a 0,2 Hz durante 60 s (las cifras del laboratorio; el simulador usa un sesgo de 0,5 °/s, ruido del giróscopo de 0,2 °/s y del acelerómetro de 3°): el giróscopo solo termina con 30,1° de error y un error cuadrático medio (RMS, *root mean square*) de 17,4°; el acelerómetro solo, 3,0° de RMS; el complementario con $\alpha$ = 0,98, **0,37°**: mejor que los dos. Con $\alpha$ = 0,90 sube a 0,69° (deja pasar más ruido) y con 0,998 a 2,33° (corrige demasiado despacio).

El filtro complementario no es óptimo, pero es barato (una multiplicación y una suma) y sorprendentemente bueno. Para 3 dimensiones existen filtros equivalentes sobre cuaterniones (**Mahony**, 2008, y **Madgwick**, 2010: informe técnico, con artículo revisado en 2011) que usan muchos controladores de vuelo sencillos de drones (los más completos usan un filtro de Kalman extendido, como se ve en el capítulo 8). La versión que **pondera según la confianza** de cada sensor y cambia el peso en cada paso es el **filtro de Kalman** del [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html).

> **Laboratorio interactivo: Filtro complementario: mezcla giróscopo y acelerómetro y mira cómo se compensan la deriva y el ruido**
>
> Un robot que cabecea ±10° a 0,2 Hz durante 60 s con una IMU a 100 Hz. Se dibujan el ángulo real (negro), el giróscopo integrado (naranja: se va para arriba), el acelerómetro (gris: ruidoso) y el filtro complementario (azul). Con los valores de partida ($\alpha$ = 0,98, sesgo de 0,5 °/s, ruido de 3°), el giróscopo solo termina con 30,1° de error (RMS 17,4°), el acelerómetro con 3,0° y el complementario con 0,4°. Baja $\alpha$ a 0,5: el filtro copia al acelerómetro y el error sube a 1,7°; súbela a 0,998: el filtro se vuelve lento, y el sesgo no se corrige a tiempo (2,3°). Sube el sesgo a 2 °/s: el giróscopo llega a 120° de error, pero el complementario se queda en 1,0° (el error permanente es $\tau b$). Sube el ruido del acelerómetro a 10°: el acelerómetro solo falla 9,9° y el complementario 1,0°. Con el sesgo en 0, el error baja a 0,28°. Activa los dos golpes (a los 20 y 40 s): el acelerómetro se sacude, pero con $\alpha$ = 0,98 el complementario apenas lo nota (0,38°); con $\alpha$ = 0,90 se deja arrastrar (0,76°). Con «Iniciar» la gráfica se dibuja diez veces más rápido que el tiempo real.
>
> Se usa en la página: https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html#06-lab-2

### Práctica (en la terminal): Mira el lidar de la aspiradora con ruido y fallas, calcula el modelo de haz y fusiona una IMU

Necesitas la carpeta `robotica` con el entorno activado y `casa.py` del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html) (`pip install numpy matplotlib`).

1. Guarda este script como `sensores.py`, en la misma carpeta que `casa.py`:

```
"""sensores.py: el lidar de la aspiradora con ruido y fallas, el modelo de haz y el filtro complementario.

Necesita casa.py (capítulo 1) en la misma carpeta.  Uso:  python sensores.py   imprime cifras y guarda sensores.png
"""
import numpy as np

from casa import CASA, ROBOT, lidar, segmentos

R_MAX, SIGMA = ROBOT["lidar"]["r_max"], ROBOT["lidar"]["sigma"]
# pesos de la mezcla del modelo de haz (de ejemplo): impacto, objeto inesperado, falla (lectura máxima), azar
Z_HIT, Z_SHORT, Z_MAX, Z_RAND = 0.90, 0.04, 0.03, 0.03
LAMBDA = 1.0                                       # 1/m: qué tan cerca suelen aparecer los objetos inesperados

def barrido_con_fallas(pose, rng, p_falla=0.10, sigma=SIGMA):
    """Lidar con ruido gaussiano y, con probabilidad p_falla por rayo, una lectura mala:
    objeto inesperado (más corta), lectura máxima o lectura al azar."""
    segs = segmentos()
    real = lidar(pose, segs)                       # sin ruido
    z = np.where(real >= R_MAX, R_MAX, real + rng.normal(0, sigma, real.shape))   # sin eco: lectura máxima, sin ruido
    mala = rng.random(real.shape) < p_falla
    tipo = rng.choice(3, size=real.shape, p=[0.4, 0.3, 0.3])
    z = np.where(mala & (tipo == 0), rng.uniform(0.12, 1.0, real.shape) * real, z)           # objeto inesperado
    z = np.where(mala & (tipo == 1), R_MAX, z)                                               # falla: lectura máxima
    z = np.where(mala & (tipo == 2), rng.uniform(0.12, R_MAX, real.shape), z)                # al azar
    return np.clip(z, 0.12, R_MAX), real, mala

def p_haz(z, z_esp, sigma=SIGMA):
    """Densidad del modelo de haz: mezcla de impacto, objeto inesperado, lectura máxima y azar."""
    hit = np.exp(-0.5 * ((z - z_esp) / sigma) ** 2) / (sigma * np.sqrt(2 * np.pi)) if 0 <= z <= R_MAX else 0.0
    corto = 0.0
    if 0 <= z < z_esp:
        eta = 1.0 / (1 - np.exp(-LAMBDA * z_esp))
        corto = eta * LAMBDA * np.exp(-LAMBDA * z)
    maximo = 1.0 if abs(z - R_MAX) < 1e-9 else 0.0      # masa puntual (se trata como densidad 1 sobre la lectura máxima)
    azar = 1.0 / R_MAX if 0 <= z < R_MAX else 0.0
    return Z_HIT * hit + Z_SHORT * corto + Z_MAX * maximo + Z_RAND * azar

def complementario(gyro, acc_ang, dt, alfa=0.98, th0=0.0):
    """theta_k = alfa (theta_{k-1} + w_k dt) + (1 - alfa) theta_acelerometro_k"""
    th = np.empty(len(gyro))
    prev = th0
    for k in range(len(gyro)):
        prev = alfa * (prev + gyro[k] * dt) + (1 - alfa) * acc_ang[k]
        th[k] = prev
    return th

if __name__ == "__main__":
    rng = np.random.default_rng(42)
    base = CASA["base"]
    z, real, mala = barrido_con_fallas(base, rng)
    print("Lidar desde la base, sin ruido (frente, izquierda, atrás, derecha): %.2f %.2f %.2f %.2f m"
          % (real[0], real[90], real[180], real[270]))
    print("Con ruido y fallas, ese barrido da: %.2f %.2f %.2f %.2f m" % (z[0], z[90], z[180], z[270]))
    print("Rayos con una falla: %d de 360; lecturas máximas: %d" % (mala.sum(), (z >= R_MAX).sum()))
    buenos = ~mala
    print("Error de los rayos buenos: media %+.3f m, desviación %.3f m" % ((z - real)[buenos].mean(), (z - real)[buenos].std()))

    print("Modelo de haz para z* = 2,00 m (densidad):")
    for zz in (2.00, 2.04, 2.10, 1.00, 6.00, 4.00):
        print("  z = %.2f m -> p = %.4g" % (zz, p_haz(zz, 2.0)))

    # IMU a 100 Hz: el robot cabecea +-10 grados a 0,2 Hz durante 60 s
    dt, T = 0.01, 60.0
    t = np.arange(0, T, dt)
    th = np.radians(10) * np.sin(2 * np.pi * 0.2 * t)
    w_real = np.gradient(th, dt)
    gyro = w_real + np.radians(0.5) + rng.normal(0, np.radians(0.2), t.shape)        # sesgo 0,5 °/s
    acc = th + rng.normal(0, np.radians(3), t.shape)                                  # inclinación por el acelerómetro
    solo_gyro = np.cumsum(gyro) * dt
    errs = {"giroscopio solo": solo_gyro - th, "acelerómetro solo": acc - th}
    for alfa in (0.90, 0.98, 0.998):
        errs["complementario %.3f" % alfa] = complementario(gyro, acc, dt, alfa) - th
    print("Cabeceo de 60 s a 100 Hz (error en grados: final y raíz del error cuadrático medio):")
    for nombre, e in errs.items():
        print("  %-22s final %+6.2f   RMS %5.2f" % (nombre, np.degrees(e[-1]), np.degrees(np.sqrt((e ** 2).mean()))))
    print("Constante de tiempo con alfa = 0,98: %.2f s" % (0.98 * dt / 0.02))

    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    from casa import dibujar
    fig, (a, b) = plt.subplots(1, 2, figsize=(12, 4.5))
    dibujar(a, base, z)
    a.set_title("Lidar con ruido y fallas")
    b.plot(t, np.degrees(th), "k", label="real")
    b.plot(t, np.degrees(solo_gyro), label="giroscopio solo")
    b.plot(t, np.degrees(complementario(gyro, acc, dt)), label="complementario 0,98")
    b.set_xlabel("tiempo (s)")
    b.set_ylabel("ángulo (°)")
    b.legend()
    fig.savefig("sensores.png", dpi=100, bbox_inches="tight")
    print("Listo: sensores.png")
```

2. Con el entorno activado, ejecútalo:

```
python sensores.py
```

3. Abre `sensores.png`. Cambia `p_falla=0.10` por `0.40` en `barrido_con_fallas`, y `np.radians(0.5)` (el sesgo del giróscopo) por `np.radians(2)`, y vuelve a ejecutar.

**Qué observar:** desde la base, el lidar sin ruido da `4.60 0.50 0.30 4.50` m (frente, izquierda, atrás, derecha: el sofá, la pared, la pared de atrás y la pared de x = 5). Con ruido y fallas, la semilla 42 da `4.61 0.51 5.90 4.49` m: la lectura de **atrás** es una falla (5,90 en lugar de 0,30), y el script cuenta 36 rayos fallados de 360 y 30 lecturas máximas (20 de ellas son rayos que, por las puertas, no encuentran nada a menos de 6 m). En los rayos buenos, el error tiene media 0,000 y desviación 0,019 m. El modelo de haz para $z^*$ = 2,00 m da 17,96 en 2,00 m, 2,435 en 2,04 m, 0,0051 en 2,10 m, 0,022 en 1,00 m, 0,03 de masa en 6 m y 0,005 en 4,00 m. En la IMU, el giróscopo solo termina con 30,1° de error y RMS 17,4°; el acelerómetro, 3,0° de RMS; el complementario, 0,90 → 0,70°, 0,98 → 0,37°, 0,998 → 2,29°. En `sensores.png`, la curva del complementario (naranja) sigue al real (negro) y la del giróscopo (azul) sube sin parar. Con el sesgo de 2 °/s, el giróscopo llega a 120° y el complementario con α = 0,98 queda cerca de 1°.

> **En la práctica.** **Dónde vive esto hoy.** Una aspiradora robot actual combina un lidar de bajo costo (o una cámara hacia el techo), codificadores en las ruedas, una IMU, sensores de caída (infrarrojos hacia el piso que evitan las escaleras) y un parachoques: justamente los sensores de este capítulo. En un teléfono, la IMU entrega la inclinación con un filtro complementario o de Kalman dentro del propio chip. En ROS 2 (*Robot Operating System*), cada sensor publica sus mensajes en un tema con un tipo estándar (`sensor_msgs/msg/LaserScan` para un barrido, `sensor_msgs/msg/Imu` para una IMU) y el [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html) muestra los de la aspiradora. Los fabricantes dan las especificaciones de ruido y sesgo en una hoja de datos, y calibrar significa medirlas de verdad en el robot.

## La electrónica y los buses (I2C, SPI) están en Sistemas embebidos e IoT

Cómo se conecta el giróscopo al microcontrolador, qué es un bus I²C (*Inter-Integrated Circuit*) o SPI (*Serial Peripheral Interface*), cómo se lee un convertidor analógico-digital y cómo se genera una señal PWM con un temporizador **no** se explica aquí: es la electrónica de [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html). Este capítulo trata a cada sensor como una caja que entrega números con ciertos errores, y a cada motor como una caja que recibe una orden y gira con cierto retraso; lo que está dentro de la caja es de ese otro curso.

## La idea clave

Un robot siente con **sensores propioceptivos** (codificadores, giróscopo y acelerómetro: su propio estado) y **exteroceptivos** (parachoques, sonar, infrarrojo, lidar y cámara: el mundo), y todos **mienten un poco**: ruido que se promedia, sesgo que se calibra, deriva que se corrige con otro sensor, valores atípicos que un buen modelo tolera. El **modelo de haz** del lidar lo hace para cada rayo con una mezcla de cuatro distribuciones (impacto, objeto inesperado, lectura máxima y azar): una lectura mala resta credibilidad pero no destruye la hipótesis. Un **motor de CC** obedece $V = Ri + K_e\omega$ y se maneja con PWM; el servo agrega un lazo de posición y el paso a paso cuenta pulsos. Y el **filtro complementario** fusiona un giróscopo que deriva con un acelerómetro ruidoso, con $\hat\theta_k = \alpha(\hat\theta_{k-1} + \omega_k\Delta t) + (1-\alpha)\theta_{acel,k}$, para estimar mejor que cada sensor por separado. Todo sensor miente un poco: se modela cómo miente para poder creerle.

## Pruébate

### Pruébate

- **La rueda de la aspiradora gira a 8,57 rad/s con un codificador de 360 pulsos por vuelta. ¿Cuántos pulsos llegan en un ciclo de 0,05 s?**
  Respuesta: $8{,}57/(2\pi) \cdot 360 \cdot 0{,}05 = 24{,}6$ pulsos (unos 491 por segundo). Por eso el control a 20 Hz puede resolver la velocidad en pasos de 0,61 mm por pulso.
- **Un giróscopo con sesgo de 0,5 °/s se integra durante 2 minutos con el robot quieto. ¿Qué ángulo «mide»?**
  Respuesta: $0{,}5 \cdot 120 = 60°$. Sin otro sensor que lo corrija, la deriva crece sin límite.
- **¿Qué tiempo tarda el eco de un sonar en volver de un obstáculo a 3 m, con 343 m/s?**
  Respuesta: $t = 2d/c = 6/343 = 17{,}5$ ms.
- **En el modelo de haz, ¿por qué el componente de objeto inesperado solo tiene probabilidad para lecturas menores que $z^*$?**
  Respuesta: Porque un objeto que no estaba en el mapa solo puede **interrumpir** el rayo antes de la pared esperada; nada hace que el rayo regrese desde más lejos que la pared.
- **¿Por qué mezclar con un componente uniforme y uno de lectura máxima, en lugar de usar solo la campana gaussiana?**
  Respuesta: Porque una lectura atípica tendría probabilidad casi cero con la campana sola y haría descartar una pose correcta. Los componentes anchos le dan un piso de probabilidad y el filtro tolera las fallas.
- **¿Qué constante de tiempo tiene un filtro complementario con $\alpha$ = 0,95 y $\Delta t$ = 0,01 s? ¿Y su frecuencia de cruce?**
  Respuesta: $\tau = 0{,}95 \cdot 0{,}01 / 0{,}05 = 0{,}19$ s y $f_c = 1/(2\pi\cdot 0{,}19) = 0{,}84$ Hz: confía antes en el acelerómetro que el de $\alpha$ = 0,98.
- **¿Qué sensor usarías para detectar el borde de una escalera, y por qué no el lidar de 360°?**
  Respuesta: Uno infrarrojo apuntado hacia abajo (la ausencia de reflejo cercano indica el vacío). El lidar 2D del curso mide en un plano horizontal y no ve el piso que falta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la varianza de Allan y cómo se usa para medir el ruido y la inestabilidad del sesgo de un giróscopo?
   Pista: busca «Allan variance gyroscope bias instability».
2. ¿Cómo mide la rotación un giróscopo de fibra óptica (efecto Sagnac) y por qué, siendo mucho más estable que un MEMS, solo se usa en aviones, barcos y submarinos?
   Pista: busca «fiber optic gyroscope Sagnac effect bias stability».
3. ¿Cómo funciona un lidar de estado sólido (sin espejo giratorio), por ejemplo con un arreglo de fases óptico (*optical phased array*) o un flash, y qué ventajas y límites tiene frente al lidar 2D de la aspiradora?
   Pista: busca «solid-state lidar OPA flash MEMS mirror».
4. ¿Cómo se ajustan los parámetros del modelo de haz ($z_{hit}$, $z_{short}$, $\sigma$, $\lambda$) a partir de datos reales de un lidar, con el algoritmo de esperanza-maximización (EM)?
   Pista: busca «learning intrinsic parameters beam model EM Thrun».
5. ¿Cómo funciona un controlador de motor tipo puente en H y qué es el frenado regenerativo?
6. ¿En qué consisten los filtros de Mahony y de Madgwick que se usan para estimar la orientación con una IMU de nueve ejes?

## Para saber más

### Para saber más

- [Thrun, Burgard y Fox, Probabilistic Robotics, cap. 6 «Robot Perception»](http://robots.stanford.edu/probabilistic-robotics/) · el modelo de haz y el de campo de verosimilitud, en inglés
- [Siegwart, Nourbakhsh y Scaramuzza, Introduction to Autonomous Mobile Robots (curso de ETH Zúrich)](https://asl.ethz.ch/education/lectures/autonomous_mobile_robots.html) · sensores de robots móviles uno por uno, en inglés
- [Siciliano y Khatib (eds.), Springer Handbook of Robotics](https://link.springer.com/book/10.1007/978-3-319-32552-1) · la referencia del área, en inglés
- [Documentación de AHRS: filtro complementario](https://ahrs.readthedocs.io/en/latest/filters/complementary.html) · el filtro complementario con ejemplos de código para IMU, en inglés
- [Documentación de ROS 2: mensajes de sensores (sensor_msgs)](https://docs.ros.org/en/rolling/p/sensor_msgs/) · las formas estándar de un barrido de lidar y de una IMU, en inglés
- [Slamtec RPLIDAR](https://www.slamtec.com/en/Lidar/A1) · un lidar 2D de bajo costo y su hoja de datos, para comparar con el del curso, en inglés
