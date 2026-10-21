# Configuración e instalación del firmware en ESP32 con Betaflight Configurator

En esta guía aprenderemos a instalar el firmware `esp-fc` en una ESP32, configurar Betaflight Configurator, conectar el sensor IMU (MPU6500) y configurar los pines mediante la terminal CLI.

---

## 1. Instalación de controladores

Antes de comenzar, instala los controladores necesarios para que el computador reconozca la ESP32. Los más comunes son:

- **CP2102**
- **CH340**

Puedes consultar el siguiente video para realizar la instalación:

[Tutorial de instalación de drivers](https://www.youtube.com/watch?v=Hcj1CokUa68)

---

## 2. Instalación del firmware `esp-fc`

Para este procedimiento utilizaremos el firmware del proyecto [rtlopez/esp-fc](https://github.com/rtlopez/esp-fc).

### Descarga del firmware

1. Accede a [esp-fc Releases](https://github.com/rtlopez/esp-fc/releases).
2. En **Assets**, descarga el archivo `.zip` correspondiente a tu modelo de ESP32.
3. Descomprime el archivo para obtener el firmware `.bin`.

### Carga del firmware

1. Ingresa a [Espressif Web ESPTool](https://espressif.github.io/esptool-js/).
2. Conecta la ESP32 y selecciona el puerto COM correspondiente.
3. Selecciona el archivo `.bin` descargado.
4. Configura la dirección de memoria indicada para el firmware.
5. Haz clic en **Program** y espera a que finalice la instalación.

> **Nota:** verifica la dirección de memoria y la velocidad de transmisión recomendadas para tu placa y versión del firmware. No todos los archivos `.bin` utilizan necesariamente la dirección `0x00`.

Al terminar, cierra la herramienta para liberar el puerto COM.

---

## 3. Configuración de Betaflight Configurator

Descarga Betaflight Configurator desde su [repositorio oficial](https://github.com/betaflight/betaflight-configurator/releases).

En este tutorial se utilizó la versión 10.0.0 para Windows de 64 bits.

Para evitar los reinicios inesperados observados durante las pruebas, abre el programa, accede a **Options** mediante el icono de engranaje y desactiva la opción **Autocompletar CLI Avanzado**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cfd50e2c-4648-4cc4-a56a-7aedde33ea05" alt="Opciones de Betaflight Configurator" width="700">
</p>

---
### Nota: para ver la conexión circuital del Drone entrar al sitio : 
https://app.cirkitdesigner.com/project/94a16c54-23db-4371-9dd2-ed6dfe5b629d 
Contiene todas las conexiones circuitales para construir el drone, agradecimientos a Crikit Designer IDE donde podras simular o diseñar diferentes circuitos.

## 4. Conexión del IMU (MPU6500)

Para consultar los demás componentes del proyecto, visita la sección [1-Componentes de un dron](https://github.com/farid3312/Pysimverse-DroneESP/wiki/1%E2%80%90-Componentes-de-un-Dron).

Conecta el MPU6500 a la ESP32-S3 de la siguiente manera:

| MPU6500 | ESP32-S3 |
|---|---|
| VCC | 3.3 V |
| GND | GND |
| SDA | GPIO 8 |
| SCL | GPIO 9 |

Comprueba que las conexiones coincidan con la configuración del firmware y que el módulo sea compatible con una alimentación de 3.3 V.

<p align="center">
  <img width="1200" height="800" alt="esp32Mpu" src="https://github.com/user-attachments/assets/fb1790db-c773-4cb6-b568-c6c5e00cdf2c" />
</p>

### Conexión con Betaflight

1. Conecta la ESP32 al computador mediante un cable USB de datos.
2. Abre Betaflight Configurator.
3. Selecciona el puerto COM y la velocidad de transmisión correspondiente.
4. Haz clic en **Connect**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8ff05cf2-b48b-4119-9b73-7b43cde3903b" alt="Selección del puerto COM" width="700">
</p>

---

## 5. Verificación y calibración del IMU

Una vez conectado, accede a la pestaña **Setup** y realiza la calibración del IMU sobre una superficie estable y horizontal.

Comprueba que el acelerómetro y el giroscopio sean reconocidos por el firmware.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3f741f95-d3a1-4bcb-b77c-702f09d24eb9" alt="Indicadores del acelerómetro y giroscopio" width="400">
</p>

El MPU6500 incorpora un acelerómetro y un giroscopio, pero no un magnetómetro. Por tanto, es normal que este último no aparezca activo.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d5307aa0-1b0c-4db9-bfa0-8b4cbf3efec8" alt="Interfaz de configuración del IMU" width="700">
</p>

### A tener en cuenta :
si nos damos cuenta la flecha que trae el drone deberia de apuntar hacia adelante como se ve en la imagen :
<p align="center">
 <img width="741" height="287" alt="image" src="https://github.com/user-attachments/assets/361bd8ba-b16a-497a-958e-b420f9c01204" />
</p>

Dado el caso esta flecha no este apuntando hacia adelante o se den cuenta que cuando mueven el MPU este se mueve de manera extraña o al contrario de como deberia moverse, se debe ajustar los parametros de pitch, Roll y yaw en el panel de configuraciones, primero iniciando por el Yaw que suele solucionarlo, aconsejablemente prueben moverlo de 90 grados o cada 45 grados, para un ejemplo mi drone se debio de ajustar a 90 grados en YAW, como se ve en la siguiente imagen:

<p align="center">
 <img width="1872" height="245" alt="image" src="https://github.com/user-attachments/assets/460edd90-87f1-4309-8ae1-8bd7e324f417" />
</p>

---

## 6. Configuración de pines mediante la CLI

Si los sensores no aparecen correctamente o necesitas modificar las conexiones, accede a la terminal **CLI** desde el menú lateral de Betaflight Configurator.

### Comandos disponibles

```text
help
dump
get param
set param value
cal [gyro]
defaults
save
reboot
scaler
mixer
stats
status
devinfo
version
logs
```

Puedes consultar los comandos compatibles con tu versión del firmware ejecutando help.

7- Consultar los pines asignados

Ejecuta el siguiente comando:

```text
get pin
```
Ejemplo de configuración para una ESP32-S3:
```text
set pin_input_rx 6
set pin_output_0 39
set pin_output_1 40
set pin_output_2 41
set pin_output_3 42
set pin_buzzer 5
set pin_serial_0_tx 43
set pin_serial_0_rx 44
set pin_serial_1_tx 16
set pin_serial_1_rx 15
set pin_serial_2_tx 18
set pin_serial_2_rx 17
set pin_i2c_scl 9
set pin_i2c_sda 8
set pin_input_adc_0 -1
set pin_input_adc_1 1
set pin_spi_0_sck 12
set pin_spi_0_mosi 11
set pin_spi_0_miso 13
set pin_spi_cs_0 8
set pin_spi_cs_1 7
set pin_spi_cs_2 -1
set pin_buzzer_invert 0
```
Importante: verifica que estos valores correspondan a tu placa y versión del firmware antes de aplicarlos.

Reasignar un pin
Por ejemplo, para cambiar la señal SDA del GPIO 8 al GPIO 4, ejecuta:
```text
set pin_i2c_sda 4
```
Guarda los cambios con:
```text
save
```

Pulsa Enter y espera a que la placa guarde la configuración y se reinicie, si corresponde.

8. Configuración rápida para ESP32-S3
Si has comprobado que esta asignación corresponde a tu placa y firmware, puedes copiar el siguiente bloque completo y pegarlo en la terminal CLI:
```text
set pin_input_rx 6
set pin_output_0 39
set pin_output_1 40
set pin_output_2 41
set pin_output_3 42
set pin_buzzer 5
set pin_serial_0_tx 43
set pin_serial_0_rx 44
set pin_serial_1_tx 16
set pin_serial_1_rx 15
set pin_serial_2_tx 18
set pin_serial_2_rx 17
set pin_i2c_scl 9
set pin_i2c_sda 8
set pin_input_adc_0 -1
set pin_input_adc_1 1
set pin_spi_0_sck 12
set pin_spi_0_mosi 11
set pin_spi_0_miso 13
set pin_spi_cs_0 8
set pin_spi_cs_1 7
set pin_spi_cs_2 -1
set pin_buzzer_invert 0
save
```
Comprueba que todos los comandos sean aceptados y que la configuración se guarde correctamente antes de continuar.

8. Comprobación 
Antes de continuar con las pruebas del dron, verifica los siguientes puntos:
- [ ] Los controladores USB a serie están instalados.
- [ ] El firmware esp-fc se ha instalado correctamente.
- [ ] Betaflight Configurator reconoce la ESP32.
- [ ] El acelerómetro y el giroscopio son reconocidos.
- [ ] La calibración del IMU se ha completado.
- [ ] Los pines I2C coinciden con las conexiones del MPU6500.
- [ ] Los cambios realizados en la CLI se han guardado.
Una vez completadas estas comprobaciones, puedes continuar con las pruebas individuales de los demás componentes del dron.

9. Buzzer.
Una vez comprobado el MPU y la calibración de este, continuamos a conectar el Buzzer, como ya comprobamos anteriormente verificamos el pin asignado a nuestro pin del buzzer en este caso sabemos que es el pin 5, por lo cuál procedemos a conectarlo a dicho pin 5 con su terminal mas larga al pin5 y con su terminal mas corta a GND.

<p align="center">
 <img width="1200" height="800" alt="esp32mpubuzzer" src="https://github.com/user-attachments/assets/27251bab-e46c-4917-9669-ce8cf0bfd201" />
</p>

10. Conexiones ESC, PDB, Motores  a esp32

Para conectar la PDB con cada uno de los ESC necesitamos emplear un soldador o cautin, pasta o flux y estaño, iniciaremos tomando las terminales gruesas de nuestro primer ESC y nos daremos cuenta que traen un color rojo y negro, en este caso siendo el color rojo la terminal positiva y la negra la terminal negativa o GND, teniendo esto en cuenta tomaremos la PDB y soldaremos una a una de sus terminales + y - que tienen a sus lados, teniendo encuenta que son los recuadros mas anchos, ya que los otros son de 5v,12v, cam, VTX y bateria siendo el central (Batt), tener en cuenta que el manual de la PDB como los ESC, para mejor visualización tenemos la siguiente imagen:

<p align="center">
 <img width="1008" height="250" alt="image" src="https://github.com/user-attachments/assets/d131dd80-05e7-4d3a-81ea-3b7765d61b00" />
</p>

una vez completado esta parte, procedemos a conectar los conectores de los ESC a los motores Brushless, nos fijaremos los motores traen 3 terminales, conectaremos estas 3 terminales a las 3 terminales de los ESC en algunos casos estas terminales suelen venir con conectores faciles de conectar, en otros casos como el nuestro debemos de soldarlos a los terminales con el cautin.

<p align="center">
<img width="565" height="110" alt="image" src="https://github.com/user-attachments/assets/641b1837-e828-4e04-83e0-f4a602dc016c" />
</p>

<p align="center">
<img width="1233" height="227" alt="image" src="https://github.com/user-attachments/assets/98589435-9dd3-41fb-ac16-74c2c2a29d88" />
</p>
