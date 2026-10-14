# Pysimverse: Simulador de drones con Python

> Página de la wiki dedicada a **Pysimverse**, el simulador que se usa en este proyecto para practicar control de drones, visión por computadora y misiones autónomas antes de pasar al hardware físico.

## Índice

- [¿Qué es Pysimverse?](#qué-es-pysimverse)
- [¿Para qué sirve?](#para-qué-sirve)
- [Características principales](#características-principales)
- [Misiones disponibles en el simulador](#misiones-disponibles-en-el-simulador)
- [¿Cómo se usa en este repositorio?](#cómo-se-usa-en-este-repositorio)
- [Flujo de control: ESP32 → Pysimverse](#flujo-de-control-esp32--pysimverse)
- [Enlaces útiles](#enlaces-útiles)
- [Preparación del entorno Python](#preparación-del-entorno-python)

---

## ¿Qué es Pysimverse?

**Pysimverse** es un simulador de drones basado en Python, diseñado específicamente para el desarrollo de programación y robótica. Permite escribir y probar código Python para controlar un dron virtual sin necesidad de comprar hardware real, arriesgarse a choques o preocuparse por baterías[reference:0][reference:1].

Fue creado por **Murtaza Hassan** (conocido por sus tutoriales de visión por computadora y robótica) y nació como respuesta a la frustración de que muchos drones educativos, como el DJI Tello, dejaron de producirse[reference:2].

El simulador está disponible de forma gratuita en [pysimverse.com](https://pysimverse.com/) y también como paquete de Python en [PyPI](https://pypi.org/project/pysimverse/)[reference:3].

---

## ¿Para qué sirve?

Pysimverse sirve para:

- **Aprender programación de drones con Python** sin riesgo de dañar hardware.
- **Practicar control de vuelo** (despegue, aterrizaje, movimientos en 3D, giros, velocidad).
- **Desarrollar y probar algoritmos de visión por computadora** (detección de color, seguimiento de líneas, gestos, poses).
- **Iterar rápidamente** sobre controladores PID y lógicas de autonomía sin costos de hardware ni tiempos de espera[reference:4].
- **Prepararse para el hardware real**: una vez que el código funciona en el simulador, se puede adaptar a un dron físico.

En el contexto de este repositorio, Pysimverse es el **entorno de práctica principal** antes de construir el dron físico.

---

## Características principales

- **Basado en Python**: se controla mediante scripts que usan la librería `pysimverse`.
- **Comandos tipo SDK**: métodos como `Drone().connect()`, `take_off()`, `send_rc_control()`, entre otros[reference:5].
- **Escenarios virtuales**: incluye entornos como un garaje para practicar navegación precisa.
- **Integración con visión por computadora**: soporta OpenCV, MediaPipe y cvzone para detección de manos, poses, líneas y colores.
- **Modo de control continuo**: mediante `send_rc_control` se pueden enviar comandos de roll, pitch, throttle y yaw de forma repetida.
- **Transmisión de video**: permite obtener el feed de la cámara del dron simulado.
- **Misiones guiadas**: el simulador incluye cinco misiones prácticas que cubren desde navegación básica hasta seguimiento autónomo de líneas[reference:6][reference:7].

---

## Misiones disponibles en el simulador

Pysimverse incluye cinco misiones diseñadas para aprender progresivamente:

| Misión | Nombre | Qué se practica |
| --- | --- | --- |
| 1 | Garage Navigation | Movimiento de precisión y aterrizaje |
| 2 | Image Capture | Uso de la cámara y captura de imágenes |
| 3 | Hand Gesture Control | Control por gestos de mano con MediaPipe |
| 4 | Body Following Game | Seguimiento de pose corporal y detección de saltos |
| 5 | Line Following | Navegación autónoma con controlador PID |

Estas misiones se corresponden con las carpetas de `misiones/` en este repositorio[reference:8].

---

## ¿Cómo se usa en este repositorio?

En este proyecto, Pysimverse se usa como **entorno de simulación** para probar el código antes de llevarlo a un dron físico. La estructura es la siguiente:

| Ruta | Relación con Pysimverse |
| --- | --- |
| `templates/` | Ejemplos reutilizables: vuelo básico, control por teclado, mando ESP32, video y detección con OpenCV/MediaPipe. |
| `misiones/garage/` | Trayectorias de práctica en el escenario del garaje. |
| `misiones/control/` | Detección de color y seguimiento de línea con PID. |
| `misiones/camara/` | Captura de imágenes y combinación de video con mando serial. |
| `misiones/gestos/` | Detección de gestos de mano como entrada de control. |
| `misiones/body/` | Análisis de pose corporal y conteo de saltos. |

Los scripts de Python que controlan el dron simulado utilizan la librería `pysimverse` para conectarse, despegar, moverse y aterrizar.

---

## Flujo de control: ESP32 → Pysimverse

El flujo de control físico que integra el mando ESP32 con Pysimverse es el siguiente:

1. **Los joysticks e interruptores se leen en la ESP32**.
2. **El firmware filtra y convierte las lecturas** a seis canales RC en el rango de 1000 a 2000.
3. **La ESP32 envía una línea por USB/serial** a 115200 baudios, con el formato `RC: canal1 canal2 canal3 canal4 canal5 canal6`.
4. **Python lee el puerto serie**, convierte los canales al rango de control de Pysimverse y envía comandos al dron simulado mediante `send_rc_control`.

> **Importante**: la comunicación implementada en este repositorio es **serial por USB**. No debe confundirse con el enlace ESP-NOW de otros proyectos de referencia.

Los scripts principales que reciben el mando son:

- `templates/esp32_controller.py`: controlador general. Lee seis canales, convierte roll, pitch, throttle y yaw al rango de Pysimverse, aplica condición de armado (throttle bajo + switch activado) y contempla timeout de seguridad.
- `misiones/camara/mission2imagecapturecontrol.py`: combina el mando serial con el video del simulador. Usa un switch auxiliar para accionar la captura de imagen.

---

Enlaces útiles:

- Sitio oficial de Pysimverse: https://pysimverse.com/
- Paquete en PyPI: https://pypi.org/project/pysimverse/
- Tutorial de freeCodeCamp (Learn Drone Programming with Python): https://www.youtube.com/watch?v=k-yDYgc8AmU
- Canal de Murtaza's Workshop: https://www.youtube.com/@murtazasworkshop
- Repositorio esp-fc (referencia para ESP32 + Betaflight): https://github.com/rtlopez/esp-fc

---

## Preparación del entorno Python

Se recomienda usar un entorno virtual y Python compatible con las dependencias:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

Para ejecutar un script, activa el entorno y lánzalo desde la raíz del repositorio:

python .\templates\first_flight.py

```

Los ejemplos de Pysimverse requieren que el simulador esté disponible y conectado. Los scripts de MediaPipe requieren cámara y modelos .task en models/. Los de control físico requieren también la ESP32, el puerto serial correcto (por defecto COM3) y el firmware cargado.

Nota: Pysimverse es una herramienta educativa. Este repositorio no implementa un firmware completo de vuelo para drones reales; el simulador es el entorno de práctica y experimentación.