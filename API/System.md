# System

## Descripción

Interfaz de la que heredan todos los sistemas que se usen en los juegos y en el motor.

Utiliza el tipo `IScene`.

## Miembros

#### Protegidos

- `IScene& scene`
    Escena a la que pertenece el sistema.

## Métodos

#### Públicos

- `explicit System(IScene& scene)`

    Constructora por defecto.

- `virtual ~System()`

    Destructora por defecto.

- `virtual void init() = 0`

    Se llama cuando el sistema es creado.

- `virtual void onLoad() = 0`

    Se llama cada vez que se carga la escena a la que pertenece el sistema.

- `virtual void onExit()`

    Se llama cada vez que se destruye la escena a la que pertenece el sistema.

- `virtual void fixedUpdate(uint32_t dt) = 0`

    Se llama en cada vuelta del bucle físico.

- `virtual void update(uint32_t dt) = 0`

    Se llama en cada vuelta del bucle lógico.