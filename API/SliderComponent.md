# SliderComponent

## Descripción
Componente de la interfaz de usuario que representa un slider. Gestiona un valor dentro de un rango configurable, la orientación del control, los elementos gráficos asociados y la interacción mediante arrastre del cursor.

## Miembros

#### Públicos

- `HUGO::Float minValue = 0.0f`

    Valor mínimo que puede tomar el slider.

- `HUGO::Float maxValue = 1.0f`

    Valor máximo que puede tomar el slider.

- `HUGO::Float currentValue = 0.0f`

    Valor actual representado por el slider.

- `HUGO::Float previousValue = 0.0f`

    Valor almacenado durante la actualización anterior. Se utiliza para detectar cambios en el slider.

- `HUGO::SliderOrientation orientation = HUGO::SliderOrientation::HORIZONTAL`

    Orientación del slider.

- `HUGO::String trackElementName = ""`

    Nombre del elemento gráfico que representa la pista del slider.

- `HUGO::String knobElementName = ""`

    Nombre del elemento gráfico que representa el knob o controlador del slider.

- `HUGO::String trackMaterial = ""`

    Material utilizado para renderizar la pista del slider.

- `HUGO::String knobMaterial = ""`

    Material utilizado para renderizar el knob del slider.

- `HUGO::Float knobWidth = 0.05f`

    Anchura relativa del knob.

- `HUGO::Float knobHeight = 0.05f`

    Altura relativa del knob.

- `HUGO::Float knobLeft = 0.0f`

    Posición horizontal relativa del knob dentro de la pista.

- `HUGO::Float knobTop = 0.0f`

    Posición vertical relativa del knob dentro de la pista.

- `HUGO::Bool isDragging = false`

    Indica si se está arrastrando el knob del slider.

- `std::function<void(HUGO::Float)> onChangeCallback = nullptr`

    Callback ejecutado cuando el valor del slider cambia.