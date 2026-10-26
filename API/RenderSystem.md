# RenderSystem
## Descripción
Sistema de render de HUGO. Es el sistema que actúa de intermediario entre el mundo de Ogre y el mundo del motor. Se sirve de componentes como TransformComponent, RenderComponent y AnimationComponent para actualizar la información del mundo de Ogre.

## Miembros

#### Privados
- `Ogre::Root* ogreRoot`

    Referencia a Ogre::Root.
- `Ogre::SceneManager* sceneManager = nullptr`

    Referencia al Ogre::SceneManager asociado a la escena de RenderSystem.
- `std::unordered_map<EntityID, OgreObject> ogreObjects`

    Mapa que asocia el EntityID de las entidades del motor que tienen RenderComponent con los nodos del mundo de Ogre.
## Métodos

#### Privados
- `void updateAnimations(double dt)`

    Actualiza las animaciones de las entidades que tengan RenderComponent y AnimationComponent, usando la información de ogreObjects.
- `void registerRenderEntity(RenderComponent& comp)`

    Se llama al añadir el RenderComponent a una entidad. Añade a _ogreObjects_ el EntityID de la entidad, y crea los nodos de Ogre y los asocia en el mapa.
- `void unregisterRenderEntity(RenderComponent& comp)`

    Se llama al quitar RenderComponent a una entidad. Borra el equivalente en el mundo de Ogre y quita la entrada del mapa de _ogreObjects_.
- `void destroyOgreObject(OgreObject& obj)`

    Llamado por _unregisterRenderEntity_, borra los nodos de Ogre referenciados en _obj_.
- `void clearAnimationStates(OgreObject &obj)`

    Borra los animationStates de _object_.
- `void onUpdateRenderComponet(RenderComponent& rc)`

    Llamado cuando se ha cambiado algún parámetro de RenderComponent. Cambia el equivalente en el mundo de Ogre de los parámetros que hayan cambiado, como la mesh o las animaciones.
- `void onUpdateAnimationComponet(AnimationComponent& animComp)`

    Llamado cuando se ha cambiado algún parámetro de AnimationComponent. Cambia el equivalente en el mundo de Ogre de los parámetros que hayan cambiado.
- `void onRemoveAnimationComponet(AnimationComponent& animComp)`

    Llama a _clearAnimationStates_ al eliminar AnimationComponent.
#### Públicos
- `void init()`

    Al crear RenderSystem, suscribe los eventos de construcción, actualización y destrucción de RenderComponent y AnimationComponent.
- `void update(uint32_t dt)`

    Actualiza el transform de los nodos de Ogre con el TransformComponent de las entidades que tienen RenderComponent y TransformComponent.
- `Ogre::SceneManager* getSM()`

    Getter del Ogre::SceneManager de la escena.

# OgreObject

```cpp
    // OgreObject Data
    // Represents an Ogre renderable entity.
    struct OgreObject{
        Ogre::Entity* ogreEntity = nullptr;
        Ogre::SceneNode* ogreSceneNode = nullptr;   // Scene node for transform
        std::unordered_map<std::string, Ogre::AnimationState*> animationStates; //Stored animation states
        std::string meshName;
    };

```