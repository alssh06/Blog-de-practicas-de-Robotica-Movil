## Guion de funcionamiento

### Idea general: mapa de ocupación probabilístico + exploración por fronteras

El robot construye una **rejilla de ocupación** de la nave industrial mientras la recorre. Cada celda guarda la probabilidad de estar ocupada, que empieza en 0,5 (sin información) y se corrige con cada medida del láser usando la regla de Bayes. Para recorrer todo el entorno, el robot se dirige siempre hacia las **fronteras**: celdas libres ya dibujadas que están pegadas a una zona todavía sin explorar.

Hay dos partes que trabajan juntas en el mismo bucle:

- **Construcción del mapa:** convierte las medidas del láser (360 rayos) en celdas libres y ocupadas, y las combina con lo que ya había.
- **Exploración:** mira el mapa, busca la frontera más barata de alcanzar y avanza hacia ella evitando obstáculos con el láser.

```mermaid
flowchart LR
    A[Láser 360 rayos] --> B[Rayos a puntos del mundo]
    P[Pose del robot] --> B
    B --> C[Pared / libre]
    C --> D[Mundo a píxel con poseToMap]
    D --> E[Regla de Bayes con saturación]
    E --> F[Mapa de ocupación]
    F --> G[Mapa grueso: ocupado / libre / desconocido]
    G --> H[Fronteras]
    H --> I[Dijkstra con penalización]
    I --> J[Seguir el camino]
    A --> K[Seguridad con el láser]
    K --> J
    J --> L[V y W]
```

La aplicación es un bucle infinito. En cada iteración se actualiza el mapa (si procede) y se calcula el movimiento.

### 1º. Modelo sensorial del láser

El láser da 360 rayos con radio máximo de 3,5 m, es decir, un círculo alrededor del robot. Como el haz apenas se abre, cada rayo se trata como una **línea recta** (geometría axial):

- **El rayo choca** (distancia menor que el radio máximo menos 0,10 m): el punto final es **pared** y todos los puntos anteriores son **libres**.
- **El rayo no choca** (llega al radio máximo o es infinito): todo el rayo es **libre** hasta el borde del círculo y **no se pone pared** en el borde.

Así, al empezar, el robot ve un círculo blanco a su alrededor, y solo aparecen paredes donde el círculo se acorta.

### 2º. Del mundo al píxel

Todos los puntos se pasan a píxeles con `WebGUI.poseToMap`. Llamarla miles de veces por barrido era demasiado lento, así que se llama una sola vez al arrancar en 3 puntos y se deduce la transformación lineal mundo → píxel. Después se aplica a todos los puntos a la vez con numpy.

### 3º. Regla de Bayes con ratios y saturación

Cada celda guarda el ratio `ρ = p / (1 − p)`. Con cada observación:

`ρ_mapa(t) = ρ_obs / ρ_apriori · ρ_mapa(t−1)`


- **Saturación:** `ρ` se limita al rango [0,01 ; 100]. Así una celda vista muchas veces como pared se puede corregir en pocos barridos si luego se ve libre, y la inercia probabilística no es excesiva.
- **Pintado:** p → 1 se dibuja negro, p → 0 blanco y p = 0,5 gris (127).
- Una celda se actualiza **una sola vez por barrido**, y una celda de pared no se marca también como libre en el mismo barrido.
- Las paredes se dibujan en bloques de 3×3 píxeles para que se vean en la GUI.

### 4º. Cuándo se actualiza el mapa

Para que las medidas sean independientes y el mapa no se emborrone, solo se integra un barrido si:

- El robot se ha movido más de 0,10 m o ha girado más de 0,10 rad.
- Han pasado al menos 0,15 s desde el último.
- El robot **no está girando** (velocidad angular medida ≤ 0,25 rad/s y giro ordenado ≤ 0,10 rad/s).

### 5º. Mapa grueso y fronteras

Cada segundo, la imagen del mapa se resume en celdas de 0,125 m y cada celda se clasifica en **ocupada**, **libre** o **desconocida**. Una celda libre es **frontera** si tiene al menos 2 vecinas desconocidas.

### 6º. Planificación: Dijkstra con penalización

Se lanza un Dijkstra de 8 vecinos (coste 1 en recto y √2 en diagonal, sin cortar esquinas) desde el robot por las celdas libres. Hay dos márgenes respecto a las paredes:

- **Margen duro:** 1 celda pegada a una pared que nunca se pisa.
- **Margen blando:** hasta 4 celdas de una pared, pasar cuesta más (hasta `OBSTACLE_PENALTY` = 3,0). Así el robot puede pasar por huecos estrechos, pero prefiere ir por el centro.

Se elige la frontera de menor coste. Se mantiene el objetivo anterior si no es mucho peor que el mejor, para evitar cambios constantes. Los objetivos imposibles se meten en una **lista negra** y no se vuelven a elegir. Cuando no queda ninguna frontera alcanzable, el mapa está terminado.

### 7º. Seguir el camino (V y W)

- El robot apunta a un punto del camino a 0,9 m (*lookahead*).
- Si el error de ángulo es mayor de 0,30 rad, **gira parado** hasta quedar alineado (menos de 0,10 rad). Si no, avanza casi recto, con una corrección de giro mínima.
- La velocidad máxima es 0,5 m/s y se reduce al acercarse a algo por delante.
- Esta forma de moverse (girar parado y avanzar recto) no es casualidad: es lo que permite que el mapa salga limpio (ver problemas).

### 8º. Seguridad con el láser

El láser de 360° se divide en sectores (frente ±40°, izquierda, derecha, atrás):

- **Obstáculo delante** (menos de 0,45 m): para y gira hacia el lado con más espacio.
- **Paredes laterales cercanas:** una pequeña corrección de giro lo separa de ellas.
- **Algo pegado** (menos de 0,30 m): se aleja en línea recta.
- **Atascado o esquivas repetidas:** retrocede, gira y descarta ese objetivo.
- **Choque:** si se ordena avanzar y el robot no se mueve durante 1,5 s, pasa a recuperación.

### 9º. Al terminar el mapa

El robot se queda quieto al terminar el mapa

### 10º. Localización

La pose se obtiene de `HAL.getOdom()`. En el código se puede cambiar de fuente de localización, lo que permite repetir la construcción del mapa con odometrías más ruidosas.

## Vídeo del funcionamiento

Video de Youtube: 

## Conclusiones

