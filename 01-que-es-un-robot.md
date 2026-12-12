---
titulo: "Qué es un robot: sentir, pensar, actuar"
curso: "Robótica"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/robotica/01-que-es-un-robot.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un robot: sentir, pensar, actuar

*Una aspiradora recorre una casa de ocho por seis metros sin saber dónde está. No tiene mapa, no ve la silla hasta que casi la toca y, aun así, en diez minutos limpia cerca de la mitad del piso, más o menos según el azar. Este capítulo define qué es un robot, repasa de dónde viene, separa sus familias, describe el ciclo de sentir, pensar y actuar que todos comparten y presenta la casa, la aspiradora y las cifras que acompañarán todo el curso. Termina con la idea que lo une todo: el mundo es incierto, y por eso la robótica es probabilística.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/01-que-es-un-robot.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo abre el hilo del curso: la **aspiradora**, un punto que obedece órdenes y que a lo largo de los doce capítulos gana ruedas, sensores, un controlador, un filtro, un mapa y un planificador. Aquí le damos su cuerpo, su casa y su primer comportamiento, el más torpe de todos: avanzar y, al chocar, girar al azar.

## Historia: de los autómatas al Unimate, Shakey y los robots de bodega

> **Imagínalo así.** Piensa en la historia de la robótica como la de un niño que aprende a moverse en una casa. Primero repite un gesto, igual cada vez (los autómatas). Después aprende a repetir un trabajo útil sin cansarse (el brazo de fábrica). Más tarde empieza a mirar y a decidir (Shakey). Y al final sale de la sala y trabaja entre gente (el robot de bodega, la aspiradora).

Los **autómatas** (*automata*) son máquinas que repiten una secuencia fija, sin mirar lo que pasa afuera. En 1206 el ingeniero Al-Jazari describió en su libro de artificios mecánicos relojes, fuentes y figuras que servían bebidas; en 1739 Vaucanson mostró en París un pato mecánico que parecía comer y en la década de 1770 la familia Jaquet-Droz construyó figuras que escribían y dibujaban con una leva por letra. Eran maravillosos y ciegos: si alguien movía la hoja, el escritor seguía escribiendo en el aire.

La palabra «robot» es mucho más reciente. Aparece en la obra de teatro *R.U.R.* («Robots Universales de Rossum») del checo Karel Čapek, publicada en 1920 y estrenada en Praga en 1921; viene del checo *robota*, trabajo forzado, y Čapek contó que se la sugirió su hermano Josef. En 1942 Isaac Asimov escribió en el cuento «Runaround» las tres leyes de la robótica, que ya imaginaban una máquina que decide entre órdenes que chocan. Ninguna de las dos cosas era ingeniería, pero fijaron lo que esperamos de un robot: una máquina que trabaja por nosotros y que tiene que juzgar.

La ingeniería llegó con el **Unimate**, de George Devol y Joseph Engelberger. Devol solicitó en 1954 la patente de un brazo programable; el primer Unimate empezó a trabajar en una planta de General Motors en 1961, sacando piezas calientes de una máquina de fundición. Era un manipulador que repetía una trayectoria grabada: eficaz, pero tan ciego como un autómata. Lo nuevo era que se podía **reprogramar** sin rehacer la mecánica.

El salto a la percepción llegó con **Shakey**, del Instituto de Investigación de Stanford (SRI, *Stanford Research Institute*), entre 1966 y 1972: un robot móvil con una cámara y un telémetro que recibía una orden («empuja la caja al otro cuarto»), construía un modelo de su mundo, planeaba una secuencia de acciones y las ejecutaba. De Shakey salieron ideas que usas hoy: el planificador STRIPS y el algoritmo de búsqueda **A\*** (Hart, Nilsson y Raphael, 1968), que verás en el capítulo 11. También salió una lección dura: planear con un modelo completo era muy lento (una orden sencilla podía llevar mucho tiempo) y se rompía en cuanto el mundo cambiaba.

Esa lección movió a la comunidad en dos direcciones. Rodney Brooks propuso en 1986 la arquitectura de **subsunción** (*subsumption*): olvidar el modelo y apilar comportamientos simples y rápidos, donde los de abajo («no choques») pueden anular a los de arriba. De ahí vienen robots baratos como el **Roomba**, que iRobot lanzó en 2002. En paralelo, la probabilidad entró en la robótica: en lugar de suponer que se sabe dónde se está, se trabaja con una creencia (capítulos 8 a 10).

Y los robots salieron de la fábrica enjaulada. **Kiva Systems** (2003) puso miles de robots móviles a llevar estanterías hasta las personas que arman los pedidos, y Amazon la compró en 2012. Del lado del software, **ROS** (*Robot Operating System*, sistema operativo para robots) nació en Willow Garage entre 2007 y 2010 para que cada laboratorio dejara de reescribir los mismos controladores, y **ROS 2** tuvo su primera distribución estable en 2017 con una arquitectura pensada para robots que trabajan de verdad (capítulo 12).

*Diagrama: **Una historia en ocho hitos.** De 1920 a 2017: la palabra «robot», las leyes de Asimov, el Unimate (1961), Shakey y A\* (1966-1972), la subsunción de Brooks (1986), el Roomba (2002), los robots de bodega de Kiva (2003) y ROS (2007-2010) y ROS 2 (2017). Arriba y abajo se alternan para que quepan los textos; la línea no está a escala.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-3))

**¿Qué es, entonces, un robot?** Una definición útil para este curso: una máquina que **percibe** su entorno con sensores, **decide** con un programa y **actúa** sobre el mundo físico con actuadores, y que repite eso continuamente. Tres cosas quedan fuera. Un programa sin cuerpo (un asistente de chat) no actúa sobre el mundo físico. Un autómata no percibe. Una lavadora con programas fijos percibe poco y no decide casi nada. La frontera es difusa y no importa: lo que importa es el ciclo que veremos en la sección 3.

## Manipuladores, robots móviles, humanoides y drones

> **Imagínalo así.** Compara tres trabajadores. Un cajero de supermercado tiene los pies fijos y los brazos largos: llega a todo lo que está a su alcance (un manipulador). Un repartidor de pizza se mueve por la ciudad pero no levanta nada pesado (un robot móvil). Un obrero de la construcción tiene piernas y brazos y trabaja en suelo irregular (un humanoide). Y un dron es un repartidor al que le quitaron el suelo.

Los robots se agrupan por **cómo se mueven**, porque eso decide qué matemática necesitan.

Un **manipulador** (*manipulator*) es un brazo de eslabones rígidos unidos por articulaciones, con la base fija en el suelo o en una mesa. Es el robot industrial clásico: soldar, pintar, mover cajas. Su pregunta central es geométrica: dados los ángulos de las articulaciones, ¿dónde queda la mano? (capítulo 3), y al revés (capítulo 4). Un brazo industrial típico tiene seis articulaciones, las justas para poner la mano en cualquier posición con cualquier orientación.

Un **robot móvil** (*mobile robot*) se desplaza sobre el piso, casi siempre con ruedas. La aspiradora es uno. Su problema es otro: no basta con saber cómo se mueve, hay que saber **dónde está** en un mundo más grande que el robot (capítulos 8 a 10) y por dónde ir (capítulo 11). Los hay con ruedas, orugas, ruedas omnidireccionales o patas.

Un **robot con piernas** (*legged robot*), como un humanoide o un robot cuadrúpedo, suma un problema de equilibrio: se puede caer. Es la familia con más articulaciones, decenas, y donde la dinámica (capítulo 5) pesa más que la geometría. Un **dron** (*unmanned aerial vehicle*, UAV) vuela: un cuadricóptero tiene seis grados de libertad (posición y orientación en el espacio) pero solo cuatro motores para mandarlos, así que no puede ir de lado sin inclinarse primero.

*Diagrama: **Cuatro familias de robots.** Manipulador (base fija, seis articulaciones), móvil con ruedas (pose de tres números, dos órdenes), con piernas (decenas de articulaciones, el equilibrio es el reto) y dron (seis grados de libertad con cuatro entradas). Cada tarjeta dibuja su silueta y resume lo que la distingue.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-4))

Hay también robots que no caben en una caja: un vehículo autónomo es un robot móvil con reglas de tráfico, un robot quirúrgico es un manipulador con la mano de un cirujano, un exoesqueleto se lleva puesto. Lo que se aprende aquí sirve para todos porque lo común no son los fierros sino el ciclo y la incertidumbre. El curso recorre dos ejemplos que cubren casi toda la teoría: un **brazo planar** de dos o tres eslabones (cinemática, jacobiano, control) y una **aspiradora** de ruedas (localización, mapas, planificación).

## El ciclo sentir-pensar-actuar y las arquitecturas reactiva, deliberativa e híbrida

> **Imagínalo así.** Cuando caminas por tu casa de noche con la luz apagada, haces tres cosas sin pensarlo: tocas la pared (sentir), imaginas dónde está la puerta (pensar) y das un paso corto con una mano adelante (actuar). Con cada paso cambia lo que tocas, y el ciclo vuelve a empezar. Un robot hace exactamente eso, pero con números y varias veces por segundo.

Todo robot es un **ciclo cerrado** (*closed loop*): lo que hace cambia lo que siente, y lo que siente cambia lo que hace. La figura lo muestra con la aspiradora. Los **sensores** (*sensors*) convierten el mundo en números: el lidar mide distancias, los codificadores cuentan cuánto giró cada rueda, el parachoques dice si chocó y el giróscopo mide cuánto gira el cuerpo. **Percibir** es convertir esos números en una idea del mundo: dónde estoy, qué hay alrededor. **Decidir** es escoger qué hacer a partir de esa idea. **Controlar** es convertir esa decisión en órdenes precisas para los motores. Los **actuadores** (*actuators*) ejecutan, y al hacerlo cambian el mundo.

*Diagrama: **El ciclo de un robot, con la aspiradora.** Cinco etapas de izquierda a derecha: sensores (lidar, codificadores, parachoques, giroscopio), percibir, decidir, controlar y actuadores (dos motores). Los actuadores empujan al robot por el mundo y el mundo devuelve luz al lidar, así que el ciclo se cierra. En naranja, dónde entra la incertidumbre: el ruido del sensor, lo que el robot cree y el deslizamiento de las ruedas.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-1))

La pregunta de diseño es **cuánto pensar entre sentir y actuar**. Hay tres respuestas clásicas.

**Reactiva** (*reactive*): casi nada. Las lecturas se conectan con reglas directas («si el parachoques toca, retrocede y gira»). Es rápida (responde en milisegundos), barata y sorprendentemente capaz, pero no tiene memoria ni plan: no sabe qué ya limpió, y puede entrar mil veces al mismo rincón. La arquitectura de subsunción de Brooks es la versión ordenada: capas de reglas donde la de más abajo (evitar choques) manda sobre la de arriba (explorar).

**Deliberativa** (*deliberative*), también llamada *sense-plan-act* (sentir, planear, actuar): se construye un modelo del mundo, se planea una ruta completa con un algoritmo de búsqueda y recién entonces se ejecuta. Es la herencia de Shakey. Planea bien cuando el mundo es conocido y quieto, pero cada ciclo es lento y un cambio inesperado (alguien deja una mochila en el pasillo) invalida el plan.

**Híbrida** (*hybrid*): las dos, en capas. Una capa lenta (una vez por segundo) mantiene el mapa y la ruta global; una capa rápida (veinte veces por segundo) esquiva lo que aparece y sigue la ruta. Es lo que usan casi todos los robots serios, incluida la pila de navegación Nav2 de ROS 2, con su planificador global y su controlador local (capítulo 12).

*Diagrama: **Tres arquitecturas.** La reactiva une sensores y actuadores con reglas; la deliberativa pasa por un modelo y un planificador; la híbrida combina una capa deliberativa lenta con una reactiva rápida que comparten los actuadores. Cada columna resume la rapidez de respuesta y su punto débil.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-2))

Para sentir qué puede lograr una arquitectura puramente reactiva, mira el **vehículo de Braitenberg**. El neurocientífico Valentino Braitenberg describió en su libro *Vehicles* (1984) máquinas de pensamiento: un carrito con dos sensores de luz y dos ruedas, y cables que conectan cada sensor con una rueda. Según cómo se cablee (del mismo lado o cruzado, excitando o frenando), el carrito huye de la luz, la persigue, se queda mirándola o la rodea. Parece tener emociones, y no tiene nada más que cuatro cables. Esa es la lección: un comportamiento aparentemente inteligente puede surgir de la interacción entre un cuerpo simple y su entorno, sin un solo plan.

> **Laboratorio interactivo: Comportamientos de Braitenberg: conecta sensores de luz a las ruedas y mira al vehículo huir o perseguir**
>
> Empieza en «2a · Miedo» y pulsa Iniciar: cada sensor acelera la rueda de su lado, así que el vehículo se aleja de la luz. Cambia a «2b · Agresión» (cables cruzados): ahora va hacia la luz y acelera al llegar. «3a · Amor» usa cables que frenan: se acerca despacio y se detiene mirándola a unos 0,6 m. «3b · Explorador» se desvía y se frena si queda de frente. Arrastra la luz a otro lugar mientras corre y sube la ganancia a 4: el mismo cable da un comportamiento más brusco. Agrega la segunda luz y mira cuál gana.
>
> Se usa en la página: https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-lab-1

## Grados de libertad, espacio de trabajo y espacio de configuraciones

> **Imagínalo así.** Para describir dónde está un libro sobre una mesa necesitas tres datos: a qué distancia del borde izquierdo, a qué distancia del borde de abajo y hacia dónde apunta el lomo. Si lo levantas y lo giras en el aire, necesitas seis. Ese número mínimo de datos independientes es lo que se llama grado de libertad.

Los **grados de libertad** (*degrees of freedom*, DOF o GDL) de un sistema son los números independientes que hacen falta para dar su configuración. Un cuerpo rígido en un plano tiene 3 (x, y y un ángulo); en el espacio, 6 (tres posiciones y tres giros). Para un mecanismo de eslabones, la **fórmula de Grübler** (*Grübler-Kutzbach criterion*) cuenta: tantos grados como tenía cada eslabón libre menos lo que quitan las articulaciones. En el plano, con $N$ eslabones (contando la base), $J$ articulaciones y $f_i$ grados de libertad de cada articulación,

$$
\text{GDL} = 3\,(N - 1 - J) + \sum_i f_i .
$$

El brazo de dos eslabones tiene base y dos eslabones ($N = 3$) y dos articulaciones de giro con $f_i = 1$, entonces $3\,(3 - 1 - 2) + 2 = 2$: dos ángulos bastan, $q_1$ y $q_2$. El de tres eslabones tiene 3.

Distinguimos tres espacios. La **configuración** (*configuration*) es el conjunto de valores que describe al robot completo, por ejemplo $(q_1, q_2)$ para el brazo o $(x, y, \theta)$ para la aspiradora. El **espacio de configuraciones** (*configuration space*, C-space) es el conjunto de todas las configuraciones posibles. El **espacio de trabajo** (*workspace*) es el conjunto de puntos del mundo que el robot puede alcanzar con su punta.

Para el brazo de $l_1$ = 0,4 m y $l_2$ = 0,3 m, el espacio de trabajo es un anillo, los puntos entre 0,1 y 0,7 m de la base: $|l_1 - l_2|$ y $l_1 + l_2$. Con $q_2 = 0$ está estirado y llega a 0,7 m; con $q_2 = 180°$ está plegado sobre sí mismo y la punta queda a 0,1 m. El espacio de configuraciones del mismo brazo es un **toro** (un cuadrado en el que los lados opuestos son el mismo, porque 180° y −180° son el mismo ángulo). Y el de la aspiradora es el plano por un círculo, $\mathbb{R}^2 \times S^1$, con tres números aunque solo tenga dos motores. Esto último es importante y vuelve en el capítulo 3: una aspiradora tiene **tres** grados de libertad de pose pero solo se puede mandar con **dos** números (la velocidad $v$ y el giro $\omega$), así que no puede deslizarse de lado.

*Diagrama: **El mismo brazo en dos espacios.** A la izquierda, el brazo en el plano con sus ángulos $q_1$ y $q_2$ y su punta. A la derecha, el mismo brazo como un único punto de un cuadrado de ángulos cuyos lados opuestos se identifican (un toro). Abajo, la aspiradora: su espacio de configuraciones es el plano por un círculo de orientaciones.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-6))

¿Por qué importa el C-space? Porque en él el robot completo es **un punto**. Un obstáculo en el mundo se convierte en una región prohibida del espacio de configuraciones, y «encontrar un camino» pasa a ser «unir dos puntos sin pisar la región prohibida» (capítulo 11).

## Incertidumbre: por qué la robótica es probabilística

> **Imagínalo así.** Intenta caminar diez pasos en línea recta con los ojos cerrados y detente. Casi nunca llegas donde crees: un paso un poco más largo, un pie que gira apenas, el piso resbaloso. Si repites cien veces, no terminarás en un punto sino en una mancha. Un robot sin sensores externos está siempre en esa situación, y un robot con sensores solo la mejora.

Una aspiradora que fuera perfecta sabría con exactitud dónde está y haría exactamente lo que se le manda. La real no. Las fuentes de **incertidumbre** (*uncertainty*) son cuatro.

- **Los sensores** miden con ruido: el lidar de la aspiradora tiene una desviación típica de 2 cm (el cap. 6 lo modela), y a veces falla del todo.
- **Los actuadores** no hacen lo que se les manda: las ruedas patinan, un motor es un poco más rápido que el otro, el piso tiene alfombra.
- **El modelo** es una simplificación: se supone que las ruedas tienen exactamente 3,5 cm de radio y están separadas 23 cm, y no es verdad con precisión de milímetros.
- **El mundo** cambia y es solo parcialmente visible: nadie le avisa de la silla que movieron, y el lidar no ve detrás del sofá.

Lo grave es cómo se **acumula**. Un caso con números: si la rueda derecha de la aspiradora es apenas un 1 % mayor que la izquierda, por cada metro que avanza en línea recta su rumbo gira unos 2,5° ($0{,}01/0{,}23$ radianes, con 0,23 m entre las ruedas); tras los 14,8 m de la vuelta a la mesa del capítulo 3, ya lleva unos 37° de rumbo equivocado sin saberlo. Cada error pequeño se suma al anterior y el resultado crece sin límite.

La respuesta de la robótica a esto, formulada con claridad en el libro *Probabilistic Robotics* de Thrun, Burgard y Fox (2005), es dejar de pretender que se sabe y **representar lo que se ignora**. En vez de «el robot está en (2,0; 1,0)», se escribe una **creencia** (*belief*): una distribución de probabilidad sobre las posiciones posibles. Moverse **agranda** la creencia (se sabe menos); medir la **achica** (se sabe más). Ese ciclo, predecir y corregir, es el corazón de los capítulos 8, 9 y 10, y por eso este curso, que empieza con geometría y control, termina siendo de probabilidad.

La incertidumbre tiene también una cara práctica: **un solo experimento no basta**. Con una semilla distinta, la misma aspiradora con las mismas reglas limpia mucho más o mucho menos; lo verás en el laboratorio de más abajo.

## La aspiradora del curso: ruedas, parachoques, un lidar y una casa

Esta es la aspiradora que recorre el curso. Es **circular** de 34 cm de diámetro (radio 0,17 m) y se mueve con **tracción diferencial** (*differential drive*): dos ruedas fijas de 3,5 cm de radio separadas 23 cm, cada una con su motor, y una rueda libre que solo la sostiene. Si las dos ruedas giran igual, avanza recto; si una gira más rápido, curva; si giran en sentidos opuestos, gira en el sitio. Sus límites son 0,30 m/s de velocidad y 2,0 rad/s de giro.

Tiene cuatro sensores:

- **Codificadores** (*encoders*) en cada rueda, de 360 pulsos por vuelta: cada pulso equivale a $2\pi \cdot 0{,}035/360$ = 0,000611 m de recorrido de rueda.
- Un **parachoques** (*bumper*) delantero que cierra un contacto al chocar.
- Un **giróscopo** (*gyroscope*) en su unidad inercial (IMU, *inertial measurement unit*), que mide la velocidad de giro del cuerpo.
- Un **lidar 2D** (*LIght Detection And Ranging*, detección y medición por luz) en el centro, 9 cm sobre el piso: gira cinco veces por segundo y da 360 rayos, uno por grado, con alcance de 0,12 a 6,0 m y ruido de 2 cm. Una lectura fuera de alcance devuelve 6,0 m, la **lectura máxima**, que no se dibuja como punto.

Su ciclo de control y de **odometría** (*odometry*, estimar cuánto se movió el robot a partir de cuánto giró cada rueda) corre a 20 Hz, es decir, cada 0,05 s.

Vive en **la casa del curso**, vista desde arriba: 8 m de ancho por 6 m de alto. A la izquierda, la **sala-comedor** (30 m²) con el sofá, la mesa y la silla, esa silla que la aspiradora tiene que esquivar. A la derecha, el **dormitorio** abajo (con la cama) y la **cocina** arriba (con el mesón). Hay tres puertas de un metro: sala-dormitorio, sala-cocina y dormitorio-cocina. Todo se mide en metros, segundos y radianes, con el marco `map` en la esquina inferior izquierda: x a la derecha, y hacia arriba, ángulos antihorarios desde +x, como manda la convención de ROS (la **REP 103**, *ROS Enhancement Proposal* 103, propuesta de mejora de ROS que fija unidades y ejes). La **base de carga** está en la sala, en (0,5; 0,3), y la aspiradora sale de ella mirando hacia +y. En las esquinas hay cuatro **balizas** de posición conocida que usará el capítulo 8.

*Diagrama: **La casa del curso.** Sala-comedor a la izquierda (x de 0 a 5 m) con el sofá, la mesa y la silla; dormitorio abajo a la derecha con la cama; cocina arriba a la derecha con el mesón. Tres puertas de 1 m (líneas naranjas), la base de carga (cuadro verde) con la aspiradora a su lado y las cuatro balizas B1 a B4 (rombos). Las medidas, las puertas y los muebles son las mismas en todos los laboratorios y scripts del curso.* ([ver el diagrama](https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-diagrama-5))

Para que la casa y la aspiradora sean **exactamente** las mismas en los doce capítulos, el curso las define una vez, en un script de Python. Lo guardas como `casa.py` y los demás capítulos lo importan.

### Práctica (en la terminal): Prepara la carpeta `robotica` y dibuja la casa con un barrido del lidar

Necesitas Python 3.9 o más reciente (`python --version` lo dice; si no lo tienes, instálalo desde python.org). Todo es local y gratuito; la instalación baja unos pocos megabytes de NumPy y Matplotlib. Cada capítulo agrega un script a esta carpeta y usa los anteriores.

```
# Windows (PowerShell)
cd ~
mkdir robotica
cd robotica
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install numpy matplotlib

# macOS y Linux
cd ~
mkdir robotica
cd robotica
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib
```

Si PowerShell se niega a activar el entorno («la ejecución de scripts está deshabilitada»), escribe `Set-ExecutionPolicy -Scope Process RemoteSigned`, que solo vale para esa ventana, y repite la línea de `Activate.ps1`.

1. Guarda este script en la carpeta `robotica` con el nombre `casa.py`. No lo cambies: los demás capítulos lo importan.

```
"""casa.py: la casa y la aspiradora del curso «Robótica» (mismas cifras que los laboratorios).

Uso:
    python casa.py            dibuja la casa, la base y un barrido del lidar en casa.png
    python casa.py --rejilla  guarda además la rejilla de ocupación inflada en rejilla.png
Los demás scripts del curso la importan:  from casa import CASA, ROBOT, segmentos, lidar, mover, rejilla
"""
import math
import sys

import numpy as np

CASA = {
    "ancho": 8.0, "alto": 6.0,
    "paredes": [
        (0, 0, 8, 0), (8, 0, 8, 6), (8, 6, 0, 6), (0, 6, 0, 0),
        (5, 0, 5, 1.0), (5, 2.0, 5, 4.0), (5, 5.0, 5, 6),
        (5, 3, 6.5, 3), (7.5, 3, 8, 3),
    ],
    "muebles": {
        "sofa": (0.4, 4.9, 2.6, 5.7),
        "mesa": (2.2, 1.8, 3.4, 2.8),
        "silla": (3.6, 2.1, 4.05, 2.55),
        "cama": (6.4, 0.6, 7.9, 2.6),
        "meson": (5.1, 5.4, 7.9, 5.9),
    },
    "base": (0.5, 0.3, math.pi / 2),
    "balizas": [(0.1, 5.9), (4.9, 0.1), (7.9, 5.9), (7.9, 0.1)],
}

ROBOT = {
    "radio": 0.17, "r_rueda": 0.035, "eje": 0.23, "ticks": 360,
    "v_max": 0.30, "w_max": 2.0, "hz_control": 20,
    "lidar": {"rayos": 360, "hz": 5, "r_min": 0.12, "r_max": 6.0, "sigma": 0.02},
}
CELDA = 0.1

def segmentos():
    """Paredes y lados de los muebles como un arreglo N x 4 (x1, y1, x2, y2)."""
    s = list(CASA["paredes"])
    for a, b, c, d in CASA["muebles"].values():
        s += [(a, b, c, b), (c, b, c, d), (c, d, a, d), (a, d, a, b)]
    return np.array(s, dtype=float)

def lidar(pose, segs=None, rng=None):
    """Barrido de 360 rayos (1 por grado, relativos al frente). Sin ruido si rng es None."""
    segs = segmentos() if segs is None else segs
    L = ROBOT["lidar"]
    x, y, th = pose
    ang = th + 2 * np.pi * np.arange(L["rayos"]) / L["rayos"]
    dx, dy = np.cos(ang)[:, None], np.sin(ang)[:, None]
    x1, y1, x2, y2 = (segs[:, k][None, :] for k in range(4))
    ex, ey = x2 - x1, y2 - y1
    den = dx * ey - dy * ex
    with np.errstate(divide="ignore", invalid="ignore"):
        t = ((x1 - x) * ey - (y1 - y) * ex) / den
        u = ((x1 - x) * dy - (y1 - y) * dx) / den
    ok = (np.abs(den) > 1e-12) & (t > 1e-9) & (u >= 0) & (u <= 1)
    d = np.where(ok, t, np.inf).min(axis=1)
    if rng is not None:
        d = d + rng.normal(0, L["sigma"], d.shape)
    return np.where((d > L["r_max"]) | (d < L["r_min"]), L["r_max"], d)

def mover(pose, v, w, dt):
    """Un paso exacto del uniciclo (tracción diferencial)."""
    x, y, th = pose
    if abs(w) < 1e-9:
        return (x + v * dt * math.cos(th), y + v * dt * math.sin(th), th)
    th2 = th + w * dt
    x2 = x + v / w * (math.sin(th2) - math.sin(th))
    y2 = y - v / w * (math.cos(th2) - math.cos(th))
    return (x2, y2, math.atan2(math.sin(th2), math.cos(th2)))

def rejilla(inflar=0.0):
    """Rejilla de ocupación de 10 cm (60 filas x 80 columnas): 1 ocupada, 0 libre. Fila 0 = y entre 0 y 0,1."""
    nx, ny = round(CASA["ancho"] / CELDA), round(CASA["alto"] / CELDA)
    cx = (np.arange(nx) + 0.5) * CELDA
    cy = (np.arange(ny) + 0.5) * CELDA
    X, Y = np.meshgrid(cx, cy)
    occ = np.zeros((ny, nx), dtype=bool)
    for a, b, c, d in CASA["muebles"].values():
        occ |= (X >= a) & (X <= c) & (Y >= b) & (Y <= d)
    r = inflar + CELDA * 0.5
    for x1, y1, x2, y2 in segmentos():
        ex, ey = x2 - x1, y2 - y1
        t = np.clip(((X - x1) * ex + (Y - y1) * ey) / (ex * ex + ey * ey), 0, 1)
        occ |= np.hypot(X - x1 - t * ex, Y - y1 - t * ey) < r
    return occ.astype(np.uint8)

def dibujar(ax, pose=None, barrido=None):
    from matplotlib.patches import Circle, Rectangle

    for a, b, c, d in CASA["muebles"].values():
        ax.add_patch(Rectangle((a, b), c - a, d - b, color="#c9c2b4"))
    for x1, y1, x2, y2 in CASA["paredes"]:
        ax.plot([x1, x2], [y1, y2], color="#333", lw=3)
    if pose is not None:
        x, y, th = pose
        if barrido is not None:
            ang = th + 2 * np.pi * np.arange(len(barrido)) / len(barrido)
            ok = barrido < ROBOT["lidar"]["r_max"]  # la lectura máxima no es un punto: no se dibuja
            ax.scatter(x + barrido[ok] * np.cos(ang[ok]), y + barrido[ok] * np.sin(ang[ok]), s=3, color="#d1495b")
        ax.add_patch(Circle((x, y), ROBOT["radio"], color="#2a6fdb"))
        ax.plot([x, x + ROBOT["radio"] * math.cos(th)], [y, y + ROBOT["radio"] * math.sin(th)], color="white", lw=2)
    ax.set_xlim(-0.2, 8.2)
    ax.set_ylim(-0.2, 6.2)
    ax.set_aspect("equal")

if __name__ == "__main__":
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    base = CASA["base"]
    barrido = lidar(base, rng=np.random.default_rng(42))
    fig, ax = plt.subplots(figsize=(8, 6))
    dibujar(ax, base, barrido)
    ax.set_title("La casa del curso y un barrido del lidar desde la base")
    fig.savefig("casa.png", dpi=100, bbox_inches="tight")
    sin_ruido = lidar(base)
    print(f"Lidar desde la base (frente, izquierda, atrás, derecha): "
          f"{sin_ruido[0]:.2f} {sin_ruido[90]:.2f} {sin_ruido[180]:.2f} {sin_ruido[270]:.2f} m")
    g0, g1 = rejilla(), rejilla(ROBOT["radio"])
    print(f"Rejilla {g0.shape[1]} x {g0.shape[0]}: {int((g0 == 0).sum())} celdas libres; "
          f"infladas con el radio del robot: {int((g1 == 0).sum())}")
    if "--rejilla" in sys.argv:
        fig2, ax2 = plt.subplots(figsize=(8, 6))
        ax2.imshow(g1, origin="lower", extent=(0, 8, 0, 6), cmap="Greys")
        ax2.set_title("Rejilla de ocupación inflada (10 cm)")
        fig2.savefig("rejilla.png", dpi=100, bbox_inches="tight")
    print("Listo: casa.png" + (" y rejilla.png" if "--rejilla" in sys.argv else ""))
```

2. Ejecútalo:

```
python casa.py
```

3. Abre `casa.png`. Después edita la línea `barrido = lidar(base, rng=np.random.default_rng(42))` y cambia la pose: cambia la línea `base = CASA["base"]` por `base = (2.0, 1.0, 0.0)`, la sala mirando hacia +x, o por `(4.5, 2.3, 1.0)`, junto a la silla, y vuelve a correr.

**Qué observar:** el programa imprime `Lidar desde la base (frente, izquierda, atrás, derecha): 4.60 0.50 0.30 4.50 m` (sin ruido): de frente, a 4,60 m, está el sofá; a la izquierda, la pared de x = 0 a 0,50 m; atrás, la pared de y = 0 a 0,30 m; y a la derecha, la pared de x = 5 a 4,50 m. También imprime `Rejilla 80 x 60: 3712 celdas libres; infladas con el radio del robot: 2891`: de las 4.800 celdas de 10 cm, 3.712 no tocan un mueble ni una pared, y solo 2.891 le sirven al centro de la aspiradora, porque su cuerpo mide 17 cm de radio (el capítulo 11 usa esto para planear). En `casa.png`, los puntos rojos son las lecturas del lidar; no hay puntos donde la lectura es máxima.

Con la casa y la aspiradora definidas, queda el primer comportamiento: el reactivo. La **aspiradora reactiva** avanza a 0,30 m/s; si el paso siguiente la haría chocar, gira en el sitio a 2 rad/s un ángulo al azar entre 90° y 270° y sigue. No tiene mapa, no sabe dónde está ni qué ya limpió. Es la aspiradora más sencilla posible, y mide una cosa importante: cuánto del piso cubre cierta cantidad de tiempo con solo suerte. La medida del curso es la **fracción del piso libre limpiado** en una rejilla de 5 cm: el piso libre, descontando los muebles, es de 40,44 m². Con la semilla 42, desde la base:

| Tiempo | 1 min | 5 min | 10 min | 20 min |
|---|---|---|---|---|
| Piso limpio | 12,3 % | 33,2 % | 58,5 % | 76,4 % |

La curva sube rápido al principio y se aplana: cada minuto adicional encuentra menos piso sucio y más piso ya pasado. Pero esa es **una** corrida. Con las semillas 1 a 20, el promedio a los 10 minutos es 50,7 %, con valores de 27,5 % a 58,0 %: la semilla 42 resultó una corrida afortunada. Esto es incertidumbre, ahora del lado del comportamiento: para comparar dos estrategias (el capítulo 11 compara la reactiva con la espiral y el bustrofedón) hay que promediar varias corridas, no mirar una.

> **Laboratorio interactivo: La aspiradora reactiva: rebota al chocar y mira qué fracción de la casa limpia en diez minutos**
>
> Pulsa Iniciar con la semilla 42 y mira cómo se pinta el piso limpio: a los 10 minutos son 58,5 %, el valor de la tabla. Pulsa «Otra semilla» y repite: cambia mucho. «Promedio de 20 semillas» da 50,7 % a los 10 minutos. Cambia el giro al chocar a «Siempre 180°»: la aspiradora ya no rebota al azar, sino que repite lazos, y a los 10 minutos lleva solo 15,1 %. Prueba el giro «Poco»: a los 10 minutos parece igual (58,1 %), pero a los 20 se queda en 60,1 % mientras el del curso llega a 76,4 %. Baja la velocidad de avance a 0,10 m/s: a los 10 minutos solo lleva 29,7 %.
>
> Se usa en la página: https://aaramirez.github.io/robotica/01-que-es-un-robot.html#01-lab-2

### Práctica (en la terminal): Corre la aspiradora reactiva en Python y compara semillas

Necesitas la carpeta `robotica` con `casa.py` (la práctica anterior) y el entorno activado. El script usa un generador con semilla (mulberry32, el mismo del laboratorio), así que las cifras coinciden con las del navegador.

1. Guarda este script como `reactiva.py`:

```
"""reactiva.py: la aspiradora reactiva del capítulo 1 (avanza y rebota al azar) y cuánto piso limpia.

Uso:
    python reactiva.py                 tabla de cobertura a 1, 5, 10 y 20 minutos (semilla 42)
    python reactiva.py --semilla 7     lo mismo con otra semilla
    python reactiva.py --png           además guarda reactiva.png con el 10 minutos
"""
import math
import sys

import numpy as np

from casa import CASA, ROBOT, mover, segmentos

C = 0.05                      # celda de la medida de cobertura: 5 cm
NX, NY = round(CASA["ancho"] / C), round(CASA["alto"] / C)   # 160 x 120

class Azar:
    """mulberry32: el mismo generador con semilla que usan los laboratorios del curso."""

    def __init__(self, semilla):
        self.a = semilla & 0xFFFFFFFF

    def __call__(self):
        self.a = (self.a + 0x6D2B79F5) & 0xFFFFFFFF
        t = self.a
        t = ((t ^ (t >> 15)) * (t | 1)) & 0xFFFFFFFF
        t ^= (t + (((t ^ (t >> 7)) * (t | 61)) & 0xFFFFFFFF)) & 0xFFFFFFFF
        return ((t ^ (t >> 14)) & 0xFFFFFFFF) / 4294967296

    def normal(self, sigma=1.0):
        """Normal de media 0 y desviación sigma (Box-Muller)."""
        u1, u2 = max(self(), 1e-12), self()
        return sigma * math.sqrt(-2 * math.log(u1)) * math.cos(2 * math.pi * u2)

def piso_libre():
    """1 donde hay piso sin mueble (rejilla de 5 cm)."""
    x = (np.arange(NX) + 0.5) * C
    y = (np.arange(NY) + 0.5) * C
    X, Y = np.meshgrid(x, y)
    libre = np.ones((NY, NX), dtype=bool)
    for a, b, c, d in CASA["muebles"].values():
        libre &= ~((X >= a) & (X <= c) & (Y >= b) & (Y <= d))
    return libre

def choca(p, segs):
    """True si el centro del robot queda a menos de un radio de alguna pared o mueble."""
    x1, y1, x2, y2 = segs.T
    ex, ey = x2 - x1, y2 - y1
    t = np.clip(((p[0] - x1) * ex + (p[1] - y1) * ey) / (ex * ex + ey * ey), 0, 1)
    return bool((np.hypot(p[0] - x1 - t * ex, p[1] - y1 - t * ey) < ROBOT["radio"]).any())

def rebote(segundos, semilla=42, dt=0.05):
    """Avanza a v_max; si el paso siguiente choca, gira en el sitio a w_max un ángulo al azar de 90 a 270 grados."""
    segs, rnd, libre = segmentos(), Azar(semilla), piso_libre()
    limpio = np.zeros((NY, NX), dtype=bool)
    X, Y = np.meshgrid((np.arange(NX) + 0.5) * C, (np.arange(NY) + 0.5) * C)
    x0, y0, th0 = CASA["base"]
    p, giro = (x0, y0 + 0.05, th0), 0.0
    historia = []
    for _ in range(round(segundos / dt)):
        if giro > 0:
            p = mover(p, 0.0, ROBOT["w_max"], dt)
            giro -= ROBOT["w_max"] * dt
        else:
            q = mover(p, ROBOT["v_max"], 0.0, dt)
            if choca(q, segs):
                giro = math.pi / 2 + rnd() * math.pi
            else:
                p = q
        i0, i1 = int((p[0] - ROBOT["radio"]) / C), int((p[0] + ROBOT["radio"]) / C)
        j0, j1 = int((p[1] - ROBOT["radio"]) / C), int((p[1] + ROBOT["radio"]) / C)
        i0, j0, i1, j1 = max(i0, 0), max(j0, 0), min(i1, NX - 1), min(j1, NY - 1)
        sub = (X[j0:j1 + 1, i0:i1 + 1] - p[0]) ** 2 + (Y[j0:j1 + 1, i0:i1 + 1] - p[1]) ** 2 <= ROBOT["radio"] ** 2
        limpio[j0:j1 + 1, i0:i1 + 1] |= sub
        historia.append(p)
    return 100.0 * (limpio & libre).sum() / libre.sum(), limpio, libre, np.array(historia)

if __name__ == "__main__":
    semilla = int(sys.argv[sys.argv.index("--semilla") + 1]) if "--semilla" in sys.argv else 42
    print(f"Piso libre (sin muebles): {piso_libre().sum() * C * C:.2f} m2; semilla {semilla}")
    for minutos in (1, 5, 10, 20):
        pct = rebote(60 * minutos, semilla)[0]
        print(f"{minutos:2d} min: {pct:5.1f} % del piso limpio")
    if "--png" in sys.argv:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        from casa import dibujar

        pct, limpio, libre, hist = rebote(600, semilla)
        fig, ax = plt.subplots(figsize=(8, 6))
        ax.imshow(limpio & libre, origin="lower", extent=(0, 8, 0, 6), cmap="Blues", alpha=0.5)
        ax.plot(hist[:, 0], hist[:, 1], lw=0.5, color="#d1495b")
        dibujar(ax)
        ax.set_title(f"Rebote al azar, 10 minutos: {pct:.1f} % del piso")
        fig.savefig("reactiva.png", dpi=100, bbox_inches="tight")
        print("Listo: reactiva.png")
```

2. Ejecútalo con la semilla del curso y con otra:

```
python reactiva.py
python reactiva.py --semilla 7
python reactiva.py --png
```

3. Abre `reactiva.png`. Después cambia en la función `rebote` el giro (`math.pi / 2 + rnd() * math.pi`) por `math.pi` y vuelve a correr.

**Qué observar:** con la semilla 42 imprime `12.3`, `33.2`, `58.5` y `76.4 %` a 1, 5, 10 y 20 minutos, los mismos números del laboratorio. Con la semilla 7 salen `10.0`, `24.1`, `27.5` y `67.1 %`: a los 10 minutos esa corrida limpió menos de la mitad que la de la semilla 42. Con el giro fijo de 180° la trayectoria se repite y a los 10 minutos queda en `15.1 %`. En `reactiva.png` ves el mismo trazo que en el laboratorio: líneas rectas que rebotan, un rincón que se visita diez veces y otro que no se pisa nunca.

> **Un caso real.** **Una aspiradora que no sabe dónde está.** Los primeros Roomba, a partir de 2002, no tenían mapa: seguían una combinación de comportamientos (avanzar, espiral, seguir la pared, rebotar al chocar) con un parachoques y sensores de precipicio, y confiaban en que, con suficiente tiempo, el azar cubriría la casa. No era elegante, pero con una batería y una electrónica baratas funcionaba. Un operador de robots de servicio que quiera pasar de ahí a limpiar «cuarto por cuarto» necesita agregar justo lo que este curso construye: sensores que midan el entorno, una estimación de dónde está, un mapa y un plan de cobertura. Los modelos más recientes de varias marcas hacen exactamente esa evolución, con un lidar o una cámara para mapear.

> **En la práctica.** **Dónde vive esto hoy.** El ciclo sentir-pensar-actuar es el esqueleto de cualquier robot comercial: un brazo colaborativo en una línea de ensamblaje, un robot de bodega, un vehículo autónomo, una aspiradora con mapa. La arquitectura híbrida es la dominante: ROS 2 organiza el ciclo como nodos que se hablan por mensajes (capítulo 12) y Nav2, su pila de navegación, es literalmente un planificador global lento y un controlador local rápido. El ejemplo de Braitenberg reaparece en la robótica basada en comportamientos y en enjambres de robots baratos. Y la idea de que «un robot trabaja con creencias» es la base del filtro de Kalman en un teléfono y del filtro de partículas de un robot de bodega.

## La idea clave

Un robot es un ciclo cerrado entre sentir y actuar, siempre con incertidumbre. Los sensores convierten el mundo en números, el software los convierte en una idea del mundo y en una decisión, y los actuadores la ejecutan y cambian el mundo, que vuelve a los sensores. La cantidad de «pensar» entre medias define tres arquitecturas: la reactiva (rápida y sin memoria), la deliberativa (con modelo y plan, lenta) y la híbrida (las dos, en capas). Los grados de libertad dicen cuántos números describen al robot, y su espacio de configuraciones lo vuelve un punto. Como los sensores miden con ruido, los actuadores no obedecen del todo y el modelo simplifica, el error se acumula: por eso en este curso la posición no es un dato sino una creencia, y por eso un experimento aislado (una semilla) no demuestra nada.

## Pruébate

### Pruébate

- **¿Cuántos grados de libertad tiene un cuerpo rígido en un plano, y cuántos órdenes independientes tiene la aspiradora para moverse?**
  Respuesta: Tiene 3 (x, y y θ), pero solo puede mandarse con 2 números, la velocidad $v$ y el giro $\omega$: por eso no se desliza de lado.
- **Aplica la fórmula de Grübler al brazo de tres eslabones y tres articulaciones de giro.**
  Respuesta: Base y tres eslabones dan $N = 4$, $J = 3$ y $\sum f_i = 3$: $3\,(4 - 1 - 3) + 3 = 3$ grados de libertad.
- **¿Qué anillo de alcance tiene un brazo planar de $l_1$ = 0,4 m y $l_2$ = 0,3 m?**
  Respuesta: Los puntos entre $|l_1 - l_2|$ = 0,1 m y $l_1 + l_2$ = 0,7 m de la base. Con $q_2 = 0$ llega a 0,7 m, con $q_2 = 180°$ a 0,1 m.
- **¿Qué arquitectura usarías para un robot que debe frenar en 10 ms ante un obstáculo y además llegar a la cocina por la mejor ruta? ¿Por qué?**
  Respuesta: La híbrida: una capa reactiva rápida para frenar y una deliberativa lenta para la ruta. Una puramente deliberativa tardaría segundos en reaccionar.
- **Con la semilla 42 la aspiradora reactiva limpia el 58,5 % en 10 minutos y el promedio de 20 semillas es 50,7 %. ¿Qué concluyes?**
  Respuesta: Que la semilla 42 es una corrida afortunada: para comparar estrategias hay que promediar varias corridas, porque la incertidumbre también está en el comportamiento.
- **Si la rueda derecha tiene un radio 1 % mayor que la izquierda y la separación es de 0,23 m, ¿hacia dónde y cuánto se desvía el rumbo por cada metro recto?**
  Respuesta: Hacia la izquierda, unos $0{,}01/0{,}23 \approx 0{,}043$ rad (2,5°) por metro: la rueda mayor recorre más y empuja al robot a girar hacia el lado de la rueda menor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dicen las tres leyes de la robótica de Asimov y por qué se discute que sirvan de guía para un robot real?
   Pista: busca «Asimov three laws of robotics Runaround».
2. ¿Qué es el «cuarto chino» y qué tiene que ver con decir que un robot «entiende»?
   Pista: busca «Chinese room argument Searle».
3. ¿Qué es un lidar de tiempo de vuelo y en qué se diferencia de uno de triangulación?
   Pista: busca «lidar time of flight vs triangulation».
4. ¿Qué son las normas ISO 10218 e ISO/TS 15066 y a qué robots se aplican?
   Pista: busca «ISO 10218 robots industriales seguridad».
5. ¿Qué es la paradoja de Moravec y por qué lo fácil para una persona suele ser difícil para un robot?
   Pista: busca «Moravec's paradox».

## Para saber más

### Para saber más

- [Thrun, Burgard y Fox, Probabilistic Robotics (2005)](http://robots.stanford.edu/probabilistic-robotics/) · el libro de referencia sobre incertidumbre en robótica, en inglés
- [Lynch y Park, Modern Robotics (2017)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · libro y videos gratuitos, en inglés
- [Siegwart, Nourbakhsh y Scaramuzza, Introduction to Autonomous Mobile Robots](https://books.google.com/books?vid=ISBN9780262015356) · robots móviles, en inglés
- [Braitenberg, Vehicles: Experiments in Synthetic Psychology (1984)](https://en.wikipedia.org/wiki/Braitenberg_vehicle) · el libro de los vehículos, en inglés
- [Brooks, «A Robust Layered Control System for a Mobile Robot» (1986)](https://people.csail.mit.edu/brooks/papers/AIM-864.pdf) · el artículo de la subsunción, en inglés
- [Shakey the Robot, SRI International](https://www.sri.com/hoi/shakey-the-robot/) · la historia de Shakey, en inglés
