# Robótica

> Cómo un robot sabe dónde está y decide cómo moverse: posiciones y giros, cinemática directa e inversa, dinámica, control PID, filtros de Kalman y de partículas, SLAM, planificación de movimiento y ROS.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/robotica/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · El cuerpo del robot

Describir dónde están las piezas de un robot y cómo se mueven: la geometría y la física antes de cualquier decisión.

### 01. Qué es un robot: sentir, pensar, actuar

Tipos de robots, el ciclo de percepción y acción, y la aspiradora que recorre el curso.

- Historia: de los autómatas al Unimate, Shakey y los robots de bodega
- Manipuladores, robots móviles, humanoides y drones
- El ciclo sentir-pensar-actuar y las arquitecturas reactiva, deliberativa e híbrida
- Grados de libertad, espacio de trabajo y espacio de configuraciones
- Incertidumbre: por qué la robótica es probabilística
- La aspiradora del curso: ruedas, parachoques, un lidar y una casa

**Laboratorios**

- Comportamientos de Braitenberg: conecta sensores de luz a las ruedas y mira al vehículo huir o perseguir
- La aspiradora reactiva: rebota al chocar y mira qué fracción de la casa limpia en diez minutos

**La idea clave:** Un robot es un ciclo cerrado entre sentir y actuar, siempre con incertidumbre.

### 02. Representar posiciones y giros

Marcos de referencia, ángulos de Euler, cuaterniones y cómo el robot encadena sus marcos.

- Marcos de referencia y la pose de un objeto
- Las transformaciones, las matrices de rotación y las coordenadas homogéneas a fondo están en Computación gráfica, cap. 2 «Transformaciones y coordenadas homogéneas»; aquí se usan para describir la pose
- Ángulos de Euler y el bloqueo de cardán (*gimbal lock*)
- Eje y ángulo, y la fórmula de Rodrigues
- Cuaterniones unitarios e interpolación esférica (*slerp*)
- Qué representación usa el robot y por qué: la orientación en el controlador, en el filtro y en ROS
- El árbol de transformaciones: mundo, base, robot, sensor

**Laboratorios**

- Gira un objeto con ángulos de Euler hasta caer en el bloqueo de cardán y sálvalo con un cuaternión
- Cadena de marcos: mueve la aspiradora y su lidar y mira cómo cambia un punto visto desde cada marco

**La idea clave:** Toda pose es una transformación entre marcos, y las transformaciones se componen multiplicando.

### 03. Cinemática directa: de las articulaciones y las ruedas a la pose

Dónde queda la punta de un brazo dados sus ángulos, y dónde queda un robot móvil dadas sus ruedas.

- Eslabones y articulaciones rotacionales y prismáticas
- La convención de Denavit-Hartenberg
- El brazo planar de dos y tres eslabones
- Robots móviles: tracción diferencial y el modelo del uniciclo
- Odometría: integrar las ruedas y acumular error
- Restricciones no holónomas: por qué un auto no se mueve de lado

**Laboratorios**

- Brazo planar: mueve los ángulos y mira la punta y su espacio de trabajo
- Odometría de la aspiradora: agrega deslizamiento a las ruedas y mira crecer la diferencia entre la pose estimada y la real

**La idea clave:** La cinemática directa compone transformaciones; la odometría las integra y acumula el error.

### 04. Cinemática inversa y el jacobiano

Qué ángulos ponen la punta donde se quiere, cómo se relacionan las velocidades y dónde el robot pierde movilidad.

- El problema inverso: ninguna, una o muchas soluciones
- Solución analítica del brazo de dos eslabones: codo arriba y codo abajo
- El jacobiano: de velocidades articulares a velocidades de la punta
- Singularidades y manipulabilidad
- Solución numérica: Newton-Raphson, pseudoinversa y mínimos cuadrados amortiguados
- Redundancia: usar los grados de libertad que sobran

**Laboratorios**

- Arrastra el objetivo y mira al brazo seguirlo con la pseudoinversa, y qué pasa cerca de una singularidad
- Elipse de manipulabilidad: mueve el brazo y mira en qué direcciones le cuesta moverse

**La idea clave:** El jacobiano linealiza el robot: invierte velocidades donde no se puede invertir la geometría.

### 05. Dinámica: fuerzas, pares y simulación

Las ecuaciones de movimiento de un robot con Newton-Euler y Lagrange, y cómo se simulan.

- Cinemática frente a dinámica: posiciones o fuerzas
- Masa, inercia y el péndulo como robot de un eslabón
- Las ecuaciones de Euler-Lagrange
- La forma M(q)q̈ + C(q, q̇)q̇ + g(q) = τ
- Newton-Euler recursivo
- Integrar en el tiempo: Euler, Euler semiimplícito y Runge-Kutta
- Simuladores físicos: contacto, fricción y la brecha con la realidad

**Laboratorios**

- Péndulo doble: mueve masas y largos y mira el caos aparecer
- Integradores: el mismo péndulo con Euler y con Runge-Kutta y el paso de tiempo que lo hace explotar

**La idea clave:** Para controlar fuerzas hay que modelar la dinámica, y para simularla hay que integrar con cuidado.

## Parte 2 · Sentir y controlar

Los sensores dicen algo del mundo, los actuadores lo cambian y el control cierra el ciclo entre los dos.

### 06. Sensores y actuadores

Qué mide cada sensor, cómo se equivoca y qué motores mueven al robot.

- Sensores propioceptivos: codificadores, IMU y giróscopos
- Sensores exteroceptivos: sonar, infrarrojo, lidar y cámaras
- El modelo de un sensor: ruido, sesgo, deriva y valores atípicos
- El modelo de haz del lidar: impacto, ruido, objeto inesperado y lectura máxima
- Motores de corriente continua, servomotores y motores paso a paso
- Fusión de sensores: el filtro complementario
- La electrónica y los buses (I2C, SPI) están en Sistemas embebidos e IoT

**Laboratorios**

- El lidar de la aspiradora: cambia el ruido y la tasa de lecturas falsas y mira la nube de puntos sobre la casa
- Filtro complementario: mezcla giróscopo y acelerómetro y mira cómo se compensan la deriva y el ruido

**La idea clave:** Todo sensor miente un poco: se modela cómo miente para poder creerle.

### 07. Control: del lazo abierto al PID

Realimentación, el controlador PID, su sintonía y el seguimiento de trayectorias.

- Lazo abierto y lazo cerrado
- Proporcional, integral y derivativo: qué corrige cada término
- Sobrepaso, tiempo de establecimiento y error en estado estacionario
- Sintonía de Ziegler-Nichols y sintonía a mano
- Saturación e *integral windup*
- Estabilidad en una línea: polos y la función de transferencia
- Seguir una trayectoria: persecución pura (*pure pursuit*) y el controlador de Stanley

**Laboratorios**

- Sintoniza el PID de la aspiradora para seguir una pared: mueve Kp, Ki y Kd y mira la respuesta al escalón
- Persecución pura: cambia la distancia de anticipación y mira al robot cortar curvas u oscilar

**La idea clave:** Medir el error y corregirlo sin parar: la realimentación vuelve robusto a un sistema imperfecto.

## Parte 3 · Saber dónde está

La posición del robot es una creencia, no un dato: se representa con probabilidades y se actualiza con cada movimiento y cada medición.

### 08. Estimación bayesiana y el filtro de Kalman

El filtro de Bayes, su versión gaussiana y lineal, y la extensión a robots no lineales.

- La creencia: una distribución sobre las poses posibles
- El filtro de Bayes: predecir con el movimiento, corregir con la medición
- El filtro de histograma en un pasillo de una dimensión
- El filtro de Kalman: gaussianas que se mueven y se multiplican
- La ganancia de Kalman: cuánto creerle al sensor
- El filtro de Kalman extendido (EKF) y el *unscented* (UKF)
- Localizar la aspiradora con odometría y balizas conocidas

**Laboratorios**

- Pasillo de una dimensión: mueve al robot, mide puertas y mira la creencia concentrarse en el histograma
- Kalman en vivo: cambia el ruido del movimiento y del sensor y mira la elipse de incertidumbre crecer y encogerse

**La idea clave:** Predecir agranda la incertidumbre y medir la achica: el ciclo de todo filtro bayesiano.

### 09. Filtro de partículas y localización de Monte Carlo

Representar la creencia con miles de muestras para resolver la localización global y el robot secuestrado.

- Cuando la creencia no es una gaussiana: varias hipótesis a la vez
- Partículas: muestrear, ponderar y remuestrear
- Remuestreo de baja varianza
- Localización de Monte Carlo (MCL) con el mapa de la casa
- El robot secuestrado y las partículas aleatorias
- Cuántas partículas: KLD y el costo de la dimensión

**Laboratorios**

- MCL en la casa: suelta mil partículas, mueve la aspiradora y mira la nube converger a su pose
- Secuestra al robot: muévelo a otra habitación y compara el filtro con y sin partículas aleatorias

**La idea clave:** Si no se puede escribir la distribución, se representa con muestras.

### 10. Mapeo y SLAM

Construir el mapa de la casa mientras se estima dónde está el robot dentro de ese mapa.

- Mapas de rejilla de ocupación y la actualización en log-odds
- Mapas de características y mapas topológicos
- El problema del huevo y la gallina: localizar y mapear a la vez
- EKF-SLAM y su costo cuadrático
- Alinear lecturas: ICP (*iterative closest point*)
- SLAM con grafos de poses y optimización por mínimos cuadrados
- El cierre de lazo: reconocer un lugar ya visitado
- SLAM visual en una línea (en Visión por computador)

**Laboratorios**

- Rejilla de ocupación: recorre la casa con el lidar y mira el mapa llenarse de libre, ocupado y desconocido
- Cierre de lazo: da una vuelta completa, activa el cierre y mira cómo el grafo de poses corrige el mapa torcido

**La idea clave:** Localizar y mapear a la vez: el error se acumula hasta que reconocer un lugar conocido lo reparte.

## Parte 4 · Decidir y moverse

Con un mapa y una estimación de la pose, el robot planea por dónde ir, cubre la casa y se integra en un sistema real.

### 11. Planificación de movimiento

El espacio de configuraciones, la búsqueda en rejillas, los planificadores por muestreo, la cobertura y la evasión de obstáculos.

- El espacio de configuraciones y los obstáculos inflados
- Búsqueda en rejilla: Dijkstra y A* en una línea (a fondo en Algoritmos) aplicados al mapa
- Planificadores por muestreo: PRM, RRT y RRT*
- Suavizar la ruta y respetar la cinemática del robot
- Campos potenciales y sus mínimos locales
- La ventana dinámica (DWA): evitar lo que se mueve
- Planificación de cobertura: el recorrido en bustrofedón de la aspiradora

**Laboratorios**

- A* frente a RRT en la casa: dibuja obstáculos y compara los nodos explorados y la ruta
- Campos potenciales: pon un obstáculo en forma de U y mira al robot atascarse en el mínimo local
- Cobertura: compara rebote al azar, espiral y bustrofedón en el porcentaje de piso limpio y el tiempo

**La idea clave:** Planear en el espacio de configuraciones convierte al robot en un punto y al problema en una búsqueda.

### 12. ROS y los robots reales

Cómo se arma el software de un robot con ROS 2, se simula y se lleva al mundo con seguridad.

- Por qué un *middleware*: muchos procesos que se hablan
- ROS 2: nodos, temas, servicios y acciones
- tf2: el árbol de transformaciones en vivo
- La pila de navegación (Nav2): mapa, localización, planificador y controlador
- Simular con Gazebo y otros simuladores abiertos
- De la simulación al robot: brecha sim-real, tiempos y fallas
- Seguridad física y robots que trabajan junto a personas
- Aprender el control con recompensas está en Aprendizaje por refuerzo

**Laboratorios**

- El grafo de ROS de la aspiradora: conecta nodos de lidar, localización, planificador y motores, y mira los mensajes fluir
- Apaga un nodo en pleno recorrido y mira qué se rompe y qué sigue funcionando

**Prácticas**

- Instala ROS 2 sin contenedores (RoboStack con pixi en Windows, macOS o Linux, o apt en Ubuntu), corre el simulador de TurtleBot y lista nodos y temas con `ros2 node list` y `ros2 topic echo`. Qué observar: el ritmo al que publica el lidar y la estructura de sus mensajes
- Abre RViz con el mismo simulador y mira el árbol de transformaciones con `ros2 run tf2_tools view_frames`. Qué observar: los mismos marcos del capítulo de posiciones y giros

**La idea clave:** Un robot es un sistema distribuido de piezas pequeñas que se comunican por mensajes.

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

---

# Planificación de movimiento

*La aspiradora ya sabe dónde está (capítulos 8 y 9) y tiene un mapa de la casa (capítulo 10). Falta decidir por dónde ir. Este capítulo convierte al robot en un punto inflando los obstáculos, busca la ruta más corta de la base a la cocina con A* sobre la rejilla, la busca de otro modo con árboles al azar (RRT y RRT*), la suaviza, ve cómo los campos potenciales se atascan en una U, elige velocidades con la ventana dinámica y termina con lo que hace de verdad una aspiradora: cubrir toda la casa, comparando el rebote al azar del capítulo 1 con la espiral y el bustrofedón, con la misma función y la misma medida.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta aquí la aspiradora aprendió a estimar su pose ([capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html)) y a dibujar un mapa de la casa ([capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html)). Este capítulo le agrega **decidir por dónde ir**: de la base de carga a la cocina esquivando la silla, y después limpiar toda la casa sin dejar huecos. El siguiente ([capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html)) mostrará cómo se arma todo esto como piezas de software.

## El espacio de configuraciones y los obstáculos inflados

> **Imagínalo así.** Piensas en pasar un sofá por la puerta. Mides el sofá, mides el marco y razonas con los dos tamaños a la vez, lo cual es incómodo. Un truco de mudanzas lo simplifica: imaginas que el sofá es un punto y que el marco se hizo más angosto por el ancho del sofá. Si el punto pasa por la rendija que quedó, el sofá pasa por la puerta. Planear el movimiento de un robot es ese truco hecho sistema.

Una **configuración** (*configuration*) es el mínimo de números que fija dónde está cada parte del robot, y el **espacio de configuraciones** (*configuration space*, **C-space**) es el conjunto de todas ellas (Lozano-Pérez, 1983). Para el brazo planar de dos eslabones es el par $(q_1, q_2)$, un toro, porque los ángulos dan la vuelta, con la cinemática de los capítulos [3](https://aaramirez.github.io/robotica/03-cinematica-directa.html) y [4](https://aaramirez.github.io/robotica/04-cinematica-inversa.html). Para la aspiradora, que es un disco, basta la posición $(x, y)$ de su centro: girar sobre sí misma no cambia el espacio que ocupa. Su espacio de configuraciones es el plano de la casa, y el robot, un punto.

La ganancia viene al llevar los obstáculos al mismo espacio. Un punto choca con el obstáculo $O$ si el robot de radio $r$ lo toca, y eso pasa si el centro queda a menos de $r$ de $O$. El conjunto de centros prohibidos es el obstáculo **inflado** (*inflated obstacle*): la **suma de Minkowski** (*Minkowski sum*) del obstáculo con un disco de radio $r$. Para un rectángulo, es el mismo rectángulo con cada lado desplazado $r$ y las esquinas redondeadas con radio $r$.

*Diagrama: **El espacio de configuraciones.** A la izquierda, la mesa y la silla de la casa con el robot dibujado como disco de 34 cm: el hueco de 0,20 m entre ellas no deja pasar al disco. A la derecha, el robot es un punto y cada mueble creció 0,17 m con las esquinas redondeadas: los dos muebles inflados se tocan y el hueco queda cerrado. En la rejilla de 10 cm, inflar con el radio pasa las celdas libres de 3.712 a 2.891.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-1))

En la casa del curso la silla mide 0,45 × 0,45 m; con el radio de 0,17 m del robot pasa a ocupar 0,79 × 0,79 m ($0{,}45 + 2 \cdot 0{,}17$). Entre la mesa (hasta $x = 3{,}4$) y la silla (desde $x = 3{,}6$) hay 0,20 m, menos que los 0,34 m del robot: en el espacio de configuraciones ese hueco no existe. En la rejilla de 10 cm del capítulo 10 esto es una operación de una línea: marcar como ocupada toda celda a menos de un radio de una ocupada. La rejilla de la casa tiene 3.712 celdas libres; inflada con el radio, **2.891**, y todas siguen alcanzables desde la base. A partir de aquí **el planificador trata al robot como un punto sobre la rejilla inflada**, y no vuelve a pensar en su tamaño. Si el robot no fuera un disco, la orientación $\theta$ se sumaría como tercera dimensión del espacio (el robot rectangular de un almacén, por ejemplo), y cada obstáculo inflado dependería del ángulo.

La casa tiene un segundo ejemplo, más sutil: la puerta entre el dormitorio y la cocina (en $y = 3$, de $x = 6{,}5$ a $7{,}5$). Del lado del dormitorio queda la cama, y entre la cama y el muro hay 0,40 m. Inflados 0,17 m por lado, al centro del robot le quedan $0{,}40 - 2 \cdot 0{,}17 = 0{,}06$ m, menos que una celda de 10 cm: la rejilla inflada **cierra** esa puerta y, para el planificador, no existe. De la cocina al dormitorio la aspiradora da la vuelta por la sala, por las otras dos puertas. Es también la razón del botón «Cerrar la puerta de la cocina» del primer laboratorio (más abajo): como la puerta del dormitorio ya estaba cerrada en el espacio de configuraciones, al cerrar la de la sala la cocina queda sin ruta.

## Búsqueda en rejilla: Dijkstra y A* aplicados al mapa

Sobre la rejilla, cada celda libre es un nodo unido a sus 8 vecinos (4 rectos a 0,1 m y 4 diagonales a $0{,}1\sqrt{2} = 0{,}141$ m, sin cortar esquinas pegadas a un obstáculo). Encontrar la ruta más corta es el problema de los caminos mínimos, que se estudia a fondo en [Algoritmos, capítulo 9](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html); aquí va en una línea con lo que cambia en un robot.

**Dijkstra** (1959) expande siempre el nodo abierto de menor costo acumulado $g$, así que crece en círculos desde la salida y no sabe dónde está la meta. **A*** (Hart, Nilsson y Raphael, 1968, nacido del robot Shakey) ordena por

$$
f(n) = g(n) + h(n),
$$

con $g$ el costo ya recorrido y $h$ una estimación del que falta. Con la **heurística admisible** (*admissible heuristic*), la que nunca sobrestima el costo real, A* devuelve una ruta óptima; si además es **consistente** (*consistent*; $h(n) \le c(n, n') + h(n')$ para todo vecino $n'$: la estimación nunca baja más de lo que cuesta dar un paso) no reabre nodos. La distancia en línea recta a la meta es admisible sobre una rejilla porque ningún camino pegado a la rejilla es más corto que la recta. Con $h = 0$, A* es Dijkstra.

Para llevar la cuenta, A* usa dos listas. La **lista abierta** (*open list*) guarda los nodos descubiertos que aún no se han expandido, y de ahí sale siempre el de menor $f$. La **lista cerrada** (*closed list*) guarda los ya expandidos, cuyo costo $g$ ya es el mejor: no se vuelven a abrir. Las «celdas expandidas» que cuentan los laboratorios de este capítulo son las de la cerrada.

*Diagrama: **Las dos listas, en cinco pasos.** A la izquierda, los cinco pasos: poner la salida en la abierta, comprobar que no esté vacía, sacar el nodo de menor $f$ y pasarlo a la cerrada, comprobar si es la meta y relajar sus ocho vecinos; una flecha punteada vuelve al paso 2. A la derecha, qué guarda cada lista y cuántas celdas termina en la cerrada cada variante en la casa (Dijkstra 2.601, A* 1.491 y A* con peso 3, 75, las tres con ruta de 8,60 m).* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-7))

*Diagrama: **Lo que explora cada variante.** De la base (0,5; 0,3) a la cocina (6,5; 4,5) sobre la rejilla inflada 0,17 m: Dijkstra expande 2.601 celdas, A* (peso 1) expande 1.491 y A* con peso 3 expande 75. Las tres rutas miden 8,60 m. Las celdas azules son las expandidas y la línea verde es la ruta.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-2))

En la casa del curso, de la base a la cocina, Dijkstra expande **2.601** celdas y A* con la heurística euclidiana, **1.491**: la misma ruta óptima de **8,60 m**, explorando el 57 % (la recta mediría 7,32 m, pero la rejilla limita las direcciones a múltiplos de 45° y las paredes no dejan ir en línea recta). Para ganar velocidad se multiplica la heurística por un **peso** $w > 1$ (en inglés, *weighted A-star*): se expande mucho menos y se pierde optimalidad, con una garantía, la ruta no pasa de $w$ veces la óptima. Con $w = 2$, 95 celdas y una ruta de 8,89 m (un 3,4 % más larga); con $w = 3$ y $w = 5$, 75 celdas y de nuevo 8,60 m, porque esta vez la ruta voraz coincide con la óptima. Con pesos grandes A* se parece a la búsqueda **voraz** (*greedy best-first*), que solo mira $h$ y se deja llevar por el atractivo del final.

> **Laboratorio interactivo: A* frente a RRT (*Rapidly-exploring Random Tree*) en la casa: pinta obstáculos y compara lo explorado y la ruta**
>
> Es la rejilla inflada de la casa, con la aspiradora en la base y la meta en la cocina (6,5; 4,5). Elige el planificador, mueve el peso de la heurística o las iteraciones y pinta obstáculos de 20 cm con el ratón o el dedo (se inflan 0,17 m al planear). Con los valores de partida, A* expande 1.491 celdas y encuentra 8,60 m; con peso 0 (Dijkstra) expande 2.601 con la misma ruta, con peso 2 expande 95 y la ruta mide 8,89 m, y con peso 3, 75. Cambia a RRT (semilla 42, paso de 0,30 m, 3.000 iteraciones): el árbol tiene 100 nodos y la primera ruta, hallada en la iteración 131, mide 9,75 m; con RRT*, que sigue mejorando las 3.000 iteraciones, el árbol crece a 1.667 nodos y la ruta baja a 7,94 m. Marca «Suavizar»: la ruta de A* pasa de 8,60 a 8,00 m, y la de RRT, de 9,75 a 8,07 m. Pulsa «Poner un tabique» (una pared de x = 4,0 a 4,2 m desde el piso hasta y = 4,3 m): A* expande 984 celdas, y RRT* baja de 10,06 m (RRT) a 8,21 m. Pulsa «Cerrar la puerta de la cocina»: A* expande 2.309 celdas y concluye que no hay ruta, mientras RRT gasta sus 3.000 iteraciones y no encuentra nada ni puede saber si la ruta no existe. «Otra semilla» (43, 44…) cambia el árbol al azar: con la 43 el RRT mide 11,10 m y con la 44, 10,89 m.
>
> Se usa en la página: https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-lab-1

### Práctica (en el navegador): Compara Dijkstra, la búsqueda voraz y A* en una página interactiva

Abre la [introducción a A* de Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html), gratuita y sin cuenta. Desplázate hasta los diagramas interactivos y haz esto:

1. Arrastra la salida y la meta, y dibuja paredes en forma de U con el ratón.
2. En cada diagrama mira la zona que explora la búsqueda hasta alcanzar la meta: primero la que expande en círculos (Dijkstra), luego la voraz y luego A*.
3. Pon la U entre la salida y la meta con la abertura hacia la salida, y compara de nuevo.

**Qué observar:** con espacio libre, la búsqueda voraz y A* van casi derechas a la meta mientras Dijkstra explora un círculo entero. Con la U, la voraz se mete en el fondo y rodea mal: llega por una ruta más larga; A* explora más que antes pero encuentra la ruta correcta. Es la misma diferencia de las 75 celdas de peso 3 y las 1.491 de peso 1 del laboratorio, y anuncia el problema de los mínimos locales de la sección sobre campos potenciales.

## Planificadores por muestreo: PRM, RRT y RRT*

Una rejilla fina en un espacio de 6 dimensiones (un brazo industrial) tiene demasiadas celdas. La alternativa es no mirarlo todo: **muestrear** configuraciones al azar y conectarlas con tramos que se comprueban libres. Estos son los **planificadores por muestreo** (*sampling-based planners*).

- **PRM** (*Probabilistic Roadmap*, mapa probabilístico de rutas; Kavraki, Švestka, Latombe y Overmars, 1996): se siembran $N$ puntos libres al azar, se unen con sus vecinos cercanos cuando el tramo está libre, y el resultado es un grafo (el mapa de rutas) que se reutiliza para muchas consultas, buscando en él con A*. Sirve mucho en entornos fijos.
- **RRT** (*Rapidly-exploring Random Tree*, árbol aleatorio de exploración rápida; LaValle, 1998): crece un árbol desde la salida. Es el planificador para una sola consulta: no construye nada para después.

*Diagrama: **Una iteración de RRT.** Se toma un punto al azar de la casa (el 5 % de las veces, la meta misma), se busca el nodo del árbol más cercano, se avanza un paso de 0,30 m en esa dirección y, si el tramo está libre en la rejilla inflada, se agrega el nodo nuevo con su padre. A la derecha, el árbol de 100 nodos con semilla 42 y su primera ruta a la cocina, de 9,75 m.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-3))

El corazón es la regla del **vecino más cercano**: un punto al azar cae con más probabilidad en el espacio vacío grande, y el nodo más cercano a él suele estar en la frontera del árbol; el árbol crece hacia lo que aún no conoce (la **partición de Voronoi** de los nodos explica el nombre «de exploración rápida»). El **sesgo a la meta** del 5 % lo empuja hacia donde hay que llegar. RRT es **probabilísticamente completo** (*probabilistically complete*): si existe una ruta, la probabilidad de hallarla tiende a 1 al crecer las iteraciones; pero no avisa cuando no la hay, como se ve en el laboratorio con la puerta cerrada. Y la ruta que da no es buena: serpentea, con 9,75 m frente a los 8,60 m de A*.

**RRT*** (Karaman y Frazzoli, 2011) agrega dos pasos: al insertar un nodo, escoge como padre al vecino cercano que da el menor costo, y después **recablea** (*rewire*) los vecinos que mejoran pasando por el nodo nuevo. Con eso es **asintóticamente óptimo** (*asymptotically optimal*): el costo de la ruta converge al óptimo del espacio continuo cuando las iteraciones tienden a infinito. En la casa, con 3.000 iteraciones, RRT* mide 7,94 m: **menos** que los 8,60 m de A* sobre la rejilla, porque la rejilla solo deja moverse en 8 direcciones y el árbol no (la cota inferior es la recta, 7,32 m). El precio es el tiempo de cómputo: 1.667 nodos contra los 100 de RRT. Los planificadores por muestreo viven en bibliotecas abiertas como **OMPL** (*Open Motion Planning Library*, biblioteca abierta de planificación de movimiento) y en **MoveIt 2** (la pila de **ROS 2**, *Robot Operating System*, sistema operativo de robots, para planear el movimiento de brazos), y son la herramienta típica en espacios de muchas dimensiones; en el plano de una aspiradora, A* sobre la rejilla es más simple y suficiente.

## Suavizar la ruta y respetar la cinemática del robot

La ruta de A* son 75 puntos que zigzaguean entre celdas, y la del RRT serpentea: obedecerla al pie de la letra obligaría a girar decenas de veces. Dos remedios:

- **Atajos con línea de vista** (*shortcutting*): desde cada punto de la ruta se salta al más lejano que se ve en línea recta sobre la rejilla inflada (**Theta*** (*Theta-star*; Nash, Daniel, Koenig y Felner, 2007) hace lo mismo durante la búsqueda: al expandir un nodo, si ve en línea recta a su abuelo lo toma como padre y así da rutas de cualquier ángulo sin un paso aparte). La ruta de A* de 8,60 m queda en **4 puntos y 8,00 m**; la del RRT baja de 9,75 a 8,07 m. Se puede iterar hasta que no mejora.
- **Curvas suaves**: sustituir las esquinas por arcos o por curvas **spline** (*spline*, curva por tramos con derivadas continuas) para que el robot no frene en cada vértice.

El suavizado debe **respetar la cinemática**. La aspiradora tiene tracción diferencial y puede girar en el sitio (con $\omega_{max}$ = 2 rad/s: un giro de 90° tarda $\tfrac{\pi/2}{2} = 0{,}79$ s), así que cualquier poligonal libre es ejecutable, solo que con paradas en las esquinas. Un auto no puede girar en el sitio: tiene un radio de giro mínimo $\rho$, y las rutas que lo respetan son arcos y rectas (**curvas de Dubins**, 1957, hacia adelante; **Reeds-Shepp**, 1990, con marcha atrás). Esos planificadores, o el A* **híbrido** (*hybrid A-star*, que busca sobre $(x, y, \theta)$ con primitivas de movimiento y se usó en el vehículo autónomo de Stanford que compitió en el Urban Challenge de 2007 de la agencia estadounidense DARPA (*Defense Advanced Research Projects Agency*)), son los que **Nav2** (*Navigation 2*, la pila de navegación de ROS 2, el sistema de software de robots del [capítulo 12](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html)) ofrece en su planificador Smac para robots que no giran en su eje. Después, quien sigue la ruta es el controlador del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html), por ejemplo la persecución pura.

## Campos potenciales y sus mínimos locales

> **Imagínalo así.** Sueltas una canica en una ladera con una colina. La canica rueda hacia el valle y rodea las colinas sin saber nada del mapa: solo siente la pendiente bajo ella. Si antes de llegar al valle cae en un hoyito, se queda ahí: la pendiente es cero y no ve que más allá hay un valle más hondo. Un campo potencial es esa ladera para un robot.

Los **campos potenciales** (*potential fields*; Khatib, 1986) hacen lo mismo. La meta es un valle (una **atracción**) y cada obstáculo una colina (una **repulsión**), y el robot baja por el gradiente:

$$
\mathbf{F}_{att} = k_{att}\,(\mathbf{q}_{meta} - \mathbf{q}), \qquad \mathbf{F}_{rep} = k_{rep}\left(\frac{1}{d} - \frac{1}{d_0}\right)\frac{1}{d^2}\,\hat{\mathbf{n}} \quad (d \lt d_0),
$$

con $d$ la distancia del borde del robot al obstáculo, $d_0$ el alcance de la repulsión y $\hat{\mathbf{n}}$ la dirección que se aleja del obstáculo. Lejos de la meta la atracción se limita a módulo $k_{att}$ (cónica, no cuadrática), para que no domine. La repulsión de Khatib es la derivada de $\tfrac12 k_{rep}\left(\tfrac{1}{d} - \tfrac{1}{d_0}\right)^2$, que crece sin límite al acercarse. Es barato, reacciona en cada ciclo y no necesita un mapa de rejilla, pero tiene un defecto de fondo.

*Diagrama: **El mínimo local de la U.** La aspiradora sale del lado izquierdo con la meta detrás del fondo de una U. Avanza hasta x = 2,45 m, donde la atracción (módulo 1,00) y la repulsión del fondo (también 1,00, con $d = 0{,}28$ m) se anulan: la fuerza total es cero y se queda ahí. A la derecha, las dos fuerzas y los valores usados.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-4))

Cuando la atracción hacia la meta y la repulsión de un obstáculo se compensan, la fuerza vale cero lejos de la meta: un **mínimo local** (*local minimum*; Koren y Borenstein, 1991, analizaron estas trampas). Una U con la boca hacia el robot lo produce con seguridad. Remedios, de menor a mayor garantía: sacudir al robot con un paso al azar; combinar el campo con una ruta global (A* decide por dónde, el campo solo esquiva lo cercano); o usar **funciones de navegación** (*navigation functions*; Rimon y Koditschek, 1992) cuyo único mínimo es la meta, a costa de conocer el mapa.

> **Laboratorio interactivo: Campos potenciales: una U en el camino y el mínimo local**
>
> La aspiradora sale de (0,7; 3,7) y la meta está en (4,2; 3,7), detrás de una U de 1 m de lado con la boca hacia la izquierda. Pulsa Iniciar con los valores de partida ($k_{att}$ = 1, $k_{rep}$ = 0,05, $d_0$ = 0,50 m, sin agitación): avanza hasta (2,45; 3,70) dentro de la U y se detiene, atascada, a los 15 s. Con el obstáculo «Ninguno», llega a la meta en 11,8 s. Con «Una pared recta» (el fondo de la U), también se atasca en (2,45; 3,70), porque la meta está justo detrás de su centro. Cambia $k_{rep}$: con 0,01 se detiene en x = 2,55 m, con 0,1 en 2,40 m y con 0,3 ni siquiera entra: se queda en 1,65 m, frenada por la boca. Cambia $k_{att}$ o $d_0$: sigue atrapada (en x = 2,37 con $k_{att}$ = 0,3 y en 2,53 con 3). Sube la agitación a 1,5 m/s (semilla 42): sale de la U y llega a la meta a los 25,9 s; con la semilla 43 tarda 67,0 s y con la 46, 106,6 s, y con 0,5 m/s sigue atascada. Un clic en el lienzo mueve la meta.
>
> Se usa en la página: https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-lab-2

## La ventana dinámica (DWA): evitar lo que se mueve

Un **planificador global** (*global planner*) como A* mira el mapa entero y tarda; si alguien cruza por delante hay que reaccionar en milisegundos. Esa es la tarea de un **planificador local** (*local planner*), y la técnica clásica es la **ventana dinámica** (*dynamic window approach*, **DWA**, de *Dynamic Window Approach*; Fox, Burgard y Thrun, 1997). No busca en el espacio de posiciones sino en el de **velocidades** $(v, \omega)$, porque un robot de tracción diferencial queda definido, a corto plazo, por esas dos.

*Diagrama: **La ventana dinámica.** En el plano de velocidades, alrededor de la velocidad actual (0,20 m/s; 0,5 rad/s) hay un rectángulo con las velocidades alcanzables en un ciclo, dado lo que aceleran los motores. A la derecha, cada pareja $(v, \omega)$ de la ventana dibuja un arco: algunos chocan, otros pasan, y se elige el que maximiza una combinación de rumbo, holgura y velocidad.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-5))

En cada ciclo se hace lo siguiente. Primero, la **ventana dinámica**: las velocidades que los motores alcanzan en el próximo intervalo $\Delta t$, $v \in [v - a_v\Delta t,\; v + a_v\Delta t]$ y $\omega \in [\omega - a_\omega\Delta t,\; \omega + a_\omega\Delta t]$, recortada a $v \le 0{,}30$ m/s y $|\omega| \le 2$ rad/s. Con $v = 0{,}20$, $\omega = 0{,}5$, $a_v = 0{,}5$ m/s², $a_\omega = 3$ rad/s² y $\Delta t = 0{,}2$ s (valores de ejemplo), queda $v \in [0{,}10;\, 0{,}30]$ y $\omega \in [-0{,}1;\, 1{,}1]$. Segundo, cada pareja se simula como un arco de círculo unos instantes hacia adelante (el uniciclo del [capítulo 3](https://aaramirez.github.io/robotica/03-cinematica-directa.html)). Tercero, se descartan las **no admisibles**: aquellas con las que el robot no alcanza a frenar antes de chocar, es decir, $v > \sqrt{2\, d\, a_v}$, con $d$ la distancia al obstáculo sobre el arco (si $d = 0{,}05$ m, $v \le 0{,}22$ m/s). Cuarto, entre las que quedan se maximiza una función

$$
G(v, \omega) = \alpha\,\mathrm{rumbo}(v, \omega) + \beta\,\mathrm{holgura}(v, \omega) + \gamma\,v,
$$

donde el rumbo premia apuntar a la meta, la holgura alejarse de obstáculos y la velocidad avanzar rápido. Los pesos $\alpha$, $\beta$, $\gamma$ son los mandos que se sintonizan. Como todo se recalcula a 20 Hz con las lecturas del lidar, lo que se mueve entra al mapa local y la maniobra cambia: DWA trata a cada obstáculo como fijo durante un ciclo, y por eso funciona con personas que caminan despacio y falla con lo que cruza muy rápido. DWA tiene también un mínimo local (se atasca en la U), así que va acompañado de un planificador global. Nav2 trae un controlador basado en esta idea y otros más modernos, como el de **MPPI** (*Model Predictive Path Integral*, control predictivo por integral de caminos), que simula miles de trayectorias al azar y promedia las de menor costo.

## Planificación de cobertura: el recorrido en bustrofedón de la aspiradora

Hasta aquí había un origen y un destino. Una aspiradora necesita lo contrario: pasar por **todos** los puntos del piso. Es la **planificación de cobertura** (*coverage path planning*; Choset, 2001, y la revisión de Galceran y Carreras, 2013). El criterio no es la ruta más corta sino qué fracción del piso queda limpia y en cuánto tiempo.

Las tres estrategias que compara este capítulo usan el mismo robot (0,30 m/s, giros a 2 rad/s), el mismo ciclo de 0,05 s y la misma medida: la fracción del piso libre (40,44 m², sin muebles) que el disco de 34 cm llegó a pisar, en una rejilla de 5 cm.

1. **Rebote al azar** (*random bounce*): la del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html). Avanza en línea recta y, al chocar, gira un ángulo al azar entre 90° y 270°. No necesita mapa ni localización. En la corrida con semilla 42 limpia 12,3 % en 1 minuto, 33,2 % en 5, 58,5 % en 10 y 76,4 % en 20. Esa corrida es afortunada: el promedio de las semillas 1 a 20 a los 10 minutos es **50,7 %** (de 27,5 a 58,0 %), el que cita el [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html), y es el que sirve para comparar.
2. **Espiral** (*spiral*): una espiral de Arquímedes hacia afuera, con 0,30 m entre vueltas, que cubre muy bien un círculo mientras no choque. Aquí arranca en el centro de la sala (1,5; 3,5) y, al chocar con algo, sigue con el rebote.
3. **Bustrofedón** (*boustrophedon*, «como giran los bueyes al arar» en griego): carriles paralelos de pared a pared, recorridos en un sentido y en el otro. Como la casa tiene muebles y puertas, se hace **por habitaciones**, una a la vez (la idea de la **descomposición celular** (*cellular decomposition*) de Choset y Pignon, 1998: partir el espacio libre en celdas que se recorren una a una): dentro de cada una, carriles horizontales cada **0,30 m**, que se parten en tramos donde un mueble corta el carril; entre tramos se viaja con A* sobre la rejilla inflada y atajos, y de una habitación a otra solo por las puertas que esa rejilla deja abiertas: del dormitorio a la cocina se vuelve por la sala, porque la puerta que los une está cerrada para el robot.

*Diagrama: **El bustrofedón de la casa.** Orden: sala, dormitorio y cocina. Dentro de cada habitación, carriles horizontales cada 0,30 m; los muebles parten los carriles en tramos y A* lleva al robot de un tramo al siguiente, y del dormitorio a la cocina vuelve por la sala. Con 34 cm de ancho y 30 cm entre carriles, cada pasada solapa 4 cm con la anterior. Termina a los 11 min 9 s con 91,6 % del piso limpio tras 165 m.* ([ver el diagrama](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-diagrama-6))

El margen de 4 cm es una cuña de seguridad: en la simulación no hay error de odometría, pero en la vida real la aspiradora se desvía unos centímetros por carril (capítulo 3 y capítulo 8), y sin solape quedarían rayas sin limpiar. El último carril del dormitorio corre pegado al muro, bajo el vano de la puerta, pero el centro del robot nunca pasa de $y = 2{,}83$ m: ninguna parte de la ruta cruza esa puerta, y las visitas a la cocina entran por la sala.

> **Laboratorio interactivo: Cobertura: rebote, espiral y bustrofedón, con la misma medida**
>
> Pulsa «Calcular las tres» (simula 20 minutos de cada una con semilla 42) y mueve el tiempo o pulsa Reproducir. Mira en la casa lo ya limpio. En esta corrida, a los 10 minutos: rebote 58,5 %, espiral 46,1 %, bustrofedón 79,2 %. A los 20: 76,4 %, 64,7 % y 91,6 %. El bustrofedón **termina** a los 11 min 9 s, con 165 m recorridos, y el techo, el piso que un robot de 34 cm puede pisar, es 96,4 %: las esquinas y los bordes de los muebles quedan fuera. La espiral chocó a los 65 s con 11,6 % limpio y siguió al azar. «Otra semilla» (de la 42 a la 49) cambia el rebote y la espiral: a los 10 minutos el rebote da 58,6 % con la 43, 46,0 % con la 44 y 40,8 % con la 45, y la espiral, 44,3 %, 55,1 % y 40,6 %; el bustrofedón no cambia, porque no usa el azar. Mira que en el dormitorio y la cocina la ruta verde nunca cruza la puerta que los une: vuelve por la sala. Cambia la separación de los carriles: con 0,20 m el bustrofedón limpia 94,4 % pero tarda 16 min 1 s; con 0,35 m, 91,8 % en 10 min 6 s; con 0,40 m, 85,4 % en 9 min 29 s; con 0,50 m, 74,3 % en 8 min 2 s, ya con rayas sin limpiar. El laboratorio solo reproduce las semillas 42 a 49: no calcula promedios.
>
> Se usa en la página: https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html#11-lab-3

La comparación enseña tres cosas. El rebote no sabe qué ha limpiado: en la corrida con semilla 42 llega a 76,4 % a los 20 minutos y sigue repitiendo zonas (recorre 276 m, 111 más que el bustrofedón, que ya terminó). La espiral es excelente localmente y mala como estrategia única: se acaba al primer choque, así que sirve de arranque. Y el bustrofedón necesita saber dónde está (el [capítulo 8](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html) y el [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html)) y tener un mapa (el [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html)): su ventaja a los 10 minutos (79,2 % contra el promedio de 50,7 % del rebote: 28,5 puntos) se compra con todo lo que construyó el curso. Contra la corrida afortunada de la semilla 42 la ventaja parece de 20,7 puntos, y por eso no se compara con una sola semilla. La espiral, con 52,1 % de promedio en esas mismas 20 semillas, tampoco tiene una ventaja clara sobre el rebote; los dos promedios se calcularon fuera del laboratorio, con el mismo código. Los modelos más baratos de aspiradoras combinan espiral, seguimiento de paredes y rebote; los que construyen un mapa recorren la casa en carriles por habitaciones, como el de aquí.

### Práctica (en la terminal): Planea con A* y cubre la casa en bustrofedón con Python

Necesitas la carpeta `robotica` con el entorno activado y `casa.py` del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html); `numpy` y `matplotlib` ya están instalados.

1. Guarda este script como `planear.py`:

```
"""planear.py: A* sobre la rejilla de la casa y cobertura en bustrofedón, con las mismas cifras que los laboratorios.

Uso:
    python planear.py    imprime los números y guarda planear.png
Necesita casa.py (capítulo 1) en la misma carpeta.
"""
import heapq
import math

import numpy as np

from casa import CASA, CELDA, ROBOT, rejilla, segmentos

R = ROBOT["radio"]
V, W = ROBOT["v_max"], ROBOT["w_max"]
DT = 0.05
C5 = 0.05                       # rejilla de 5 cm para medir el piso limpio
NX5, NY5 = 160, 120

# ---------- A* sobre la rejilla inflada ----------
def celda(x, y, ny, nx):
    return min(ny - 1, max(0, int(y / CELDA))), min(nx - 1, max(0, int(x / CELDA)))

def astar(g, a, b, peso=1.0):
    """8 vecinos, costo 0,1 m recto y 0,1·√2 m en diagonal, sin cortar esquinas; peso 0 = Dijkstra.
    Devuelve (ruta en metros, largo, celdas expandidas, lista de celdas expandidas) o (None, inf, ..)."""
    ny, nx = g.shape
    (sj, si), (tj, ti) = celda(*a, ny, nx), celda(*b, ny, nx)
    if g[sj, si] or g[tj, ti]:
        return None, math.inf, 0, []
    costo = {(sj, si): 0.0}
    padre = {}
    cerrada = set()
    abierta = [(peso * math.hypot(si - ti, sj - tj) * CELDA, 0, (sj, si))]
    orden = 1
    expandidas = []
    while abierta:
        _, _, u = heapq.heappop(abierta)
        if u in cerrada:
            continue
        cerrada.add(u)
        expandidas.append(u)
        if u == (tj, ti):
            break
        uj, ui = u
        for dj in (-1, 0, 1):
            for di in (-1, 0, 1):
                if not di and not dj:
                    continue
                vj, vi = uj + dj, ui + di
                if not (0 <= vj < ny and 0 <= vi < nx) or g[vj, vi] or (vj, vi) in cerrada:
                    continue
                if di and dj and (g[uj, vi] or g[vj, ui]):
                    continue                    # no se corta una esquina
                c = costo[u] + (math.sqrt(2) if di and dj else 1.0) * CELDA
                if c < costo.get((vj, vi), math.inf):
                    costo[(vj, vi)] = c
                    padre[(vj, vi)] = u
                    h = peso * math.hypot(vi - ti, vj - tj) * CELDA
                    heapq.heappush(abierta, (c + h, orden, (vj, vi)))
                    orden += 1
    if (tj, ti) not in costo:
        return None, math.inf, len(expandidas), expandidas
    ruta, u = [], (tj, ti)
    while True:
        ruta.append(((u[1] + 0.5) * CELDA, (u[0] + 0.5) * CELDA))
        if u == (sj, si):
            break
        u = padre[u]
    return ruta[::-1], costo[(tj, ti)], len(expandidas), expandidas

def libre_en(g, x, y):
    ny, nx = g.shape
    if not (0 <= x < nx * CELDA and 0 <= y < ny * CELDA):
        return False
    return g[int(y / CELDA), int(x / CELDA)] == 0

def tramo_libre(g, a, b):
    n = max(1, math.ceil(math.hypot(b[0] - a[0], b[1] - a[1]) / 0.02))
    return all(libre_en(g, a[0] + (b[0] - a[0]) * k / n, a[1] + (b[1] - a[1]) * k / n) for k in range(n + 1))

def suavizar(g, ruta):
    """Atajos voraces: desde cada punto, salta al más lejano que se ve en línea recta."""
    out, i = [ruta[0]], 0
    while i < len(ruta) - 1:
        j = len(ruta) - 1
        while j > i + 1 and not tramo_libre(g, ruta[i], ruta[j]):
            j -= 1
        out.append(ruta[j])
        i = j
    return out

# ---------- bustrofedón ----------
SEGS = segmentos()

def libre_c(x, y):
    """¿Puede estar el centro del robot en (x, y)? A más de un radio de toda pared y todo mueble."""
    for a, b, c, d in CASA["muebles"].values():
        if a <= x <= c and b <= y <= d:
            return False
    x1, y1, x2, y2 = SEGS.T
    ex, ey = x2 - x1, y2 - y1
    t = np.clip(((x - x1) * ex + (y - y1) * ey) / (ex * ex + ey * ey), 0, 1)
    return bool((np.hypot(x - x1 - t * ex, y - y1 - t * ey) >= R - 1e-6).all())

HABITACIONES = {"sala": (0, 0, 5, 6), "dormitorio": (5, 0, 8, 3), "cocina": (5, 3, 8, 6)}

def plan_bustrofedon(g, sep=0.30):
    """Lista de puntos por visitar: habitación por habitación, carriles horizontales cada `sep` metros."""
    wp = [(CASA["base"][0], CASA["base"][1] + 0.05)]

    def sala_de(p):
        return "sala" if p[0] < 5 else ("dormitorio" if p[1] < 3 else "cocina")

    ny, nx = g.shape
    zona = {}                                    # celdas libres alcanzables dentro de cada habitación
    for nombre, (x0, y0, x1, y1), semilla in zip(HABITACIONES, HABITACIONES.values(), ((1.0, 3.0), (5.5, 1.5), (5.5, 4.0))):
        pend, visto = [celda(*semilla, ny, nx)], set()
        while pend:
            j, i = pend.pop()
            if (j, i) in visto or not (x0 <= (i + 0.5) * CELDA <= x1 and y0 <= (j + 0.5) * CELDA <= y1) or g[j, i]:
                continue
            visto.add((j, i))
            pend.extend(((j + 1, i), (j - 1, i), (j, i + 1), (j, i - 1)))
        zona[nombre] = np.array(sorted(visto))

    def cerca(p):                                # celda libre más cercana de la MISMA habitación (el carril roza la pared)
        cs = zona[sala_de(p)]
        if libre_en(g, *p) and any((cs == celda(*p, ny, nx)).all(axis=1)):
            return p
        d = np.hypot((cs[:, 1] + 0.5) * CELDA - p[0], (cs[:, 0] + 0.5) * CELDA - p[1])
        k = np.argmin(d)
        return ((cs[k, 1] + 0.5) * CELDA, (cs[k, 0] + 0.5) * CELDA)

    def enlace(a, b):
        d = math.hypot(b[0] - a[0], b[1] - a[1])
        if d < 1e-6:
            return
        n = math.ceil(d / 0.02)
        if sala_de(a) == sala_de(b) and all(libre_c(a[0] + (b[0] - a[0]) * k / n, a[1] + (b[1] - a[1]) * k / n) for k in range(n + 1)):
            wp.append(b)                         # en línea recta, dentro de la misma habitación
            return
        a2, b2 = cerca(a), cerca(b)
        ruta = suavizar(g, astar(g, a2, b2)[0])   # si no, A* por las puertas y atajos
        wp.append(a2)
        wp.extend(ruta[1:-1])
        wp.extend([b2, b])

    carriles = []
    for x0, y0, x1, y1 in HABITACIONES.values():
        ys = list(np.arange(y0 + R, y1 - R + 1e-9, sep))
        if y1 - R - ys[-1] > 0.01:
            ys.append(y1 - R)
        for k, y in enumerate(ys):
            tramos, ini = [], None
            xs = np.arange(x0 + R, x1 - R + 1e-9, 0.01)
            for i, x in enumerate(xs):
                ok = libre_c(x, y)
                if ok and ini is None:
                    ini = x
                if ini is not None and (not ok or i == len(xs) - 1):
                    fin = x if ok else xs[i - 1]
                    if fin - ini > 0.02:
                        tramos.append((ini, fin))
                    ini = None
            carriles.append((y, [(b, a) for a, b in tramos[::-1]] if k % 2 else tramos))
    for y, tramos in carriles:
        for a, b in tramos:
            enlace(wp[-1], (a, y))
            enlace(wp[-1], (b, y))
    return wp

def recorrer(wp, tope=1e9):
    """Sigue los puntos: gira en el sitio si el cambio de rumbo pasa de 20°, avanza a 0,30 m/s y marca el piso que pisa.
    Devuelve (piso libre, piso limpio, segundos, metros, % limpio cada 60 s)."""
    libre = np.ones((NY5, NX5), dtype=bool)
    for a, b, c, d in CASA["muebles"].values():
        i0, i1, j0, j1 = int(a / C5), int(c / C5), int(b / C5), int(d / C5)
        libre[j0:j1, i0:i1] = False
    cx = (np.arange(NX5) + 0.5) * C5            # el centro de cada celda de 5 cm
    cy = (np.arange(NY5) + 0.5) * C5
    limpio = np.zeros((NY5, NX5), dtype=bool)
    p, th, pasos, metros, serie, siguiente = np.array(wp[0]), math.pi / 2, 0, 0.0, [0.0], 60
    total = libre.sum()

    def marcar(q):
        i0, i1 = max(0, int((q[0] - R) / C5)), min(NX5, int((q[0] + R) / C5) + 2)
        j0, j1 = max(0, int((q[1] - R) / C5)), min(NY5, int((q[1] + R) / C5) + 2)
        d = np.hypot(cx[None, i0:i1] - q[0], cy[j0:j1, None] - q[1])
        limpio[j0:j1, i0:i1] |= d <= R

    marcar(p)
    for q in wp[1:]:
        q = np.array(q)
        d = float(np.hypot(*(q - p)))
        if d < 1e-6:
            continue
        nuevo = math.atan2(q[1] - p[1], q[0] - p[0])
        dth = math.atan2(math.sin(nuevo - th), math.cos(nuevo - th))
        if abs(dth) > 0.35:
            pasos += math.ceil(abs(dth) / (W * DT) - 1e-9)
        th = nuevo
        n = math.ceil(d / (V * DT) - 1e-9)
        for k in range(1, n + 1):
            marcar(p + (q - p) * min(1.0, k * V * DT / d))
            pasos += 1
            if pasos * DT >= siguiente:
                serie.append(100 * (limpio & libre).sum() / total)
                siguiente += 60
        p, metros = q, metros + d
        if pasos * DT >= tope:
            break
    return libre, limpio, pasos * DT, metros, serie

if __name__ == "__main__":
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    from matplotlib.patches import Rectangle

    g = rejilla(R)
    meta = (6.5, 4.5)
    print(f"Rejilla inflada con el radio del robot: {int((g == 0).sum())} celdas libres")
    resultados = {}
    for nombre, peso in (("Dijkstra (peso 0)", 0.0), ("A* (peso 1)", 1.0), ("A* voraz (peso 3)", 3.0)):
        ruta, largo, n, exp = astar(g, CASA["base"][:2], meta, peso)
        resultados[peso] = (ruta, exp)
        print(f"{nombre}: {n} celdas expandidas, ruta de {largo:.2f} m")
    ruta = resultados[1.0][0]
    suave = suavizar(g, ruta)
    largo_suave = sum(math.dist(suave[k], suave[k + 1]) for k in range(len(suave) - 1))
    print(f"A* suavizado: {len(suave)} puntos, {largo_suave:.2f} m")

    wp = plan_bustrofedon(g)
    libre, limpio, seg, metros, serie = recorrer(wp)
    final = 100 * (limpio & libre).sum() / libre.sum()
    for minuto in (1, 5, 10):
        if minuto < len(serie):
            print(f"Bustrofedón a los {minuto} min: {serie[minuto]:.1f} % del piso limpio")
    print(f"Bustrofedón: termina a los {int(seg // 60)} min {int(seg % 60)} s, {metros:.0f} m recorridos, {final:.1f} % del piso limpio")

    fig, ejes = plt.subplots(1, 2, figsize=(14, 5.4))
    for ax in ejes:
        for a, b, c, d in CASA["muebles"].values():
            ax.add_patch(Rectangle((a, b), c - a, d - b, color="#c9c2b4"))
        for x1, y1, x2, y2 in CASA["paredes"]:
            ax.plot([x1, x2], [y1, y2], color="#333", lw=3)
        ax.set_xlim(-0.2, 8.2)
        ax.set_ylim(-0.2, 6.2)
        ax.set_aspect("equal")
    ex = np.array([(i + 0.5) * CELDA for j, i in resultados[1.0][1]])
    ey = np.array([(j + 0.5) * CELDA for j, i in resultados[1.0][1]])
    ejes[0].scatter(ex, ey, s=4, color="#9bb7ee")
    ejes[0].plot(*zip(*ruta), color="#2a9d5c", lw=2)
    ejes[0].set_title("A*: celdas expandidas y ruta")
    ejes[1].imshow((limpio & libre), origin="lower", extent=(0, 8, 0, 6), cmap="Blues", alpha=0.5)
    ejes[1].plot(*zip(*wp), color="#2a9d5c", lw=0.8)
    ejes[1].set_title("Bustrofedón por habitaciones")
    fig.savefig("planear.png", dpi=100, bbox_inches="tight")
    print("Listo: planear.png")
```

2. Con el entorno activado, ejecútalo:

```
python planear.py
```

3. Abre `planear.png`: a la izquierda las celdas que expandió A* y su ruta, a la derecha el piso limpio y la ruta del bustrofedón. Cambia `sep=0.30` en la definición de `plan_bustrofedon` a `0.40` y a `0.20` y vuelve a ejecutar. Cambia el `peso` de `A* voraz` de 3.0 a 2.0.

**Qué observar:** el script imprime 2.891 celdas libres; Dijkstra con **2.601** celdas expandidas, A* con **1.491** y la versión voraz con **75**, las tres con ruta de **8,60 m**, y el suavizado con 4 puntos y 8,00 m. Del bustrofedón imprime 12,3 % a 1 minuto, 47,4 % a 5, **79,2 % a 10** y, al terminar, 11 min 9 s, 165 m y **91,6 %**: son las mismas cifras del laboratorio. Con peso 2.0 la ruta pasa a 8,89 m con 95 celdas; con carriles cada 0,40 m el bustrofedón termina antes (9 min 28 s) pero deja rayas (85,6 %), y a 0,20 m limpia más (94,5 %) y tarda un 44 % más (16 min).

> **Un caso real.** **Una aspiradora que se acuerda de la casa.** Un fabricante de robots de limpieza de la región vende dos modelos: uno sin mapa, que rebota, y uno con lidar que dibuja la casa la primera vez que recorre. El segundo divide el mapa en habitaciones, las limpia una a una en carriles, vuelve a la base a cargarse cuando le queda poca batería y, cuando está llena, **retoma donde se quedó**. Eso lo hacen la localización (en qué punto del mapa está), la cobertura (qué falta limpiar) y A* (cómo volver a la base). Lo que más pesa para el cliente no es el algoritmo sino cosas como no quedarse atascado bajo un mueble y esquivar un cable en el piso: casos que el mapa no tenía y que el planificador local debe resolver. Por eso el equipo mide el porcentaje de la casa limpiada en una prueba con muebles movidos, no solo en el plano ideal.

## La idea clave

Planear es una **búsqueda** tras un truco: el **espacio de configuraciones** reduce al robot de 34 cm a un punto inflando los obstáculos 0,17 m (de 3.712 a 2.891 celdas libres). Sobre la rejilla, **A*** ordena por $f = g + h$ y, con una heurística admisible, da la ruta óptima explorando mucho menos que Dijkstra (1.491 celdas frente a 2.601, 8,60 m en las dos). Los **planificadores por muestreo** (RRT, RRT*) cambian completitud y optimalidad exactas por escalar a muchas dimensiones, y la ruta se **suaviza** respetando lo que el robot sí puede hacer. Los **campos potenciales** y la **ventana dinámica** reaccionan en cada ciclo, pero son locales: se atascan en mínimos como la U y necesitan una ruta global que los guíe. Y cubrir la casa es otro problema: no la ruta más corta sino pasar por todo, y el **bustrofedón** por habitaciones llega a 79,2 % a los 10 minutos y a 91,6 % al terminar, a los 11 min 9 s, mientras el rebote del capítulo 1 promedia 50,7 % a los 10 minutos (76,4 % a los 20 en su corrida con semilla 42). Planear en el espacio de configuraciones convierte al robot en un punto y al problema en una búsqueda.

## Pruébate

### Pruébate

- **La silla mide 0,45 × 0,45 m y el robot tiene 0,17 m de radio. ¿Cuánto mide la silla inflada y por qué se infla?**
  Respuesta: $0{,}45 + 2 \cdot 0{,}17 = 0{,}79$ m por lado, con las esquinas redondeadas. Se infla para que el planificador pueda tratar al robot como un punto: si el centro queda fuera de la silla inflada, el disco del robot no toca la silla.
- **¿Qué pasa con A* si la heurística es $h = 0$ y qué pasa si sobrestima?**
  Respuesta: Con $h = 0$, A* es Dijkstra: óptimo pero explora más (2.601 celdas contra 1.491 en la casa). Si $h$ sobrestima (no es admisible), A* ya no garantiza la ruta óptima: puede devolver una más larga, como con peso 2 (8,89 m en lugar de 8,60 m).
- **Con peso $w = 2$ la ruta de A* mide 8,89 m y la óptima 8,60 m. ¿Se cumple la garantía del A* con peso?**
  Respuesta: Sí: la garantía es que la ruta no pase de $w$ veces la óptima, es decir, 17,2 m; la ruta mide 1,03 veces la óptima.
- **El RRT halló una ruta de 9,75 m y A* una de 8,60 m. ¿RRT es peor? ¿Y RRT*?**
  Respuesta: RRT no optimiza: devuelve la primera ruta que encuentra. RRT* sigue mejorando el árbol y con 3.000 iteraciones llega a 7,94 m, menos que A* sobre la rejilla (que solo se mueve en 8 direcciones); la cota inferior es la recta de 7,32 m.
- **La aspiradora se detiene a 0,45 m del fondo de una U con la meta del otro lado. ¿Qué pasó y cómo se sale?**
  Respuesta: Un mínimo local: a esa distancia la atracción hacia la meta y la repulsión del fondo se anulan y el gradiente vale cero. Se sale con agitación al azar, combinando con una ruta global o con una función de navegación sin mínimos locales.
- **Con $v = 0{,}20$ m/s, $a_v = 0{,}5$ m/s² y $\Delta t = 0{,}2$ s, ¿qué velocidades lineales contiene la ventana dinámica, y cuál es la máxima admisible si el obstáculo del arco está a 0,05 m?**
  Respuesta: La ventana va de $0{,}20 - 0{,}1 = 0{,}10$ a $0{,}30$ m/s. La admisible cumple $v \le \sqrt{2 \cdot 0{,}05 \cdot 0{,}5} = 0{,}22$ m/s.
- **La puerta entre el dormitorio y la cocina mide 1 m, pero el planificador la da por cerrada. ¿Por qué?**
  Respuesta: Entre la cama y el muro quedan 0,40 m; inflados 0,17 m por lado queda $0{,}40 - 2 \cdot 0{,}17 = 0{,}06$ m, menos que una celda de 10 cm, y la rejilla la marca ocupada. Para ir de la cocina al dormitorio la ruta vuelve por la sala.
- **En el dormitorio (3 m de alto), ¿cuántos carriles de 0,30 m necesita el bustrofedón?**
  Respuesta: El centro del robot se mueve entre 0,17 y 2,83 m, un tramo de 2,66 m. Con 0,30 m entre carriles caben 9 carriles (de 0,17 a 2,57 m), y el borde del último llega a 2,74 m; para cubrir hasta la pared hace falta un décimo, en 2,83 m: 10 carriles.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **planificador de frente de onda** (*wavefront planner*), un campo de distancias a la meta calculado sobre la rejilla, y por qué se parece a una función de navegación sin mínimos locales?
   Pista: busca «wavefront planner grid distance transform».
2. ¿Cómo hacen **D* Lite** y los planificadores incrementales para replanear rápido cuando el mapa cambia, sin recomenzar A* desde cero?
   Pista: busca «D* Lite Koenig Likhachev».
3. ¿Qué diferencia hay entre un obstáculo que se mueve y uno fijo para un planificador, y qué son los **obstáculos de velocidad** (*velocity obstacles*) de Fiorini y Shiller?
4. ¿Cómo plantea Nav2 el **costmap** (mapa de costos) con capas y por qué infla los obstáculos en dos pasos (el radio del robot y un decaimiento)?
   Pista: busca «Nav2 costmap inflation layer».
5. Cuando un obstáculo parte una celda del bustrofedón en dos y luego se reúnen, ¿cómo ordena el método de Choset y Pignon las celdas para recorrerlas una sola vez?
   Pista: busca «boustrophedon cellular decomposition Reeb graph».
6. ¿Cómo hace RRT-Connect para crecer dos árboles, uno desde la salida y otro desde la meta, y por qué en un brazo lo más caro suele ser comprobar choques y no crecer el árbol?
   Pista: busca «RRT-Connect Kuffner LaValle collision checking».

## Para saber más

### Para saber más

- [LaValle, Planning Algorithms (2006)](https://lavalle.pl/planning/) · el libro de referencia de la planificación, gratis, en inglés (el capítulo 5 es de los planificadores por muestreo)
- [Lynch y Park, Modern Robotics](https://modernrobotics.org/) · el capítulo 10, de planificación de movimiento, con espacio de configuraciones, A* y RRT, en inglés
- [Introducción a A* de Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html) · diagramas interactivos de Dijkstra, la búsqueda voraz y A*, en inglés
- [Karaman y Frazzoli, «Sampling-based Algorithms for Optimal Motion Planning» (RRT*, 2011)](https://arxiv.org/abs/1105.1186) · el artículo que demuestra la optimalidad asintótica, en inglés
- [Fox, Burgard y Thrun, «The Dynamic Window Approach to Collision Avoidance» (1997)](https://www.ri.cmu.edu/pub_files/pub1/fox_dieter_1997_1/fox_dieter_1997_1.pdf) · el artículo original de la ventana dinámica, en inglés
- [Galceran y Carreras, «A survey on coverage path planning for robotics» (2013)](https://doi.org/10.1016/j.robot.2013.09.004) · revisión de estrategias de cobertura, en inglés
- [Choset, «Coverage for robotics: a survey of recent results» (2001)](https://doi.org/10.1023/A:1016639210559) · la descomposición celular y el bustrofedón, en inglés
- [OMPL, la biblioteca abierta de planificación de movimiento](https://ompl.kavrakilab.org/) · las implementaciones de PRM, RRT y RRT* que usan MoveIt y otros sistemas, en inglés
- [Documentación de Nav2](https://docs.nav2.org/) · la pila de navegación de ROS 2: planificadores, controladores y mapas de costos, en inglés

---

# ROS y los robots reales

*Hasta aquí la aspiradora fue una colección de ideas y de laboratorios sueltos: un lidar, una odometría, un filtro, un mapa, un planificador. Este capítulo la arma como la arman en la vida real: siete programas pequeños, los nodos, que no se conocen entre sí y se hablan por mensajes con nombre, sobre ROS 2. Verás por qué un robot necesita un middleware, qué son los nodos, los temas, los servicios y las acciones, cómo tf2 mantiene el árbol de marcos del capítulo 2 en vivo, cómo la pila Nav2 junta el mapa, la localización, el planificador y el controlador de los capítulos anteriores, y qué cambia cuando se pasa del simulador al robot de verdad. Sin Docker: o corre en el navegador, o con Python, o con ROS 2 instalado sin contenedores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué un *middleware*: muchos procesos que se hablan

> **Imagínalo así.** Una oficina pequeña funciona con llamadas directas: con cinco personas hay diez pares posibles y se maneja; con cincuenta hay 1.225. Las empresas resuelven eso con un tablón de anuncios: quien tiene algo que decir lo publica con un título, y quien lo necesita se suscribe al título, sin saber quién escribe ni quién lee. Un *middleware* (en español, «capa intermedia» o «programa intermediario») es ese tablón para programas.

Un robot real es un **sistema distribuido** (*distributed system*): varios programas que corren a la vez, a ritmos distintos, a veces en computadoras distintas, y que no deben esperarse unos a otros. El lidar entrega 5 barridos por segundo, la odometría 20 posiciones por segundo, el planificador una ruta por segundo y el controlador una orden cada 50 ms. En un solo programa con un bucle, un planificador que a veces tarda 200 ms retrasaría el control y la aspiradora se saldría de su ruta. Los fundamentos están en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html).

Con $N$ programas que hablan todos con todos hay $N(N-1)/2$ conexiones: 10 con 5 y 45 con 10. Con un bus hay $N$.

*Diagrama: **Con y sin middleware.** A la izquierda, cinco procesos del robot conectados todos con todos: 10 conexiones, cada una con su formato. A la derecha, los mismos cinco conectados a un bus de temas: 5 conexiones, y un sexto proceso agrega una sola. El middleware descubre quién publica y quién escucha, serializa los mensajes, los reparte y aplica la calidad de servicio.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-1))

Lo que un *middleware* hace por el robot:

- **Descubrimiento** (*discovery*): un nodo que arranca encuentra solo a los que publican y escuchan lo que le interesa.
- **Serialización**: convierte un mensaje, como un barrido de 360 distancias, en bytes que viajan por un cable o por la memoria compartida y los vuelve a armar del otro lado, aunque un nodo esté escrito en C++ y el otro en Python.
- **Reparto y calidad de servicio**: decide qué se garantiza (que llegue todo o que llegue lo último), cuánto se guarda y cuánto se espera.
- **Tiempo**: un reloj común, útil para repetir una grabación como si fuera en vivo.

**ROS** (*Robot Operating System*) nació en 2007 en Stanford y en Willow Garage y publicó su primera distribución, Box Turtle, en 2010. A pesar del nombre no es un sistema operativo: son bibliotecas, herramientas y convenciones sobre Linux, Windows y macOS. Su primera versión dependía de un proceso central, el *master*, un punto de falla, y no pensaba en varios robots ni en tiempo real. **ROS 2** rehízo la base sobre un estándar industrial de comunicación, **DDS** (*Data Distribution Service*), y su primera distribución estable, Ardent Apalone, salió en diciembre de 2017 ([«Why ROS 2?»](https://design.ros2.org/articles/why_ros2.html) cuenta las razones).

La capa que habla con DDS se llama RMW (*ROS middleware interface*, la interfaz entre ROS 2 y el DDS que se use) y se puede cambiar sin tocar los nodos: según la documentación actual, el predeterminado es Fast DDS (de eProsima) y se pueden instalar otros, como Cyclone DDS (de la Fundación Eclipse) y Zenoh (un protocolo liviano, también de la Fundación Eclipse). Una distribución de ROS 2 es un conjunto versionado de paquetes, como una de Linux. Las que importan hoy, de la tabla oficial de [docs.ros.org](https://docs.ros.org/en/rolling/Releases.html), con **LTS** (*long term support*, soporte de largo plazo) marcando las de cinco años:

| Distribución | Salió | Soporte hasta |
|---|---|---|
| Humble Hawksbill (LTS) | mayo de 2022 | mayo de 2027 |
| Jazzy Jalisco (LTS) | mayo de 2024 | mayo de 2029 |
| Kilted Kaiju | mayo de 2025 | noviembre de 2026 (ya terminó) |
| **Lyrical Luth (LTS)** | **22 de mayo de 2026** | **mayo de 2031** |

Lyrical Luth es la LTS vigente al escribir este capítulo (diciembre de 2026) y la que usan las prácticas. Más adelante, mira la tabla oficial: solo cambia el nombre de la distribución.

## ROS 2: nodos, temas, servicios y acciones

> **Imagínalo así.** Una cocina de restaurante. Un cocinero canta «¡pedido listo!» y lo oye quien esté cerca, sin saber quién (un **tema**). Otro le pregunta a la bodega «¿hay cebolla?» y espera un sí o un no (un **servicio**). El jefe pide «prepárame el menú de la mesa 5», recibe avisos («ya está la entrada») hasta que se lo entregan y puede cancelar a mitad (una **acción**).

Los bloques de un sistema ROS 2:

- **Nodo** (*node*): un proceso que hace una sola cosa. Los de la aspiradora son siete: `lidar`, `odometria`, `amcl`, `planificador`, `controlador`, `motores` y `mapa`.
- **Tema** (*topic*): un canal con nombre y tipo de mensaje. Muchos publican y muchos se suscriben (*publish/subscribe*), sin respuesta; es para flujos continuos.
- **Mensaje** (*message*): el dato que viaja, con estructura fija, por ejemplo `sensor_msgs/msg/LaserScan`.
- **Servicio** (*service*): una pregunta con una respuesta, en la que el cliente espera: pedir el mapa, borrar los costos.
- **Acción** (*action*): una tarea larga que da avances y se puede cancelar: ir a la cocina.
- **Parámetro** (*parameter*): un valor que se cambia sin recompilar, como la distancia de anticipación del controlador.

*Diagrama: **Tres formas de hablar.** Tema: el lidar publica `/scan` a 5 Hz y quien quiera, como `amcl`, se suscribe; nadie responde. Servicio: el cliente pregunta y espera la respuesta única del servidor. Acción: el cliente manda una meta («ir a la cocina»), el servidor la acepta, envía avances periódicos, termina con un resultado y puede ser cancelado.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-3))

### La aspiradora, convertida en un grafo

Cada pieza que se construyó en el curso es un nodo, y cada flecha entre ellas, un tema. Los nombres son los estándar de ROS:

| Tema | Tipo | Ritmo | Publica | Escuchan |
|---|---|---|---|---|
| `/scan` | `sensor_msgs/msg/LaserScan` | 5 Hz | `lidar` | `amcl` |
| `/odom` | `nav_msgs/msg/Odometry` | 20 Hz | `odometria` | `controlador` |
| `/tf` | `tf2_msgs/msg/TFMessage` | 20 Hz + 5 Hz | `odometria` y `amcl` | `amcl`, `planificador`, `controlador` |
| `/map` | `nav_msgs/msg/OccupancyGrid` | una vez | `mapa` | `amcl`, `planificador` |
| `/plan` | `nav_msgs/msg/Path` | 1 Hz | `planificador` | `controlador` |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | 20 Hz | `controlador` | `motores` |
| `/encoders` | `std_msgs/msg/Int32MultiArray` | 20 Hz | `motores` | `odometria` |

`/scan`, `/odom`, `/cmd_vel`, `/map` y `/tf` son los nombres estándar de todo el ecosistema; `/encoders` y `/plan` son del curso. (`amcl` lee la odometría de `/tf`, no de `/odom`: así lo hace Nav2.)

*Diagrama: **El grafo de ROS de la aspiradora.** Las elipses son nodos y las etiquetas, temas con su ritmo. El camino sensor → estimación → decisión → orden recorre `lidar` y `odometria` → `amcl` → `planificador` → `controlador` → `motores`, y el ciclo se cierra por el mundo físico: lo que hacen los motores cambia lo que miden los encoders y el lidar.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-2))

Cada mensaje se puede mirar entero con `ros2 interface show`. El de `/scan`, `sensor_msgs/msg/LaserScan`, tiene `header` (marca de tiempo y marco de referencia), `angle_min`, `angle_max`, `angle_increment`, `time_increment`, `scan_time`, `range_min`, `range_max`, `ranges` e `intensities`. Con el lidar de la aspiradora, `angle_increment` es $2\pi/360 = 0{,}01745$ rad (un grado), `scan_time` es 0,2 s y `time_increment` vale $0{,}2/360 = 0{,}000556$ s. `ranges` son 360 números de 32 bits: 1.440 bytes por barrido, unos 7 kB por segundo a 5 Hz. El mapa, un `OccupancyGrid` con `resolution` 0,1, `width` 80 y `height` 60, lleva 4.800 celdas de un byte con la probabilidad de 0 a 100 (y −1 para lo desconocido): el mapa del [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html).

### Calidad de servicio: no todos los temas son iguales

Un tema lleva una **calidad de servicio** (*quality of service*, QoS) que el publicador y el suscriptor deben acordar (ser compatibles). Dos reglas importan en la aspiradora:

- **Confiabilidad**: `reliable` reintenta hasta que el mensaje llega; `best effort` envía y sigue. `/scan` usa `best effort` (el perfil `sensor data`): un barrido perdido a 5 Hz no importa, y uno reenviado llegaría viejo.
- **Durabilidad**: `volatile` solo entrega a quien ya escucha; `transient local` guarda el último mensaje para quien llegue tarde. El mapa se publica **una sola vez**, así que `/map` usa `transient local`. En el laboratorio, `/map` muestra «1 mensaje (latched)» y se entrega a un suscriptor nuevo al conectarlo.

Si el publicador ofrece `best effort` y el suscriptor pide `reliable`, no se conectan y, por lo general, nadie lo avisa: la causa más común de «el nodo está vivo pero no recibe nada». El renombrado del laboratorio muestra el mismo silencio: dos nodos activos que no se hablan porque difieren en el nombre.

> **Laboratorio interactivo: El grafo de ROS de la aspiradora: conecta los nodos y mira fluir los mensajes**
>
> El laboratorio dibuja los siete nodos, los siete temas y las diez suscripciones con las que se arma la aspiradora; los puntos que viajan son mensajes (la simulación va a una fracción del tiempo real para que se vean). Como en Nav2, `amcl` toma la odometría de `/tf` (`odom → base_link`), no del tema `/odom`. Arranca con todo conectado y en pausa. Pulsa «Iniciar»: los siete nodos pasan a verde, la lectura dice «7 de 7 nodos activos» y, al inspeccionar cada tema, mide **5,0 Hz** en `/scan`, **20,0 Hz** en `/odom`, `/cmd_vel` y `/encoders`, **1,0 Hz** en `/plan` y **25,0 Hz** en `/tf` (20 de la odometría más 5 de `amcl`, dos publicadores en un mismo tema); `/map` muestra un solo mensaje. Un nodo se pone verde solo cuando le llegan todas sus entradas. Pulsa «Desconectar todo»: quedan activos solo 2 de 7 (el lidar y el mapa, que no esperan nada). Con «Siguiente conexión» conecta una suscripción a la vez, de a 3 s de simulación: la odometría se activa con la primera, `amcl` con la cuarta (4 de 7), el planificador con la sexta (5 de 7), el controlador con la novena (6 de 7) y los motores con la décima: 7 de 7 y «la aspiradora se mueve». Cambia el ritmo del lidar a 10 Hz y `/scan` mide 10,0 Hz (y `/tf`, 30,0). Elige que el controlador publique en `/cmd_vel_nav`: el nodo `motores` queda esperando `/cmd_vel`, 6 de 7 activos y la aspiradora quieta, sin ningún error a la vista: los nombres no coinciden y el mensaje se pierde.
>
> Se usa en la página: https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-lab-1

### Un nodo, por dentro

Un nodo en Python con `rclpy` (*ROS client library for Python*, la biblioteca de ROS 2 para Python) es corto. Este publica un contador cada 0,2 s (la forma del [tutorial oficial](https://docs.ros.org/en/lyrical/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html); aquí solo se ve la forma, no es una práctica):

```
import rclpy
from rclpy.node import Node
from std_msgs.msg import Int32

class Contador(Node):
    def __init__(self):
        super().__init__("contador")
        self.pub = self.create_publisher(Int32, "/cuenta", 10)   # tema, profundidad de la cola
        self.n = 0
        self.create_timer(0.2, self.tic)                        # 5 Hz

    def tic(self):
        self.pub.publish(Int32(data=self.n))
        self.n += 1

rclpy.init()
rclpy.spin(Contador())
```

Lo importante: el nodo no sabe quién escucha `/cuenta`; mañana se puede agregar un suscriptor en otra computadora sin cambiar una línea. Cuando los nodos son muchos, un **archivo de lanzamiento** (*launch file*) los arranca con sus parámetros y sus renombrados de temas (*remapping*).

### Práctica (en la terminal): Mensajes con la forma de LaserScan, sin instalar ROS

Es la salida para quien aún no puede instalar ROS 2. Necesitas la carpeta `robotica` con el entorno activado y `casa.py` del [capítulo 1](https://aaramirez.github.io/robotica/01-que-es-un-robot.html). El script imita al nodo `lidar`: la aspiradora sale de la base, avanza a 0,2 m/s y publica un barrido cada 0,2 s con los campos de un `sensor_msgs/msg/LaserScan`.

1. Guarda este script como `scan_falso.py`:

```
"""scan_falso.py: mensajes con la forma de sensor_msgs/msg/LaserScan, sin instalar ROS.

La aspiradora sale de la base mirando a +y, avanza a 0,2 m/s y su lidar publica a 5 Hz, como el
nodo `lidar` del capítulo. Cada mensaje tiene los mismos campos que el LaserScan de ROS 2.
Uso:
    python scan_falso.py             # 6 mensajes (1,2 s de recorrido), resumidos
    python scan_falso.py --completo  # imprime también los 360 rangos
Necesita casa.py (capítulo 1) en la misma carpeta.
"""
import math
import sys

import numpy as np

from casa import CASA, ROBOT, lidar, mover, segmentos

HZ_LIDAR = ROBOT["lidar"]["hz"]  # 5 barridos por segundo
RAYOS = ROBOT["lidar"]["rayos"]  # 360

def laserscan(pose, t, rng):
    """Un mensaje con los campos de sensor_msgs/msg/LaserScan."""
    segundos = int(t)
    nanosegundos = int(round((t - segundos) * 1e9))
    return {
        "header": {"stamp": {"sec": segundos, "nanosec": nanosegundos}, "frame_id": "laser"},
        "angle_min": 0.0,
        "angle_max": 2 * math.pi * (RAYOS - 1) / RAYOS,
        "angle_increment": 2 * math.pi / RAYOS,
        "time_increment": 1.0 / (HZ_LIDAR * RAYOS),
        "scan_time": 1.0 / HZ_LIDAR,
        "range_min": ROBOT["lidar"]["r_min"],
        "range_max": ROBOT["lidar"]["r_max"],
        "ranges": lidar(pose, segs, rng),
        "intensities": [],
    }

def mostrar(msg, completo):
    h = msg["header"]
    print("---")
    print(f"header: stamp: sec={h['stamp']['sec']} nanosec={h['stamp']['nanosec']:,}".replace(",", "") + f"  frame_id: {h['frame_id']}")
    for campo in ("angle_min", "angle_max", "angle_increment", "time_increment", "scan_time", "range_min", "range_max"):
        print(f"{campo}: {msg[campo]:.6f}")
    r = msg["ranges"]
    validos = r[r < msg["range_max"]]
    print(f"ranges: {len(r)} valores; menor {r.min():.2f} m (rayo {int(r.argmin())}), "
          f"{len(r) - len(validos)} en lectura máxima ({msg['range_max']:.1f} m)")
    print(f"        frente {r[0]:.2f} m, izquierda {r[90]:.2f} m, atrás {r[180]:.2f} m, derecha {r[270]:.2f} m")
    print(f"intensities: {len(msg['intensities'])} valores")
    if completo:
        print("ranges:", np.round(r, 2).tolist())

if __name__ == "__main__":
    completo = "--completo" in sys.argv
    segs = segmentos()
    rng = np.random.default_rng(42)
    pose = (CASA["base"][0], CASA["base"][1], CASA["base"][2])
    dt = 1.0 / ROBOT["hz_control"]  # el control corre a 20 Hz
    t = 0.0
    sellos = []
    siguiente = 0.0
    while len(sellos) < 6:
        if t >= siguiente - 1e-9:  # el lidar publica cada 0,2 s
            mostrar(laserscan(pose, t, rng), completo)
            sellos.append(t)
            siguiente += 1.0 / HZ_LIDAR
        pose = mover(pose, 0.2, 0.0, dt)
        t += dt
    print("---")
    periodo = (sellos[-1] - sellos[0]) / (len(sellos) - 1)
    print(f"{len(sellos)} mensajes; periodo medio {periodo:.3f} s, o sea {1 / periodo:.1f} Hz "
          f"(lo que daría `ros2 topic hz /scan`). Pose: x={pose[0]:.2f} y={pose[1]:.2f} m")
```

2. Con el entorno activado, ejecútalo:

```
python scan_falso.py
python scan_falso.py --completo
```

3. Cambia `0.2` por `0.0` en `mover(pose, 0.2, 0.0, dt)` y mira cómo cambian `frente` y `atrás` entre un mensaje y el siguiente.

**Qué observar:** el primer mensaje trae el `frame_id` `laser`, `angle_increment` 0,017453 (un grado) y `scan_time` 0,2 s, y lo que ve el lidar desde la base: frente 4,61 m (el sofá), izquierda 0,51 m, atrás 0,33 m y derecha 4,49 m (con el ruido de 2 cm), con 20 de los 360 rayos en la lectura máxima de 6,0 m. Al final, el periodo entre mensajes es 0,200 s, o sea 5,0 Hz: es la cifra que mostraría `ros2 topic hz /scan`. Con la aspiradora quieta (paso 3) los rangos casi no cambian; en movimiento, `frente` baja unos 4 cm por mensaje, que es lo que avanza en 0,2 s a 0,2 m/s.

### Práctica (en la terminal): Instala ROS 2 sin contenedores y corre el simulador de TurtleBot

ROS 2 se instala sin Docker de dos maneras: con **RoboStack** y **pixi** (un administrador de paquetes que instala todo dentro de una carpeta, en Windows, macOS o Linux) o con **apt** en Ubuntu. No pide cuentas. En Windows, RoboStack pide Visual Studio 2022 con herramientas de C++, y no se mezcla con un ROS instalado por apt. El simulador es **TurtleBot3**, un robot móvil didáctico de ROBOTIS, con ruedas y lidar, que corre en **Gazebo** (un simulador de robots con física y sensores simulados; se explica más abajo, en «Simular con Gazebo y otros simuladores abiertos»), con paquetes para Lyrical Luth tanto en RoboStack como en apt. La descarga es grande, del orden de gigabytes. Los comandos son los de la documentación oficial ([RoboStack](https://robostack.github.io/GettingStarted.html), [apt](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html), [TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/)). Si un paso falla, la referencia es la documentación oficial, en esos enlaces.

1. Instala pixi, cierra y vuelve a abrir la terminal, y crea el espacio de trabajo:

```
# Windows (PowerShell)
winget install prefix-dev.pixi
# cierra y abre la terminal
pixi init ros_ws --channel https://prefix.dev/robostack-lyrical
cd ros_ws

# macOS
curl -fsSL https://pixi.sh/install.sh | bash
# cierra y abre la terminal
pixi init ros_ws --channel https://prefix.dev/robostack-lyrical
cd ros_ws
# En un Mac con Intel, cambia osx-arm64 por osx-64 en las dos líneas siguientes
pixi workspace platform add osx-latest=osx-arm64 --osx 14
pixi workspace platform rm osx-arm64

# Linux
curl -fsSL https://pixi.sh/install.sh | bash
# cierra y abre la terminal
pixi init ros_ws --channel https://prefix.dev/robostack-lyrical
cd ros_ws
```

2. Agrega ROS 2 y el simulador:

```
pixi add ros-lyrical-desktop
pixi add ros-lyrical-turtlebot3-gazebo
pixi shell
```

En Ubuntu 26.04 puedes saltarte pixi: agrega el repositorio de ROS como dice la documentación oficial y corre lo siguiente, que hace lo mismo:

```
# Linux (Ubuntu, en lugar de pixi)
sudo apt install ros-lyrical-desktop ros-lyrical-turtlebot3-gazebo
source /opt/ros/lyrical/setup.bash
```

3. Dentro de la terminal de pixi, prueba que ROS 2 funciona con el par de nodos de ejemplo (el primero en esta terminal, el segundo en otra que también abra `pixi shell` en `ros_ws`):

```
ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_cpp listener
```

4. Detén los dos con Ctrl+C. En una terminal con `pixi shell`, elige el modelo de robot y lanza el mundo del simulador (se abre la ventana de Gazebo, el simulador):

```
# Windows (PowerShell)
$env:TURTLEBOT3_MODEL = "burger"
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# macOS y Linux
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

5. En otra terminal con `pixi shell` (y en macOS y Linux con `export TURTLEBOT3_MODEL=burger` otra vez), lista lo que corre y mira el lidar. Ojo: `ros2 topic hz /scan` sigue midiendo hasta que lo detengas con Ctrl+C (igual que `ros2 topic echo` sin `--once`):

```
ros2 node list
ros2 topic list
ros2 topic info /scan
ros2 topic hz /scan
ros2 topic echo --once /scan
ros2 interface show sensor_msgs/msg/LaserScan
```

**Qué observar:** `ros2 topic hz /scan` debe dar **unos 5 Hz**, el ritmo que el modelo del TurtleBot3 Burger fija para su lidar, y `ros2 topic info /scan` el tipo `sensor_msgs/msg/LaserScan`, el mismo del nodo `lidar` de la aspiradora. En el mensaje de `echo` mira `angle_increment` (un grado, 360 rayos), `range_min` 0,12 y `range_max`: 3,5 m en el simulador, no los 6,0 m de la aspiradora. En `ros2 topic list` busca `/odom`, `/cmd_vel` y `/tf`, los nombres del grafo del laboratorio (en la rama principal de `turtlebot3_simulations` el puente de `/cmd_vel` usa `TwistStamped`, con marca de tiempo, y no `Twist`; confírmalo con `ros2 topic info /cmd_vel`). Si Gazebo no abre ventana en tu máquina, el resto de los comandos funciona con el simulador sin interfaz, y el script de la práctica anterior sigue siendo tu salida.

## tf2: el árbol de transformaciones en vivo

> **Imagínalo así.** Un edificio, una sala y una silla. Para saber dónde está la silla en el edificio sumas la posición de la sala y la de la silla en la sala. Y para saber dónde está la puerta vista desde la silla recorres la misma cadena al revés.

El [capítulo 2](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html) dijo que toda pose es una transformación entre marcos y que las transformaciones se componen multiplicando. **tf2** (*transform library 2*) es ese mismo árbol, pero vivo: cada nodo publica en `/tf` el tramo que conoce, con su marca de tiempo, y cualquiera puede preguntar por la transformada entre dos marcos cualesquiera; tf2 recorre el árbol y multiplica. Las convenciones salen de dos **REP** (*ROS Enhancement Proposal*, propuesta de mejora de ROS): [REP 103](https://reps.openrobotics.org/rep-0103/) (unidades en metros y radianes, $x$ adelante, $y$ a la izquierda, $z$ arriba, ángulos antihorarios) y [REP 105](https://reps.openrobotics.org/rep-0105/) (los marcos `map`, `odom` y `base_link`).

*Diagrama: **El árbol tf de la aspiradora.** `map` es la raíz; `amcl` publica `map → odom` a unos 5 Hz; la odometría publica `odom → base_link` a 20 Hz; `base_link → laser` es fija (9 cm arriba) y sale del modelo del robot. A la derecha, un ejemplo con números: la aspiradora está en (1,5; 0,5) a 90° en `odom` y `map → odom` suma (0,5; 0,5), así que en el mapa está en (2,0; 1,0); un punto a 1 m frente al lidar queda en (2,0; 2,0).* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-4))

¿Por qué hay dos marcos de «mundo», `map` y `odom`? Cada uno tiene un defecto que el otro cubre:

- `odom → base_link` es **suave**: la odometría integra las ruedas y nunca salta, ideal para el controlador. Pero se **desvía** con el tiempo ([capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html)).
- `map → base_link` es **correcta a largo plazo**: sale de comparar el lidar con el mapa. Pero **salta** cada vez que el filtro corrige.

La solución es no publicar `map → base_link` directamente. `amcl` estima la pose en el mapa, $T_{map}^{base}$, y la odometría da la de `odom`, $T_{odom}^{base}$. Lo que `amcl` publica es la transformada que lleva `odom` al mapa:

$$
T_{map}^{odom} = T_{map}^{base}\,\bigl(T_{odom}^{base}\bigr)^{-1}
$$

y tf2 recupera la pose en el mapa componiendo: $T_{map}^{base} = T_{map}^{odom}\,T_{odom}^{base}$. Con los números de la figura (el robot está en (2,0; 1,0) a 90° según `amcl` y en (1,5; 0,5) a 90° según la odometría) las dos rotaciones son iguales y se cancelan, y la corrección es solo la traslación (0,5; 0,5) sin giro. Mientras `amcl` no corrija, `map → odom` queda quieta y la aspiradora se mueve suave; cuando corrige, **cambia `map → odom` y no el tramo que consume el controlador**, de modo que la pose se entera del salto de una forma ordenada. Es la idea del [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html) hecha mensaje.

La cadena completa del lidar al mapa es $T_{map}^{laser} = T_{map}^{odom}\,T_{odom}^{base}\,T_{base}^{laser}$. Con el punto $p_{laser} = (1;\ 0)$ del ejemplo, a 1 m frente al lidar:

1. `base_link → laser` es la identidad en el plano (solo hay 9 cm de altura), así que el punto es $(1;\ 0)$ en `base_link`.
2. `odom → base_link` gira 90°: $R(90°)\,(1;\ 0)^\top = (0;\ 1)$, y suma (1,5; 0,5): $(1{,}5;\ 1{,}5)$ en `odom`.
3. `map → odom` suma (0,5; 0,5): el punto queda en $(2{,}0;\ 2{,}0)$ en el mapa. Mira la figura: está 1 m por encima de la aspiradora, que mira hacia +y.

Dos detalles hacen práctico a tf2. El árbol guarda un **historial** (unos 10 s por omisión): al preguntar «dónde estaba el robot cuando el lidar tomó este barrido» se pide la transformada **en esa marca de tiempo**, por eso cada `header` lleva su `stamp`. Y cada marco tiene **un solo padre**: dos nodos no pueden publicar el mismo tramo, así que `amcl` publica `map → odom` y no `odom → base_link`, que es de la odometría.

### Práctica (en la terminal): Mira el árbol de transformaciones del simulador con `view_frames`

Necesitas la instalación y el simulador de la práctica anterior (carpeta `ros_ws`, con `pixi shell` y el mundo de TurtleBot3 en marcha). `view_frames` dibuja el árbol con Graphviz: si no lo tienes, `pixi add graphviz`.

1. En una terminal con `pixi shell` en `ros_ws`, con el simulador corriendo, escucha `/tf` unos segundos y dibuja el árbol (se guarda en la carpeta actual, en un archivo `frames_<fecha>.pdf`):

```
ros2 run tf2_tools view_frames
```

2. Pregunta por una transformada concreta, la que cuenta dónde está el robot (`base_footprint`, el marco pegado al piso) respecto de su punto de partida. Sigue imprimiendo hasta que lo cortes con Ctrl+C:

```
ros2 run tf2_ros tf2_echo odom base_footprint
```

3. Abre RViz (*ROS visualization*, el visor 3D de ROS) y, en «Fixed Frame», elige `odom`; agrega «**TF**» (*transform*: los marcos) y «LaserScan» con el tema `/scan`:

```
ros2 run rviz2 rviz2
```

**Qué observar:** el PDF muestra una cadena de marcos que empieza en `odom` y llega hasta el lidar, con `base_footprint` y `base_link`: los marcos del [capítulo 2](https://aaramirez.github.io/robotica/02-posiciones-y-giros.html), hechos tema de ROS. En el simulador no corre `amcl`, así que **no hay `map`** (con Nav2 aparecería encima de `odom`, con el tramo `map → odom` de la fórmula). Mueve el robot y mira cómo la traslación de `tf2_echo` cambia con suavidad, sin saltos. En RViz, las cruces de `/scan` quedan fijas sobre las paredes cuando el robot gira: tf2 aplica la transformada de la marca de tiempo del barrido.

## La pila de navegación (Nav2): mapa, localización, planificador y controlador

> **Imagínalo así.** Un taxi. El pasajero dice una dirección (la meta). El despachador decide el orden: primero pedir la ruta, luego manejar, y si el camino está cerrado, retroceder o esperar. Uno dibuja la ruta, otro gira el volante y otro dice dónde cree que está el coche.

**Nav2** (*Navigation 2*) es el sistema de navegación autónoma de ROS 2, de código abierto y mantenido por la comunidad (el artículo que lo describe es [Macenski y colaboradores, «The Marathon 2: A Navigation System», 2020](https://arxiv.org/abs/2003.00368)). Junta las piezas de los capítulos 7 a 11 y las corre como nodos. La documentación de hoy lista Lyrical Luth entre las distribuciones con soporte activo. Los nombres de sus piezas, con su equivalente en el curso:

- **`map_server`**: publica `/map`, un `OccupancyGrid` como el del [capítulo 10](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html). Para construir el mapa, en vez de cargarlo, se usa un nodo de mapeo y localización simultáneos (*SLAM*, *Simultaneous Localization And Mapping*) como `slam_toolbox`.
- **`amcl`** (*adaptive Monte Carlo localization*): la localización de Monte Carlo del [capítulo 9](https://aaramirez.github.io/robotica/09-filtro-de-particulas.html), con partículas adaptativas (KLD, *Kullback-Leibler distance*). Se suscribe a `/scan`, `/map` e `initialpose` (la pose inicial que se le da a mano), toma la odometría de la transformada `odom → base_link` en `/tf` (no del tema `/odom`) y publica `map → odom`.
- **`planner_server`**: el **planificador** global del [capítulo 11](https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html). Los complementos (*plugins*) de la documentación son NavFn (Dijkstra o A\*), Smac (con A\* híbrido y retículas de estados) y Theta\*. Planea sobre el **mapa de costos global** (*costmap*): la rejilla con los muebles inflados por el radio del robot, 0,17 m en la aspiradora.
- **`controller_server`**: el **controlador** local. Complementos: DWB (la ventana dinámica del capítulo 11), Regulated Pure Pursuit (la persecución pura del [capítulo 7](https://aaramirez.github.io/robotica/07-control.html), con la velocidad regulada por curvatura y proximidad), MPPI (*model predictive path integral*) y otros. Sigue la ruta sobre un **mapa de costos local**, una ventana alrededor del robot que se actualiza con `/scan` y publica `/cmd_vel`.
- **`behavior_server`** (giros, retrocesos, esperas) y **`smoother_server`** (suaviza la ruta).
- **`bt_navigator`**: el director, que corre un **árbol de comportamiento** (*behavior tree*): un árbol de condiciones y acciones que dice «calcula la ruta; sigue la ruta; si falla, borra los costos, gira, retrocede y reintenta».
- **`velocity_smoother`** y **`collision_monitor`**: entre el controlador y los motores, suavizan las velocidades y frenan si algo aparece muy cerca.
- **`lifecycle_manager`**: enciende los nodos en orden, porque son **de ciclo de vida** (*lifecycle nodes*): tienen estados (sin configurar, inactivo, activo, finalizado) y no trabajan hasta que el administrador los activa.

*Diagrama: **La pila de Nav2 con los nombres del curso.** Una meta llega por la acción `NavigateToPose` al `bt_navigator`, que le pide a cuatro servidores el trabajo: `planner_server` (el planificador, sobre el costmap global), `controller_server` (el controlador, sobre el costmap local), `behavior_server` (recuperaciones) y `smoother_server`. `map_server`, `amcl` y `lifecycle_manager` sostienen el resto. El resultado sale por `/cmd_vel`.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-5))

Cada servidor expone una **acción**, y el navegador es su cliente. El usuario manda la meta a `NavigateToPose` desde RViz o desde una app; si el controlador no logra avanzar, el árbol decide qué recuperación probar. Cada pieza se reemplaza sin tocar el resto. Para verlo completo, [el inicio rápido de Nav2](https://docs.nav2.org/rolling/getting_started/quickstart/quickstart/) lanza `ros2 launch nav2_bringup tb3_simulation_launch.py` con `headless:=False`; en RViz se marca la pose inicial con «2D Pose Estimate» y la meta con el botón de navegación.

*Diagrama: **Una navegación en Nav2, paso a paso.** Se lee de arriba abajo y cada flecha es un mensaje numerado. ①: la app o RViz manda la meta con la acción `NavigateToPose`. ②③: `bt_navigator` pide la ruta a `planner_server` (`ComputePathToPose`) y la recibe. ④⑤: le pide a `controller_server` que la siga (`FollowPath`) y recibe avances. ⑥⑦⑧: si el controlador no logra avanzar, el árbol de comportamiento llama a `behavior_server`, que borra los costos, gira o retrocede. ⑨ a ⑬: se vuelve a planear, se vuelve a seguir y llega el resultado. Naranja: falla y recuperación.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-7))

## Simular con Gazebo y otros simuladores abiertos

> **Imagínalo así.** Un piloto aprende en un simulador de vuelo: puede estrellarse cien veces y probar una falla que en el aire sería peligrosa. El simulador no es el avión, y por eso el piloto confirma con el avión real. El del robot es igual.

Un **simulador** da al robot un mundo con física, sensores simulados y actuadores que reciben las mismas órdenes que los reales. Si el simulador publica `/scan` y `/odom` y escucha `/cmd_vel`, **el resto de los nodos no sabe si habla con un robot o con un programa**: es el beneficio de la separación en nodos. Un puente (*bridge*) traduce los temas del simulador a temas de ROS; el del TurtleBot3 es un archivo con una entrada por tema.

Los simuladores abiertos más usados con ROS:

- **Gazebo**, ahora el simulador «moderno» (`gz sim`, antes llamado Ignition), con la biblioteca de integración `ros_gz`. El anterior, **Gazebo Classic** (Gazebo 11), llegó al fin de su vida en enero de 2025: los tutoriales viejos lo usan y ya no se actualizan.
- **Webots**, de código abierto, con soporte para ROS 2 y modelos de muchos robots comerciales.
- **MuJoCo**, **PyBullet** y **NVIDIA Isaac Sim**, muy usados para brazos, robots con patas y aprendizaje por refuerzo, el último con GPU (*graphics processing unit*, tarjeta gráfica).

El de los laboratorios del curso es un mundo 2D con un lidar de trazado de rayos; Gazebo agrega inercia, rozamiento y choques.

Un detalle sutil: el reloj del simulador puede ir más lento o más rápido que el real. Por eso publica `/clock` y los nodos se lanzan con `use_sim_time:=true`: su «ahora» pasa a ser el del simulador. Olvidar ese parámetro es una causa común de mensajes que «llegan del pasado»: tf2 descarta transformadas cuya marca no coincide con el reloj.

## De la simulación al robot: brecha sim-real, tiempos y fallas

> **Imagínalo así.** Manejar en un videojuego y luego en la carretera: los controles son los mismos, pero hay baches, el volante tarda en responder y un choque cuesta de verdad.

Esa diferencia se llama **brecha entre simulación y realidad** (*sim-to-real gap*). Casi nunca está en los algoritmos: está en lo que el simulador supone sin decirlo.

*Diagrama: **Seis brechas.** Sensores: lecturas limpias contra ruido, huecos y reflejos. Tiempo: un reloj perfecto contra latencias y relojes desfasados. Ruedas: sin patinaje contra patinaje en el piso. Fallas: nada se desconecta contra cables sueltos y nodos que caen. Entorno: un mundo fijo contra personas, luz y puertas. Seguridad: se reinicia el simulador contra se choca de verdad. A la derecha, cómo se cierra cada una.* ([ver el diagrama](https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-diagrama-6))

**Sensores y ruedas.** En el [capítulo 6](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html) el lidar tiene ruido de 2 cm; un lidar real además tiene reflejos en espejos y vidrios, huecos con superficies negras y puntos sueltos. Cierra la brecha **midiendo** el ruido del sensor real y poniéndoselo al simulador; esa es la idea de la **aleatorización de dominio** (*domain randomization*): entrenar o probar con muchos valores de fricción, ruido y masa para que el sistema no dependa de uno solo ([Tobin y colaboradores, 2017](https://arxiv.org/abs/1703.06907)). Con las ruedas pasa lo mismo: en el laboratorio de abajo, una rueda real es un 0,5 % más grande de lo que cuentan los encoders, y esa diferencia pequeña se vuelve metros.

**Tiempos.** Un lazo de control a 20 Hz tiene 50 ms para leer, calcular y publicar. Si un nodo tarda 120 ms de vez en cuando, lo que se rompe es el peor caso, no el promedio: la latencia y su variación (*jitter*). Se miden con `ros2 topic hz` y `ros2 topic delay`. Por eso el planificador y el controlador son nodos separados: el planificador puede tardar sin parar al controlador. Un robot con varias computadoras además sincroniza sus relojes (con protocolos de hora de red), o las marcas de `tf2` dejan de coincidir.

**Fallas.** En el simulador nada se cae. En un robot, un cable del lidar se afloja, un nodo muere por memoria o el Wi-Fi se pierde. El diseño se prueba preguntando «¿y si este nodo muere?». Dos defensas simples: un **perro guardián** (*watchdog*), un temporizador que frena si deja de llegar una orden, y los nodos de **ciclo de vida**, que se reinician en orden. Los motores de la aspiradora llevan el primero: si pasan 0,5 s sin un `/cmd_vel` fresco, se detienen. Y `ros2 bag record` graba lo que pasó y `ros2 bag play` lo repite, para depurar una falla real en el escritorio.

> **Laboratorio interactivo: Apaga un nodo en pleno recorrido y mira qué se rompe y qué sigue**
>
> La aspiradora recorre la casa del curso con los siete nodos en marcha: va a la cocina, al dormitorio y vuelve a la base, planeando por los puntos de paso de la casa (la puerta estrecha entre la cama y la pared, de 0,40 m, no la usa: el disco de 0,34 m sí cabe en 0,40 m, pero inflada 0,17 m por lado queda una franja de 6 cm, menos que una celda de 10 cm, y la rejilla la cierra). El `amcl` del laboratorio es un sustituto simplificado, no un filtro de partículas: toma la pose real, le suma un ruido pequeño y corrige la estimación un 30 % hacia ella en cada barrido (ganancia 0,3). Se ven dos aspiradoras: la real, en azul, y la que **cree** ser, en naranja, que sale de la odometría más la corrección de `amcl`; en verde, la ruta. Los encoders cuentan las ruedas con su radio nominal, pero la rueda izquierda real avanza un 0,5 % más: es el patinaje y el error de calibración de una rueda de verdad. Con todo en marcha y la velocidad en 5×, las tres metas se cumplen a los 32, 86 y 109,5 s de simulación, tras 26,2 m, con **0 choques** y un error entre la pose real y la estimada de **0,13 m como máximo**. Reinicia y desmarca un nodo a los 30 s (con la aspiradora yendo a la cocina) y compara a los 70 s: sin **`controlador`** o sin **`motores`** nadie manda o nadie obedece, y la aspiradora se queda quieta, sin choques (con el controlador, el perro guardián de los motores la frena a los 0,5 s); sin **`odometria`** el controlador no tiene desde dónde calcular, manda cero y se queda quieta; sin **`planificador`** termina la ruta que ya tenía (llega a la cocina) y se queda esperando la siguiente: aparece la meta y nadie publica `/plan`; sin **`mapa`** no pasa nada, porque `amcl` y el planificador ya recibieron el mapa (`transient local`) y los 3 metas se cumplen igual; sin **`lidar`** o sin **`amcl`** no hay quien corrija la odometría y el error crece a más de **1,7 m** a los 70 s, con la aspiradora chocando con las paredes (6 choques a los 130 s sin lidar) mientras cree ir bien. Apaga el `controlador` solo 5 s y vuélvelo a marcar: la misión continúa. Pulsa «Pedir otra meta» para agregar metas a la cola, y «Otra semilla» para repetir con otro azar de los patinajes.
>
> Se usa en la página: https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html#12-lab-2

## Seguridad física y robots que trabajan junto a personas

> **Imagínalo así.** El botón de parada de una cinta de gimnasio corta la corriente del motor aunque el programa esté colgado. Si dependiera del programa, fallaría justo cuando hace falta.

La seguridad física tiene su propia ingeniería, que se escribe antes que la navegación:

- **La parada de emergencia no es software.** Un botón que corta la energía de los motores por hardware, independiente de ROS: si un nodo se cuelga, el botón sigue funcionando. ROS 2 por sí solo no es un sistema certificado de seguridad funcional; lo que protege a las personas es el hardware y los componentes de seguridad certificados, y el software navega por encima.
- **Defensas en capas.** El `collision_monitor` y el perro guardián frenan por software; un parachoques con interruptor, por hardware; un lidar de seguridad con **campos de protección** (una zona de aviso donde el robot reduce la velocidad y otra, más cerca, donde se detiene) es un componente certificado, distinto del lidar con el que se navega.
- **Velocidad y fuerza limitadas.** La aspiradora tiene un tope de 0,30 m/s por una razón: la energía de un choque crece con el cuadrado de la velocidad. Un brazo que trabaja junto a una persona limita su fuerza y su potencia.
- **Modos de trabajo con personas.** Las normas de robots colaborativos distinguen cuatro: parada monitoreada de seguridad, guiado a mano, **monitoreo de velocidad y separación** (el robot frena según la distancia a la persona) y **limitación de potencia y fuerza**.

Las normas que rigen cada caso, de la ISO (*International Organization for Standardization*) y la IEC (*International Electrotechnical Commission*): ISO 10218 (robots industriales), la especificación técnica ISO/TS 15066 (robots colaborativos), ISO 13482 (asistencia personal) y, para una aspiradora doméstica, la serie IEC 60335 de electrodomésticos.

> **Un caso real.** **Robots y personas en el mismo pasillo.** Un operador logístico de la región pone robots móviles en una bodega donde también trabajan personas. La navegación (planificador, controlador, localización) es la parte conocida del capítulo; lo difícil es lo de alrededor: zonas donde el robot frena y zonas donde se detiene, señales para que las personas lo vean venir, pruebas de choque con un maniquí a la velocidad real, y una regla que no se negocia, que cualquier persona pueda detener a todos los robots con un botón que corta la energía sin depender de ningún programa.

## Aprender el control con recompensas está en Aprendizaje por refuerzo

Todo el control de este curso está escrito a mano: un controlador **PID** (proporcional-integral-derivativo), una persecución pura, una ventana dinámica. Hay otra familia que lo **aprende** probando y recibiendo recompensas, y que además se entrena casi siempre en simulación y se pasa al robot real con la brecha de arriba como obstáculo principal. Eso es de otro curso: ver [Aprendizaje por refuerzo, capítulo 12, «El aprendizaje por refuerzo en el mundo»](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html).

## La idea clave

Un robot es un **sistema distribuido** de piezas pequeñas que se hablan por mensajes. ROS 2 pone el tablón de anuncios: **nodos** que hacen una sola cosa, **temas** para los flujos continuos, **servicios** para preguntar y **acciones** para las tareas largas, con una **calidad de servicio** que decide qué se garantiza. **tf2** mantiene el árbol de marcos del capítulo 2 en vivo: `amcl` publica la diferencia entre la pose del mapa y la de la odometría, para que el control reciba una pose suave y la localización una correcta. **Nav2** junta el mapa, `amcl`, el planificador y el controlador de los capítulos 7 a 11 como servidores coordinados por un árbol de comportamiento. El simulador permite probar sin romper nada, pero la brecha con el robot real (ruido, tiempos, patinaje, fallas) es el trabajo de verdad, y la seguridad no se delega al software que navega. Un robot es un sistema distribuido de piezas pequeñas que se comunican por mensajes.

## Pruébate

### Pruébate

- **¿Cuántas conexiones directas hacen falta entre 8 programas que hablan todos con todos, y cuántas con un bus de mensajes?**
  Respuesta: $8 \cdot 7/2 = 28$ directas y 8 con el bus, una por programa. Agregar un noveno programa cuesta 8 conexiones nuevas sin bus y 1 con él.
- **¿Por qué `/map` usa durabilidad `transient local` y `/scan` usa `best effort`?**
  Respuesta: El mapa se publica una sola vez, y quien arranque después debe poder recibirlo: `transient local` guarda el último mensaje para los que llegan tarde. Un barrido a 5 Hz se reemplaza cada 0,2 s: reenviar uno perdido solo llegaría viejo, y `best effort` no reintenta.
- **La aspiradora está en (2,0; 1,0) a 90° según `amcl` y en (1,5; 0,5) a 90° según la odometría. ¿Cuánto vale `map → odom`?**
  Respuesta: Las dos rotaciones son iguales y se cancelan: solo hay traslación, $(2{,}0 - 1{,}5;\ 1{,}0 - 0{,}5) = (0{,}5;\ 0{,}5)$ y rotación 0.
- **¿Por qué no se publica `map → base_link` directamente desde `amcl`?**
  Respuesta: Porque saltaría cada vez que el filtro corrige y el controlador recibiría brincos; con `map → odom`, el tramo suave `odom → base_link` sigue intacto.
- **Un lazo de control a 20 Hz y un nodo que tarda 120 ms cada tanto. ¿Qué se rompe y cómo se evita?**
  Respuesta: El peor caso: el lazo tiene 50 ms. Se separa el trabajo lento en otro nodo (el planificador, aparte del controlador) y se mide con `ros2 topic hz` y `ros2 topic delay`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **árbol de comportamiento** (*behavior tree*) y en qué se diferencia de una máquina de estados?
   Pista: busca «behavior trees in robotics» y la sección de árboles de comportamiento de la documentación de Nav2.
2. ¿Qué son la **cadena de herramientas** de ROS 2 (`colcon`, `rosdep`, `ament`) y cómo se compila un paquete propio?
3. ¿Qué es **micro-ROS** y cómo se conecta un microcontrolador, como el de las ruedas, al grafo de ROS 2?
4. ¿Qué es **SROS 2** (seguridad de ROS 2) y qué agrega a la comunicación: cifrado, autenticación y permisos por nodo?
5. ¿Cómo se comparan DDS y **Zenoh** como capa de transporte de ROS 2, y cuándo conviene uno u otro?
6. ¿Qué dice la norma **ISO 13849** sobre los «niveles de desempeño» (*performance levels*) de una función de seguridad como la parada de emergencia?

## Para saber más

### Para saber más

- [Distribuciones de ROS 2](https://docs.ros.org/en/rolling/Releases.html) · la tabla oficial de fechas y de fin de soporte, en inglés
- [RoboStack: Getting Started](https://robostack.github.io/GettingStarted.html) · ROS 2 con pixi en Windows, macOS y Linux, en inglés
- [Documentación de Nav2](https://docs.nav2.org/rolling/getting_started/) · la pila de navegación, sus servidores y el inicio rápido, en inglés
- [Macenski y colaboradores, «Robot Operating System 2: Design, Architecture, and Uses In The Wild»](https://arxiv.org/abs/2211.07752) · la arquitectura de ROS 2 y sus usos, en inglés
- [Macenski y colaboradores, «The Marathon 2: A Navigation System»](https://arxiv.org/abs/2003.00368) · el artículo de Nav2, en inglés
- [Simulación de TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/) · el simulador de la práctica, en inglés
- [Tobin y colaboradores, «Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World»](https://arxiv.org/abs/1703.06907) · aleatorizar la simulación para cruzar la brecha, en inglés
