# HUGODispatcher

## Descripción

Despachador de colisiones de `Bullet` para HUGO. A mayores de la funcionalidad del despachador de `Bullet` registra las colisiones en componentes del motor.

Utiliza el tipo `BulletSimulation`.

Hereda de `btCollisionDispatcher`.

## Miembros

#### Privados

- `BulletSimulation* simulation`

    Referencia a la simulación a la que pertenece el despachador.

## Métodos

#### Públicos

- `HUGODispatcher(btCollisionConfiguration* collisionConfiguration, BulletSimulation* simulation)`

    Constructora por defecto.

- `~HUGODispatcher()`

    Destructora por defecto.

- `virtual void dispatchAllCollisionPairs(btOverlappingPairCache *pairCache, const btDispatcherInfo &dispatchInfo, btDispatcher* dispatcher)`

    Método invocado por `Bullet` una vez por step. Además de mantener la lógica de `Bullet`, registra en el miembro `info` de todos los `ColliderComponent` que han chocado en dicho step las ids de las entidades con las que ha chocado.