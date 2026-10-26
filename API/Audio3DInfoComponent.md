# Audio3DInfoComponent

## Descripción

Componente que habilita la reproducción de audio espacial para una entidad.

Cuando una entidad dispone tanto de un `AudioComponent` como de un `Audio3DInfoComponent`, el `AudioSystem` configura automáticamente el sonido para que su volumen se atenúe en función de la distancia al oyente utilizando la posición proporcionada por el `WorldTransformComponent`.

## Miembros

### Públicos

- `float minDistance`
  Distancia a partir de la cual comienza a aplicarse la atenuación del sonido.

  Su valor por defecto es `1.0`.

- `float maxDistance`
  Distancia máxima a la que el sonido continúa siendo audible.

  Su valor por defecto es `100.0`.

- `float rolloff`
  Factor que controla la velocidad con la que disminuye el volumen conforme aumenta la distancia entre el emisor y el oyente.

  Su valor por defecto es `2.0`.

## Notas de diseño

Durante el desarrollo se contempló una implementación más completa del audio 3D que incluía parámetros como los conos de emisión (*inner cone* y *outer cone*), el factor Doppler y otras opciones avanzadas de espacialización.

Finalmente, estos parámetros fueron eliminados con el objetivo de mantener una **versión mínima funcional** del sistema de audio. Los tres parámetros actuales (`minDistance`, `maxDistance` y `rolloff`) proporcionan el comportamiento necesario para la mayor parte de los casos de uso del proyecto, reduciendo además la complejidad del componente y de su mantenimiento.