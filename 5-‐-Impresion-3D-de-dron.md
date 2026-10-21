## Materiales y criterios de impresión 3D para el dron

La elección del filamento en un dron no es un detalle menor: de ella dependen la **relación resistencia-peso**, la **tolerancia a los impactos**, la **estabilidad térmica** cerca de motores y electrónica, y la **resistencia a la intemperie** si el dron va a volar al aire libre. Un material demasiado frágil puede romperse en el primer aterrizaje brusco; uno demasiado blando o pesado puede comprometer la rigidez del conjunto y reducir el tiempo de vuelo.

En este proyecto se combinaron tres materiales con funciones muy distintas: **Nylon para las hélices, ABS para el chasis y TPU para las partes defensivas o expuestas a golpes**. La impresora de referencia es una **Anycubic Chiron**, y cada material exige una configuración y unos cuidados específicos.

### Comparativa rápida de materiales para piezas de dron

Antes de justificar la selección, conviene tener presente el panorama general de los filamentos más usados en drones de impresión 3D:

- **PLA**: útil solo para **prototipos y comprobaciones geométricas**. Es frágil, se rompe en lugar de deformarse ante un impacto y su temperatura de transición vítrea ronda los 55–60 °C, por lo que no soporta bien el calor cerca de motores brushless. **No se recomienda para piezas que vayan a volar**.
- **PETG**: es el **punto medio práctico** entre la facilidad del PLA y la dureza del ABS. Deforma antes de fracturarse, tiene buena resistencia al impacto y no requiere recinto cerrado, pero **se degrada con la luz solar directa durante meses**, por lo que no es la mejor opción para piezas exteriores permanentes.
- **ABS**: aporta **rigidez, dureza y buena resistencia térmica** (hasta ~100 °C), pero es propenso al **warping** (deformación por contracción) y requiere cama caliente y, a ser posible, un recinto que mantenga el calor.
- **Nylon (PA)**: destaca por su **resistencia al impacto, a la abrasión y a la temperatura** (hasta ~120 °C), pero es **higroscópico** —absorbe humedad del aire— y exige secado previo y un manejo cuidadoso para imprimir sin burbujas ni pérdida de propiedades.
- **TPU**: es un filamento **flexible y elástico**, excelente para **absorber impactos y amortiguar vibraciones**. Se usa en monturas de cámara, topes, protectores y cualquier pieza que deba deformarse y recuperar su forma en lugar de romperse.

> Fuentes consultadas:
> - [3D Demand – Best 3D printing materials for drone parts](https://www.3d-demand.com/blog/best-3d-printing-materials-drone-parts)
> - [Kingroon – How to 3D print an RC plane](https://kingroon.com/es/blogs/3d-printing-guides/how-to-3d-print-rc-plane)

### Por qué Nylon para las hélices

Las hélices son la pieza más exigente del conjunto: giran a altas revoluciones, soportan cargas cíclicas y deben ser **ligeras pero tenaces**. El Nylon ofrece una combinación difícil de igualar: **alta resistencia a la tracción, buena tenacidad al impacto y capacidad de flexionar sin fracturarse**, lo que ayuda a que la hélice sobreviva a pequeños golpes sin astillarse. Además, su resistencia térmica es superior a la del PLA o el PETG, un factor relevante porque la hélice está cerca del motor y del flujo de aire caliente que este genera.

**Consejos para imprimir Nylon en la Anycubic Chiron**:

- **Seca el filamento antes de usarlo**. El Nylon absorbe humedad rápidamente; imprimirlo húmedo produce burbujas, mal acabado superficial y pérdida de resistencia mecánica. Guárdalo con desecante y, si es posible, usa un secador de filamento justo antes de imprimir.
- **Temperaturas orientativas**: boquilla en el rango **250–270 °C** y cama caliente en **70–90 °C** (ajusta según la ficha técnica del fabricante del Nylon que uses). La Chiron puede alcanzar estas temperaturas, pero verifica que el hotend y el termistor estén en buen estado.
- **Velocidad moderada**: para Nylon conviene no superar **40–50 mm/s** en perímetros externos; velocidades altas aumentan el riesgo de delaminación y de malas uniones entre capas.
- **Ventilador de capa bajo o apagado** en las primeras capas: el Nylon necesita conservar calor para que las capas se fusionen bien. Un enfriamiento excesivo favorece el desprendimiento y las grietas.
- **Usa una boquilla de acero o endurecida** si el Nylon lleva fibra (por ejemplo, PA-CF). Para Nylon sin refuerzo, una boquilla de latón en buen estado suele ser suficiente, pero revisa el desgaste.

### Por qué ABS para el chasis

El chasis debe ser **rígido, estable dimensionalmente y capaz de soportar el calor** que generan los componentes electrónicos y los motores. El ABS ofrece **alta rigidez y una temperatura de servicio superior a la del PETG**, lo que lo hace adecuado para una estructura que no debe deformarse ni perder alineación con el calor. Su principal desventaja es la **tendencia al warping**, pero con una cama bien nivelada y temperaturas adecuadas se puede controlar.

**Consejos para imprimir ABS en la Anycubic Chiron**:

- **Cama caliente a 100–110 °C** y **boquilla a 240–260 °C** como punto de partida. Ajusta según el fabricante.
- **Minimiza las corrientes de aire**: el ABS se contrae al enfriarse y las corrientes de aire frío acentúan el warping. Si no tienes recinto, puedes improvisar uno con una caja de cartón grande o una bolsa de plástico resistente al calor; incluso una barrera que corte el aire acondicionado o las corrientes de la habitación ayuda.
- **Primera capa lenta y bien aplastada**: una primera capa gruesa y con buena adhesión es la mejor defensa contra el despegue de las esquinas. Usa laca o adhesivo para cama si es necesario.
- **Evita el ventilador de capa** en las primeras capas y mantenlo al mínimo durante el resto de la impresión.

### Por qué TPU para las partes defensivas

Las defensas, topes y protectores tienen una misión distinta: **absorber energía de impacto y amortiguar vibraciones** sin transmitirlas al chasis. El TPU es el material idóneo porque es **flexible y elástico**, y puede deformarse repetidamente sin romperse. En la práctica, una defensa de TPU bien impresa sobrevive a golpes que fracturarían la misma pieza en ABS o PLA.

**Consejos para imprimir TPU en la Anycubic Chiron**:

- **Velocidad baja**: el TPU tiende a atascarse si se imprime rápido. Se recomienda **30–50 mm/s** o incluso menos en el extrusor; la Chiron, con extrusión directa, maneja el TPU flexible mejor que una configuración Bowden, pero la lentitud sigue siendo clave.
- **Temperaturas orientativas**: boquilla **200–220 °C** y cama **40–60 °C**.
- **Retracción reducida**: el TPU se comprime y expande en el extrusor; una retracción excesiva puede provocar atascos. Empieza con valores bajos y ajusta según los hilos (*stringing*) que veas.
- **Diseña las piezas con el TPU en mente**: evita paredes demasiado finas y usa rellenos que permitan cierta flexibilidad sin colapsar. Para defensas, un patrón de relleno flexible (como gyroid) suele funcionar bien.

### Hélices: modelo V3 Tri-Loop modificado

Para las hélices se partió del modelo **“V3 Tri-Loop or Tri-Blade Toroidal Propellers for FPV Drone Quadcopter Cinewhoop”** de STRIKING FPV en Printables. Es un diseño **toroidal de tercera generación** que busca mejorar la respuesta de la hélice reduciendo peso en el borde exterior y manteniendo una geometría de pala más convencional que la de versiones anteriores. El autor incluye archivos **STEP y Fusion 360** para tallas desde 40 mm hasta 5 pulgadas, lo que permite adaptar el modelo a distintos motores y configuraciones.

- Modelo original: [Printables – V3 Tri-Loop Toroidal Propellers](https://www.printables.com/model/393972-v3-tri-loop-or-tri-blade-toroidal-propellers-for-f)

En este proyecto se **modificó el archivo `.f3d` original** para que las hélices resultantes fueran **compatibles con los motores 1503 Mount-T**. El archivo listo para imprimir está disponible en el repositorio:

- [**Diseños3D/V3 Tri-Loop 3-inch.stl**](https://github.com/farid3312/Pysimverse-DroneESP/blob/main/Dise%C3%B1os3D/V3%20Tri-Loop%203-inch.stl)

Este STL puede descargarse y usarse en cualquier impresora FDM; en nuestro caso se imprimirá en la **Anycubic Chiron con Nylon**, siguiendo las recomendaciones de secado, temperatura y velocidad indicadas arriba.

#### Hélices CW y CCW: por qué hay que imprimir dos versiones

En un dron tipo cuadricóptero, los motores no giran todos en el mismo sentido: **dos giran en sentido horario (CW, *clockwise*) y dos en sentido antihorario (CCW, *counter-clockwise*)**. Esto es necesario para compensar el par de reacción de los motores y mantener el dron estable en yaw. Como consecuencia, las hélices también deben tener **dos sentidos de paso distintos**: una hélice CW no genera empuje correctamente si se monta en un motor que gira CCW, y viceversa.

El archivo `V3 Tri-Loop 3-inch.stl` corresponde a **una sola mano o sentido de giro**. Para obtener la hélice del sentido opuesto no hace falta otro archivo: se usa la función **“Mirror” o “Espejo”** del software de laminado o *slicer* (Anycubic Slicer, Cura, PrusaSlicer, etc.). Al aplicar un espejo sobre el eje **X** o **Y** —siempre en el plano horizontal, sin invertir el eje Z— se obtiene la hélice de sentido contrario.

**Procedimiento recomendado:**

1. Carga el STL original en el slicer y láminado tal cual. Esa será la hélice de un sentido, por ejemplo **CCW**.
2. Duplica el modelo y aplica **Mirror/Espejo en X o en Y**. Esa será la hélice del sentido opuesto, **CW**.
3. Revisa la vista previa: la curvatura y el paso de la pala deben verse invertidos respecto al original. No basta con girar la pieza 180° ni con voltearla boca abajo; eso no cambia la mano de la hélice.
4. Imprime **dos hélices del sentido normal y dos del sentido espejado** para completar un cuadricóptero. Si quieres llevar repuestos, imprime pares completos: una normal y una espejada por cada repuesto.
5. Etiqueta o marca las piezas inmediatamente después de imprimirlas. Al ser geométricamente similares, es fácil confundirlas y montarlas en el motor equivocado.

**Montaje en los motores:**

- Monta cada hélice en un motor cuyo **sentido de giro coincida con el de la hélice**. La hélice normal va en los motores que giran en un sentido y la espejada en los que giran en el sentido contrario.
- Verifica la dirección de giro de cada motor desde el software de los ESCs o la controladora antes de montar las hélices. Si un motor gira al revés, invierte dos cables del motor o cambia su sentido en la configuración del ESC.
- Si los motores o las tuercas tienen **rosca CW/CCW**, usa la tuerca correspondiente a cada lado. En montajes tipo **Mount-T** esto no suele aplicar, pero conviene comprobarlo según el motor concreto.
- Antes del primer vuelo, haz una prueba **sin hélices** para confirmar el sentido de giro de los cuatro motores y después monta las hélices con la orientación correcta.

> **Regla práctica:** si al acelerar el dron tiende a volcarse o a girar de forma violenta nada más despegar, lo primero que hay que revisar es si una hélice está montada en el motor equivocado o si se imprimió el sentido incorrecto.

### Estado del chasis y las piezas de TPU

El **chasis en ABS** y las **piezas defensivas en TPU** se están desarrollando y se publicarán próximamente en este mismo repositorio de GitHub. Mientras tanto, las decisiones de material y los parámetros de impresión aquí descritos sirven como base para cuando los archivos estén disponibles.

### Consejos generales que aplican a todos los materiales

- **Orienta las piezas pensando en las cargas**: en piezas estructurales, imprime de forma que las capas no queden perpendiculares a los esfuerzos principales (por ejemplo, evita que la unión entre capas sea el punto más solicitado de un brazo o un soporte).
- **Aumenta el número de perímetros antes que el relleno**: en drones, las paredes sólidas suelen aportar más resistencia que un relleno alto. Para piezas sometidas a impacto, 3–4 perímetros con un relleno moderado (20–40 %) suele ser un buen equilibrio.
- **Prueba siempre una pieza de calibración** antes de imprimir una hélice o un chasis completo: un cubo de 20 mm o una torre de temperatura te dirán si el material está seco, si la temperatura es la correcta y si la adhesión entre capas es buena.
- **Registra los parámetros que funcionan**: cada bobina de filamento (incluso del mismo tipo) puede comportarse de forma ligeramente distinta. Anotar temperatura, velocidad y retracción para cada marca y color ahorra tiempo y material en el futuro.

## Felicitacciones una vez montado todo, solo queda probar el dron, has llegado lejos felicitate no cualquiera llega a este punto, muchos animos y a probar el drone y a seguir imagenindo y creciendo recuerda siempre disfrutando lo que haces, como una frase de una pelicula recuerda que tu eres lo que ames no lo que te ame.