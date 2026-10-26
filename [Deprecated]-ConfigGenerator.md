# ConfigGenerator \[DEPRECATED\]

## Descripción
Clase responsable de generar los archivos `resources.cfg` y `plugins.cfg` para Ogre cuando comienza la ejecución del motor

## Miembros y métodos

#### Privados
- `const std::filesystem::path RESOURCES`

    Ruta a la carpeta `Resources/` donde se almacenan los recursos del juego.

- `const std::filesystem::path ASSETS`

    Ruta a la carpeta `Assets/` donde se almacenan los recursos del motor.

- `const std::vector<std::string> requiredPlugins`
    
    *PROVISIONAL*. Vector que almacena los plugins de Ogre que el motor necesita para usar todas sus capacidades.

- `void appendResources(const std::filesystem::path& path, std::ofstream& configFile)`

    Método recursivo que añade a un fichero todos los recursos de una carpeta.

#### Públicos
- `void generateResourcesConfig()`

    Genera el archivo `resources.cfg`.

- `void generatePluginsConfig()`

    Genera el archivo `plugins.cfg`.
