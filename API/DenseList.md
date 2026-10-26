# DenseList

## Descripción

Estructura de datos que almacena datos seguidos en memoria.

Hereda de la clase `IDenseList` definida dentro del propio **DenseList.h**.

Utiliza los tipos `DenseListIndex` y `EntityID` (ambos `unsigned long int`) y `IComponentEvent`.

## Métodos (IDenseList)

#### Públicos

- `virtual DenseListIndex getCount() = 0`

    Debería devolver el número de elementos en la lista.

- `virtual std::pair<bool, EntityID> remove(DenseListIndex index) = 0`

    Debería devolver si ha sido posible eliminar el elemento en `index` y el elemento que lo ha sustituido si ha sido así.

- `virtual std::vector<EntityID> getAffectedEntities() = 0`

    Debería devolver una lista de elementos con aquellos que sean relevantes para la lista en cuestión.

- `virtual void dispatchEvent(std::shared_ptr<IComponentEvent> event, DenseListIndex index) = 0`

    Debería procesar el evento `event` disparado al interactuar con un componente específico sobre el componente en `index`.
---

## Miembros

#### Privados

- `std::vector<T> components`

    Vector que guarda los componentes que queramos añadir a la lista.

- ``std::vector<EntityID> entityIdList``

    Vector que guarda las entidades propietarias de los componentes en el vector `components` (`entityIdList[index]` es el propietario de `components[index]`)

- `DenseListIndex activeComponentCount`
    
    Contador del número de componentes válidos que hay guardados en la lista.

## Métodos

#### Públicos

- `DenseList()`

    Constructora de una lista densa sin argumentos. Inicializa el vector `components` vacío y el contador `activeComponentCount` a 0.

- ``DenseListIndex addComponent(const T &component, EntityID entity)``
    
     Añade el componente `component` al vector de `components` y la entidad `entity` al vector `entityIdList` ambos con el mismo índice. Aumenta el contador `activeComponentCount` y devuelve el índice que corresponda al componente recién añadido.

- `DenseListIndex getCount()`
    
     Devuelve `activeComponentCount`.

- `std::pair<bool, EntityID> remove(DenseListIndex index)`

    Invalida el componente en el índice `index` del vector `components` moviéndolo al final del vector y restándole 1 a `activeComponentCount`.

- `T &getComponent(DenseListIndex index)`

    Devuelve `components[index]` si es posible.

- `std::vector<EntityID> getAffectedEntities()`

    Devuelve un vector con los primeros `activeComponentCount` componentes del vector `components`.

- `void dispatchEvent(std::shared_ptr<IComponentEvent> event, DenseListIndex index)`

    Se llama al método `dispatch` (Declarado en la clase `ComponentEvent`) de `event` pasando como parámetro el componente en `components[index]` si es posible.