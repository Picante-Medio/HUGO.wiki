# Arquitectura ECS
El manejo de entidades del motor se hará a través del patrón de diseño **ECS (Entity Component System).**  Hemos elegido ECS frente a EC para tener mayor control sobre el orden de ejecución del código y también por motivos didácticos: nunca hemos usado ECS en un proyecto de esta escala, es una oportunidad para aprender.

Las **entidades** toman la forma de un identificador, que no necesita almacenar ningún tipo de información. 
```cpp
using EntityID = long long unsigned int;
EntityID ent;
```

Los **componentes** solo son responsables de almacenar el estado del juego. Son porciones de la información de las entidades.
```cpp
struct Component {
    EntityID myEntity;
public:
    Component(EntityID myEntity) : myEntity {}
};
```

Los **sistemas** alteran la información provista por los componentes, añadiendo la capa de funcionalidad. Guardan un puntero compartido a la escena a la que pertenecen.
```cpp
// Los sistemas operan sobre entidades y componentes, a través de las escenas
class System {
protected:
    std::shared_ptr<Scene> scene;
public:
  System(std::shared_ptr<Scene> scene): scene(scene) {}
  virtual void update(uint32_t dt) = 0;
  virtual void fixedUpdate(uint32_t dt) = 0;

  virtual void init() = 0;
  virtual void onLoad() = 0;
};
```

Tanto componentes como sistemas pueden ser creados con macros proporcionadas por el motor, de la siguiente manera:
```cpp
HCOMPONENT(ComponentName)
END_HCOMPONENT

HSYSTEM(SystemName)
public:
  virtual void update(uint32_t dt) override;
  virtual void fixedUpdate(uint32_t dt) override;

  virtual void init() override;
  virtual void onLoad() override;
END_HSYSTEM
```

Las **escenas** son los contenedores de componentes y sistemas.
- Implementan la estructura sparse-set en dos clases, `EntityTable` y `ComponentDenseTable`, para almacenar los componentes de cada entidad *contiguos en memoria*
- Almacenan los sitemas en un vector y los actualizan
- Crean estructuras iterables para recorrer entidades que tienen ciertos componentes (Instancias de la clase `Query`)
    - La única forma de ver o alterar el contenido de los componentes es a través de estas queries
- Funcionan como accesor a la API del motor HUGO para los juegos, conteniendo una gran cantidad de métodos que realizan acciones del motor como cambiar de escena o cerrar la aplicación.
```cpp
class Scene {
protected:
  EntityTable entityTable;
  ComponentDenseTable componentTable;
  std::vector<std::shared_ptr<System>> systems;

    void update(float dt); //Llama a update de todos los sistemas en la lista
    void fixedUpdate(float dt); //Llama a fixedUpdate de todos los sistemas en la lista

    // Manejo de entidades
    EntityID createEntity();
    void removeEntity(EntityID entity);

    // Manejo de componentes
    template <typename T, typename... Ts>
    void addComponent(EntityID entity, Ts &&...args);

    template<tpename T>
    void removeComponent(EntityID entity);

    // Accesor a modo de iterador a los componentes
    template <typename... Ts> 
    Query<Ts...> query();

    // Métodos de la API del motor
    ...
};
```

