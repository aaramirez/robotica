---
titulo: "Planificación de movimiento"
curso: "Robótica"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/robotica/11-planificacion-de-movimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
