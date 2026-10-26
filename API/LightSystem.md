# LightSystem

## Descripción
Sistema que hace de intermediario entre las luces de Ogre y LightComponent de HUGO.

## Miembros

#### Privados

- `Ogre::Root* ogreRoot`

    Referencia de Ogre::Root para tenerla a mano.
- `Ogre::SceneManager* sceneManager`

    Referencia al Ogre::SceneManager asociado a la escena de LightSystem.
- `std::unordered_map<EntityID, LightInfo> lightMap`

    Mapa que asocia el EntityID de las entidades del motor que tienen LightComponent con los nodos del mundo de Ogre.

## Métodos

#### Privados

- `void unregisterLightEntity(LightComponent& comp)`
    Se llama al quitar LightComponent a una entidad. Borra el equivalente en el mundo de Ogre y quita la entrada del mapa de _lightMap_.
- `void registerLightEntity(LightComponent& comp)`

    Se llama al añadir LightComponent a una entidad. Añade a _lightMap_ el EntityID de la entidad, y crea los nodos de Ogre y los asocia en el mapa.
- `void destroyLight(LightInfo& info)`

    Llamado por _unregisterLightEntity_, borra los nodos de Ogre referenciados en _info_.
- `void onUpdateLightComponent(LightComponent& light)`

    Llamado cuando se ha cambiado algún parámetro de LightComponent. Cambia el equivalente en el mundo de Ogre de los parámetros que hayan cambiado.

- `void setAmbientLight(float r, float g, float b)`

    Cambia la luz ambiente de la escena.

#### Públicos

- `void init() override`

    Al crear LightSystem, suscribe los eventos de construcción, actualización y destrucción de LightComponent.
- `void onLoad() override`

    Registra métodos de LightSystem a LUA.
- `void update(uint32_t) override`

    Cambia la posición de los nodos de Ogre con el TransformComponent de HUGO.
