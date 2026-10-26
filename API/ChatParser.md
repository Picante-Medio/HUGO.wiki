# ComponentData

## Descripción
Estructura de datos de la información de un componente. Creada tras la lectura de un componente del formato de .chat, y leída en la instanciación de dicho componente. Esto ocurre en SceneManager.
## Miembros

#### Públicos

- `std::string componentName`

    Nombre del componente. Es el nombre de la clase, y posteriormente se instancia usando ComponentFactory.
- `std::unordered_map<std::string, HVariant> parameters`

    Mapa de los parámetros serializados del componente. Los no serializados no hace falta guardarlos, ya que tienen valor por defecto en el motor.

# EntityData

## Descripción
Estructura de datos de la información de una entidad. Creada tras la lectura de una entidad del formato de .chat, y leída en la instanciación de dicha entidad. Esto ocurre en SceneManager.
## Miembros

#### Públicos

- `std::vector<ComponentData> components`

    Vector de ComponentData. Son todos los componentes con los que cuenta la entidad.
- `std::vector<EntityData> children`

    Vector de EntityData que representa los hijos de la entidad.

# SceneData

## Descripción
Estructura de datos de la información de una escena. Creada tras la lectura de una escena del formato de .chat, y leída en la instanciación de dicha escena. Esto ocurre en SceneManager.

## Miembros

#### Públicos

- `std::vector<EntityData> entities`

    Entidades que existen en la escena al crearla.
- `std::vector<std::string> systems`

    Sistemas que existen en la escena al crearla. Posteriormente se usa SystemFactory para la instanciación del sistema.

# ChatParser
## Descripción
Clase encargada de la lectura de archivos .chat para convertirlos en estructuras de datos, que luego pueden ser pedidos. Es usada por SceneManager para poder instanciar escenas y prefabs a partir de los archivos .chat.
## Miembros

#### Privados
- `std::unordered_map<std::string, SceneData> m_sceneData`

    Mapa donde se asigna la información de una escena (SceneData) con el nombre de la escena. Se rellena al llamar a readChat().
- `std::unordered_map<std::string, EntityData> m_prefabData`

    Mapa donde se asigna la información de un prefab (EntityData) con el nombre del prefab. Se rellena al llamar a readChat().
- `HUGO::ErrorOrVoid readChat(const std::string& chatPath)`

    Método que se encarga de guardar en estructuras de datos (SceneData, EntityData, ComponentData) la información del .chat dado por _chatPath_. Devuelve un error si se ha encontrado algún error en la lectura del archivo.
- `HUGO::ErrorOrVoid handleSceneType(std::ifstream& file)`

    Método helper que se llama cuando el .chat que se está leyendo es de tipo SCENE. Devuelve un error si se ha encontrado algún error en la lectura del archivo.
- `HUGO::ErrorOrType<EntityData> handleEntity(std::ifstream& file)`

    Método helper que se llama cuando el .chat que se está leyendo es de tipo ENTITY. Devuelve un error si se ha encontrado algún error en la lectura del archivo.
- `HUGO::ErrorOrVoid handlePrefabType(std::ifstream& file)`

    Método helper que se llama cuando el .chat que se está leyendo es de tipo PREFAB. Devuelve un error si se ha encontrado algún error en la lectura del archivo.

#### Públicos

- `ChatParser()`

    Constructor. Inicializa las estructuras de datos vacías.
- `void readChatFolder(const std::string& chatFolder)`

    Método que se encarga de guardar en estructuras de datos (SceneData, EntityData, ComponentData) la información de los .chats encontrados en _chatPath_. Las estructuras de datos se guardan en m_sceneData y en m_prefabData.
- `HUGO::ErrorOrType<EntityData> getPrefabData(const std::string& prefabName)`

    Devuelve la estructura de datos EntityData asociada con _prefabName_ si existe. Si no, devuelve un error.
- `HUGO::ErrorOrType<SceneData> getSceneData(const std::string& sceneName)`
    Devuelve la estructura de datos SceneData asociada con _sceneName_ si existe. Si no, devuelve un error.