# ColliderComponent

## Descripción

Componente que crea un objeto colisionable y lo añade a la simulación física. Solamente simula las colisiones.

Utiliza los tipos `Vector3`, `Quaternion`, `CollisionShapeID` (`int`), `CollisionObjectID` (`int`), `EntityID` (`unsigned long int`), `UpdateFlags` (enum con valores que son potencias de 2 para setear flags como un `int`) y `ColliderInfo` (alias para un `std::variant` que guarda información sobre la forma del collider).

## Miembros

#### Públicos

- `int flags`

    Flags de actualización. Cuando su valor es distinto de 0 es que  hay cambios en `RigidBodyComponent` no actualizados en su equivalente de `Bullet`.

- `float restitution`

    Restitución del collider.
    
- `float friction`

    Fricción del collider en la simulación.

- `Vector3 positionOffset`

    Offset de la posición del collider con respecto a la posición del transform de la entidad a la que pertenece.

- `Quaternion rotationOffset`

    Offset de la rotación del collider con respecto a la posición del transform de la entidad a la que pertenece.
    
- `bool active`

    Booleano que indica si el collider está activo o no. Se puede leer información acerca de colliders activos e inactivos en [[Módulo-Físicas]].

- `bool useGizmo`

    Booleano que indica si se dibujará el cuerpo físico como forma de debug utilizando `OgreBulletDebugger`.

- `bool isTrigger`

    Booleano que indica si el collider es un Trigger. Si está activo detectará colisiones pero otros elementos de la simulación lo atravesarán.

- `std::vector<EntityID> collisionInfo`

    Vector que se actualiza cada iteración del bucle de juego que registra los ids de las entidades con las que colisiona el `ColliderComponent`.

- `std::vector<EntityID> collisionBuffer`

    Vector auxiliar para evitar problemas de sincronización al actualizar el vector anterior.

- `ColliderInfo info`

    Información acerca de la forma del collider.

- `CollisionShapeID shapeID`

    ID asociado a la forma de `Bullet` correspondiente a este `ColliderComponent`.

- `CollisionObjectID objectID`
    ID asociado al objeto colisionable correspondiente a este `ColliderComponent`.

## Métodos

#### Públicos

Los métodos de este componente son getters y setters de sus miembros. Los setters activan la flag correspondiente a la propiedad que se este modificando utilizando el enum `UpdateFlags`.