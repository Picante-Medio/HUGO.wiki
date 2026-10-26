# IComponentDenseTable

## Descripción

Una interfaz para lista de listas densas. Utilizadas para guardar los componentes de la escena en ejecución. Cada una de las listas densas registra un tipo específico de componente, por lo que habrá tantas listas como tipos de componente.

Utiliza los tipos `ComponentManipulationEvents` (definido en el propio **IComponentDenseTable.h**), `ComponentID` (`unsigned int`), `DenseListIndex`, `EntityID` (ambos `unsigned long int`), `IDenseList` y `IComponentEvent`.

Utiliza la constante `MAX_COMPONENTS` (de tipo `ComponentID` con valor 255).

## Miembros (ComponentManipulationEvents)

#### Públicos

- `std::shared_ptr<IComponentEvent> onAdd`
- `std::shared_ptr<IComponentEvent> onUpdate`
- `std::shared_ptr<IComponentEvent> onRemove`

    Eventos a procesar cuando se añade, se actualiza o se elimina un tipo de componente, respectivamente.

## Miembros

#### Protegidos

- `std::array<std::unique_ptr<IDenseList>, MAX_COMPONENTS> componentLists`

    Array de listas densas donde se guardan componentes de hasta un máximo de `MAX_COMPONENTS` tipos de componente distintos.

- `std::array<std::unique_ptr<ComponentManipulationEvents>, MAX_COMPONENTS> eventsList`

    Array con los `ComponentManipulationEvents` que hay que procesar para cada tipo de componente (para el tipo de componente `componentLists[index]` se procesan los eventos registrados en `eventsList[index]`).

## Métodos

#### Protegidos

- `template<typename T> void ensureListExists()`

    Método auxiliar que comprueba si existe una lista densa para un tipo de componente específico `T` y la crea si no es así.

- `template<typename T> std::shared_ptr<DenseList<T>> getComponentList()`

    Método auxiliar que castea de forma segura la `IDenseList` de un tipo de componente específico `T` a `DenseList`.

#### Públicos

- `~IComponentDenseTable()`

    Destructora por defecto.

- `virtual std::pair<bool, EntityID> removeComponent(ComponentID componentID, DenseListIndex index) = 0`

    Debería procesar la eliminación del componente `index` en la lista densa `componentID`. En última instancia debería llamar a `remove()` de `DenseList`.

- `virtual DenseListIndex getCount(ComponentID componentID) = 0`

    Debería devolver el número de componentes válidos en la lista densa `componentID`. En última instancia debería llamar a `getCount()` de `DenseList`.

- `template<typename T> T& getComponent(DenseListIndex index)`

    Devuelve el componente en el índice `index` de la lista densa correspondiente al tipo de componente `T`.

- `template<typename T> DenseListIndex addComponent(const T& component, EntityID entity)`

    Añade el componente `component` asociado a la entidad `entity` a la lista densa del tipo de componente `T`.

- `template<typename T> std::pair<bool, EntityID> removeComponent(DenseListIndex index)`

    Elimina el componente en el índice `index` de la lista densa correspondiente el tipo de componente `T`.

- `template<typename T> std::shared_ptr<ComponentEvent<T>> getAddEvent()`
- `template<typename T> std::shared_ptr<ComponentEvent<T>> getUpdateEvent()`
- `template<typename T> std::shared_ptr<ComponentEvent<T>> getRemoveEvent()`

    Los tres métodos devuelven una referencia temporal a los eventos invocados al añadir, modificar y eliminar, respectivamente, el tipo de componente `T`.

- `void dispatchAddEvent(ComponentID componentID, DenseListIndex index)`
- `void dispatchUpdateEvent(ComponentID componentID, DenseListIndex index)`
- `void dispatchRemoveEvent(ComponentID componentID, DenseListIndex index)`

    Los tres métodos se encargan de procesar los eventos de añadir, actualizar o eliminar, respectivamente, un componente de tipo correspondiente al tipo de componente asociado al índice `componentID` en `componentLists` sobre el componente en el índice `index` dentro de dicha lista.

- `template<typename T> DenseListIndex getCount()`

    Devuelve el número de componentes activos y válidos en la escena de tipo `T`.

- `virtual std::vector<EntityID> affectedEntities(ComponentID componentID) = 0`

    Debería devolver una lista con las entidades válidas en la lista densa en el índice `componentID` de `componentLists`.