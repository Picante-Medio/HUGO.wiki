# HUGOMotionState

## Descripción

`MotionState` de `Bullet` Para HUGO. Hereda de la clase `btMotionState` que ofrece `Bullet` para sincronizar los transforms del mundo de físicas con un transform externo. En este caso sincroniza los transforms del mundo de físicas con los del motor.

Hereda de `btMotionState`.

Utiliza el tipo `InternalScene`.

## Miembros

#### Privados

- `unsigned long int entityID`

    Id asociado a la entidad de HUGO propietaria del `HUGOMotionState`.

- `InternalScene& hugoScene`

    Escena en la que esta la entidad con el id asociado `entityID`.

- `btTransform btTransformRegister`

    Transform de bullet utilizado como puente para intercambiar información entre el transform del mundo de físicas y el de HUGO.

- `btTransform centerOfMassOffset`

    NO SE UTILIZA.

## Métodos

#### Públicos

- `HUGOMotionState(const btTransform initialPos, InternalScene& scene, unsigned long int id, btTransform offset = btTransform::getIdentity())`

    Constructora. Inicializa `btTransformRegister` a `initialPos`, `hugoScene` a `scene` y `entityID` a `id`.

- `void updateBulletTransform()`

    Actualiza `btTransformRegister` para sincronizarlo con el `WorldTransformComponent` de la entidad de HUGO con id `entityID`.

- `void getWorldTransform(btTransform& worldTrans) const`

    Setea la información del transform `worldTrans` del cuerpo físico asociado a este `MotionState` a la que contiene `btTransformRegister`. Método invocado por `Bullet`.

- `void setWorldTransform(const btTransform& worldTrans)`

    Setea la información de `btTransformRegister` a la que contiene el transform `worldTrans` del cuerpo físico asociado a este `MotionState`. Después sincroniza la información del `WorldTransformComponent` de la entidad de HUGO con id `entityID` con la del `btTransformRegister`.

    