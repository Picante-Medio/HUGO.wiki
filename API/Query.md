# Query

## Descripción

Clase que funciona como estructura de datos consistente en una lista con todas las tuplas (clase `ComponentTuple`) de componentes específicos pertenecientes a una misma entidad por cada entidad que tenga todos los componentes especificados en la query.

> Por ejemplo hacer una query con los componentes FooComponent y BarComponent devolverá una lista de pares FooComponent y BarComponent. Cada uno de esos pares son componentes que pertenecen a una misma entidad.

Utiliza los tipos `ComponentEvent` y `ComponentTuple` (definido dentro del propio archivo **HugoQuery.h**).

Utiliza los `typename` `Ts...` correspondiente a la lista de componentes que se especifique para la tupla, `T` correspondiente a un componente específico de la tupla y `Func` correspondiente al tipo de las funciones utilizadas para modificar el componente que interese.

Utiliza el alias `TupleList` para `std::vector<ComponentTuple<Ts...>>`.

## Miembros

#### Privados

- `TupleList componentPacks`

    Lista con las tuplas de componentes de todas las entidades que tengan los componentes de los tipos `Ts...`.

- `std::tuple<std::shared_ptr<ComponentEvent<Ts>>...> updateEvents`

    Tupla con todos los `ComponentEvent` de los componentes de la query para que puedan llamarlos las tuplas si se modifican alguno de sus componentes.

## Métodos

#### Públicos

- `Query(std::shared_ptr<ComponentEvent<Ts>>... events)`

    Constructora por defecto.

- `void push_back(Ts&... components)`

    Añade a `componentPacks` una nueva `ComponentTuple` que recibe como parámetros `components` y `updateEvents`.

- `typename TupleList::iterator begin()`
- `typename TupleList::iterator end()`
- `typename TupleList::const_iterator cbegin()`
- `typename TupleList::const_iterator cend()`

    Iteradores para poder recorrer la query.

- `ComponentTuple<Ts...>& operator[](size_t index)`
- `const ComponentTuple<Ts...>& at(size_t index)`

    Métodos para poder acceder a tuplas específicas de la query.

- `size_t size() const`

    Devuelve el tamaño de la query.