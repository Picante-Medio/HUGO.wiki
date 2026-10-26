# SceneManager

## Descripción

Clase que se encarga de gestionar las escenas del juego. Es el intermediario entre Core e InternalScene. Core llama a SceneManager para actualizar las escenas durante el bucle de juego, e InternalScene llama a SceneManager para cambiar de escena, cargar una escena, o borrar una escena.

## Miembros y métodos

#### Privados
- `HUGO::ChatParser m_chatParser`

    Instancia de ChatParser, del que va a pedir datos para crear una escena.
- `std::unordered_map<HUGO::String, std::shared_ptr<InternalScene>> m_sceneMap`

    Mapa con las escenas cargadas en memoria. Están relacionadas por nombres, que es el nombre de la escena del proyecto de Godot.
- `std::weak_ptr<InternalScene> m_currentScene`

    Referencia a la escena actual.
- `HUGO::String m_currentSceneName`

    Nombre de la escena actual, necesario para ciertas operaciones.
- `HUGO::ErrorOrVoid destroyScene(const HUGO::String& sceneName)`

    Si está cargada, borra la escena de nombre _sceneName_ de memoria.
- `HUGO::ErrorOrVoid createScene(const HUGO::String& sceneName)`

    Si no está cargada, crea la escena de nombre _sceneName_ en memoria, usando m_chatParser.
- `IPhysicsModule& m_physicsModule`

    Referencia al módulo de físicas del motor. Es pasado por Core.
- `HUGO::IInput& m_input`

    Referencia al módulo de input del motor. Es pasado por Core.
- `std::vector<SceneQuery> m_sceneQueries`

    Peticiones que ha recibido SceneManager en ese frame. Al final del frame se van a leer y se van a reproducir.
- `bool quit`

    Flag que indica si se ha pedido el cierre del juego en la escena.

### Públicos

- `SceneManager(HUGO::IInput& inputModule, const std::string& chatFolder,IPhysicsModule& physicsModule)`

    Inicialización de SceneManager. Se le pasan los módulos de input y de físicas. Además, la ruta donde se encuentra la carpeta contenedora de .chats.
- `void loadScene(const std::string& sceneName)`

    Añade a m_sceneQueries la petición de crear una escena con nombre _sceneName_.
- `void unloadScene(const std::string& sceneName)`

    Añade a m_sceneQueries la petición de borrar una escena con nombre _sceneName_.
- `void setCurrentScene(const std::string& sceneName)`

    Añade a m_sceneQueries la petición de cambiar a una escena con nombre _sceneName_.
- `void setCurrentSceneAndDestroyPrevious(const std::string& sceneName)`

    Añade a m_sceneQueries la petición de crear una escena con nombre _sceneName_ y otra de cambiar la escena principal a ésta.
- `void setCurrentSceneLUA(const std::string sceneName)`

    Binding de llamada a setCurrentScene desde LUA.
- `HUGO::ErrorOrVoid manageQueries()`

    Lectura y ejecución de las peticiones del frame. Se ejecuta al final del frame, siendo llamado por Core al final del bucle.
- `void updateCurrentScene(uint32_t dt)`

    Wrapper que actualiza m_currentScene. Llama a su update.
- `void fixedUpdateCurrentScene(uint32_t dt)`

    Wrapper que llama al fixedUpdate de m_currentScene.
- `void dispatchMessagesCurrentScene()`

    Wrapper que llama a dispatchMessages de m_currentScene.
- `HUGO::ErrorOrType<EntityID> instantiatePrefab(const std::string& prefabName, std::shared_ptr<InternalScene> scene)`

    Instancia el prefab con nombre _prefabName_ en la escena _scene_.
- `inline bool getQuit()`

    Getter de quit.
- `inline void setQuit(bool newQuit)`

    Setter de quit.
- `void setAmbientLight(const HUGO::Vector3& l)`
