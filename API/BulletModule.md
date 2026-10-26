# Módulo de físicas

## Descripción

El módulo de físicas está compuesto por 2 interfaces y 2 clases:

- `IPhysicsModule`
- `IPhysicsSimulation`
- `BulletModule`
- `BulletSimulation`

El módulo de físicas es el encargado de crear y gestionar el mundo de físicas, es decir, crear, modificar y eliminar los objetos con un cuerpo físico que se añadan a una escena y simular su comportamiento, normalmente a través de un motor de físicas.

## IPhysicsModule

## Descripción

Interfaz que define el módulo de físicas. Funciona como contenedor de mundos físicos (`IPhysicsSimulation`), ya que cada escena debe tener su mundo independiente para que los objetos físicos de una escena no interactúen con los de otra.

Utiliza los tipos `IPhysicsSimulation` y `InternalScene`.

## Miembros

#### Protegidos

- `std::unordered_map<std::string, std::shared_ptr<IPhysicsSimulation>> activeSimulations`

    Diccionario que se utiliza para registrar las escenas activas (es decir, que en el bucle físico del motor deben simularse) con el nombre de la escena a la que pertenecen.

- `std::unordered_map<std::string, std::shared_ptr<IPhysicsSimulation>> inactiveSimulations`

    Diccionario que se utiliza para registrar las escenas inactivas (es decir, que en el bucle físico del motor NO deben simularse) con el nombre de la escena a la que pertenecen.

## Métodos

#### Públicos

- `explicit IPhysicsModule()`

    Constructora por defecto.

- `virtual ~IPhysicsModule()`

    Destructora por defecto.

- `virtual void createSceneSimulation(std::string sceneName, InternalScene& scene) = 0`

    Debería crear una simulación física utilizando `scene` y registrarla en `activeSimulations` asociandole al string `sceneName`.

- `virtual void destroySceneSimulation(std::string sceneName) = 0`

    Debería buscar en `activeSimulations` y en `inactiveSImulations` las simulación registrada con el nombre `sceneName` y destruirla.

- `virtual void resumeSceneSimulation(std::string sceneName) = 0`

    Debería hacer la gestión necesaria para habilitar la simulación física con nombre asociado `sceneName` en `inactiveSimulations` y moverla a `activeSimulations`.

- `virtual void pauseSceneSimulation(std::string sceneName) = 0`

    Debería hacer la gestión necesaria para deshabilitar la simulación física con nombre asociado `sceneName` en `activeSimulations` y moverla a `inactiveSimulations`.

- `virtual void performSimulations(uint32_t dt) = 0`

    Debería sincronizar todos los elementos del motor con los mundos físicos en `activeSimulations` y simularlos con un step de `dt` milisegundos de duración.

- `virtual void DebugDraw() = 0`

    Debería dibujar los cuerpos físicos como forma de debug para todas las simulaciones en `activeSimulations`.

## IPhysicsSimulation

## Descripción

Interfaz para definir simulaciones físicas, es decir, mundos físicos diferenciados unos de otros con sus objetos físicos y la posibilidad de simularlos.

Utiliza el tipo `InternalScene`.

## Miembros

#### Protegidos

- `InternalScene& scene`

    Referencia a la escena del motor a la que está asociada la simulación física.

## Métodos

#### Públicos

- ``explicit IPhysicsSimulation(InternalScene& scene)``

    Constructora por defecto.

- `virtual ~IPhysicsSimulation()`

    Destructora por defecto.

- `virtual void destroySimulation() = 0`

    Debería destruir el mundo físico de la simulación.

- `virtual void performSimulation(double dt) = 0`

    Debería sincronizar la información de la simulación con la información de los elementos del motor y ejecutar un step físico de `dt` milisegundos de duración.
    
- `virtual void debugDraw() = 0`

    Debería dibujar los cuerpos físicos de la simulación como forma de debug.

- `InternalScene& getScene()`

    Devuelve una referencia a `scene`.

## BulletModule

## Descripción

Implementación por defecto de HUGO de la interfaz `IPhysicsModule` utilizando `Bullet` como motor físico.

Hereda de `IPhysicsModule`.

Su implementación consiste en todos los métodos y miembros de la interaz `IPhysicsModule` utilizando `Bullet`.

## BulletSimulation

## Descripción

Implementación por defecto de HUGO de la interfaz `IPhyscsSimulation` utilizando `Bullet` como motor físico.

Hereda de `IPhysicsSimulation`.

Utiliza los tipos `CollisionObjectID`, `ShapeObjectId` (ambos `int`), `EntityID` (`unsigned long int`), `PagedArray`, `ColliderComponent`, `RigidBodyComponent` y `WorldTransformComponent`.

Es amiga de la clase `HugoDispatcher`.

La implementación de los métodos heredados consiste en lo ya definido en la interfaz `IPhysicsSimulation` utilizando `Bullet`. A mayores también implementa lo siguiente.

## Estructuras definidas

- `struct CollisionObject`

    - `CollisionObjectID id`

        ID asociado a un cuerpo físico creado y registrado en la simulación.

    - `EntityID hugoId`

        ID de la entidad a la que pertenece dicho cuerpo físico dentro del motor.

    - `btCollisionObject* bulletRB`

        Referencia al cuerpo físico dentro de la simulación de `Bullet` asociado a la id `id`.
    
- `struct ShapeObject`

    - `CollisionShapeID id`

        ID asociado a una forma creada y registrada en la simulación para cuerpos físicos.

    - `btCollisionShape* bulletShape`

        Referencia a la forma dentro de la simulación de `Bullet` asociada a la id `id`.

## Miembros

#### Privados

- `btDefaultCollisionConfiguration* collisionConfig`

    Referencia a la configuración de colisiones de `Bullet` necesaria para crear el mundo físico.

- `btCollisionDispatcher* dispatcher`

    Referencia al despachador de colisiones de `Bullet` necesaria para crear el mundo físico.

- `btDbvtBroadphase* overlappingPairCache`

    Referencia a la cache de colisiones en la broadphase de `Bullet` necesaria para crear el mundo físico.

- `btSequentialImpulseConstraintSolver* solver`

    Referencia a el resolutor de impulsos secuenciales de `Bullet` necesaria para crear el mundo físico.

- `btDynamicsWorld* btWorld`

    Referencia al mundo físico de `Bullet`.

- `int numSubSteps`

    Número de steps que ha hecho la simulación en una iteración lógica del bucle del motor.

- `btIDebugDraw* debugDrawer`

    Referencia a un objeto que hereda de `btIDebugDrawer` para dibujar los objetos físicos de `Bullet` como forma de debug.

- `PagedArray<CollisionObject, 128> rigidBodies`

    Array paginado que registra los cuerpos físicos creados para la simulación utilizando `CollisionObject`.

- `std::vector<HUGO::CollisionObjectId> freeBulletRBObjectId`

    Vector de ids disponibles para ser usadas en el array paginado.

- `std::vector<std::size_t> rbIdToIndex`

    Vector que asocia el `id` de los `CollisionObject` a una posición en el array paginado.

    >Forma de uso: ``rbIdToIndex[id] = index en rigidBodies``

- `PagedArray<SHapeObject, 128> collisionShapes`
- `std::vector<HUGO::CollisionShapeID> freeBulletShapeId`
- `std::vector<std::size_t> shapeIdToIndex`

    Misma lógica que los 3 anteriores pero con formas.

## Métodos

#### Privados

- `HUGO::CollisionShapeID createShapeObject(ColliderComponent& col)`

    Crea una forma de bullet utilizando la información en `info` de `col` y la registra en `collisionShapes`. Devuelve el ID de la forma creada.

- `ShapeObject& getShapeObject(const HUGO::CollisionShapeID id)`

    Devuelve una referencia al `ShapeObject` asociado a la id `id`.

- `void removeShapeObject(HUGO::CollisionShapeID id)`

    Elimina el `ShapeObject` con id `id` de `collisionShapes` y deja su id libre (añadiéndola a `freeBulletShapeId`).

- `void destroyShapeObject(ShapeObject& shObj)`

    Destruye shObj.

- `btCollisionShape* getOrCreateShape(HUGO::CollisionShapeID& id, ColliderComponent& hgCol)`

    Comprueba si ya existe un `btCollisionShape` con id asociada `id` y devuelve una referencia a él si es así. Si no, lo crea y devuelve una referencia a él.

- `HUGO::CollisionObjectID createColliderObject(ColliderComponent& hgCol)`

    Crea un objeto de tipo collider en el mundo físico utilizando la información de `hgCol`, lo registra en `rigidbodies` y registra a qué entidad de HUGO está asociado. Devuelve el id de su `CollisionObject`.

- `HUGO::CollisionObjectID upgradeToRigidBodyObject(ColliderComponent& hgCol, RigidBodyComponent& hgRb)`

    Comprueba si existe un objeto de tipo collider asociado a `hgCol`. Si es así, transforma el objeto de tipo collider en un objeto de tipo rigidbody, si no lo crea desde cero. En ambos casos utiliza la información de `hgRb`, lo registra en `rigidbodies` y registra a qué entidad de HUGO está asociado. Devuelve el id de su `CollisionObject`.

- `CollisionObject& getCollisionObject(HUGO::CollisionObjectID id)`

    Devuelve una referencia al `CollisionObject` asociadoo a la id `id`.

- `void removeRigidBodyObject(HUGO::CollisionObjectID id)`

    Elimina y destruye el `CollisionObject` de tipo rigidbody con id `id` de `rigidbodies` y deja su id libre (añadiéndola a `freeBulletRBObjectId`).

- `void removeColliderObject(HUGO::CollisionObjectID id)`

    Elimina y destruye el `CollisionObject` de tipo collider con id `id` de `rigidbodies` y deja su id libre (añadiéndola a `freeBulletRBObjectId`).

- `void checkRigidBodyFlags(RigidBodyComponent& hgRB)`

    Comprueba qué flags de `hgRB` están activas y actualiza la información de su equivalente en bullet con la información registrada en `hgRB`.

- `void checkColliderFlags(ColliderComponent& hgCol)`

    Comprueba qué flags de `hgCol` están activas y actualiza la información de su equivalente en bullet con la información registrada en `hgCol`.

- `void updateColliderTransform(const ColliderComponent& collider, const WorldTransformComponent& wTransform)`

    Actualiza el transform del collider de `Bullet` asociado a `collider` con la información en `wTransform`.

- `void syncBodiesToBullet()`

    Comprueba todas las entidades con un `RigidBodyComponent` o `ColliderComponent` en la escena `scene`. Si hay entidades nuevas sin un cuerpo de `Bullet` asociado todavía, crea un cuerpo nuevo y lo asocia a dicha entidad. Tras eso, sincroniza la información del cuerpo físico de bullet a la de los componentes `RigidBodyComponent` (si tiene) y `ColliderComponent` de la entidad que está siendo procesada. Si la entidad tiene un `RigidBodyComponent` kinemático, también actualiza su transform.

- `void stepSimulation(double dt)`

    Realiza un step de `btWorld` utilizando `dt` como milisegundos.

- `void syncBodiesToGame()`

    Sincroniza la información de los `RigidBodyComponent` y `ColliderComponent` en la escena `scene` con la información de sus contrapartes de `Bullet` tras un step físico.

- `void onRemoveCollider(ColliderComponent& collider)`

    Método que se llama cuando `collider` es destruido (por ejemplo, porque se destruye una entidad con este componente) y destruye el `CollisionObject` asociado.

- `void onRemoveRigidBody(RigidBodyComponent& rb)`

    Método que se llama cuando `rb` es destruido (por ejemplo, porque se destruye una entidad con este componente) y destruye el `CollisionObject` asociado.

#### Públicos

- `BulletSimulation(InternalScene& scene)`

    Constructora. Inicializa `btWorld` y todas las clases necesarias para ello.

- `~BulletSimulation()`

    Destructora. Destruye la simulación física con todos los elementos de bullet.

- `void destroySimulation()`
- `void performSimulation(double dt)`
- `void debugDraw()`