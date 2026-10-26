# ComponentEventFunctionHandle

## Descripción

Wrapper de funciones asociadas a los eventos que añadir, eliminar o modificar un componente que se encarga de eliminar liberar dicha función cuando ya no es necesario tenerla registrada.

Tiene el `typename` `T` que corresponde al tipo de componente sobre el que actúa la función asociada al `ComponentEventFunctionHandle`.

Hereda de la clase `AbstractComponentEventFunctionHandle` definido dentro del propio archivo **ComponentEventFunctionHandle.h**.

Utiliza el alias `ComponentEventFunction` para `std::function<void(T&)>`.

Es amiga de la clase `ComponentEvent`.

## Métodos (AbstractComponentEventFunctionHandle)

#### Públicos

- `virtual void release() = 0`

    Debería liberar la función asociada al handle.

## Miembros

#### Privados

- `ComponentEventFunction<T> fn`

    Función asociada al handle.

## Métodos

#### Privados

- `ComponentEventFunctionHandle(ComponentEventFunction<T> newFn)`

    Constructor por defecto.

#### Públicos

- `void release()`

    Setea `fn` a `nullptr`.