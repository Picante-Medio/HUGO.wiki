# InputFieldComponent

## Descripción
Componente que permite a una entidad actuar como campo de entrada de texto. Gestiona el foco, el texto introducido por el usuario, el desplazamiento del cursor y los callbacks asociados a la confirmación de entrada.

## Miembros

#### Públicos

- `bool isActive = false`

    Indica si el campo de texto está activo y recibiendo entrada del usuario.

- `HUGO::String fullText`

    Texto completo introducido por el usuario. Actúa como fuente principal de datos del campo de entrada.

- `HUGO::String originalText`

    Texto original mostrado antes de activar el modo de edición. Se utiliza para restaurar el contenido visual al finalizar la edición.

- `HUGO::String deactiveText`

    Texto mostrado cuando el campo se encuentra desactivado.

- `size_t cursorPos = 0`

    Posición actual del cursor dentro de `fullText`.

- `HUGO::Float scrollOffset = 0.0f`

    Desplazamiento horizontal utilizado cuando el texto excede el espacio visible disponible.

- `HUGO::String result = ""`

    Resultado final almacenado tras confirmar la entrada de texto.

- `std::function<void(const HUGO::String&)> onChangeCallback`

    Callback ejecutado cuando el usuario confirma o modifica el contenido del campo.