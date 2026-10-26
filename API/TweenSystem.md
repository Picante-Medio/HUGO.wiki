# TweenSystem

## Descripción
Sistema base de HUGO, que se encarga de interpolar parámetros de componentes usando la información hallada en la lista _currentTweens_ de TweenComponent.

## Miembros

#### Públicos

- `void update(uint32_t dt)`

    Se encarga de hacer una query de los componentes que sean TweenComponent, e itera su lista de HugoTweens, llamando al método de tweenParameter de cada uno. Si el HugoTween ha finalizado, se borra de la lista de TweenComponent.