# IInput

## Descripción

Interfaz que se usa para definir cómo se va a interpretar el input en el motor.

Utiliza los tipos `ErrorOrVoid` (Definido en `HugoError`), `KeyCode` y `MouseCode` (Ambos definidos en **HugoInputCodes.h**).

Define las estructuras `MousePosition` (consistente en dos `int`: `x` e `y`) y `MouseRelativePosition` (consistente en dos `float`: `x` e `y`).

## Métodos

#### Públicos

- `virtual void registerAction(std::string actionName, std::vector<HUGO::KeyCode> keys) = 0`
- `virtual void registerAction(std::string actionName, HUGO::KeyCode key) = 0`

    Debería crear y asociar la acción con nombre `actionName` a las teclas o tecla `keys` o `key` respectivamente.

- `virtual void addKeyToAction(std::string actionName, HUGO::KeyCode key) = 0`

    Debería añadir la tecla `key` al conjunto de teclas asociadas a la acción con nombre `actionName`

- `virtual void removeKeyFromAction(std::string actionName, HUGO::KeyCode key) = 0`

    Debería eliminar la tecla `key` de la lista de teclas asociadas a la acción con nombre `actionName`.

- `virtual bool isKeyPressed(HUGO::KeyCode key) = 0`

    Debería devolver si la tecla `key` está siendo presionada o no.

- `virtual bool isMouseButtonPressed(HUGO::MouseCode button) = 0`

    Debería devolver si el botón del ratón `button` está presionado o no.

- `virtual bool isActionPressed(std::string action) = 0`

    Debería devolver si alguna de las teclas asociadas a la acción con nombre `action` está presionada o no.

- `virtual bool windowHasChanged() const = 0`

    Debería volver si ha habido algún cambio significativo sobre la ventana de la aplicación.

- `virtual bool wasKeyJustPressed(HUGO::KeyCode key) = 0`

    Debería devolver `true` solamente si la tecla `key` no estaba siendo presionada y ahora sí.

- `virtual bool wasMouseButtonJustPressed(HUGO::MouseCode button) = 0`

    Debería devolver `true` solamente si el botón del ratón `button` no estaba siendo presionado y ahora sí.

- `virtual bool wasActionJustPressed(std::string action) = 0`

    Debería devolver `true` solamente si alguna de las teclas asociadas a la acción con nombre `action` no estaba siendo presionada y ahora sí.

- ``virtual bool wasKeyJustReleased(HUGO::KeyCode key) = 0``

    Debería devolver `true` solamente si la tecla `key` estaba siendo presionada y ahora no.

- `virtual bool wasMouseButtonJustPressed(HUGO::MouseCode button) = 0`

    Debería devolver `true` solamente si el botón del ratón `button` estaba siendo presionado y ahora no.

- `virtual bool wasActionJustPressed(std::string action) = 0`

    Debería devolver `true` solamente si alguna de las teclas asociadas a la acción con nombre `action` estaba siendo presionada y ahora no está siendo presionada ninguna.

- `virtual MousePosition getMousePosition() = 0`

    Debería devolver la posición absoluta del ratón medida en píxeles.

- `virtual MouseRelativePosition getMouseRelativePosition()`

    Debería devolver la posición relativa del ratón con respecto a la ventana de la aplicación.

- `virtual ErrorOrVoid captureMouse(bool capture) = 0`

    Debería capturar el ratón (es decir, hacerlo invisible y mantenerlo en una posición fija, pero permitiendo leer el movimiento que se hace en cada frame) si `capture` vale `true` y liberarlo si vale `false`

- `virtual MousePosition getMouseDelta() = 0`

    Debería devolver en un `MousePosition` la cantidad de movimiento del ratón en un frame.

- `virtual const std::string &getTextInput() const = 0`

    Debería actuar como accesor a un buffer de inserción de texto para elementos que permitan introducirlo.

- `virtual void clearTextInput() = 0`

    Debería vaciar el buffer de inserción de texto mencionado anteriormente.

- `virtual void clearWindowFlag() = 0`

    Debería bajar la flag que señala si la ventana ha tenido algún cambio significaivo o no.

- `virtual void toggleTextInput(bool state) = 0`

    Debería activar/desactivar la posibilidad de inserción de texto en un buffer de texto en función de `state`.