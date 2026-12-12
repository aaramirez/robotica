---
titulo: "ROS y los robots reales"
curso: "Robótica"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/robotica/12-ros-y-robots-reales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
