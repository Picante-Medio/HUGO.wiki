# ComponentFactory

## Descripción

Clase encargada de registrar, crear y destruir componentes en ejecución.

Utiliza los tipos `ErrorOrVoid` (definido en `HugoError`), `HVariant` (definido en `HugoParsingVariant`) `IScene` y `EntityID` (`unsigned long int`).

Utiliza el alias `ComponentConstructorFn` para `HUGO::ErrorOrVoid(*)(std::shared_ptr<IScene>, EntityID, const std::unordered_map<std::string, HVariant>&)` y `ComponentDestructorFn` para `HUGO::ErrorOrVoid(*)(std::shared_ptr<IScene>, EntityID)`.

## Métodos

#### Privados

- `static std::unordered_map<std::string, ComponentConstructorFn>& constructors()`

    Devuelve una referencia a un ``unordered_map`` estático que usa como clave el nombre de un componente y como valor la función asociada a la constructora de dicho componente (que recibe la **escena** en la que se está generando ese componente, la **entidad** a la que pertenece y los **parámetros específicos** que recibe).

- `static std::unordered_map<std::string, ComponentDestructorFn>& destructors()`

    Devuelve una referencia a un `unordered_map` estático que usa como clave el nombre de un componente y como valor la función asociada a la destructora de dicho componente.

#### Públicos

- `static void addConstructor(const std::string& name, ComponentConstructorFn generator)`

    Añade `generator` con clave `name` al `unordered_map` estático que devuelve `constructors()`.

- `static void addDestructor(const std::string& name, ComponentDestructorFn destructor)`

    Añade `destructor` con clave `name` al `unordered_map` estático que devuelve `destructors()`.

- `static HUGO::ErrorOrVoid makeComponent(std::shared_ptr<IScene> scene, Entity ent, const std::string& name, const std::unordered_map<std::string, HVariant>& args)`

    Si el componente con clave `name` está registrado, crea un componente nuevo de ese tipo utilizando la función asociada s dicha clave en el `unordered_map` estático que devuelve `constructors()` pasándole los argumentos `scene`, `ent` y `args`. Si no existe la clave devuelve un error.

- `static HUGO::ErrorOrVoid removeComponent(std::shared_ptr<IScene> scene, EntityID ent, const std::string& name)`

    Si el componente con clave `name` está registrado, destruye el componente asociado a la entidad `ent` y escena `scene` utilizando la función asociada a dicha clave en el `unordered_map` estático que devuelve `destructors()`. Si no existe la clave devuelve un error.