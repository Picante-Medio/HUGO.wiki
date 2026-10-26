# LuaBinder

## Descripción

Clase encargada de registrar, ejecutar y recibir valores de Lua. Esta clase es la que utiliza el motor para ejecutar cualquier cosa en Lua, o para llamar a funciones de C++ desde Lua.

Define y utiliza la estructura `LuaRuntimeError` (que hereda de `Error`) y que tiene un `string` con la descripción del error.

Utiliza los `typename` `ReturnType` para el tipo que devuelve una función ejecutada en Lua, `ArgTypes...` para los tipos de los argumentos que recibe una función que va a ser ejecutada en Lua, `ClassType` para el tipo de objeto en caso de que se quiera relacionar el nombre de una función en Lua a una llamada al método de un objeto y `T` para el tipo de valores que se envian o reciben desde Lua.

Utiliza el tipo `StringError`.

## Funciones auxiliares

- `template<typename T> T lua_get(lua_State* lua, int idx)`

    Devuelve el valor que esté guardado en la posición ``idx`` del stack de Lua como ``T`` si es posible (donde 1 es el elemento en la cima del stack, 2 el que está inmediatamente debajo, etc.). Si no lanza una cadena de texto.

- `template<typename T> static void lua_push_result(lua_State* lua, T value)`

    Inserta en la parte superior del stack de Lua el valor ``value` como tipo `T`.

## Miembros

#### Privados

- `lua_State* lua`

    Referencia al intérprete de Lua.

## Métodos

#### Privados

- `template<typename ReturnType, typename ...Argtypes, std::size_t... I> static int callLuaFunc(lua_State* lua, ReturnType(*func)(ArgTypes...), std::index_sequence<I...>)`

    Sirve para relacionar una función en C++ con un nombre de Lua. De esta forma se llama a la función `func` con los argumentos de tipo `ArgTypes` en los índices `I` en adelante. Devuelve 0 si la función devuelve `void` y 1 en otro caso.

- `template<typename ClassType, typename ReturnType, typename ...Argtypes, std::size_t... I> static int callLuaMethod(lua_State* lua, ClassType* obj, ReturnType(ClassType::*fn)(ArgTypes...), std::index_sequence<I...>)`

    Sirve para relacionar un método de los objetos de tipo `ClassType` en C++ con un nombre de Lua. De esta forma se llama al método `fn` con los argumentos de tipo `ArgTypes` en los índices `I` en adelante. Devuelve 0 si la función devuelve `void` y 1 en otro caso.

- `void setLuaPath(HUGO::String path)`

    Setea la ruta donde se encuentra la instancia del intérprete de lua a `path`.

#### Públicos

- `LuaBinder()`

    Constructora por defecto.

- `~LuaBinder()`

    Destructora por defecto.

- `static LuaBinder& getInstance()`

    Devuelve una referencia a la instancia estática de LuaBinder.

- `void setPrintFunction(lua_CFunction nPrint)`

    Cambia la función que se ejecuta al llamar a `print()` desde Lua para que se ejecute `nPrint` en su lugar.

- `template<typename ReturnType, typename ...ArgTypes> void registerFunc(ReturnType(*function)(ArgTypes...), HUGO::String luaName)`

    Registra en Lua la función `function` con el nombre `luaName` para que se pueda llamar a dicha función desde Lua utilizando dicho nombre.

- `template<typename ClassType, typename ReturnType, typename ...ArgTypes> void registerMethod(ClassType& obj, ReturnType(ClassType::*fn)(ArgTypes...), HUGO::String name)`

    Registra en Lua el método `fn` del objeto `obj` con el nombre `name` para que se pueda llamar a dicho método desde Lua utilizando dicho nombre.

- `template<typename T> HUGO::ErrorOrType<T, HUGO::StringError> getFromFile(HUGO::String path)`

    Llama al script de Lua que esté en la ruta `path` y devuelve su resultado como `T`. Si la ruta especificada no existe o el resultado no se puede transformar a tipo `T` lanza un error.

- `HUGO::ErrorOrVoid interpretString(HUGO::String command)`

    Interpreta `command` como una expresión de Lua, lo ejecuta e ignora el valor que devuelve si devolviera alguno. Si Lua no es capaz de interpretar `command` como una expresión devuelve un error.

- `template<typename T> HUGO::ErrorOrType<T> getFromString(HUGO::String command)`

    Interpreta `command` como una expresión de Lua, lo ejecuta y devuelve su resultado como valor de tipo ``T``. Si no es capaz de transformar el resultado al tipo `T` o interpretar `command` como una expresión de Lua devuelve un error.

- `template<typename T> void sendTable(std::vector<T> array, HUGO::String luaGlobalName = "arrayTable")`

    Guarda en el stack de Lua `array` como una tabla con el nombre `luaGlobalName`.

- `void requireFolder(HUGO::String folderPath)`

    Hace el equivalente de `require` en Lua para los archivos que se encuentren en la ruta `folderPath`.