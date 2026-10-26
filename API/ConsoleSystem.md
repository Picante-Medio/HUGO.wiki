# ConsoleSystem

## Descripción

Sistema que se encarga de instanciar la consola en la escena en la que está incluído y de gestionar tanto el input del usuario para que se procese en `Lua` como el output desde `Lua` para que se imprima en la consola. La consola se activa con `Ctrl + T`.

Utiliza los tipos `TextComponent`, `Input`, `ErrorOrType` y `StringError` (definido en `HugoError`).

## Miembros

#### Privados

- `std::vector<std::string> history`

    Historial de todos los `string` introducidos introducidos por el usuario en la consola.

- `size_t historyIndex`

    Índice que indica en que elemento del historial está ahora mismo el usuario (para desplazarse a través de él).

- `EntityID consoleInput`

    ID de la entidad que corresponde al espacio para introducir texto en la consola.

- `EntityID consoleText`

    ID de la entidad que corresponde al texto de los `string` introducidos en consola.

- `EntityID consoleInfo`

    ID de la entidad que corresponde al texto informativo que explica como mostrar/ocultar la consola.

- `HUGO::Input* input`

    Referencia a la instancia de la clase `Input` del motor.

- `std::string logIni`

    Cadena de texto que se escribe antes de cada uno de los `string` del output de la consola. Por defecto es "`> `".

- `static HUGO::Int AUX_CONSOLE_INDEX`

    Índice auxiliar estático para darle un nombre distinto a cada elemento de la consola entre consolas de distintas escenas dentro de `Ogre`.

- `static std::queue<std::string> luaOutput`

    Cola estática de cadenas de texto que guarda las cadenas impresas desde `Lua`.

## Métodos

#### Privados

- `static int consoleLuaPrint(lua_State* lua)`

    Método que se ejecuta al llamar a la función `print` desde `Lua` en lugar del que está por defecto. En lugar de imprimirlo en la consola lo añade a `luaOutput` para ser procesado más adelante.

- `void printLuaOutput(const TextComponent& consoleText)`

    Imprime en la consola, modificando el texto del componente `consoleText`, las cadenas de texto guardadas en `luaOutput` y lo vacía.

- `void printLogs(const TextComponent& consoleText)`

    Imprime en la consola, modificando el texto del componente `consoleText`, las cadenas de texto guardadas en la escena para ser impresas en la consola.

- `void printErrors(const TextComponent& consoleText)`

    Imprime en la consola, modificando el texto del componente `consoleText`, las cadenas de texto guardadas en la escena para ser impresas como errores en la consola.

- `std::string getNextHistoric()`

    Devuelve el elemento que está en `history` en el índice `historyIndex--`. En caso de que no se pueda ir más atrás en el historial, devuelve el elemento 0 del historial. Si el historial está vacío devuelve "-".

- `std::string getPreviousHistoric()`

    Devuelve el elemento que está en `history` en el índice `historyIndex++`. En caso de que no se pueda ir más adelante en el historial o el historial está vacío devuelve " ".

- `void receiveInput(const std::string& inputText)`

    Recibe y gestiona el input del usuario para ser interpretado como una llamada a `Lua`.

- `void handleKeyInput()`

    Gestiona que la consola reaccione a los inputs para hacer aparecer la consola y navegar el historial.

- `void updateInputField(std::string nText)`

    Actualiza los componentes de texto e introducción de texto de la entidad `consoleInput` a medida que escribe el usuario utilizando la cadena `nText`.

- `template<typename T> void handleReturn(HUGO::ErrorOrType<T>& returnedInfo)`

    Gestiona el tipo `T` que devuelve `Lua` cuando se ejecuta una función que devuelve un valor para imprimirlo por la consola.

#### Públicos

- `void update(uint32_t)`

    Imprime en consola el output de `Lua`, logs y errores y maneja el input del usuario.

- `void init`

    Crea las entidades que conforman la consola, setea el método `print` de `Lua` e inicializa los valores necesarios para el correcto funcionamiento de la consola.

- `void fixedUpdate(uint32_t)`
- `void onLoad()`

    Métodos vacíos necesarios por la implementación de `System`.