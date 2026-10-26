# ProgressBarComponent

## Descripción
Componente de interfaz de usuario que representa una barra de progreso. Permite definir el rango de valores, el progreso actual, el modo de relleno y la apariencia de la barra y relleno.

## Miembros

#### Públicos

- `HUGO::Float minValue = 0.0f`

    Valor mínimo permitido para la barra de progreso.

- `HUGO::Float maxValue = 100.0f`

    Valor máximo permitido para la barra de progreso.

- `HUGO::Float currentValue = 0.0f`

    Valor actual de la barra de progreso.

- `HUGO::ProgressBarFillMode fillMode = HUGO::ProgressBarFillMode::HORIZONTAL_LEFT_TO_RIGHT`

    Define la dirección en la que se rellena la barra de progreso.

- `HUGO::String fillElementName = ""`

    Nombre del elemento visual utilizado para representar el relleno de la barra.

- `HUGO::String fillMaterial = ""`

    Material de Ogre utilizado para renderizar la parte rellenada de la barra.