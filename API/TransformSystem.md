## Descripción
Sistema encargado de sincronizar los transforms locales con los de mundo, y actualizar la posición de entidades hijas cuando el transform de una entidad padre ha sido modificado.




## Miembros
- `std::unordered_set<EntityID> dirtyEntities`  
Contiene los IDs de las entidades cuyo transform, o el de su padre, ha sido modificado en el último frame.

- `std::unordered_map<EntityID, size_t> entityToIndex`  
Relación entre el ID de una entidad y el índice de su [nodo](#node) equivalente.

- `std::vector<Node> nodes`   
Cada [nodo](#node) almacena las relaciones de parentesco de una entidad. Aquí es donde realmente se crea la jerarquía entre entidades.

- `bool eventsDisconnected`  
Activa o desactiva el disparo de eventos al modificar un componente transform.  

## Métodos
**Privados**
- `size_t getIndex(EntityID e) const`  
Obtiene el índice del nodo asociado a la entidad `e` en el vector `nodes`.

- `bool hasDirtyAncestor(size_t potentialDirtyRoot)`  
Devuelve `true` si el transform de la entidad o el de algún antecesor han sido modificados desde la última sincronización.

- `void markDirty(size_t dirtyIndex)`  
Marca el nodo correspondiente como dirty.

- `void swapAndDelete(size_t deleted)`  
Intercambia las posiciones en `nodes` del último nodo con el nodo a borrar. Este último el eliminado.

- `void removeFromParent(size_t node)`  
Elimina el parentesco de un nodo.

- `void detachNode(size_t detachedNode)`  
Libera a una entidad de su padre, y por tanto también de posibles hermanos.

- `void attachNode(size_t parentIndex, size_t childIndex)`  
Establece una relación de parentesco entre dos entidades. Si la entidad hija ya estaba emparentada, la relación previa es eliminada.

- `bool isLoop(size_t parentIndex, size_t childIndex)`  
Devuelve `true` si el nodo en `childIndex` es ancestro del nodo en `parentIndex`. Este método se emplea para evitar crear parentescos circulares.

- `void worldToLocal(const WorldTransformComponent& worldTrCmp)`  
Sincroniza el tranform local con la información del transform de mundo. Si la entidad no es hija de otra entidad, el `transform` y `worldTransform` serán equivalentes.

- `void localToWorld(const TransformComponent& localToWorld)`  
Sincroniza el transform de mundo con la información del transform local. Si la entidad no es hija de otra entidad, el `transform` y `worldTransform` serán equivalentes.

- `void initNode(TransformComponent& trCmp)`  
Inicializa el nodo asociado a una entidad.

- `void destroyNode(const TransformComponent& trCmp)`  
Destruye el nodo asociado a una entidad.

#### Eventos de `Transform`
- `void addTransform(TransformComponent& trCmp)`  
Añade un `worldTransform` a la entidad si no posee uno.

- `void updateTransform(TransformComponent& trCmp)`  
Se llama al recibir un evento de modificación del `transform`. Sincroniza el transform de mundo en base al local, si `eventsDisconnected` no es `true`.

- `void removeTransform(TransformComponent& trCmp)`  
Elimina el `worldTransform` de una entidad, si lo tiene.

#### Eventos de `WorldTransform`
- `void addWorldTransform(WorldTransformComponent& worldTrCmp)`  
Añade un `transform` a la entidad si no posee uno.

- `void updateWorldTransform(WorldTransformComponent& worldTrCmp)`  
Se llama al recibir un evento de modificación del `worldTransform`. Sincroniza el transform local en base al de mundo, si `eventsDisconnected` no es `true`.

- `void removeWorldTransform(WorldTransformComponent& trCmp)`  
Elimina el `transform` de una entidad, si lo tiene.

<br>

 - `void addChild(ParentComponent& childCmp)`  
Añade una relación de parentesco entre dos entidades.

- `void updateChild(ParentComponent& childCmp)`  
Actualiza la relación de parentesco de una entidad.  

- `void removeChild(ParentComponent& childCmp)`  
Elimina una relación de parentesco entre dos entidades.

<br>

- `void calculateWorldTransform(size_t rootIndex)`  
Actualiza el `worldTransform` de una entidad cualquiera.  

**Públicos**
- `void init() override`  
Suscribe los métodos correpondientes a los eventos de añadir, modificar o eliminar los componentes `transform`, `worldTransform` y `parentComponent`.

- `void update(uint32_t dt) override`  
Sincroniza las entidades cuyos transforms, o el de sus ancestros, fueron modificados desde la última sincronización.


# Node
## Descripción
Estructura responsable de almacenar las relaciones de parentesco de una entidad.

```
struct Node {

    EntityID entity;

    bool dirty = false;

    size_t parent = INVALID_NODE;
    size_t firstChild = INVALID_NODE;
    size_t previousSibling = INVALID_NODE;
    size_t nextSibling = INVALID_NODE;
}
```

## Miembros
- `EntityID entity`  
Entidad sobre la cual se guarda la información de jerarquía.

- `bool dirty`  
Indica si el transform, o el de su padre, han sido modificados desde la última sincronización.

- `size_t parent`, `size_t firstChild`, `size_t previousSibling`, `nextSibling`  
IDs de las entidades padre, primer hijo, y hermanos anterior y posterior, respectivamente. En caso de no existir tomarán el valor `INVALID_NODE`.
