# Sistemas Informáticos Industriales

![UPM](https://img.shields.io/badge/UPM-ETSIDI-red)
![Curso](https://img.shields.io/badge/Curso-2026--2027-blue)
![Lenguaje](https://img.shields.io/badge/C++-Programming-00599C?logo=c%2B%2B)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?logo=git)

---

## 🧑‍🎓 Portfolio del Alumno
**Autor:** Daniel Félix Sotomayor  
**Titulación:** Ingeniería en Electrónica Industrial y Automática  
**Centro:** Escuela Técnica Superior de Ingeniería y Diseño Industrial (ETSIDI - UPM)  

### 🚀 Registro de Prácticas
* ✅ **Práctica 1: Entorno de Desarrollo e Introducción a C++**
  * **Entorno Linux:** Manejo de la terminal en Ubuntu 24.04 y estructuración del espacio de trabajo.
  * **Control de Versiones:** Bifurcación (*fork*) del repositorio base, configuración de Git, uso de credenciales (Token clásico) y sincronización con repositorio remoto en GitHub.
  * **Construcción y Compilación:** Uso de la herramienta CMake y Make para la generación automatizada del ejecutable del juego dentro del directorio `build/`, manteniendo el código fuente aislado. Creación del archivo oculto `.gitignore` para bloquear la subida de binarios.
  * **Programación Orientada a Objetos (C++):** Modificación de las clases `Esfera` y `Raqueta`. Implementación de ecuaciones matemáticas básicas para actualizar las coordenadas de posición de los objetos en pantalla vinculándolas a la entrada del teclado (teclas w/s y o/l).

- ✅ **Práctica 2: Comunicación entre Procesos mediante Tuberías Nombradas (FIFO)**
  * **Inter-Process Communication (IPC):** Implementación de comunicación unidireccional en tiempo real entre el ejecutable principal (`tenis`) y un proceso independiente de registro (`logger`) utilizando las llamadas al sistema POSIX (`mkfifo`, `open`, `write`, `read`, `close`, `unlink`).
  * **Proceso Receptor (`logger`):** Creación y gestión del archivo de tubería en `/tmp/tuberia_tenis`, lectura en bucle bloqueante de mensajes entrantes y limpieza del sistema de ficheros.
  * **Proceso Emisor (`tenis`):** Modificación de la clase `CMundo` para abrir la tubería en modo escritura y transmitir los eventos de anotación y victoria de los jugadores al ser detectados en el bucle de refresco `OnTimer()`.
  * **Estructuración en CMake:** Actualización de `CMakeLists.txt` mediante la instrucción `ADD_EXECUTABLE` para generar de forma simultánea ambos binarios en la carpeta `build/`.
  * **Flujo Git Avanzado:** Desarrollo en la rama secundaria `practica2`, fusión (*merge*) sin conflictos hacia `master` y etiquetado formal del hito de entrega mediante la etiqueta `v2.0`.

### Práctica 3: Comunicación mediante Archivo Proyectado en Memoria (`v3.0`)
Integración de un proceso autónomo (`bot`) que controla automáticamente una de las raquetas del juego compartiendo información en tiempo real a través de memoria proyectada (`mmap`):
* **Estructura compartida (`DatosMemCompartida.h`):** Define los datos comunes intercambiados entre procesos (estado de la pelota `esfera`, posición de la raqueta `raqueta1` y la `accion` a realizar) mediante el archivo proyectado en `/tmp/memoria_tenis`.
* **Juego (`tenis`):** Crea y mapea el archivo de memoria compartida en `Init()` (`open`, `ftruncate`, `mmap`), actualiza en cada ciclo de `OnTimer()` las coordenadas de la pelota y la raqueta, y traduce la orden del `bot` (`1` / `-1`) en pulsaciones de movimiento (`w` / `s`).
* **Bot autónomo (`bot.cpp`):** Proceso independiente escrito en C que accede a la misma región de memoria compartida para leer la trayectoria de la pelota y decidir en cada instante si debe subir o bajar la raqueta izquierda.

 ### Práctica 4: Concurrencia y Arquitectura Cliente-Servidor (`v4.0`)
Separación del videojuego de tenis en dos procesos independientes (`tenis_servidor` y `tenis_cliente`) comunicados de forma bidireccional mediante tuberías con nombre (FIFO) y programación concurrente con hilos POSIX (`pthread`):
* **Servidor (`MundoServidor` / `servidor.cpp`):** Ejecuta la física del juego, gestiona la comunicación de eventos con el `logger` mediante FIFO (`/tmp/tuberia_tenis`), envía las coordenadas de la pelota, raquetas y marcadores al cliente (`/tmp/tuberia_ser_cli`) y lanza un hilo secundario (`hilo_comandos`) para recibir las pulsaciones de teclado sin bloquear el refresco gráfico de OpenGL.
* **Cliente (`MundoCliente` / `cliente.cpp`):** Actúa como terminal gráfico que recibe el estado de la partida del servidor, envía las teclas pulsadas (`/tmp/tuberia_cli_ser`) y se comunica con el `bot` autónomo mediante un archivo proyectado en memoria (`/tmp/memoria_tenis`).

### Práctica 5: Comunicación por Sockets TCP (`v5.0`)
Sustitución de las tuberías FIFO entre servidor y cliente por comunicación en red mediante **sockets POSIX** (encapsulados en la clase `Socket`), manteniendo el `logger` en el servidor y el `bot` en el cliente:
* **Versión básica (1 cliente):** El servidor escucha en un puerto TCP (`5000`), acepta la conexión, recibe el nombre del jugador y gestiona el intercambio bidireccional de coordenadas y teclas a través del socket.
* **Versión concurrente (múltiples clientes):** El servidor utiliza un hilo dedicado (`GestionaConexiones`) para aceptar conexiones de forma continua, almacenando los sockets y nombres en vectores (`std::vector<Socket>` y `std::vector<std::string>`), y crea un hilo independiente (`RecibeComandosJugador(int indice)`) por cada jugador conectado para que dos clientes puedan controlar sus respectivas raquetas simultáneamente.

## 📖 Descripción (Repositorio Original)

Este repositorio contiene el material utilizado en las prácticas de la asignatura **Sistemas Informáticos Industriales**, incluyendo los guiones y el código de inicio.

El objetivo de la asignatura es introducir en el desarrollo de aplicaciones para sistemas informáticos industriales, haciendo especial énfasis en el uso del lenguaje C y del sistema operativo Linux.

---


## 📚 Wiki

La documentación detallada de cada una de las prácticas se encuentra en la Wiki del repositorio.

➡️ **Acceso a la Wiki:**  
https://github.com/raquelcedazo/sistemas-informaticos-industriales/wiki

---

## 🎓 Profesorado

Asignatura impartida por el **Departamento de Ingeniería Eléctrica, Electrónica, Automática y Física Aplicada** de la **Universidad Politécnica de Madrid**:

- **Raquel Cedazo** *(coordinadora de las prácticas)*
- **David Álvarez**
- **Imanol Izcara**

---

## 🤝 Contribuciones

Este repositorio tiene finalidad exclusivamente docente.

Si detectas algún error o tienes alguna sugerencia de mejora, puedes comunicarlo al profesorado de la asignatura.
