# VirtualTimer

## Descripción

Clase encargada de gestionar un temporizador virtual basado en SDL.

Resulta útil para sistemas que requieren controlar el avance del tiempo de juego, animaciones o simulaciones sin depender directamente del reloj global.

## Miembros

### Privados

- `Uint32 lastTime`
  Almacena la marca temporal de la última actualización del temporizador, utilizada para calcular el tiempo transcurrido entre frames.

- `Uint32 deltaTime`
  Tiempo transcurrido (milisegundos) desde la última llamada a `update()`.

- `bool isPaused`
  Indica si el temporizador se encuentra pausado. Cuando está pausado, el valor de `deltaTime` permanece en cero.

## Métodos

### Públicos

- 
  ```cpp
  VirtualTimer();
  ```
  Constructor por defecto. Inicializa la referencia temporal utilizando el tiempo actual proporcionado por SDL, establece el tiempo transcurrido a cero y deja el temporizador en estado activo.

- 
  ```cpp
  void update();
  ```
  Actualiza el temporizador calculando el tiempo transcurrido desde la última actualización. Si el temporizador está pausado, el valor de `deltaTime` se mantiene en cero.

- 
  ```cpp
  void pause();
  ```
  Pausa el temporizador. Mientras permanezca pausado, las llamadas a `update()` no acumularán tiempo transcurrido.

- 
  ```cpp
  void resume();
  ```
  Reanuda el funcionamiento del temporizador tras una pausa. El tiempo de referencia se reinicia para evitar que el período pausado afecte al siguiente cálculo de `deltaTime`.

- 
  ```cpp
  void reset();
  ```
  Reinicia completamente el temporizador. Actualiza la referencia temporal al instante actual, pone `deltaTime` a cero y establece el estado como no pausado.

- 
  ```cpp
  bool getIsPaused() const;
  ```
  Devuelve si el temporizador se encuentra actualmente pausado.

- 
  ```cpp
  Uint32 getDeltaTime() const;
  ```
  Devuelve el tiempo transcurrido (milisegundos) calculado durante la última actualización.
