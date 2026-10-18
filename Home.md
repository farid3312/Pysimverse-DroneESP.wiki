# Pysimverse DroneESP 🛸

Bienvenido a la wiki del proyecto **Pysimverse DroneESP**, un espacio educativo y experimental para aprender control de drones combinando simulación, Python, visión por computadora y hardware de bajo coste.

La idea central es simple: **practicar primero en el simulador y construir después**. Aquí encontrarás documentación sobre los componentes del dron, el uso del simulador Pysimverse, el mando físico basado en ESP32 y las misiones de visión artificial que se han desarrollado.

---

## ¿Qué encontrarás en esta wiki?

| Sección | Descripción |
| --- | --- |
| [[1‐ Componentes de un Dron]] | Componentes principales, materiales, consideraciones previas y enlaces útiles. |
| [[2‐ Pysimverse: Simulador de drones con Python]] | Qué es Pysimverse, para qué sirve y cómo se integra con este repositorio. |
| [[3‐ Control ESP32 ‐ Pysimverse]] | Montaje y fimware de un control fisico para interactuar con Pysimverse
| [[4‐construccion del Drone ESP]] | Guia paso a paso para instalar el Fimware, configurar y montar el dron
| [[5 ‐ Impresion 3D de dron]] | Guia paso a paso para lograr impresion del Chasis, Hélices y otras partes de  nuestro dron esp32

---

## Sobre el proyecto

Este repositorio explora el camino desde la simulación hasta el hardware real:

- **Simulación:** misiones de vuelo, control por teclado, gestos, poses y seguimiento de líneas con Pysimverse.
- **Visión por computadora:** detección de color, manos y cuerpos con OpenCV, MediaPipe y cvzone.
- **Hardware:** mando físico construido con ESP32, joysticks, interruptores y pantalla OLED.
- **Construcción:** construcción de un dron físico de bajo coste que pueda probarse con el mismo mando.

> **Nota importante:** este proyecto es educativo y experimental. No implementa un firmware completo de vuelo ni control de motores de un dron real; el simulador es el entorno principal de práctica.

---

## Referencias e inspiración

- [Learn Drone Programming with Python – freeCodeCamp](https://www.youtube.com/watch?v=k-yDYgc8AmU&t=5305s)
- [mini-esp-now-rc-drone – Nikhil Telase](https://github.com/nikhiltelase/mini-esp-now-rc-drone/tree/main)
- [esp-fc – rtlopez](https://github.com/rtlopez/esp-fc)
- [Pysimverse](https://pysimverse.com/)

---

## ¿Cómo empezar?

1. Revisa la sección de **Componentes de un dron** para conocer los componentes.
2. Lee la página de **Pysimverse** para entender el simulador y cómo se usa en este repositorio.
3. Explora las misiones en `templates/` y `misiones/` del repositorio.
4. Luego continua en orden las paginas de la wiki.
