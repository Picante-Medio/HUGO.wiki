# CameraSystem

## Descripción
Sistema base de HUGO que hace de intermediario entre las cámaras del motor y de Ogre. Se encarga de actualizar los parámetros entre los datos de CameraComponent y los nodos de Ogre.

## Miembros
#### Privados

- `Ogre::Root* ogreRoot`

    Referencia a Ogre::Root para tenerla a mano.
- `Ogre::SceneManager* sceneManager`

    Referencia al Ogre::SceneManager de la escena en la que se encuentra el sistema.
- `std::unordered_map<EntityID, CameraInfo> cameraMap`

     Mapa que asocia el EntityID de las entidades del motor que tienen CameraComponent con los nodos del mundo de Ogre.
- `EntityID m_mainCamera = HUGO::INVALID_ENTITY`

    EntityID de la cámara principal que está activa en ese momento. Si no hay cámaras activas, su valor es HUGO::INVALID_ENTITY.

## Métodos

#### Privados

- `void setMainCamera(const CameraComponent& camComp)`

    Hace que OgreModule cambie el viewport a la cámara asociada con la entidad de _camComp_.
- `void registerCameraEntity(CameraComponent& comp)`

    Se llama al añadir CameraComponent a una entidad. Crea el CameraInfo asociado con la entidad de _comp_, y lo indexa en _cameraMap_.
- `void unregisterCameraEntity(CameraComponent& comp)`

    Se llama al eliminar CameraComponent de una entidad. Llama a _destroyCamera()_.
- `void cameraChanged(CameraComponent& comp)`

    Se llama al actualizar un CameraComponent de una entidad. Si la cámara está seteada a main, llama a _setMainCamera()_.
- `void destroyCamera(EntityID entity, CameraInfo& camInfo)`

    Borra el CameraInfo asociado con la entidad de _comp_ de _cameraMap_.

#### Públicos

- `void init() override`

    Al crear CameraSystem, suscribe los eventos de construcción, actualización y destrucción de CameraComponent.
- `void onLoad() override`

    Se llama al entrar en la escena, que previamente ha sido creada. Recorre todas las cámaras y llama a _setMainCamera()_.
- `void update(uint32_t) override`

    Actualiza los parámetros de las cámaras de Ogre con la información de CameraComponent de las entidades.

# CameraInfo

```cpp
    // Ogre Camera Data
    struct CameraInfo {
        Ogre::Camera* ogreCamera = nullptr; // Pointer to the Ogre camera object
        Ogre::SceneNode* node = nullptr;    // Scene node that controls camera transform
    };
```