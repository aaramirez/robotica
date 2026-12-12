---
titulo: "Tabla de contenido"
curso: "Robótica"
url: https://aaramirez.github.io/robotica/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
