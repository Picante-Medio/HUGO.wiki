# CameraComponent


## Descripción
Componente de cámara, que se encarga de renderizar en pantalla. Todo lo que tenga este componente es considerado como una cámara, y para que aparezca su contenido en pantalla se debe poner _mainCamera_ a true.

## Miembros

#### Privados

- `HUGO::ProjectionType projectionType = HUGO::ProjectionType::Perspective` 

    Tipo de proyección que tiene la cámara.
- `float fovY = 60.0f`

    Campo de visión de la cámara.
- `float nearClip = 1.0f`

    Desde qué distancia de la cámara se comienza a renderizar.
- `float farClip = 10000.0f`

    Hasta qué distancia de la cámara se renderiza.
- `float orthoWidth = 10.f`

    Altura de render de proyección ortográfica. El número de unidades de mundo que renderiza en pantalla.
- `float orthoHeight = 10.f`

    Anchura de render de proyección ortográfica. El número de unidades de mundo que renderiza en pantalla.
- `bool autoAspectRatio = true`
- `bool mainCamera = false`

    Si la cámara es la principal.
- `HUGO::Vector4 clearColor = HUGO::Vector4(0.3f, 0.3f, 0.5f, 1.0f)`

    Color del fondo que renderiza la cámara.

## Métodos

#### Públicos

- `inline void setProjectionType(HUGO::ProjectionType type)`

    Setter de _proyectionType_.
- `inline void setFOVY(float fov)`

    Setter de _fovY_.
- `inline void setNearClip(float nearC)`

    Setter de _nearClip_.
- `inline void setFarClip(float farC)`

    Setter de _farClip_.
- `inline void setOrthographicDimensions(float w, float h)`

    Setter de _ortoHeight_ y _ortoWidth_.
- `inline void setMain(bool boolean)`

    Setter de _mainCamera_.
- `inline HUGO::ProjectionType getProjectionType() const`

    Getter de _proyectionType_.
- `inline float getFOVY() const`

    Getter de _fovY_.
- `inline float getNearClip() const`

    Getter de _nearClip_.
- `inline float getFarClip() const`

    Getter de _farClip_.
- `inline std::pair<float, float> getOrthographicDimensions() const`

    Getter de _ortoWidth_ y _ortoHeight_.
- `inline bool getAutoAspectRatio() const`

    Getter de _autoAspectRatio_.
- `inline bool isMain() const`

    Getter de _mainCamera_.
- `inline void setClearColor(const HUGO::Vector4& color)`

    Setter de _clearColor_.
- `inline HUGO::Vector4 getClearColor() const`

    Getter de _clearColor_.