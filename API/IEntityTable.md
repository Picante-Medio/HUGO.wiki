# IEntityTable

## Descripción

Interfaz para un objeto encargado de almacenar los índices de los componentes pertenecientes a cada entidad dentro de las listas densas donde están almacenados.

Utiliza los tipos `EntityID`, `DenseListIndex` (ambos `unsigned long int`) y `ComponentID` (`unsigned int`).

Utiliza la constante `MAX_COMPONENTS` (de tipo `ComponentID` con valor 255).

## Métodos

- `~IEntity()`
    
    Destructora por defecto.

- `virtual EntityID createEntity() = 0`

    Debería registrar una entidad nueva y devolver su ID.

- `virtual void removeEntity(EntityID entity) = 0`

    Debería Invalidar la entidad con id `entity` dejarla libre para ser reaginado a otra entidad.

- `virtual void registerComponent(EntityId entity, ComponentID componentID, DenseListIndex index) = 0`

    Debería asociar el componente en el índice `index` de la lista densa correspondiente al tipo de componente con índice `componentID` a la entidad con id `entity`.

- `virtual void deregisterComponent(EntityID entity, ComponentID componentID) = 0`

    Debería buscar el componente del tipo con índice `componentID` asociado a la entidad con id `entity` y desasociarlo.

- `virtual void updateDenseListIndex(EntityId entity, ComponentId componentID, DenseListIndex index) = 0`

    Debería hacer lo mismo que `registerComponent` pero sin activar su flag `attached`.

- `virtual bool hasComponent(EntityID entity, ComponentID componentID) = 0`

    Debería devolver si la entidad con id `entity` tiene asociado el componente del tipo asociado al índice `componentID`.

- `virtual bool isInQuery(EntityID entity, std::bitset<MAX_COMPONENTS> queryMask) = 0`

    Debería devolver si la entidad con id `entity` tiene los componentes definidos en la máscara `queryMask` (Dónde cada componente tiene un índice de la máscara asociado).

- `virtual DenseListIndex getDenseListIndex(EntityId entity, ComponentID componentID) = 0`

    Debería devolver el índice que tiene el componente asociado a la entidad con id `entity` dentro de la lista densa con el índice `componentID`.

- `virtual std::vector<std::pair<ComponentID, DenseListIndex>> getAllDenseListIndexes(EntityID entity) = 0`

    Debería devolver un vector con los índices que tiene el componente de un tipo específico asociado a la entidad con id `entity`.

- `virtual std::vector<std::bitset<MAX_COMPONENTS>> getComponentMask() = 0`

    Debería devolver un vector con máscaras indicando los componentes que tienen asociados cada entidad.