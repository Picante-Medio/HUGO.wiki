# PanelComponent

## Descripción
Componente base de interfaz de usuario que define un panel dentro del sistema UI. Contiene la información necesaria para crear y posicionar un contenedor visual en pantalla.

## Miembros

#### Públicos

- `HUGO::String overlayName = ""`

    Nombre del overlay de Ogre al que pertenece el panel.

- `HUGO::String containerName = ""`

    Nombre del contenedor de Ogre asociado al panel.

- `HUGO::Bool isVisible = true`

    Indica si el panel debe mostrarse o no.

- `HUGO::UIMetricsMode metricsMode = HUGO::UIMetricsMode::GMM_RELATIVE`

    Modo de métrica utilizado para la posición y el tamaño del panel.

- `HUGO::Float left = 0.0f`

    Posición horizontal del panel.

- `HUGO::Float top = 0.0f`

    Posición vertical del panel.

- `HUGO::Float width = 0.1f`

    Anchura del panel.

- `HUGO::Float height = 0.1f`

    Altura del panel.

- `HUGO::Int zOrder = 100`

    Orden de renderizado del panel.

- `HUGO::String material = ""`

    Material utilizado para renderizar el panel.
