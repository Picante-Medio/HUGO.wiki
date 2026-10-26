# AudioSystem

## Descripción

Sistema encargado de gestionar la reproducción de audio de todas las entidades de la escena. Se encarga de crear, sincronizar y destruir las voces de audio asociadas a los componentes `AudioComponent`, así como de mantener actualizadas sus propiedades de reproducción y espacialización 3D mediante la biblioteca **miniaudio**.

El sistema escucha automáticamente la creación, modificación y eliminación de componentes relacionados con el audio, permitiendo que cualquier cambio realizado sobre ellos se refleje inmediatamente en la reproducción.

Además, actualiza la posición y orientación de los emisores y del oyente principal para proporcionar audio espacial en tiempo real.

---
## Estructura auxiliar

- `struct AudioVoice`
  Estructura interna que representa una instancia de sonido asociada a una entidad.

  Contiene:

  - `ma_sound sound`
    Objeto de reproducción de miniaudio.

  - `bool initialized`
    Indica si el sonido ha sido creado correctamente.

  - `bool started`
    Indica si el sonido ha llegado a iniciarse al menos una vez durante su reproducción.

  - `HUGO::AudioID id`
    Identificador (entero) del recurso de audio actualmente cargado.

## Miembros

### Privados

* `ma_engine* engine`
  Referencia al motor de audio de miniaudio utilizado para crear y reproducir sonidos.

* `std::unordered_map<EntityID, AudioVoice> voices`
  Mapa que asocia cada entidad con la voz de audio utilizada para reproducir su sonido.

---

## Métodos

### Privados

- 
```cpp
AudioVoice* getVoice(
    EntityID e // Entidad
);
```
Obtiene la voz de audio asociada a una entidad. Devuelve `nullptr` si la entidad no posee una voz registrada.

- 
```cpp
void tryCreateSound(
    AudioAssetInfo* asset, // Recurso de audio
    AudioVoice& voice,     // Voz destino
    bool stream = false    // Reproducción en streaming
);
```
Intenta crear un objeto `ma_sound` a partir del recurso indicado. Si la creación tiene éxito, la voz queda inicializada y asociada al identificador del recurso. En caso contrario la voz permanece sin inicializar.

- 
```cpp
void sync(
    AudioComponent& audioCmp, // Componente de audio
    AudioVoice& voice         // Voz asociada
);
```
Sincroniza el estado del componente con la voz de miniaudio. Actualiza propiedades como volumen, tono, reproducción en bucle y estado de reproducción. También detecta automáticamente la finalización natural de sonidos no repetitivos.

- 
```cpp
void sync3D(
    const Audio3DInfoComponent& audio3dCmp, // Configuración 3D
    AudioVoice& voice                       // Voz asociada
);
```
Actualiza los parámetros de espacialización 3D de una voz. Configura la distancia mínima, distancia máxima y el factor de atenuación del sonido.

#### Eventos internos
- 
```cpp
void onAddAudioComponent(
    AudioComponent& audioCmp
);
```
Se ejecuta cuando una entidad recibe un `AudioComponent`.

Crea la voz correspondiente, carga el recurso de audio desde `AudioAssetsModule` y sincroniza todas las propiedades iniciales del componente.

Si la entidad posee un `Audio3DInfoComponent`, habilita automáticamente la espacialización del sonido.

- 
```cpp
void onUpdateAudioComponent(
    AudioComponent& audioCmp
);
```
Se ejecuta cuando se modifica un `AudioComponent`.

Si el recurso de audio cambia, destruye el sonido anterior y crea uno nuevo.

Posteriormente sincroniza todas las propiedades del componente con la reproducción.

- 
```cpp
void onRemoveAudioComponent(
    AudioComponent& audioCmp
);
```
Se ejecuta al eliminar un `AudioComponent`.

Detiene la reproducción, libera el sonido asociado y elimina la voz registrada para la entidad.

- 
```cpp
void onAddAudio3DInfoComponent(
    Audio3DInfoComponent& audio3dCmp
);
```
Se ejecuta cuando una entidad recibe un `Audio3DInfoComponent`.

Activa la espacialización del sonido y sincroniza los parámetros iniciales del audio 3D.

- 
```cpp
void onUpdateAudio3DInfoComponent(
    Audio3DInfoComponent& audio3dCmp
);
```
Actualiza los parámetros de espacialización del sonido cuando cambia el componente correspondiente.

- 
```cpp
void onRemoveAudio3DInfoComponent(
    Audio3DInfoComponent& audio3dCmp
);
```
Desactiva la espacialización del sonido cuando el componente de audio 3D es eliminado, haciendo que el sonido vuelva a reproducirse en modo 2D.

### Públicos

- 
```cpp
~AudioSystem();
```
Destructor del sistema. Detiene todas las reproducciones activas, libera los recursos de miniaudio asociados a cada voz y vacía las estructuras internas.

#### Ciclo de vida

- 
```cpp
void init() override;
```
Inicializa el sistema.

Obtiene la referencia al motor de audio de miniaudio y registra todos los eventos relacionados con la creación, modificación y eliminación de componentes de audio.

- 
```cpp
void onLoad() override;
```
Reconstruye todas las voces correspondientes a los `AudioComponent` ya existentes en la escena cuando ésta es cargada.

- 
```cpp
void onExit() override;
```
Libera todos los sonidos actualmente cargados y elimina las voces registradas antes de abandonar la escena.

#### Actualización

- 
```cpp
void update(
    uint32_t deltaTime
) override;
```
Actualiza el estado de reproducción de todos los sonidos. Comprueba la finalización natural de las reproducciones para mantener sincronizado el estado interno de cada `AudioComponent`.

- 
```cpp
void fixedUpdate(
    uint32_t fixedDeltaTime
) override;
```
Actualiza toda la información relacionada con el audio espacial. Durante cada actualización:
- Sincroniza la posición de todos los emisores 3D con su `WorldTransformComponent`.
- Actualiza la posición del oyente principal.
- Actualiza la dirección hacia la que mira el oyente.
- Actualiza el vector vertical (*up vector*) utilizado para el cálculo del audio espacial.

Si existen varios `AudioListenerComponent`, únicamente se utiliza el primero encontrado.
