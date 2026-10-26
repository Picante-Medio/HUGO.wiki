# AudioComponent

## Descripción

Componente encargado de definir las propiedades de reproducción de un sonido asociado a una entidad.

El sistema de audio utiliza este componente para localizar el recurso de audio registrado, crear la instancia de reproducción correspondiente y mantener sincronizados parámetros como el volumen, el tono, el estado de reproducción o la reproducción en bucle.

## Miembros

### Públicos

- `std::string audioName`
  Nombre lógico del recurso de audio registrado en `AudioAssetsModule` que será reproducido por la entidad.

- `bool loop`
  Indica si el sonido debe reproducirse en bucle.

- `bool streaming`
  Indica si el recurso debe cargarse mediante reproducción en *streaming*. Está pensado para sonidos de larga duración, como música de fondo, reduciendo el consumo de memoria.

- `bool isPlaying`
  Controla el estado de reproducción del sonido:
  - `true`: inicia o mantiene la reproducción.
  - `false`: detiene la reproducción.

  En sonidos no configurados en bucle, este valor vuelve automáticamente a `false` cuando la reproducción finaliza.

- `float volume`
  Volumen de reproducción del sonido.

  Su valor por defecto es `1.0`, correspondiente al volumen original del recurso.

- `float pitch`
  Factor de variación del tono del sonido.

  Un valor de `1.0` reproduce el audio a su velocidad original. Valores superiores aumentan el tono y la velocidad de reproducción, mientras que valores inferiores los reducen.
