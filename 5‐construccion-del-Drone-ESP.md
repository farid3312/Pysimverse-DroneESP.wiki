Configuración e Instalación del Firmware en ESP32 con Betaflight Configurator

1. Requisitos Previos e Instalación de Controladores (Drivers)

Antes de comenzar, es necesario descargar e instalar el controlador (driver) adecuado para que tu sistema operativo reconozca correctamente la placa ESP32. Existen dos chips principales de conversión USB a serie utilizados en estas placas:

CP2102

CH340

Video tutorial de apoyo: Si necesitas ayuda para instalar los controladores, puedes consultar este video: Tutorial de instalación:
https://www.youtube.com/watch?v=Hcj1CokUa68 

2. Elección y Carga del Firmware esp-fc en la ESP32

Para este procedimiento nos guiaremos por la documentación oficial de [rtlopez/esp-fc](https://github.com/rtlopez/esp-fc).

Descarga del Firmware:

Ingresa a la sección de publicaciones (Releases) del proyecto: [esp-fc Releases](https://github.com/rtlopez/esp-fc/releases).

En la sección Assets, selecciona y descarga el archivo .zip correspondiente a tu versión de ESP32 (por ejemplo, para la ESP32 estándar o ESP32-S3).

Descomprime el archivo .zip en la ruta de tu preferencia para obtener el archivo binario (.bin).

Carga del Firmware con Espressif Web ESPTool:

Ve a la herramienta web oficial: [Espressif Web ESPTool](https://espressif.github.io/esptool-js/).

Haz clic en el botón Seleccionar / Connect y elige el puerto COM asignado a tu ESP32.

Selecciona el archivo .bin previamente descomprimido.

Asegúrate de definir la dirección de memoria en 0x00.

Haz clic en Program y espera a que finalice la transferencia del programa.

Nota: En diferentes modelos de ESP32, verifica la velocidad en baudios (baudrate) recomendada para evitar fallos durante la programación.

Cierre de la herramienta:

Una vez finalizado el proceso, cierra la pestaña de Espressif Web ESPTool para liberar el puerto COM.

3. Instalación y Configuración de Betaflight Configurator

Descarga la versión 10.0.0 de Betaflight Configurator desde la sección de Releases del instalador (para este tutorial se utilizó la versión de Windows de 64 bits).

Configuración importante para evitar reinicios:

- Abre Betaflight Configurator.

- Ve a la sección de Opciones (icono de engranaje).

- Desactiva la opción Autocompletar CLI Avanzado. Esto es fundamental para evitar reinicios inesperados en la ESP32.
como se ve en la siguiente imagen: 

<img width="1917" height="998" alt="image" src="https://github.com/user-attachments/assets/cfd50e2c-4648-4cc4-a56a-7aedde33ea05" />


4. Conexión de Componentes (IMU / MPU6500)

Para consultar la lista completa de componentes, revisa la sección: [2- Componentes de un Dron](https://github.com/farid3312/Pysimverse-DroneESP/wiki/2%E2%80%90-Componentes-de-un-Dron) de esta wiki.

Esquema de Conexión del IMU:

VCC ➡️ 3.3V

GND ➡️ GND

SDA ➡️ Pin 8

SCL ➡️ Pin 9

Pasos para conectar a Betaflight Configurator:

Conecta la ESP32 a tu PC mediante el cable USB.

Abre Betaflight Configurator.

Selecciona el Puerto COM y la velocidad de transmisión (baudrate).

Haz clic en el botón Conectar.

<img width="1917" height="172" alt="image" src="https://github.com/user-attachments/assets/8ff05cf2-b48b-4119-9b73-7b43cde3903b" />

5. Verificación y Calibración del IMU

Una vez dentro de Betaflight Configurator, entra a la pestaña de Ajustes (Setup):

Omite las advertencias de conexiones faltantes por el momento.

Procede a calibrar el IMU.

En la barra superior central, verifica que los indicadores de Giroscopio y Acelerómetro estén iluminados en color amarillo. Esto confirma que la placa está reconociendo el sensor MPU:

<img width="332" height="83" alt="image" src="https://github.com/user-attachments/assets/3f741f95-d3a1-4bcb-b77c-702f09d24eb9" />

ℹ️ Nota: Dado que estamos utilizando el módulo MPU6500, únicamente cuenta con acelerómetro y giroscopio, por lo que solo estos dos sensores aparecerán activos en amarillo.
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/d5307aa0-1b0c-4db9-bfa0-8b4cbf3efec8" /> 

6. Configuración de Pines mediante la Terminal CLI

Si no aparecen los sensores o deseas personalizar los pines de conexión, dirígete al menú lateral izquierdo y selecciona la opción CLI:

Comandos disponibles en la CLI:

En esta consola puedes ejecutar los siguientes comandos:
'''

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

'''
<img width="253" height="492" alt="image" src="https://github.com/user-attachments/assets/76ac1848-b859-401a-9b0f-98cfbf4ca842" />

Consulta de asignación de pines:

Para ver los pines actualmente asignados, escribe en la terminal:

get pin


Obtendrás un resultado similar al siguiente:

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


¿Cómo reasignar un pin?

Para reasignar un pin, solo debes escribir el comando set correspondiente al pin que deseas cambiar y asignarle el nuevo número.

Ejemplo de cambio de pin para SDA (I2C):

Actualmente el pin SDA está asignado al GPIO 8:

set pin_i2c_sda 8


Si deseas cambiar el pin SDA al GPIO 4, ingresa:

set pin_i2c_sda 4


Guarda los cambios con el comando:

save


Presiona Enter para guardar y reiniciar automáticamente la ESP32.

Asignación Rápida de Pines para ESP32-S3

Si estás utilizando la placa ESP32-S3, puedes copiar y pegar el siguiente bloque completo de código en la consola CLI para configurar todos los pines de forma rápida:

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

⚠️ Recuerda: Asegúrate de incluir la instrucción save al final y presionar Enter para que los cambios se guarden e inicien correctamente. Después de este paso, procede a realizar el mismo proceso de prueba individual con el resto de componentes.