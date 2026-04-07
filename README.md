# 💻 Simulador de Sistema Operativo Distribuido

**Implementación en C de un sistema distribuido: planificación de procesos (VRR), paginación de memoria y file system.**

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/GNU%20Bash-4EAA25?style=for-the-badge&logo=GNU%20Bash&logoColor=white)
![Sockets](https://img.shields.io/badge/Network-Sockets-blue?style=for-the-badge)

## 📌 Sobre el Proyecto

Este proyecto es la simulación de un sistema operativo distribuido desarrollado enteramente en lenguaje **C** para entornos **Linux**. Su objetivo es modelar el comportamiento interno de un SO real, coordinando múltiples módulos a través de comunicación en red (Sockets TCP/IP) para gestionar recursos compartidos, sincronizar hilos y administrar el hardware simulado.

El desarrollo está enfocado en aplicar conceptos avanzados de arquitectura de sistemas, priorizando el manejo seguro de memoria dinámica, la prevención de *deadlocks* y la concurrencia.

## 🏗️ Módulos de la Arquitectura

El sistema está dividido en cuatro módulos independientes que interactúan entre sí:

* **Kernel:** Encargado de la coordinación global. Implementa algoritmos de planificación de corto plazo (FIFO, Round Robin y Virtual Round Robin) y administra los recursos compartidos del sistema atendiendo peticiones concurrentes de entrada/salida.
* **CPU:** Simula el ciclo de instrucción (Fetch, Decode, Execute, Check Interrupt). Incluye una **MMU** para la traducción de direcciones lógicas a físicas y una **TLB** (Translation Lookaside Buffer) con algoritmos de reemplazo FIFO/LRU para optimizar el acceso a memoria.
* **Memoria:** Implementa un esquema de **Paginación Simple** administrando el espacio de usuario y las tablas de páginas de cada proceso, resolviendo peticiones de lectura/escritura y redimensionamiento dinámico.
* **Interfaces de I/O (DialFS):** Gestiona la interacción con dispositivos simulados, destacando la implementación de **DialFS**, un sistema de archivos propio basado en asignación contigua de bloques con capacidad de compactación y manejo de metadatos.

## ⚙️ Habilidades y Características Técnicas

* **Concurrencia y Sincronización:** Uso intensivo de *pthreads*, semáforos y *mutex* para coordinar el acceso a recursos críticos y evitar condiciones de carrera.
* **Comunicación Inter-Proceso (IPC):** Desarrollo de un protocolo de mensajería propio mediante Sockets para la serialización y transmisión de Contextos de Ejecución (PCB) entre módulos.
* **Manejo de Memoria Dinámica:** Asignación y liberación manual de memoria (`malloc`/`free`), testeado estrictamente con **Valgrind** para asegurar un entorno libre de fugas de memoria.
* **Entorno de Desarrollo:** Workspace configurado para Visual Studio Code (`tp.code-workspace`) y control de versiones mediante hitos (tags) en Git.
