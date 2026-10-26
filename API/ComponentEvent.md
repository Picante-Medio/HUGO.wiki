# ComponentEvent

## Descripción

Clase utilizada para registrar e invocar funciones cuando se disparen eventos con determinado tipo de componente (añadirlo, modificarlo o elminarlo).

Tiene el ``typename`` `T` correspondiente al tipo de componente sobre el que se procesan las funciones.

Hereda de la clase `IComponentEvent` definida dentro del propio **ComponentEvent.h**.

**ComponentEvent.h** tambien define `ComponentEventTemporalReference` como clase templatizada.

Utiliza los tipos `Component`, `ComponentEventFunctionHandle` y `ComponentEventFunction`.

## Métodos (IComponentEvent)

- `virtual ~IComponentEvent()`

    Destructora por defecto.

## Miembros

#### Privados

- `std::vector<std::shared_ptr<ComponentEventFunctionHandle<T>>> functionList`

    Lista de funciones a ejecutar cuando se dispara el evento.

## Métodos

#### Públicos

- `std::shared_ptr<ComponentEventFunctionHandle<T>> connect(ComponentEventFunction<T> fn)`

    Añade un `ComponentEventFunctionHandle` con la función `fn` a `functionList` para ser ejecutada cuando se dispare el evento.

- `void dispatch(T& component)`

    Llama a todas las funciones registradas en `functionList` sobre el componente `component`.

## Miembros (ComponentEventTemporalReference)

#### Privados

- `std::shared_ptr<ComponentEvent<T>> event`

    `ComponentEvent` al que apunta la referencia temporal.

## Métodos

#### Públicos

- `template<typename Caller, typename Method> std::shared_ptr<ComponentFunctionHandle<T>> connect(Caller* instance, Method method)`

    Conecta el método `method` de `instance` al evento `event`.

- `template<typename Func> std::shared_ptr<ComponentEventFunctionHandle<T>> connect(Func func)`

    Conecta la función `Func` al evento ``event``.