# OgreModule

## Descripción
Módulo de HUGO que se encarga de hacer de intermediario entre Ogre y los sistemas que lo requieran.

## Miembros
#### Privados
- `const char* OGRE_WINDOW_NAME`

    No es el nombre de la ventana de la aplicación, sino el nombre interno de la ventana dentro de Ogre.
- `std::unique_ptr<Ogre::Root> m_ogreRoot`

    Puntero a Ogre::Root, para tenerlo a mano.
- `std::unique_ptr<Ogre::OverlaySystem> m_ogreOverlaySystem`

    Puntero a Ogre::OverlaySystem.
- `Ogre::RenderWindow* m_ogreRenderWindow`

    Puntero a Ogre::RenderWindow.
- `SDL_Window* m_sdlWindow`

    Puntero a la ventana de la aplicación.
- `std::unordered_map<std::string, Ogre::SceneManager*> m_sceneManagers`

    Mapa que asocia los nombres de las escenas del motor con sus Ogre::SceneManager.
- `Ogre::SceneManager* m_currentSceneManager`

    Ogre::SceneManager de la escena actual.
- `Ogre::Viewport* m_viewport`

    Viewport de Ogre. Sólo hay uno.
- `Ogre::Camera* m_defaultCamera`

    Cámara default, que es la principal cuando el motor se está ejecutando y no hay una escena puesta.
- `Ogre::SceneManager* m_defaultCameraSceneManager`

    Ogre::SceneManager de la cámara default.
- `static OgreModule* instance`

    Instancia estática de OgreModule.
- `const std::filesystem::path RESOURCES`

    Path de la carpeta de recursos del motor.
- `const std::filesystem::path ASSETS`

    Path de la carpeta de recursos del juego.
- `const std::vector<std::string> requiredPlugins`

    Plugins de Ogre requeridos para el funcionamiento del motor.


## Métodos

#### Privados
- `OgreModule()`

    Inicializa los Singletons de Ogre y la ventana de SDL.
- `void loadResources()`

    Llama a _addResourceRecursive()_ para las carpetas de RESOURCES y ASSETS.
- `void addResourceRecursive(const std::filesystem::path& path)`

    Añade a Ogre::ResourceGroupManager las carpetas de forma recursiva a partir de _path_.
- `void loadPlugins()`

    Carga en Ogre _requiredPlugins_.

#### Públicos
- `static OgreModule& getInstance()`

    Devuelve _instance_.
- `static void createInstance()`

    Crea _instance_.
- `static void destroyInstance()`

    Destruye _instance_.
- `void setCurrentSceneManager(std::string sceneName)`

    Pone el Ogre::SceneManager asociado a _sceneName_ como principal.
- `void createSceneManager(std::string sceneName)`

    Si no existe un Ogre::SceneManager asociado a _sceneName_, lo crea.
- `void destroySceneManager(std::string sceneName)`

    Destruye el Ogre::SceneManager asociado con _sceneName_.
- `Ogre::SceneManager* getCurrentSceneManager()`

    Devuelve _m\_currentSceneManager_.
- `Ogre::Viewport* getViewport()`

    Devuelve _m\_viewport_.
- `void viewportToDefaultCamera()`


- `~OgreModule()`

    Destruye los Singletons de Ogre y la ventana de SDL.
- `void renderOneFrame()`

    Renderiza el frame de Ogre.
- `void updateWindowDimensions()`

    Actualiza las dimensiones de la pantalla.
- `Ogre::RenderWindow* getOgreRenderWindow() const`

    Devuelve _m\_ogreRenderWindow_.
- `SDL_Window* getSDLWindow() const`

    Devuelve _m\_sdlWindow_.
- `void setAmbientLight(const HUGO::Vector3& l)`

    Cambia la luz ambiente.
- `void setFullscreen(bool fullscreen)`

    Cambia la pantalla completa de la aplicación.
