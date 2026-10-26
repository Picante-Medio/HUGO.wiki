# TweenComponent

## Descripción
Componente que se encarga de las interpolaciones de parámetros de otros componentes de su entidad. Para ser usado requiere que exista TweenSystem en la escena. Si no existe, no se interpolará nada.
## Miembros

### Públicos

- `std::list<std::shared_ptr<HUGO::ITween>> currentTweens`

    Lista con todos los Tweens activos. Para añadir un Tween, se debe crear usando TweenFactory\<T>::makeTween() y haciendo push_back a la lista. Al acabar un Tween, TweenSystem se encarga de eliminarlo de la lista.