# Descripción
`Core` es la clase que contiene la inicialización, bucle principal y destrucción del motor HUGO. Es la clase entorno a la que gira el archivo `main.cpp`, que hace que se ejecuten tanto el motor como los juegos.

# Miembros y métodos

## Privados

- `const int32_t FIXED_STEP = 1000/60`:

    Constante que define cada cuánto tiempo avanza el método `fixedUpdate` de los sistemas.

- `void initLua()`:

    Inicialización de la clase `LuaBinder`.

- `VirtualTimer vt`:

    Timer virtual que se emplea para mantener la actualización de `update` y `fixedUpdate`.

- `std::unique_ptr<Input> input`:

    Puntero a la instancia del manejador de entrada, que existe durante toda la ejecución de la aplicación.

- `std::unique_ptr<IPhysicsModule> physicsModule`:

    Puntero a la instacia del módulo de físicas, que existe durante toda la ejecución de la aplicación.

- `std::unique_ptr<SceneManager> sceneManager`:

    Puntero a la instacia del manejador de escenas, que existe durante toda la ejecución de la aplicación.

- `std::string gameName`:

    Nombre de la librería dinámica del juego que se va a cargar. 
- `std::string chatsDirectory`:

    Ruta a la carpeta donde se almacenan los archivos `.chat` de las escenas y prefabs del juego.
- `std::string initialScene`:

    Nombre de la primera escena que debe cargarse en el juego. El nombre debe ser el mismo que hay definido en un archivo `.chat` de escena.

- `bool fullscreen = false`:

    Booleano que indica si el juego ha de estar en pantalla completa o no.

- `std::unique_ptr<HUGO::GameLibrary> gameInstance`:

    Puntero al manejador de la librería dinámica del juego que ya ha sido cargada.


- `void processHugoConfig()`:

    Reads hugo.config file. Throws exception if process goes wrong
    Lee y procesa el archivo de configuración `hugo.config` y lanza una excepción si no puede parsear correctamente o no lo encuentra.

- `void initializeDependencies()`:

    Inicializa `LuaBinder`, `MiniAuidoModule`, `OgreModule`, `PhysicsModule` y la instancia de `Input`. Estos a su vez incializan las librerías `lua`, `MiniAudio`, `OGRE3D`, `Bullet` y `SDL` respectivamente.


- `void loadGameLibrary()`:

    Carga la librería dinámica del juego y la asigna a `gameInstance`.

- `void loadSceneManager()`:

    Crea el `SceneManager` y lo asigna a `sceneManager`. Asigna a la escena actual el valor de `initialScene`.


- `void destroySceneManager()`:

    Destruye el `SceneManager`.

- `void unloadGameLibrary()`:

    Descarga la librería dinámica del juego.

- `void destroyDependencies()`:

    Destruye todos los módulos inicializados en `initializeDependencies`. Cada módulo libera la información cargada de su respectiva librería.

## Públicos

- `Core()`:

    Constructora de `Core`. Llama a los métodos `processHugoConfig`, `initializeDependencies`, `loadGameLibrary` y `loadSceneManager`.

- `~Core()`:

    Destructora de `Core`. Llama a los métodos `destroySceneManager`, `unloadGameLibrary` y `destroyDependencies`.

- `HUGO::ErrorOrVoid run()`:

    Maneja el bucle principal de juego. Es conveniente en este caso mostrar la implementación completa comentada:

```cpp
HUGO::ErrorOrVoid Core::run(){
    // Reinicia el VirtualTimer
    vt.reset();

    // Se asegura de no salir del bucle hasta que sea solicitado

    bool exit = false;

    // Si un error es detectado, se almacena aquí y se devuelve esta variable
    HUGO::ErrorOrVoid exitValue = HUGO::ErrorOrVoid();

    // Acumulador de tiempo transcurrido en el frame para manejar llamadas a fixedUpdate
    int32_t accumulator = 0;

    // Inicio del bucle principal
	while (!exit) {
        // Actualiza el virtual timer
        vt.update();

        // Añade el tiempo transcurrido en el último frame al acumulador
        uint32_t frameTime = vt.getDeltaTime(); //ms
        accumulator += frameTime;

        // Posible error manejando las solicitudes de SceneManager
        exitValue = sceneManager->manageQueries();
        if(sceneManager->getQuit() || exitValue.isError()) exit = true;

        else{
            // Manejo de la simulación física en steps de tamaño FIXED_STEP
            while(accumulator > FIXED_STEP) {
                sceneManager->fixedUpdateCurrentScene(FIXED_STEP);
                physicsModule->performSimulations(FIXED_STEP);
                accumulator -= FIXED_STEP;
            }

            // Manejo de entrada
            input->handleInput();

            // Posible salida del bucle a través de la acción de cerrar ventana
            if(input->isQuitPressed()) {
                exit = true;
            }

            // Posible cambio de tamaño de la escena si las dimensiones han sido cambiadas por el usuario
            if(input->windowHasChanged()){   
                OgreModule::getInstance().updateWindowDimensions();
                input->clearWindowFlag();
            }

            // Actualizar la escena actual
            sceneManager->updateCurrentScene(frameTime);

            // Enviar los mensajes de la escena actual
            sceneManager->dispatchMessagesCurrentScene();

            // Renderizar un frame
            OgreModule::getInstance().renderOneFrame();
        }
	}

    return exitValue;
}
```
