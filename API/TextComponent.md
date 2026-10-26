# TextComponent

## Descripción
Componente que permite mostrar texto dentro de la interfaz de usuario. Define el contenido textual, la fuente y la posición.

## Miembros

#### Públicos

- `HUGO::String textAreaName = ""`

    Nombre del elemento de texto de Ogre asociado al componente.

- `HUGO::String text = ""`

    Texto que se mostrará en pantalla.

- `HUGO::String textFont = "Roboto"`

    Nombre de la fuente utilizada para renderizar el texto.

- `HUGO::Float characterHeight = 0.04f`

    Altura de los caracteres en unidades relativas.

- `HUGO::Float spaceWidth = 0.025f`

    Anchura utilizada para representar los espacios entre palabras.

- `HUGO::Vector4 colour = HUGO::Vector4(-1.0f)`

    Color aplicado a todo el texto.

- `HUGO::Vector4 colourTop = HUGO::Vector4(-1.0f)`

    Color aplicado a la parte superior del texto.

- `HUGO::Vector4 colourBottom = HUGO::Vector4(-1.0f)`

    Color aplicado a la parte inferior del texto.

- `HUGO::Float left = 0.0f`

    Posición horizontal del texto dentro de su contenedor.

- `HUGO::Float top = 0.0f`

    Posición vertical del texto dentro de su contenedor.

- `HUGO::Float maxWidth = 0.0f`

    Anchura máxima disponible para el texto.

- `HUGO::Float maxHeight = 0.0f`

    Altura máxima disponible para el texto.