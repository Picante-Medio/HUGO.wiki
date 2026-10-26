# UISystem

## Descripción
Sistema encargado de gestionar la interfaz de usuario del motor utilizando el sistema de overlays de Ogre. Actúa como intermediario entre los componentes UI del ECS y los elementos gráficos de Ogre.
Gestiona paneles, textos, botones, barras de progreso, sliders y campos de entrada de texto.

## Miembros

### Privados

- `EntityID consoleID`

    Identificador de la entidad asociada a la consola del sistema UI.

- `Ogre::RenderWindow* renderWindow`

    Referencia a la ventana de renderizado de Ogre.

- `std::unordered_map<EntityID, std::shared_ptr<UIElementCache>> uiCache`

    Caché que asocia cada entidad UI con los elementos Ogre creados para representarla.

## Métodos

### Privados

- `std::shared_ptr<UIElementCache> createElementCache(EntityID entity, const HUGO::String& overlayName, const HUGO::String& containerName)`

    Crea la estructura `UIElementCache` asociada a una entidad. Obtiene o crea el overlay y el contenedor raíz de Ogre, almacenándolos en `uiCache`.

- `UIElementCache* getCache(EntityID entity)`

    Devuelve la caché asociada a una entidad o `nullptr` si no existe.

- `bool isMouseOver(HUGO::Float left, HUGO::Float top, HUGO::Float width, HUGO::Float height, HUGO::Float mouseX, HUGO::Float mouseY)`

    Comprueba si unas coordenadas de ratón se encuentran dentro de un rectángulo.

- `bool isMouseOverPanel(const PanelComponent& panel, HUGO::Float mouseX, HUGO::Float mouseY)`

    Comprueba si el cursor se encuentra sobre un panel, teniendo en cuenta el modo de métricas configurado.

- `void syncPanel(const PanelComponent& p)`

    Actualiza posición, tamaño, visibilidad, material y orden de dibujo del contenedor Ogre asociado a un panel.

- `void syncText(const TextComponent& t)`

    Sincroniza el contenido, posición, colores y parámetros tipográficos de un elemento de texto.

- `bool isValidColour(const HUGO::Vector4& colour)`

    Comprueba si un color contiene valores válidos y debe aplicarse al elemento visual.

- `HUGO::String formatText(const HUGO::String& text, Ogre::TextAreaOverlayElement* textArea, HUGO::Float maxWidth, HUGO::Float maxHeight)`

    Ajusta un texto al área disponible, realizando saltos de línea automáticos y limitando el número máximo de líneas visibles.

- `void syncButton(const ButtonComponent& b)`

    Actualiza el material visual de un botón según su estado actual (`UP`, `OVER` o `DOWN`).

- `void syncProgressBar(const PanelComponent& p, const ProgressBarComponent& pr)`

    Sincroniza la representación visual de una barra de progreso calculando el porcentaje de relleno y ajustando el elemento gráfico correspondiente.

- `void syncSlider(const PanelComponent& p, SliderComponent& s)`

    Actualiza la posición del knob, el relleno del track y ejecuta el callback de cambio de valor cuando corresponda.

- `void onUpdatePanelComponent(PanelComponent& panel)`

    Se llama cuando un `PanelComponent` es modificado. Actualiza su representación visual.

- `void onUpdateTextComponent(TextComponent& t)`

    Se llama cuando un `TextComponent` es modificado. Aplica el formateo necesario y sincroniza el elemento gráfico.

- `void onUpdateButtonComponent(ButtonComponent& b)`

    Actualiza la apariencia visual de un botón.

- `void onUpdateProgressBarComponent(ProgressBarComponent& pb)`

    Actualiza la representación gráfica de una barra de progreso.

- `void onUpdateSliderComponent(SliderComponent& s)`

    Actualiza la representación gráfica de un slider.

- `void onAddPanelComponent(PanelComponent& p)`

    Se llama al añadir un `PanelComponent`. Crea la caché asociada y sincroniza el panel.

- `void onAddTextComponent(TextComponent& t)`

    Se llama al añadir un `TextComponent`. Obtiene o crea el elemento de texto de Ogre y realiza la sincronización inicial.

- `void onAddProgressBarComponent(ProgressBarComponent& pb)`

    Inicializa los elementos gráficos asociados a una barra de progreso.

- `void onAddSliderComponent(SliderComponent& s)`

    Inicializa los elementos gráficos asociados a un slider.

- `void processInput()`

    Procesa toda la interacción del usuario con la interfaz: pulsaciones de botones, arrastre de sliders, activación de campos de texto, escritura mediante teclado y ejecución de callbacks.


- `void hideCache(UIElementCache* cache, Ogre::OverlayManager& mng)`

    Destruye todos los elementos Ogre asociados a una entidad UI y libera sus recursos.

- `void clearAllCaches()`

    Elimina todas las cachés registradas por el sistema y destruye los overlays asociados.

### Públicos

- `virtual ~UISystem()`

    Libera todas las cachés activas y elimina el listener de overlays registrado en Ogre.

- `void init() override`

    Inicializa el sistema, obtiene referencias a Ogre y suscribe todos los eventos de creación y actualización de componentes UI.

- `void onLoad() override`

    Recorre todos los paneles existentes y sincroniza su estado.

- `void onExit() override`

    Oculta todos los elementos UI almacenados en caché.

- `void update(uint32_t dt) override`

    Ejecuta el procesamiento de entrada y actualiza el estado interactivo de la interfaz.

- `void fixedUpdate(uint32_t dt) override`

    Método reservado para actualizaciones de tiempo fijo. Actualmente no realiza ninguna operación.

# UIElementCache

```cpp
struct UIElementCache
{
    Ogre::Overlay* overlay = nullptr;
    Ogre::OverlayContainer* container = nullptr;

    Ogre::OverlayElement* element = nullptr;
    Ogre::OverlayElement* extra = nullptr;
};
```

## Descripción

Estructura auxiliar utilizada por `UISystem` para almacenar los elementos Ogre asociados a una entidad de interfaz.

- `overlay`

    Overlay principal donde se renderiza el elemento UI.

- `container`

    Contenedor raíz que representa el panel principal de la entidad.

- `element`

    Elemento visual principal asociado al componente UI (texto, relleno de barra de progreso, track de slider, etc.).

- `extra`

    Elemento visual adicional utilizado por componentes que requieren más de una representación gráfica, como el knob de un slider.