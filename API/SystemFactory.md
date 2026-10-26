# SystemFactory

## Descripción

Clase encargada de registrar y crear sistemas en ejecución.

Utiliza los tipos `ErrorOrType` (definifo en `HugoError`), `System` y `IScene`.

Utiliza el alias `SystemGeneratorFn` para `HUGO::ErrorOrType<std::shared_ptr<HUGO::System>>(*)(IScene&)`.

## Métodos

#### Privados

- `std::unordered_map<std::string, SystemGeneratorFn>& generators()`

    Devuelve una referencia a un ``unordered_map`` estático que usa como clave el nombre de un sistema y como valor la función asociada a la constructora de dicho sistema (que recibe la **escena** en la que se está generando ese sistema).

#### Públicos

- `static void add(const std::string& name, SystemGeneratorFn generator)`

    Añade `generator` con clave `name` al `unordered_map` estático que devuelve `generators()`.

- `static HUGO::ErrorOrType<std::shared_ptr<HUGO::System>> makeSystem(HUGO::IScene& scene, const std::string& name)`

    Si el sistema con clave `name` está registrado, crea un sistema nuevo de ese tipo utilizando la función asociada a dicha clave en el `unordered_map` estático que devuelve `generators()` pasándole `scene`. Si no existe la clave devuelve un error.