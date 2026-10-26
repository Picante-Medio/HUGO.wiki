# FieldData

## Descripción

Estructura templatizada de datos que sirve para registrar un parámetro de un componente y asignarle un valor de forma agnóstica al componente y el tipo del parámetro.

Tiene los `typename` ``Cmp`` (correspondiente al tipo del componente al que pertenece el parámetro) y `T` correspondiente al tipo del parámetro.

Hereda de la clase `IFieldData` definida dentro del propio **FieldData.h**.

Utiliza los tipos `ErrorOrVoid`, `StringError` (ambos definidos en `HugoError`) y `HVariant` definido en `HugoParsingVariant`.

## Métodos (IFieldVariant\<Cmp>)

- `virtual HUGO::ErrorOrVoid Set(Cmp& obj, const HVariant& value) const = 0`

    Debería setear el parámetro asociado al FieldData del componente `obj` al valor `value`.

- `virtual ~IFieldData()`

    Destructora por defecto.

## Miembros

#### Públicos

- `T Cmp::*member_ptr`

    Parámetro de tipo `T` correspondiente a un miembro específico del componente `Cmp`.

## Métodos

- `FieldData(T Cmp::*ptr)`

    Constructora por defecto. `Cmp::*ptr` corresponde al miembro `Cmp::*member_ptr`.

- `HUGO::ErrorOrVoid Set(Cmp& component, const HVariant& value) const override`

    Si el valor `value` es del mismo tipo que el del parámetro asociado a `Cmp::*member_ptr`, se setea el parámetro correspondiente del componente `component` con dicho valor. De lo contrario devuelve un error.