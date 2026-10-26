# Descripción
Clase que maneja la entrada usando los eventos de la ventana SDL. Define el `enum KeyState`, que tiene la siguiente implementación:

```cpp
enum KeyState {
    NOT_PRESSED,
    JUST_PRESSED,
    PRESSED,
    JUST_RELEASED
};
```

# Miembros y métodos privados
- `std::unordered_map<SDL_Keycode, KeyState> keyState`:

    Mapa que relaciona una tecla de SDL con el estado de dicha tecla.
    
- `std::queue<SDL_Keycode> toChange`:

    Cola de teclas que tienen que cambiar su estado en el siguiente frame.

- `std::unordered_map<int, KeyState> mouseState`:

    Mapa que relaciona un botón de ratón de SDL con el estado de dicho botón.

- `std::queue<int> mouseToChange`:

    Cola de botones de ratón que tienen que cambiar su estado en el siguiente frame.

- `std::unordered_map<std::string, std::vector<HUGO::KeyCode>> keysOfAction`:
    
    Mapa que relaciona un identificador (string) con una serie de teclas. Así se puede comprobar fácilmente si una "acción" está pulsada.

- `bool quit`:

    Booleano que almacena si se ha recibido en algún momento el evento de cerrar ventana de SDL.

- `bool windowChanged`:

    Booleano que almacena si se ha recibido en algún momento el evento de cambiar el tamaño de la ventana de SDL.

- `SDL_Window *sdlWindow = nullptr`:

    Puntero a la ventana de SDL.

- `void processKeyQueue()`:

    Método que procesa los cambios de estado de la cola `toChange`.

- `void processMouseQueue()`:

    Método que procesa los cambios de estado de la cola `mouseToChange`.

- `int hugoMouseInputToSDLMouseInput(HUGO::MouseCode button)`:

    Método que traduce a un entero (codificador de botón de ratón de SDL) un `MouseCode`, definido en `HugoInputCodes.h`.

- `SDL_Keycode hugoKeyToSDLKey(HUGO::KeyCode key)`:

    Método que traduce a un `SDL_KeyCode` un `HUGO::KeyCode`, definido en `HugoInputCodes.h`.

# Apunte sobre los métodos públicos
Todos los métodos públicos que implementa esta clase son aquellos definidos como virtuales en la clase `IInput`.
