# AudioListenerComponent

## Descripción

Componente que identifica a una entidad como el oyente (*listener*) del sistema de audio.

El `AudioSystem` utiliza la posición y orientación del `WorldTransformComponent` de la entidad para actualizar el oyente de **miniaudio**, permitiendo calcular correctamente la espacialización de los sonidos 3D.

Solo un oyente es utilizado durante la ejecución. En caso de existir varias entidades con este componente, el sistema emplea únicamente la primera encontrada.

## Miembros

Este componente no contiene datos de configuración. Su mera presencia en una entidad indica al sistema de audio que dicha entidad debe actuar como oyente para el cálculo del audio espacial.

## Notas de diseño
En versiones anteriores este componente almacenaba un volumen maestro (master) y un vector de orientación. Actualmente estos datos han sido eliminados, ya que el volumen global es gestionado directamente por el motor de audio y la posición/orientación del oyente se obtiene del WorldTransformComponent de la entidad que posee el AudioListenerComponent.