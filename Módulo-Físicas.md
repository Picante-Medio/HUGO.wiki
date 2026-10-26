# Simulación de físicas de Bullet
El módulo de físicas de HUGO utiliza `Bullet` como motor físico. `Bullet` posee funcionalidades que es necesario explicar para poseer un buen entendimiento del funcionamiento de las físicas en el motor como complemento a la **API**. 

## ColliderComponent y Objetos colisionables

El ``ColliderComponent`` es el componente de las físicas de **HUGO** que se usa para definir la forma de un objeto físico. Este componente está asociado a un objeto colisionable de `Bullet` y por lo tanto tiene parte de sus propiedades. Al ser inicializado debe definirse su forma accediendo a su parámetro ``info`` o de lo contrario no se cargará ninguna forma. Un objeto físico en `Bullet` no puede cambiar de forma, por lo que **la forma de un collider se tiene que definir obligatoriamente al añadir el componente** o no funcionará. Si se cambia el parámetro de info después de la inicialización del componente **no ocurrirá nada**. Esto ocurre porque `Bullet` no cuenta con formas sencillas de modificar la forma de un collider una vez creado.

`Bullet` debe saber al crear un objeto de colisiones si es trigger o no, por ellos la especificación debe hacerse **en la inicialización del componente**. Si no se hace durante la inicialización del componente **no ocurrirá nada**. Esto ocurre porque `Bullet` trata de forma distinta a triggers y a objetos de colisión genérico, son clases distintas, y por lo tanto deben ser inicializados de formas distintas.

## RigidbodyComponent

Para añadir un **RigidBody** a una entidad es necesario que tenga antes un ``ColliderComponent`` que defina su forma. **Si a una entidad se le añade un RigidBody sin tener un Collider, no ocurrirá nada**. En la inicialización del componente se debe definir el tipo de cuerpo que se está creando (**dinámico**, **estático** o **kinemático**, por defecto **dinámico**) utilizando el método ``setBodyType``. El cuerpo se crea del tipo especificado. **Si se cambia el tipo de cuerpo después de haberlo inicializado, no ocurrirá nada**. Esto ocurre porque `Bullet` necesita una forma que darle al cuerpo rígido que proporciona la clase collider, toda la información del componente `ColliderComponent` la usa `Bullet` para crear cuerpos rígidos. `Bullet` no facilita formas de cambiar el tipo de cuerpo de forma segura.

## Sleep y Active

Los colliders en `Bullet` tienen dos posibles estados: **Active** e **Inactive**.  
Los cuerpos definen un estado a mayores: **Asleep**.

- **Active** es el estado por defecto. Si un **Collider** está activo, se actualizará en cada frame y se procesarán las colisiones que tenga. 

- **Asleep** es un estado pensado para ahorrar recursos. Si un cuerpo no se mueve más de un umbral en un tiempo determinado, **bullet** considerará que ese cuerpo está quieto y no lo actualizará. De esta forma no se procesan datos sobre una entidad que no cambia. **El estado del RigidBody pasa a ser Activo en cuanto actualiza alguna de alguna forma alguna de sus propiedades**. Las propiedades de un RigidBody pueden cambiar porque:

    - El usuario cambia la propiedadcon su setter
    - El RigidBody colisiona contra otro
    - El usuario aplica una fuerza/impulso sobre el rigidbody

    Es posible dormir un **RigidBody** manualmente y setear a mano el umbral lineal y angular a partir del cual un objeto se duerme con los setters ``setAsleep``, ``setLinearSleepingThreshold`` y ``setAngularSleepingThreshold`` respectivamente.

- **Inactive** dejará al **Collider** en un estado en el que no se actualiza en ningún frame. Sigue siendo posible cambiar los valores del **Collider** y que estén cambiados al reactivarlo, pero mientras esté en este estado **el RigidBody asociado a dicho collider no se va a ver afectado por ningún tipo de fuerza/impulso y el Collider no va a detectar colisiones de ningún tipo**. Se puede activar/desactivar el Collider con el método ``SetActive``.

>**Nota**: un **RigidBody** inactivo no se puede poner en estado dormido usando ``setAsleep``, es necesario activarlo primero para poder dormirlo. Esto debido a que el estado **Asleep** es innecesario si un objeto está inactivo.

## Pipeline de físicas a nivel de usuario
Para crear una entidad con un componente físico que funcione correctamente con `Bullet` el usuario debe añadirle un componente ``ColliderComponent`` e inicializarlo con una forma **al menos**. Opcionalmente se pueden inicializar más valores con sus setters y getters. Por ejemplo:

```cpp
#include "HugoPhysics.h"
#include "ColliderComponent.h"

EntityId e1 = scene->createEntity();

// Añadimos transform

scene->AddComponent<ColliderComponent>(e1, [](ColliderComponent &col){
    col.info = HUGO::BoxColliderInfo(HUGO::Vector3(0.5f, 0.5f, 0.5f));
    // Esto le da una forma de caja, si queremos otra forma usaremos otro
    // ColliderInfo
});
```

Si queremos que una entidad tenga un **RigidBody** debemos añadir **a una entidad que ya tenga un Collider añadido como ya se ha explicado** un componente ``RigidBodyComponent`` de la forma que sigue:

```cpp
#include "HugoPhysics.h"
#include "ColliderComponent.h"
#include "RigidBodyCOmponent.h"

EntityId e1 = scene->createEntity();

// Añadimos transform y collider

scene->AddComponent<RigidBodyComponent>(e1, [](RigidBodyComponent& rb){
    rb->setBodyType(HUGO::BodyType::STATIC);
    // Por defecto el BodyType de un RigidBody es HUGO::BodyType::DYNAMIC
    // Si queremos que el tipo de cuerpo sea otro es necesario
    // especificarlo de esta forma
});
```

No es necesario añadir el ``RigidBodyComponent`` inmediatamente después del ``ColliderComponent``. Mientras se añada primero el **Collider** y después el **RigidBody**, se puede añadir en cualquier momento y se actualizará de forma correspondiente.

>**Nota**: Se pueden crear desde **Hugodot** objetos con físicas siempre que se defina el parámetro info de ``ColliderComponent`` como ya hemos definido y se añada el **Collider** antes que el **RigidBody**.