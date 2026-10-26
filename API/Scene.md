# Los archivos de escena
La implementación de la escena de HUGO se divide en dos clases: `IScene` e `InternalScene`.

# IScene

## Descripción
Clase abstracta que contiene todos los métodos que se quieren exponer a los juegos. Los sistemas que crea el usuario en los juegos tienen un puntero a `IScene`

## Miembros
- `std::unique_ptr<IEntityTable> entityTable`

    Puntero a la tabla dispersa de indirecciones que representa el estado de todas las entidades de escena.

- `std::unique_ptr<IComponentDenseTable> componentTable`

    Puntero a la tabla densa de que contiene todos los componentes activos de escena.

- `Messenger messenger`

    Responsable de manejar los envíos de mensajes por canales a los sistemas.

## Métodos

### Manejo de entidades
- `virtual EntityID createEntity()`

    Crea una entidad en escena, usando la tabla de entidades.

- `virtual void removeEntity(EntityID entity)`

    Elimina una entidad de escena, borrando también todos sus componentes de la tabla densa.

### Manejo de componentes
- `template<typename T> const T& getComponentConst(EntityID entity) const `

    Devuelve una referencia constante al componente de tipo `T` que la entidad tiene asociado en la tabla.

- `template<typename T, typename Func> void modifyComponent(EntityID entity, Func&& modifier)`

    Devuelve una referencia al componente de tipo `T` que la entidad tiene asociado en la tabla la tabla, después envía el evento de modificación de componente.

- `template<typename T> bool hasComponent(EntityID entity) const`

    Devuelve `true` si la entidad tiene un componente de tipo `T` y `false` de lo contrario.

- `template<typename T> void addComponent(EntityID entity)`

    Añade un componente de tipo `T` con valores por defecto y lanza el evento de creación de componente.

- `template<typename T> void addComponent(EntityID entity, Func&& initializer)`

    Añade el componente un componente de tipo `T` y lanza el evento de creación de componente después de que este sea modificado por una función lambda que recibe un `T&`.

- `template <typename T> void removeComponent(EntityID entity)`

    Elimina el componente de tipo `T` asociado a la entidad. Si este existe, envía un evento de eliminación.

- `template <typename T> ComponentEventTemporalReference<T> onAddComponent()`

    Devuelve la una referencia de evento al componente de tipo `T` añadido, que puede ser modificado con el uso de una lambda que reciba `T&`.

- `template <typename T> ComponentEventTemporalReference<T> onUpdateComponent()`

    Devuelve la una referencia de evento al componente de tipo `T` modificado, que puede ser modificado con el uso de una lambda que reciba `T&`.

- `template <typename T> ComponentEventTemporalReference<T> onRemoveComponent()` 

    Devuelve la una referencia de evento al componente de tipo `T` eliminado, que puede ser modificado con el uso de una lambda que reciba `T&`.

- `template <typename... Ts> HUGO::Query<Ts...> query()`

    Devuelve una `query` (lista iterable de tuplas de componentes) con una tupla de componentes por cada entidad que tenga componentes de todos los tipos especificados en el parameter pack `Ts`.

### Manejo de logs en la consola de comandos
- `virtual void log(const HUGO::String& message)` 

    Encola una string a la cola de mensajes a mostrar por consola.

- `virtual void log(const HUGO::StringError&)` 

    Encola una string a la cola de mensajes de error a mostrar por consola.

- `virtual HUGO::ErrorOrType<HUGO::String> getNextLog()` 

    Si la cola está vacía devuelve un error, de lo contrario devuelve el siguiente mensaje a mostrar por consola y lo elimina de la cola.

- `virtual HUGO::ErrorOrType<HUGO::String> getNextError()` 

    Si la cola está vacía devuelve un error, de lo contrario devuelve el siguiente error a mostrar por consola y lo elimina de la cola.

### Manejo del sistema de mensajería
- `template <typename T> void subscribe(std::function<void(std::shared_ptr<Message>)> callback)`

    Suscribe a un sistema al envío de un mensaje de tipo `T`.

- `template <typename TMessage> void sendMessage(TMessage msg)`

    Encola el envío de un mensaje de tipo `T`.

- `virtual void dispatchMessages()`

    Envía todos los mensajes encolados a los sistemas suscritos al tipo de mensaje que se va a enviar.

### Manejo de entrada
- `virtual IInput& getInput()`

    Devuelve una referencia al módulo de Input.

### Manejo de escenas
- `virtual void changeScene(const HUGO::String& sceneName) `

    Encola un cambio de escenas en el `SceneManager`.

- `virtual void changeAndDestroyPreviousScene(const HUGO::String& sceneName) `

    Encola un cambio de escenas con destrucción de la actual en el `SceneManager`.

- `virtual void exitGame() `

    Envía al bucle principal una señal para cerrar la aplicación a través del `SceneManager`.

- `virtual HUGO::ErrorOrType<EntityID> instantiatePrefab(const HUGO::String& prefabName) `

    Instancia un prefab como entidad y devuelve su ID si el nombre dado como string existe como identificador de Prefab; si no existe devuelve un error.

- `virtual void changeAmbientLight(const HUGO::Vector3& l) `

    Cambia la luz ambiente de escena a través del `SceneManager`.

- `virtual void loadScene(const HUGO::String& sceneName) `

    Pide al `SceneManager` recargar una escena leyendo su archivo `.chat`. Se usa para reiniciar escenas.

- `virtual void unloadScene(const HUGO::String& sceneName) `

    Pide al `SceneManager` borrar toda la información que tiene almacenada de una escena cargada.

# InternalScene

## Descripción
Hereda públiccamente de `IScene`. Contiene las implementaciones de la todos los métodos virtuales descritos en `IScene`, además de otros que solo usará el motor de forma interna. Solo se especificarán los métodos y miembros exclusivos de `InternalScene`

## Miembros
- `std::vector<std::shared_ptr<HUGO::System>> systems`

    Lista de sistemas acrivos de escena.
- `std::queue<HUGO::StringError> errorsToLog`

    Cola de mensajes de error a imprimir por consola.
- `std::queue<HUGO::String> stringsToLog`

    Cola de mensajes de log a imprimir por consola.
- `HUGO::IInput& input`

    Referencia al módulo de Input
- `HUGO::SceneManager& sceneManager`

    Referencia al gestor de escenas

## Métodos
- `void load()`

    Llama al método `onLoad()` de todos los sistemas del vector systems. Se llama una vez cuando la escena se carga, antes del método `init()`.
- `void init()`

    Llama al método `init()` de todos los sistemas del vector systems. Se llama una vez antes del primer ciclo de `update()` o `fixedUpdate()`.
- `void exit()`

    Llama al método `onExit()` de todos los sistemas del vector systems. Se llama una vez antes de cambiar de escena.
- `void addSystem(std::shared_ptr<HUGO::System> system)`

    Añade el sistema pasado como puntero al vector de sistemas activos.
- `void update(uint32_t dt)`

    Llama al método `update()` de todos los sistemas del vector systems. El delta time está en milisegundos.
- `void fixedUpdate(uint32_t dt)`

    Llama al método `fixedUpdate()` de todos los sistemas del vector systems. Se llama en intervalos fijos de tiempo ($\frac{1}{16s}$).
