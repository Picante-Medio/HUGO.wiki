# PhysicsGizmoSystem

## Descripción

## Miembros

#### Privados

- `std::unordered_map<EntityID, EntityID> m_gizmoEntities`

    Mapa que asocia los gizmos con las entidades que tienen el collider. Primer objeto es la entidad con ColliderComponent, el segundo objeto es la entidad del Gizmo.

## Métodos

#### Públicos

- `void createGizmo(ColliderComponent& coll)`

    Crea la mesh del gizmo, basándose en la shape del ColliderComponent. Al crearla, la asocia a _m_gizmoEntities_.
- `void destroyGizmo(ColliderComponent& coll)`

    Elimina el gizmo asociado al ColliderComponent. Borra la entrada en _m_gizmoEntities_.
- `void onUpdateGizmo(ColliderComponent& coll)`

    Comprueba si debe crear o destruir el gizmo asociado a ColliderComponent, dependiendo de la flag _useGizmo_, y de si existe la entrada en _m_gizmoEntities_.
- `void init()`

    Suscribe los eventos de creación, destrucción y actualización de ColliderComponent.

- `void update(uint32_t dt)`

    Actualiza posición y rotación de los gizmos a sus entidades, para que siempre estén donde debería estar el collider.