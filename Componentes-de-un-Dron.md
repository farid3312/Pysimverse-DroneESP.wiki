# Construcción de un dron de bajo coste con ESP32-S3

Existen múltiples componentes que se pueden integrar para construir un dron. Podemos colocarles diferentes tipos de cámaras, dispositivos GPS, sensores como LiDARs, infrarrojos, servomotores, entre muchos más.

En este caso, para la construcción del dron será mejor centrarse solo en los componentes más importantes:

## Materiales

- ESP32-S3
- IMU
- Motores
- ESC o variadores
- PDB (placa de distribución de energía)
- Hélices
- Baterías
- Speaker

Teniendo todos estos componentes podemos construir nuestro primer dron de bajo coste y ponerlo a prueba.

Pero antes de la construcción se debe tener en cuenta para qué sirve cada uno de los componentes electrónicos. De esta manera entenderemos el funcionamiento de un dron en conjunto con la parte física, y podremos adaptarlo a nuestra manera y gusto.

---

## Consideraciones previas

Antes de empezar, se debe tener en cuenta para qué quieres el dron, ya que así podrás construir el mejor dron posible para cada escenario. Para ello, ten en cuenta factores como:

- Eficiencia
- Tiempo de vuelo
- Carga
- Acrobacias
- Escenarios en los que quieres utilizarlo

---

## ESP32-S3

<p align="center">
  <img src="https://github.com/user-attachments/assets/b5b9241d-550c-4ba7-bf25-660c266bb9af" alt="ESP32-S3" width="300">
</p>

La ESP32-S3 es un microcontrolador que nos ayudará como el cerebro que hará los cálculos necesarios para leer datos como los de la IMU y, de esta manera, lograr controlar cada uno de los motores. Esto nos permitirá volar el dron de manera segura y sin destruirlo en el intento.

Los microcontroladores pueden leer grandes cantidades de datos, analizarlos y procesarlos. En este caso, la ESP32-S3 cuenta con múltiples funcionalidades como WiFi y Bluetooth, además de diferentes protocolos de comunicación como SPI, I2C, UART, e incluso trae un LED RGB.

Tiene bajo consumo, lo cual es fundamental para un vuelo prolongado. Tenemos que tener en cuenta diferentes aspectos, entre los que están los diferentes pines y que no podemos emplear todos; cada uno tiene su uso.

Muchos pines se repiten en algunas características, como los ADC, que convierten los datos analógicos a digitales. Esto quiere decir que toma datos con ayuda de sensores o por sí mismos, y toma valores de variables físicas como voltajes, calor, humedad, y los transforma en datos digitales (0 y 1), lo cual ayuda a comprender mejor qué son estos datos. También se puede emplear lo contrario: tomar datos digitales y convertirlos en analógicos.

También hay que tener en cuenta el funcionamiento de la ESP32: funciona con 5 V, pero entrega valores de 3.3 V por sus pines. Se puede alimentar de diferentes maneras, como por el puerto USB o por el pin VIN. Recuerda no olvidarte de conectar el GND o negativo en otros casos.

Para nuestro caso, le cargaremos un firmware que hará que se pueda programar con un programa llamado Betaflight. Esto es posible gracias al repositorio:

- https://github.com/rtlopez/esp-fc

---

## IMU

<p align="center">
  <img src="https://github.com/user-attachments/assets/438229b1-ced1-46d0-a63c-b508d71f506a" alt="Módulos IMU MPU" width="300">
</p>

Las IMU o unidades de medición inercial nos ayudan a medir diferentes parámetros como el movimiento, la aceleración y la orientación de un objeto en el espacio.

Hay de varios tipos; algunos incluso traen consigo magnetómetros para leer el campo magnético y servir como una brújula que apunta hacia el norte. Existen módulos llamados MPU; en este caso están los MPU-6500, MPU-6050, entre otros.

---

## Motores

<p align="center">
  <img src="https://github.com/user-attachments/assets/66ad664f-5382-4f99-8822-b89dd40fcb7f" alt="Motor brushless 1307" width="400">
</p>

En este caso, la elección de unos buenos motores es importante y se deben tener en cuenta diversos aspectos, como:

- Tamaño del estator
- Dimensiones de las hélices
- Consumo
- Tipo de motor
- Los KV del motor
- Entre otros factores más

Iniciaremos poco a poco.

### Tipos de motores

<p align="center">
  <img src="https://github.com/user-attachments/assets/58788bb0-dc01-4c92-b7d9-58a16c93155c" alt="Comparación motores brushless y brushed" width="600">
</p>

En este caso hay 2 tipos de motores que se emplean en drones: los brushless o los brushed. Para entenderlos de una manera más fácil y entendible: los que emplean escobillas y los que no.

Los motores que emplean escobillas o brushed son buenos, pequeños y suelen venir en forma de cilindro. Estos emplean unas escobillas o carboncillos y, a través de la fricción de estos, controlan la dirección del motor. Son buenos en varios aspectos, como en su costo, y se pueden emplear con una placa simple o directamente conectándolos a una batería. Pero su principal desventaja es el desgaste, pues las escobillas se desgastan después de un tiempo.

Por lo cual, para drones es mejor emplear los motores brushless, pues estos no funcionan con escobillas, sino más bien con los ESC o variadores, de los que hablaremos más adelante. Básicamente, son controlados por una placa electrónica que le dicta cuántas revoluciones debería girar y en qué dirección, en algunos casos.

Estos motores giran gracias a que funcionan con 3 bobinas y emplean el uso de imanes de neodimio, jugando al tira y afloja para hacer su movimiento. Pues un imán A+ es atraído a un imán B-, pero al momento de llegar a este, el imán B- cambia por el C-, y así de manera muy pero muy rápida, logrando el movimiento de los motores.

### Tamaño del estator y los KV

<p align="center">
  <img src="https://github.com/user-attachments/assets/28e877ee-c601-4841-860c-9e5dffe1e57b" alt="Estator de motor" width="400">
</p>

Para seleccionar un buen motor y construir un dron según su requerimiento, se debe tener presente el tamaño del estator, pues este nos indica las dimensiones del motor.

Cabe aclarar que el estator es la parte fija del motor y el rotor es la parte que rota o gira. En este caso, suelen vender los motores con una etiqueta; por ejemplo, puede ser 2207, indicándonos 22 mm de diámetro x 7 mm de altura.

Además, no solo es un número a tener en cuenta, pues el diámetro y la altura determinan la intensidad de su campo magnético y la capacidad de salida de torque. Lo cual nos dice que un estator más grande produce más empuje, permitiéndonos emplear hélices más grandes y de mayor paso.

Pero esto no es todo, pues seleccionar el motor ideal nos daría mejor funcionamiento dentro del rango de eficiencia óptimo. Si no lo seleccionamos bien, necesitaría mayores RPM para lograr el empuje necesario, aumentando el consumo de corriente y acortando el tiempo de vuelo.

Esto es importante al hablar del tiempo de vuelo, pues seleccionar un motor de un tamaño sobredimensionado tiende a gastar más corriente, lo cual no lo haría viable para vuelos más largos.

Por último, la maniobrabilidad: dependiendo de a qué quieras apuntar, se necesitan respuestas rápidas al igual que aceleración. Los motores pequeños y de altas RPM nos ofrecen un manejo mucho más rápido; pero si se quiere un dron para fotografía, se buscaría un empuje más suave y estable, por lo cual los motores grandes serían mejores para estos menesteres.

Por lo tanto se deben tener en cuenta los KV, que nos dicen cuántas revoluciones por voltio entregará el motor, teniendo la siguiente fórmula:

`RPM (teóricas) = KV × Voltaje aplicado`

Por lo cual es recomendable tener presente los siguientes usos:

| Uso | KV | Tamaño de motor | Característica |
|---|---|---|---|
| Drones de carreras / cine | KV alto | 2207, 2306 | Motores de tamaño mediano (eficiencia y velocidad de respuesta) |
| Cruceros de largo alcance | KV bajo | 2806, 3110 | Motores de gran diámetro (eficiencia y resistencia) |
| Microdrones | — | 1103, 0802 | Motores pequeños (mejor peso y agilidad) |

La elección del motor se basa en qué área quieras emplearlo: si es para fotografía, carreras, acrobacias, carga, como juguete, entre otros. Teniendo en cuenta los diferentes aspectos de eficiencia, escenario, tamaño, maniobrabilidad, tiempo de vuelo y empuje.

Para tener más ideas sobre los motores, consultar páginas como:

- https://www.ligpower.com/blog/fpv-drone-motor-sizes-guide.html

---

## ESC o variadores

<p align="center">
  <img src="https://github.com/user-attachments/assets/ccebcf77-6608-42a2-9cb1-811eefa44898" alt="ESC o variadores" width="700">
</p>

Los ESC (Electronic Speed Controller) o variadores son los encargados de controlar la velocidad y la dirección de los motores brushless. Reciben una señal desde el controlador de vuelo —en este caso la ESP32-S3 con el firmware esp-fc / Betaflight— y conmutan la energía de la batería entre las tres fases del motor para hacerlo girar.

Características importantes a tener en cuenta:

- **Corriente continua y pico:** deben soportar la corriente que consume el motor. Si se quedan cortos, pueden calentarse o quemarse.
- **Voltaje soportado:** normalmente se especifican para 2S, 3S, 4S, 6S, etc. Debe coincidir con la batería que vas a usar.
- **Protocolo de comunicación:** PWM, OneShot, Multishot, DShot150/300/600. DShot es digital, más rápido y confiable.
- **Firmware:** BLHeli_S, BLHeli_32, AM32, Bluejay, entre otros. Algunos permiten telemetría, freno, dirección invertida y configuración avanzada.
- **Tipo:** individuales (uno por motor) o 4 en 1 (una sola placa para los cuatro motores).
- **BEC integrado:** algunos ESC incluyen un regulador que entrega 5 V o 12 V para alimentar la controladora o periféricos.

Para un primer dron, un ESC 4 en 1 suele simplificar el cableado. Es importante calibrarlos o configurarlos según el protocolo que use el firmware, verificar la polaridad, usar condensadores si hay picos de voltaje y mantener una buena ventilación.

---

## PDB (placa de distribución de energía)

<p align="center">
  <img src="https://github.com/user-attachments/assets/a7a802ac-8543-4d35-b6f3-49635196ab59" alt="PDB placa de distribución de energía" width="350">
</p>

La PDB (Power Distribution Board) o placa de distribución de energía se encarga de repartir la energía de la batería hacia los ESC, la controladora y otros componentes. También puede incluir reguladores de voltaje (BEC), filtros para reducir ruido eléctrico y sensores de corriente o voltaje.

Funciones comunes:

- Distribuir los polos positivo y negativo de la batería.
- Integrar reguladores de 5 V y/o 12 V para alimentar la ESP32-S3, la IMU, el receptor, el speaker, etc.
- Incluir un sensor de corriente para telemetría.
- Incorporar filtros LC o condensadores para estabilizar la energía.

En builds modernas, muchas veces el ESC 4 en 1 ya integra la función de PDB, por lo que no siempre es necesario usar una placa separada. Si usas una PDB independiente, revisa que soporte la corriente total del dron, que las pistas sean lo suficientemente gruesas y que las soldaduras estén bien hechas. Nunca inviertas la polaridad.

---

## Hélices

<p align="center">
  <img src="https://github.com/user-attachments/assets/c4f2b62f-fba4-4808-b480-7c0cd26142c0" alt="Hélices para dron" width="400">
</p>

Las hélices son las que convierten la rotación del motor en empuje. Su elección afecta directamente la eficiencia, la velocidad, la maniobrabilidad y el tiempo de vuelo.

Aspectos importantes:

- **Diámetro y paso:** normalmente se expresan como `diámetro x paso x número de aspas`. Por ejemplo, una hélice `5045x3` tiene 5.0 pulgadas de diámetro, 4.5 pulgadas de paso y 3 aspas.
- **Número de aspas:** menos aspas suelen dar más eficiencia; más aspas dan más empuje y respuesta, pero consumen más.
- **Material:** plástico, nylon reforzado, fibra de carbono. Las de nylon o policarbonato son comunes en FPV.
- **Dirección:** existen hélices CW (horario) y CCW (antihorario). Deben montarse en el motor correspondiente.
- **Balanceo:** hélices desbalanceadas generan vibraciones que afectan la IMU y el control de vuelo.
- **Compatibilidad:** deben ir acordes al tamaño del motor, los KV y el voltaje de la batería. Una hélice demasiado grande puede sobrecargar el motor y el ESC.

Para un primer dron, conviene empezar con hélices de paso moderado y material resistente a impactos.

---

## Baterías

<p align="center">
  <img src="https://github.com/user-attachments/assets/64801356-a871-4801-aa81-b9e66335e01e" alt="Baterías LiPo" width="300">
</p>

La batería es la fuente de energía del dron. En la mayoría de drones de bajo coste se usan baterías LiPo (polímero de litio), aunque también existen Li-Ion y LiHV.

Conceptos clave:

- **Celdas en serie (S):** cada celda LiPo tiene un voltaje nominal de 3.7 V, máximo de 4.2 V y mínimo recomendado de 3.0 a 3.5 V.  
  - 3S = 11.1 V nominal  
  - 4S = 14.8 V nominal  
  - 6S = 22.2 V nominal
- **Capacidad (mAh):** indica cuánta energía puede almacenar. A mayor capacidad, más tiempo de vuelo, pero también más peso.
- **Tasa de descarga (C):** indica cuánta corriente puede entregar de forma segura. Por ejemplo, una batería de 1500 mAh y 100C puede entregar teóricamente 150 A.
- **Conectores:** XT30, XT60, XT90, entre otros. Deben coincidir con el resto del dron.
- **Seguridad:** usa siempre un cargador balanceador, no descargues por debajo del mínimo, almacena las baterías a ~3.8 V por celda, no las perfores ni las expongas al calor, y cárgalas en una bolsa ignífuga.

La elección de la batería depende del peso total, los motores, los ESC y el tiempo de vuelo deseado.

---

## Speaker

<p align="center">
  <img src="https://github.com/user-attachments/assets/2aaa5d24-b3ba-4314-85a6-e71f082ca867" alt="Speaker o buzzer" width="400">
</p>

El speaker o buzzer es un pequeño altavoz que se usa para emitir alertas y dar feedback durante el vuelo. En Betaflight se conoce como beeper y permite identificar estados como:

- Dron armado o desarmado.
- Batería baja.
- Pérdida de señal del receptor.
- Modo de vuelo activado.
- Localización del dron si se pierde.

Tipos:

- **Buzzer activo:** emite un tono fijo cuando se le aplica voltaje.
- **Buzzer pasivo:** necesita una señal PWM para generar diferentes tonos.
- **Speaker dedicado:** puede reproducir tonos más complejos, pero consume más.

Debe conectarse a un pin del controlador o a la placa controladora, respetando el voltaje y la corriente. Si consume más de lo que el pin puede entregar, se necesita un transistor o driver. Ubícalo en un lugar donde el sonido no quede bloqueado por la estructura.

---

## Enlaces útiles

- Firmware esp-fc para ESP32:  
  https://github.com/rtlopez/esp-fc
- Guía de tamaños de motores FPV:  
  https://www.ligpower.com/blog/fpv-drone-motor-sizes-guide.html
- Betaflight:  
  https://betaflight.com/

---

> Nota: Antes de soldar y ensamblar, verifica la compatibilidad entre la ESP32-S3, el firmware esp-fc, los ESC, la IMU, la batería y las hélices. Un error de polaridad o de voltaje puede dañar componentes.