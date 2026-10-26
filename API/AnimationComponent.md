# AnimationComponent

## Descripción
Componente encargado de gestionar las animaciones asociadas a una entidad. Almacena el conjunto de animaciones disponibles y permite configurar para cada una de ellas si está habilitada, si debe reproducirse en bucle y el peso utilizado durante la mezcla de animaciones.

## Miembros

#### Públicos

- `std::unordered_map<HUGO::String, AnimationInfo> anims`

    Mapa que asocia el nombre de cada animación con su información de reproducción.

## Métodos

#### Públicos

- `inline void addAnimation(const HUGO::String& animationName, bool loop = false, bool enable = false, float weight = 1.0)`

    Añade una nueva animación al componente.

- `inline void removeAnimation(const HUGO::String& animationName)`

    Elimina la animación identificada por `animationName`.

- `inline void setLoop(const HUGO::String& animationName, bool loop)`

    Modifica si la animación indicada debe reproducirse en bucle.

- `inline void setEnabled(const HUGO::String& animationName, bool enable)`

    Activa o desactiva la reproducción de la animación indicada.

- `inline void setWeight(const HUGO::String& animationName, float weight)`

    Modifica el peso utilizado para mezclar la animación indicada con el resto de animaciones activas.

# AnimationInfo

```cpp
struct AnimationInfo
{
    bool loop = false;
    bool enable = false;
    float weight = 1.0f;
};
```

## Descripción

Estructura auxiliar utilizada por `AnimationComponent` para almacenar la configuración de reproducción de una animación.

## Miembros

#### Públicos

- `bool loop = false`

    Indica si la animación debe reproducirse en bucle.

- `bool enable = false`

    Indica si la animación está habilitada.

- `float weight = 1.0f`

    Peso utilizado para la mezcla de animaciones.