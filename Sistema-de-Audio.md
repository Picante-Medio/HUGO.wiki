El sistema de audio utiliza la biblioteca externa **miniaudio** para la reproducción y espacialización de sonidos. Al igual que ocurre con el renderizado, la integración con el motor no se concentra en un único módulo, sino que se apoya en varios componentes especializados que colaboran entre sí.

## AudioSystem

Sistema encargado de gestionar la reproducción de audio de las entidades que poseen un `AudioComponent`. Se encarga de crear y destruir las instancias de sonido, sincronizar su estado de reproducción (volumen, tono, reproducción en bucle, etc.) y mantener actualizado el audio espacial cuando la entidad dispone de un `Audio3DInfoComponent`.

Además, utiliza el `AudioListenerComponent` para actualizar la posición y orientación del oyente principal, permitiendo la reproducción de audio 3D.

## AudioAssetsModule

Módulo singleton encargado de registrar y gestionar todos los recursos de audio del motor. Escanea automáticamente los directorios configurados, asigna identificadores únicos a cada archivo de sonido y permite consultar los recursos tanto por nombre como por identificador.

También incorpora herramientas de depuración para generar informes con el estado de todos los recursos registrados y detectar posibles archivos ausentes.

## MiniaudioModule

Módulo singleton responsable de inicializar y destruir el motor de audio de **miniaudio**. Centraliza la creación del `ma_engine`, proporcionando una única instancia compartida por el resto de sistemas relacionados con el audio.
