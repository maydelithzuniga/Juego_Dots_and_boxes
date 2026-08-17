# 🎮 Dots and Boxes (Arma el Cuadrado)

Implementación en **C++** del clásico juego de lápiz y papel *Dots and Boxes* (conocido en español como "puntos y cajas" o "arma el cuadrado"), construida con un diseño orientado a objetos y compilada con **CMake**.

## 🧩 Sobre el juego

*Dots and Boxes* es un juego de estrategia para dos jugadores que se remonta al siglo XIX. Se juega sobre una cuadrícula de puntos:

1. Los jugadores se turnan para trazar una línea (horizontal o vertical) entre dos puntos adyacentes.
2. Cuando un jugador completa el cuarto lado de un cuadrado, lo "reclama" (anota un punto) y **juega otra vez**.
3. El juego termina cuando ya no quedan líneas por trazar.
4. Gana quien haya cerrado más cuadrados.

La parte estratégica del juego está en anticipar qué movimientos le regalan cadenas de cuadrados al oponente, y en usar la táctica del "doble cruce" para forzar a que sea el rival quien abra las cadenas largas.

## 🏗️ Arquitectura del código

El proyecto sigue un diseño orientado a objetos clásico en C++, separando responsabilidades en distintas clases (siguiendo la convención de nombrarlas con el prefijo `C`):

| Archivo | Responsabilidad |
|---|---|
| `main.cpp` | Punto de entrada del programa. Arranca la aplicación e inicia el bucle del juego. |
| `CJuego` (.cpp / .h) | Controlador principal de la partida: gestiona el flujo del juego, alterna turnos entre jugadores y determina cuándo termina. |
| `CTablero` (.cpp / .h) | Representa el tablero: la cuadrícula de puntos, las líneas ya trazadas y los cuadrados ya formados. |
| `CCubo` (.cpp / .h) | Representa un cuadrado individual del tablero (una "caja"), incluyendo sus cuatro lados y a qué jugador pertenece una vez cerrado. |
| `CJugador` (.cpp / .h) | Representa a un jugador: su identificador, puntaje acumulado y las jugadas que realiza. |
| `CMovimientos` (.cpp / .h) | Gestiona la lógica de los movimientos válidos: qué líneas pueden trazarse y valida las jugadas del usuario. |

Esta separación permite que cada clase tenga una única responsabilidad clara: el tablero no sabe de turnos, los jugadores no saben de geometría, y `CJuego` es quien coordina a todos los demás componentes para que la partida avance correctamente.

## 🛠️ Cómo compilar y ejecutar

El proyecto usa **CMake** como sistema de build.

```bash
# Clona el repositorio
git clone https://github.com/maydelithzuniga/Juego_Dots_and_boxes.git
cd Juego_Dots_and_boxes/Proyecto_Final_ArmaCuadrado-main

# Genera los archivos de build
cmake -B build

# Compila
cmake --build build

# Ejecuta el juego (el nombre del binario puede variar según tu plataforma)
./build/Proyecto_Final_ArmaCuadrado
```

> Si usas un IDE compatible con CMake (CLion, VS Code con la extensión de CMake Tools, Visual Studio), puedes simplemente abrir la carpeta del proyecto y el propio IDE detectará el `CMakeLists.txt`.

## 📄 Licencia

Este proyecto no tiene una licencia definida actualmente.
