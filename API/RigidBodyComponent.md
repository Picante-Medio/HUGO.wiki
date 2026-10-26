# RigidBodyComponent

## Descripción

Componente que crea un cuerpo físico para una entidad y lo añade a la simulación física. Es neceario que la entidad tenga un `ColliderComponent` para que funcione.

Utiliza los tipos `Vector3`, `CollisionObjectID` (`int`), `BodyType` (enum para especificar el tipo de cuerpo físico: **Estático**, **Dinámico** o **Kinemático**) y `UpdateFlags` (enum con valores que son potencias de 2 para setear flags como un `int`).

## Miembros

#### Público

- `int flags`

    Flags de actualización. Cuando su valor es distinto de 0 es que  hay cambios en `RigidBodyComponent` no actualizados en su equivalente de `Bullet`.

- `float mass`

    Masa simulada del cuerpo.

- `float linearDamping`

    Damping del movimiento lineal del cuerpo.

- `float angularDamping`

    Damping del movimiento angular del cuerpo.

- `Vector3 linearVelocity`

    Velocidad lineal del cuerpo.

- `angularVelocity`

    Velocidad angular del cuerpo.

- `Vector3 gravity`

    Gravedad que está siendo aplicada sobre el cuerpo.

- `Vector3 impulseApplied`

    Impulso que se le va a aplicar al cuerpo en el siguiente frame.

- `Vector3 torqueImpulseApplied`

    Impulso angular que se le va a aplicar al cuerpo en el siguiente frame.

- `Vector3 forceApplied`

    Fuerza que se le va a aplicar al cuerpo en el siguiente frame.

- `Vector3 torqueApplied`

    Fuerza angular que se le va a aplicar al cuerpo en el siguiente frame.

- `bool asleep`

    Booleano que indica si un cuerpo físico está dormido o no. Se puede encontrar una explicación sobre los cuerpos dormidos en [[Módulo-Físicas]].

- `bool dontRotateWithPhysicsOnDynamic`

    Booleano que indica si un cuerpo físico rota a través de físicas o no.

- `float linearSleepingThreshold`

    Cantidad de movimiento por frame a partir del que se considera que un desplazamiento menor o igual significa que un objeto no está en movimiento y debería ser dormido.

- `float angularSleepingThreshold`

    Cantidad de movimiento angular por frame a partir del que se considera que un desplazamiento menor o igual significa que un objeto no está en movimiento y debería ser dormido.

- `CollisionObjectID objectID`

    ID asociado al objeto físico correspondiente a este `RigidBodyComponent`.

- `BodyType type`

    Tipo de cuerpo físico.

## Métodos

#### Públicos

Los métodos de este componente son getters y setters de sus miembros. Los setters activan la flag correspondiente a la propiedad que se este modificando utilizando el enum `UpdateFlags`.