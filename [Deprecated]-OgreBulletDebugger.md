# OgreBulletDebugger \[DEPRECATED\]

## Descripción

Clase que hereda de la interfaz de `Bullet` `btIDebugDraw` que define el propio bullet como forma de facilitar el pintado de los cuerpos físicos para debug a través del motor gráfico que sea. En el caso de nuestro motor `Ogre`.

Hereda de la clase `btIDebugDraw`.

## Miembros

#### Privados

- `const Ogre::String material`

    Material que se va a utilizar para renderizar el debug de los cuerpos físicos. Por defecto utiliza **debug/DefaultMaterial**.

- `Ogre::ManualObject mLines`

    Objeto de Ogre que permite dibujar utilizando `Ogre`.

- `int mDebugMode`

    Modo en el que se renderiza el debug de los cuerpos físicos definido por `Bullet`. Por defecto usa `DBG_DrawWireFrame`.

## Métodos

#### Privados

- `void clear()`

    Limpia todo el renderizado del debug.

#### Públicos

- `OgreBulletDebugger()`

    Constructora por defecto.

- `void drawLine(const btVector3& from, const btVector3& to, const btVector3& color)`

    Dibuja una linea de color `color` que va desde el punto `from` al punto `to`.

- `void drawContactPoint(const btVector3& PointOnB, const btVector3& normalOnB, btScalar distance, int, const btVector3& color)`

    Dibuja una linea desde el punto `PointOnB` con dirección hacia `normalOnB`, longitud `distance` y color `color`.

- `reportErrorWarning(const char*)`
- `draw3dText(const btVector3&, const char*)`

    No hacen nada, es necesario implementarlos para la interfaz `btIDebugDrawer`.

- `int getDebugMode()`

    Devuelve `mDebugMode`.

- `void setDebugMode(int mode)`

    Setea `mDebugMode` a `mode`.

- `void begin()`

    Inicia `mLines` para poder utilizarlo y dibujar.

- `void end()`

    Finaliza `mLines` para que no se pueda usar más.