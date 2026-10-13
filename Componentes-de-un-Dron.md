Existen multiples componentes que se pueden integrar para construir un dron, podemos colocarles diferentes tipos de cámaras, dispositvos gps, sensores como lidares, infrarojos, servomotores, entre muchos más, en este caso para la construccion del dron seria mejor centrarse solo en los componentes mas importantes, en este caso en los siguientes:

### Materiales
- Esp32-s3
- IMU
- motores
- ESC o variadores
- PDB (placa de distribucion de energia)
- Elices
- Baterias
- Speaker

teniendo todos estos componentes podemos contruir nuestro primer drone de bajo coste y ponerlo a prueba.

Pero antes de la construccion se deben tener encuenta para que sirve cada uno de los componentes electronicos y de esta manera entender el funcionamiento de un dron en conjunto con la parte fisica entenderemos y adaptaremos el dron a nuestra manera y gusto.

Antes de empezar se debe tener encuenta para que quieres el drone para construir el mejor drone posible para cada escenario, para ello ten encuenta los factores como eficiencia, tiempo de vuelo, carga, acorbacias, los escenarios que quieres utilizarlo.
### ESP32 -s3 

<img width="757" height="1600" alt="esp32s3" src="https://github.com/user-attachments/assets/b5b9241d-550c-4ba7-bf25-660c266bb9af" />

la esp32 es un microcontrolador que nos ayudara como el cerebro que hará los calculos necesarios para leer datos como los de la IMU y de esta manera lograr controlar cada uno de los motores permitiendonos volar el dron de manera segura y sin destruirlo en el intento, los microcontoladores pueden leer grandes cantidades de datos, analizaarlos y procesarlos en este caso la esp32-s3 cuenta con multiples funcionalidades como WIFI y Bluetooth, además de diferentes protocolos de comunicacion como lo son SPI, I2c, UART e incluso trae un led RGB, tiene bajo consumo lo cual es fundamental para un vuelo prolongado, tenemos que tener encuenta diferentes aspectos entre los que estan los diferentes pines y que no podemos emplear todos, cada uno tiene su uso, muchos se repiten en algunas caracteristicas como lo son los ADC que convierten los datos analogicos a digitales lo que nos quiere decir que toma datos con ayuda de sensores o por si mismos y toma valores de variables fisicas como voltages, calor, humedad y los transforma en datos digitales (0 y 1), lo cual lo ayuda a comprender mejor que son estos datos, tambien se puede emplear lo contrario tomar datos digitales y convertirlos en analogicos, tambien tener encuenta el funcionamiento de la esp32 esta funciona con 5v pero entrega valores de 3.3v por sus pines, se la puede alimentar de diferentes maneras, como lo vienen siendo por el puerto usb o por el pin VIN, recuerda de no olvidarte de conectar el GND o - en otros casos, para nuestro caso le cargaremos un fimware que hará que se pueda programar con un programa llamado betaflight, esto gracias al repositorio de : https://github.com/rtlopez/esp-fc

### IMU 
<img width="365" height="741" alt="MPUs" src="https://github.com/user-attachments/assets/438229b1-ced1-46d0-a63c-b508d71f506a" />

las Imu o unidades de medicion inercial nos ayudan a medir diferentes parametros como el movimiento, la aceleración y la orientación de un objeto en el espacio, hay de varios tipos algunos incluso traen consigo magnetometros para leer el campo magnetico y servir como una brujula que apunta hacia el norte, existen modulos llamados MPU en este caso estan los MPU-6500, MPU-6050 ...

### Motores 
En este caso la eleccion de unos buenos motores es importante y se debe tener encuenta diversos aspectos como lo vienen siendo el tamaño del estator,dimensiones de las elices, consumo, tipo de motor, los KV del motor entre otros factores mas, iniciaremos de poco en poco.

1. ### tipos de motores:

<img width="1105" height="487" alt="motoresBrushlesBrushed" src="https://github.com/user-attachments/assets/58788bb0-dc01-4c92-b7d9-58a16c93155c" />

En este caso hay 2 tipos de motores que se emplean en drones, los brushless o los brushed, para entenderlos de una manera mas facil y entendible los que emplean escobillas y los que no, en este caso los motores que emplean escobillas o brushed son buenos, pequeños y suelen venir en forma de cilindro, estos emplean unas escobillas o carboncillos y a travez de la friccion de estos controlan la direccion del motor, son buenos en varios aspectos como en su costo y se puede emplear con una placa simple o directamente conectandolo a una bateria, pero su principal desventaja es el desgaste pues las escobillas se desgastan despues de un tiempo, por lo cual para drones es mejor emplear los motores brushless pues estos no funcionan con escobillas si no mas bien con los ESC o variadores que hablaremos mas adeltante, pero basicamente son controlados por una placa electronica que le dicta cuantas revoliciones deberia de girar y en que direccion en algunos casos, estos motores giran gracias a que funcionan con 3 bobinas y empleando el uso de imanes de neodimio y juegan al tira y afloja para hacer su movimiento, pues un iman A+ es atraido a un iman B- pero al momento de llegar a este el iman B- cambia por el C- y así de manera muy pero muy rapida logrando el movimiento de los motores.

2. ### tamaño del estator y los KV 
<img width="536" height="482" alt="estrator" src="https://github.com/user-attachments/assets/28e877ee-c601-4841-860c-9e5dffe1e57b" />

para seleccionar un buen motor y construir un dron segun su requerimiento se debe tener presente el tamaño del estrator pues este nos indica las dimensiones del motor, cabe aclarar que el estator es la parte fija del motor y el rotor es la parte que rota del motor o la que gira, en este caso suelen vender los motores con una etiqueta en este caso puede ser la 2207 indicandonos 22mm de diametro x 7mm de altura, ademas no solo es un numero a tener encuenta pues el diametro y la altura determinan la intensidad de su campo magnético y la capacidad de salida de torque, lo cual nos dice que un estator mas grande produce mas empuje permitiendonos emplear elices mas grandes y de mayor paso, pero esto no es todo pues seleccionar el motor ideal nos daria mejor funcionamiento dentro del rango de eificiencia optimo, pero si no lo seleccionamos bien pues necesitaria mayores RPM para lograr el empuje necesario logrando aumentar el consumo de corriente y acortando el tiempo de vuelo, lo cual es importante hablar del tiempo de vuelo pues seleccionar un motor de un tamaño sobredimensionado tiende a gastar mas corruente lo cual no lo haria viable para vuelos mas largos, por ultimo la maniobrabilidad pues dependiendo a que quieras apuntar se necesitan respuestas rapidas al igual que la aceleracion, siendo pues que los motores pequeños y de altas RPM nos ofrecen un manejo mucho mas rapido, pero si se quiere un dron para fotografia se buscaria un empuje mas suave y estable lo cual los motores grandes serian mejores para estos menesteres.
por ultimo se deben tener encuenta los KV que nos dicen cuantas revoluciones por voltio entregara el motor teniendo la siguiente formula: 

RPM(teóricas)= KV x Voltaje aplicado

por lo cual es recomendable tener presente los siguientes usos:
drones de carreras/ cine: (KV alto, motor 2207,2306) motores de tamaño medianos (eficiencia y velocidad de respuesta).
cruceros de largo alcance: (KV bajo, motor 2806, 3110) motores grande diametro (eficiencia y resistencia)
microdrones: (motores 1103, 0802), motores pequeños (mejor peso y agilidad)

por lo cual la eleccion del motor se basa en que area quieras emplearlo si es para fotografia, carreras, acrobacias, carga, como juguete entre otros, teniendo encuenta los diferentes aspectos de eficiencia, escenario, tamaño, maniobrabilidad, tiempo de vuelo y empuje.
para tener mas ideas sobre los motores consultar paginas de ello como lo es :
https://www.ligpower.com/blog/fpv-drone-motor-sizes-guide.html


