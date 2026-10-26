# ParticleSystem

## Descripción
Sistema de partículas de HUGO. Es el sistema que actúa de intermediario entre el motor de partículas de Ogre y el mundo del motor. Se sirve de componentes como `WorldTransformComponent` y `ParticleEmitterComponent` para crear, actualizar, transformar y destruir los sistemas de partículas en la escena de Ogre.

## Miembros
#### Privados
- `std::unordered_map<EntityID, ParticleInstance> activeParticleSystems`
Mapa que asocia el EntityID de las entidades del motor que tienen `ParticleEmitterComponent` con sus respectivas instancias de Ogre (ParticleInstance), las cuales contienen el sistema de partículas y su nodo de escena asociado.

- `Ogre::SceneManager* sm = nullptr`
Puntero del SceneManager asociado a la escena activa para gestionar los ciclos de vida de los efectos.

## Métodos

### Privados

- `void createParticleSystem(...)`

    ```cpp
    void createParticleSystem(
        EntityID id,                     // ID de la entidad del motor
        const std::string& particleName, // Nombre del script de Ogre (.particle) a instanciar
        ParticleEmitterComponent& pe,    // Referencia al componente para volcar los datos iniciales de Ogre
        const HUGO::Vector3& iniPos      // Posición inicial en el mundo donde se colocará el nodo
    );
    ```
    Crea una nueva instancia de un sistema de partículas de Ogre basado en un archivo `.particle` (`particleName`). Inicializa las propiedades del componente con los valores de la instancia de Ogre creada, adjunta el sistema a un nuevo nodo de escena en la posición inicial y registra la estructura en el mapa de sistemas activos.

- `void destroyParticleSystem(...)`

    ```cpp
    void destroyParticleSystem(
        EntityID id // ID de la entidad cuyo sistema de partículas se va a destruir
    );
    ```

    Busca el sistema de partículas por su `EntityID`. Si existe, desvincula los objetos del nodo de escena, destruye de forma segura tanto el sistema de partículas como el nodo a través del `SceneManager`, y elimina la entrada del mapa de sistemas activos.

- `void processChanges(...)`

    ```cpp
    void processChanges(
        const ParticleEmitterComponent& pe, // Componente con los nuevos parámetros del emisor
        const WorldTransformComponent& tr   // Componente de transformación de la entidad
    );
    ```

    Actualiza todas las propiedades del sistema de partículas y de su emisor principal en Ogre utilizando los datos modificados del componente.

- `void processPosition(...)`

    ```cpp
    void processPosition(
        const WorldTransformComponent& tr // Componente que contiene la posición global actualizada
    );
    ```

    Sincroniza la posición del nodo de escena de Ogre con la posición global (`worldPosition`) almacenada en el `WorldTransformComponent` de la entidad correspondiente.

- `void onAddParticleEmitterComponent(...)`

    ```cpp
    void onAddParticleEmitterComponent(
        ParticleEmitterComponent& pe // Referencia al componente recién agregado
    );
    ```

    Manejador del evento de creación de un `ParticleEmitterComponent`. Si la entidad posee un `WorldTransformComponent`, invoca a `createParticleSystem` para instanciar el efecto en el mundo.

- `void onUpdateParticleEmitterComponent(...)`

    ```cpp
    void onUpdateParticleEmitterComponent(
        ParticleEmitterComponent& pe // Referencia al componente que se ha modificado
    );
    ```

    Manejador del evento de modificación de un `ParticleEmitterComponent`. Si la entidad posee un `WorldTransformComponent`, invoca a `processChanges` para reflejar las alteraciones en los parámetros del emisor de Ogre.

### Públicos

- `~ParticleSystem() override`

    ```cpp
    ~ParticleSystem() override;
    ```

    Destructor del sistema. Limpia el mapa de sistemas de partículas activos.

- `void init() override`

    ```cpp
    void init() override;
    ```

    Al inicializar el sistema, obtiene el `SceneManager` actual de `OgreModule` y suscribe los métodos manejadores a los eventos de adición y actualización de componentes `ParticleEmitterComponent` en la escena.

- `void update(...)`

    ```cpp
    void update(
        uint32_t dt // Delta-time
    ) override;
    ```

    Actualiza en cada frame la posición de todos los sistemas de partículas activos consultando las entidades que posean simultáneamente `WorldTransformComponent` y `ParticleEmitterComponent`.