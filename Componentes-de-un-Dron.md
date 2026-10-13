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

Antes de empezar, también se debe tener en cuenta para qué quieres el dron, ya que así podrás construir el mejor dron posible para cada escenario. Para ello, ten en cuenta factores como:

- Eficiencia
- Tiempo de vuelo
- Carga
- Acrobacias
- Escenarios en los que quieres utilizarlo

---

## ESP32-S3

<img width="757" height="1600" alt="esp32s3" src="https://github.com/user-attachments/assets/b5b9241d-550c-4ba7-bf25-660c266bb9af" />

La ESP32-S3 es un microcontrolador que nos ayudará como el cerebro que hará los cálculos necesarios para leer datos como los de la IMU y, de esta manera, lograr controlar cada uno de los motores. Esto nos permitirá volar el dron de manera segura y sin destruirlo en el intento.

Los microcontroladores pueden leer grandes cantidades de datos, analizarlos y procesarlos. En este caso, la ESP32-S3 cuenta con múltiples funcionalidades como WiFi y Bluetooth, además de diferentes protocolos de comunicación como SPI, I2C, UART, e incluso trae un LED RGB.

Tiene bajo consumo, lo cual es fundamental para un vuelo prolongado. Tenemos que tener en cuenta diferentes aspectos, entre los que están los diferentes pines y que no podemos emplear todos; cada uno tiene su uso.

Muchos pines se repiten en algunas características, como los ADC, que convierten los datos analógicos a digitales. Esto quiere decir que toma datos con ayuda de sensores o por sí mismos, y toma valores de variables físicas como voltajes, calor, humedad, y los transforma en datos digitales (0 y 1), lo cual ayuda a comprender mejor qué son estos datos. También se puede emplear lo contrario: tomar datos digitales y convertirlos en analógicos.

También hay que tener en cuenta el funcionamiento de la ESP32: funciona con 5 V, pero entrega valores de 3.3 V por sus pines. Se puede alimentar de diferentes maneras, como por el puerto USB o por el pin VIN. Recuerda no olvidarte de conectar el GND o negativo en otros casos.

Para nuestro caso, le cargaremos un firmware que hará que se pueda programar con un programa llamado Betaflight. Esto es posible gracias al repositorio:

- https://github.com/rtlopez/esp-fc

---

## IMU

<img width="365" height="741" alt="MPUs" src="https://github.com/user-attachments/assets/438229b1-ced1-46d0-a63c-b508d71f506a" />

Las IMU o unidades de medición inercial nos ayudan a medir diferentes parámetros como el movimiento, la aceleración y la orientación de un objeto en el espacio.

Hay de varios tipos; algunos incluso traen consigo magnetómetros para leer el campo magnético y servir como una brújula que apunta hacia el norte. Existen módulos llamados MPU; en este caso están los MPU-6500, MPU-6050, entre otros.

---

## Motores

En este caso, la elección de unos buenos motores es importante y se deben tener en cuenta diversos aspectos, como:

- Tamaño del estator
- Dimensiones de las hélices
- Consumo
- Tipo de motor
- Los KV del motor
- Entre otros factores más

Iniciaremos poco a poco.

### Tipos de motores

<img width="1105" height="487" alt="motoresBrushlesBrushed" src="https://github.com/user-attachments/assets/58788bb0-dc01-4c92-b7d9-58a16c93155c" />

En este caso hay 2 tipos de motores que se emplean en drones: los brushless o los brushed. Para entenderlos de una manera más fácil y entendible: los que emplean escobillas y los que no.

Los motores que emplean escobillas o brushed son buenos, pequeños y suelen venir en forma de cilindro. Estos emplean unas escobillas o carboncillos y, a través de la fricción de estos, controlan la dirección del motor. Son buenos en varios aspectos, como en su costo, y se pueden emplear con una placa simple o directamente conectándolos a una batería. Pero su principal desventaja es el desgaste, pues las escobillas se desgastan después de un tiempo.

Por lo cual, para drones es mejor emplear los motores brushless, pues estos no funcionan con escobillas, sino más bien con los ESC o variadores, de los que hablaremos más adelante. Básicamente, son controlados por una placa electrónica que le dicta cuántas revoluciones debería girar y en qué dirección, en algunos casos.

Estos motores giran gracias a que funcionan con 3 bobinas y emplean el uso de imanes de neodimio, jugando al tira y afloja para hacer su movimiento. Pues un imán A+ es atraído a un imán B-, pero al momento de llegar a este, el imán B- cambia por el C-, y así de manera muy pero muy rápida, logrando el movimiento de los motores.

### Tamaño del estator y los KV

<img width="536" height="482" alt="estator" src="https://github.com/user-attachments/assets/28e877ee-c601-4841-860c-9e5dffe1e57b" />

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