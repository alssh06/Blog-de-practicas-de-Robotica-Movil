## Guion de funcionamiento

### Idea general: filtro de partículas adaptativo (AMCL) sobre un mapa conocido

El robot se autolocaliza en un entorno doméstico cuyo mapa ya se conoce, sin saber dónde empieza. Mantiene una **población de partículas**, y cada una es una hipótesis de la posición del robot: `[x, y, yaw, peso]`. Al principio las partículas se reparten uniformemente por las zonas libres del mapa. Con cada movimiento y cada medida del láser, las hipótesis que encajan con lo que ve el robot ganan peso y las demás desaparecen, hasta que la población se concentra en la posición real.

Se combinan tres ideas:

- **Monte Carlo:** la probabilidad de la posición se representa con partículas con peso.
- **KLD-sampling:** el número de partículas es dinámico. Baja cuando el robot está bien localizado y sube cuando está perdido.
- **Augmented-MCL:** si las medidas dejan de encajar, se inyectan partículas aleatorias para recuperarse. Esto sirve también si el robot es "secuestrado".

```mermaid
flowchart LR
    O[Odometría] --> M[Modelo de movimiento]
    M --> W[Pesos con el modelo de observación]
    L[Láser] --> W
    MAP[Mapa conocido] --> R[Láser teórico de cada partícula]
    R --> W
    W --> D{¿Población degenerada?}
    D -- Sí --> X[Reinicio aleatorio]
    D -- No --> RU[Ruleta + KLD]
    RU --> E[Pose estimada]
    X --> E
    E --> G[WebGUI: posición y partículas]
    E --> RU2[Siguiente iteración]
```

La aplicación es un bucle infinito. En cada iteración se leen los sensores, se actualiza el filtro (si procede), se publica la pose estimada y se calcula el movimiento del robot.

### 1º. Preparación del mapa

- La imagen del mapa se convierte a grises con `cv2` y se umbraliza: lo blanco (> 235) es **libre** y el resto es **obstáculo**.
- Con `cv2.distanceTransform` se calcula la distancia de cada píxel libre al obstáculo más cercano. Se usa para avanzar los rayos con pasos grandes y seguros, y así el láser teórico se calcula rápido.
- La transformación mundo → píxel se calibra una sola vez con 25 puntos de `WebGUI.poseToMap` (mínimos cuadrados) y después se aplica con `numpy` a todas las partículas a la vez. `poseToMap` devuelve `(fila, columna)`, por eso se intercambian los ejes (`POSE_TO_MAP_FILA_COLUMNA`).

### 2º. Población inicial

Se generan 500 partículas en celdas libres elegidas al azar, con orientación aleatoria y todos los pesos iguales. Durante 5 segundos se dibuja esta nube inicial con el robot quieto.

### 3º. Modelo probabilístico de movimiento

Se usa el movimiento incremental de la odometría (`HAL.getOdom()`), descompuesto en **giro 1 → avance → giro 2**. A cada partícula se le aplica ese movimiento más un ruido gaussiano cuya desviación depende de `ALPHA1..ALPHA4`, de modo que la nube se abre al moverse, como corresponde a una odometría imperfecta. El filtro solo se actualiza si el robot se ha movido más de 5 cm o ha girado más de 5°.

### 4º. Modelo probabilístico de observación láser

Para cada partícula se calcula el **láser teórico**: lo que mediría un láser desde esa posición y orientación sobre el mapa (trazado de rayos). Se compara con el láser real usando 30 de los 180 rayos:

- **Acierto:** gaussiana (σ = 0,20 m) sobre la diferencia entre distancia medida y esperada.
- **Ruido:** una componente uniforme, para tolerar muebles, objetos que no están en el mapa y medidas erróneas.
- Los rayos se combinan con logaritmos para evitar desbordamientos, y con un factor de atemperado (`LIKELIHOOD_TEMPER`) porque los rayos vecinos no son realmente independientes.
- Las partículas en celdas ocupadas o fuera del mapa reciben peso cero.

### 5º. Algoritmo de la ruleta y remuestreo

La nueva población se genera **muestreando con reemplazo** según los pesos. Se construye la suma acumulada de pesos y para cada muestra se lanza un número aleatorio que se busca en ella (`searchsorted`). Las partículas más probables se copian varias veces y las improbables desaparecen. Después se añade un **ruido térmico** pequeño (2 cm y 0,02 rad) para no perder diversidad.

### 6º. Número de partículas adaptativo (KLD-sampling)

Mientras se remuestrea se cuentan las celdas del espacio de estados (0,5 m × 0,5 m × 15°) que ocupan las partículas. A más celdas ocupadas, más partículas hacen falta (cota de Fox, con ε = 0,05).

### 7º. Degeneración y recuperación

- **Reinicio aleatorio total** de la población en posiciones libres del mapa si:
  - menos del 5 % de las partículas están en zona libre, o
  - la mejor partícula explica menos del 45 % de los rayos durante 20 actualizaciones seguidas.
- **Augmented-MCL:** se comparan una media lenta y una media rápida de la calidad de las observaciones. Si la rápida cae por debajo de la lenta, se sustituye una fracción de las partículas (máximo 20 %) por otras aleatorias. Cuando el robot está bien localizado no se inyecta ninguna.

### 8º. Estimación de la pose

No se hace la media de todas las partículas, porque con dos hipótesis daría un punto intermedio que no es real. Se elige el **grupo de partículas con más peso** y se promedian (ponderadas) las que están a menos de 0,6 m y 35° de él. En cada iteración se entrega y visualiza la **posición y orientación estimadas**: la última estimación del filtro más el movimiento de la odometría desde entonces, de modo que se actualiza continuamente.

### 9º. Visualización y terminal

- `WebGUI.showPosition(x, y, yaw)` dibuja la estimación (azul), junto al robot real (rojo).
- `WebGUI.showParticles(...)` dibuja la población en cada iteración. Para que se vean, se envían con peso 1 (el peso real, ≈ 1/N, las hace casi transparentes).
- En el terminal se imprime una línea por iteración: Tiempo de la iteración, memoria del array de partículas y número de partículas. Con `SHOW_ERROR = True` se añade el error en metros respecto a la pose real, que solo se usa para evaluar y nunca por el algoritmo.

### 10º. Movimiento del robot

Para localizarse el robot necesita moverse y ver zonas distintas, así que lleva una navegación reactiva sencilla con el láser:

- Avanza **en línea recta** a 0,6 m/s.
- Si hay un obstáculo a menos de 0,70 m, **gira parado** hacia el lado con más espacio hasta tener 1 m libre.
- Si una pared lateral está a menos de 0,55 m, aplica una pequeña corrección.
- Si la odometría avanza pero el láser no cambia (atascado), **retrocede en línea recta** y gira parado.

## Problemas que tuvimos

- **Las partículas no se veían o caían en las paredes.** `WebGUI.poseToMap` devuelve `(fila, columna)` y no `(x, y)`, así que el filtro comparaba el láser con un mapa traspuesto. Se arregló intercambiando los ejes. Además, los pesos (≈ 1/N) hacían las partículas casi transparentes, así que se dibujan con peso 1.

- **La estimación no coincidía con el robot.** Se promediaban todas las partículas, mezclando hipótesis distintas. Ahora se promedia solo el grupo dominante. También se actualizaba y remuestreaba con el robot quieto, lo que colapsaba la población en una posición equivocada. Ahora solo se actualiza tras moverse.

- **Los rayos del láser se tomaban como independientes**, lo que concentraba demasiado los pesos. Se añadió el factor de atemperado.

- **El robot daba vueltas en espiral** y no exploraba bien. Se sustituyó el giro con ruido aleatorio por avance recto y giros parado.

- **Simulación lenta.** Con el RTF bajo, la detección de atascos basada en tiempo daba falsos positivos. Ahora se basa en la distancia recorrida según la odometría.

## Vídeo del funcionamiento

Video de Youtube: 

## Conclusiones

El robot se localiza sin conocer su posición inicial: la nube de partículas se agrupa en torno al robot real (rojo) y el número de partículas baja al estar localizado y sube al perderse. La estimación (azul) se entrega y se dibuja en cada iteración. Para evaluarlo se puede poner `SHOW_ERROR = True`, que muestra el error respecto a la pose real.
