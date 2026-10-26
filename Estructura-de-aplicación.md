# Componentes de un juego

Los componentes que componen un juego desarrollado en HUGO son los siguientes:

## Binarios

> **Advertencia:**
>
> Dada la naturaleza educativa de este proyecto no se asegura de ninguna forma
> un ABI estable. Es por eso que en los proyectos de ejemplo se decide compilar
> el motor para cada juego como dependencia, y así asegurar misma toolchain 
> de compilación.

---

Un juego hecho en HUGO tiene tres binarios principales:

### 1. El motor (ejecutable)

El motor se encarga de leer las escenas (mapas .chat) y de ejecutar los sistemas y módulos internos necesarios en runtime como el módulo físico. También implementa sistemas propios opacos, como TransformSystem, RenderSystem o AudioSystem. Estos sistemas con nombre reservado vienen con el motor pero no tienen por que usarse.

### 2. El juego (biblioteca dinámica cargada en runtime)

El binario del juego no es mas que definiciones de componentes y sistemas, e implementaciones de los sistemas. La "estructura" del juego no está definida en este binario, eso es responsabilidad de los mapas. Lo que se encarga de hacer este módulo es la ampliación del motor con nuevos componentes, nuevos sistemas, sobre lo que ya viene implementado en el motor.

En caso de ser compilado para Debug, el único prefijo válido para el binario sería "d" al final del nombre del juego. Es decir:
- Juego.dll --> Juegod.dll
- libJuego.so --> libJuegod.so

### 3. API compartida (biblioteca dinámica linkada)

Serie de utilidades y contenedores de datos compartidos que utilizan tanto el motor como las librerías de los juegos, mantienen consistente información como por ejemplo las IDs internas de componentes y sistemas. Además de proveer interfaces a tipos utilizados por el motor, como `HUGO::Vector3`, `HUGO::Quaternion`, etc.

---

## Mapas

Lo que informalmente llamamos mapas son los archivos [.chat](). Este es un formato propio que puede leer el motor en el que se definen "plantillas" (prefabs) de entidades y escenas.

Un juego obligatoriamente necesita una escena principal sobre la que empezar a ejecutar el motor.

---

## Archivo de configuración

Los juegos requieren de un archivo de texto plano de nombre hugo.config

En este archivo se definen parámetros de configuración necesarios para que el motor ejecute el juego, este es un ejemplo de dicho archivo:

```
# This file should be at the same level of HUGO executable file
#
# You can comment this file with the pound/hash sign ONLY AT THE START OF LINE, 
# like this comment you are reading. Empty lines are ignored as well
#
# Syntax (at the start of the line):
# FIELD=VALUE
#
# Fields:
# - GAME_LIB: Mandatory. Name of the game dynamic library (without debug sufix/prefix and without file extension like .so or .dll)
# - CHATS: Optional. Route to the .chats scene/prefabs directory, recommended to be relative to this file. Default value is ../chats
# - MAIN_SCENE: Mandatory. Name of the file containing the first scene to load, without .chat extension
# - FULLSCREEN: Optional. If true engine will run with fullscreen, if anything else i wil be windowed. Default value is FALSE

GAME_LIB=MyGame
MAIN_SCENE=main_scene
CHATS=../chats
FULLSCREEN=TRUE
```

---

# Dependencias

## HUGO (motor ejecutable)
| Librería  | Versión | Uso                                                                                     |
| --------- | ------- | --------------------------------------------------------------------------------------- |
| OGRE3D    | 14.5.0  | Gráficos 3D (modelos, animaciones, shaders, generación de ventana, layouts, partículas) |
| Miniaudio | 0.11.24 | Implementación de efectos de sonido y música                                            |
| Bullet3   | 3.25.5  | Físicas y detección de colisiones                                                       |

## HUGOAPI
| Librería | Versión | Uso                                       |
| -------- | ------- | ----------------------------------------- |
| SDL2     | 2.32.10 | Módulo de Input                           |
| Lua      | 5.5.0   | API de la consola de comandos (LuaBinder) |


