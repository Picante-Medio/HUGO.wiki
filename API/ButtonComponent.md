# ButtonComponent

## Descripción
Componente de botón dentro del sistema de interfaz de usuario. Gestiona el estado de interacción del botón, los materiales asociados a cada estado y el callback que se ejecuta al ser pulsado.

## Miembros

#### Públicos

- `HUGO::ButtonStateTypes state = HUGO::ButtonStateTypes::BS_UP`

    Estado actual del botón. Determina qué apariencia visual debe mostrarse.

- `HUGO::TrayLocationTypes mTrayLoc`

    Posición del botón dentro de un tray o contenedor de interfaz.

- `std::function<void()> onClickCallback`

    Callback ejecutado cuando el usuario pulsa el botón.

- `HUGO::Bool wasOver = false`

    Indica si el cursor se encontraba sobre el botón durante la actualización anterior.

- `HUGO::String normalMaterial = "Button/Normal"`

    Material utilizado cuando el botón se encuentra en estado normal.

- `HUGO::String hoverMaterial = "Button/Hover"`

    Material utilizado cuando el cursor se encuentra sobre el botón.

- `HUGO::String pressedMaterial = "Button/Pressed"`

    Material utilizado cuando el botón está siendo pulsado.

- `HUGO::String disabledMaterial = "Button/Disabled"`

    Material utilizado cuando el botón se encuentra deshabilitado.