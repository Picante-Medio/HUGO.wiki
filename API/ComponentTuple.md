# ComponentTuple

## Descripción

Clase que funciona como accesor a una tupla de referencias a componentes específicos y de tipos distintos.

Utiliza el tipo `ComponentEvent`.

Utiliza los `typename` `Ts...` correspondiente a la lista de componentes que se especifique para la tupla, `T` correspondiente a un componente específico de la tupla y `Func` correspondiente al tipo de las funciones utilizadas para modificar el componente que interese.

## Miembros

#### Privados

- `std::tuple<Ts&...> pack`

    Tupla de referencias a los componentes de la query.

- `std::tuple<std::shared_ptr<ComponentEvent<Ts>>...> updateEvents`

    Tupla con todos los `ComponentEvent` de los componentes de la tupla para llamarlos en caso de que se modifique uno de dichos componentes.

## Métodos

#### Públicos

- `ComponentTuple(Ts&... components, std::tuple<std::shared_ptr<ComponentEvent<Ts>>...> updateEvents)`

    Constructora por defecto.

- `template <typename T> const T& getConst() const`

    Devuelve una referencia constante al componente de tipo `T` de la tupla.

- `template <typename T, typename Func> void modify(Func&& modifier)`

    Permite modificar el componente de tipo `T` de la tupla a través de la función `modifier` de tipo `Func` que debe ser `void(T&)`. También llama al método `dispatch` del `ComponenteEvent` registrado en `updateEvents` correspondiente al componente de tipo `T`.