# LightComponent

## Descripción
Componente de emisión de luz. La entidad que tenga este componente emitirá una luz con los parámetros descritos en el componente.

## Miembros

#### Privados

- `HUGO::Vector4 diffuse = HUGO::Vector4(1.0f, 1.0f, 1.0f, 1.0f)`

    Color de luz difusa.
- `HUGO::Vector4 specular = HUGO::Vector4(1.0f, 1.0f, 1.0f, 1.0f)`

    Color de luz especular.
- `HUGO::LightType lightType = HUGO::LightType::LT_POINT`

    Tipo de luz.
- `float spotFalloff = 1.0f`

    Parámetro de la luz tipo HUGO::LightType::LT_SPOTLIGHT. El exponente de caída entre el cono interior y exterior. 1.0 significa caída lineal, menos significa menor caída, 2.0 significa caída cuadrática.
- `float spotNearClip = 1.0f`

    Parámetro de la luz tipo HUGO::LightType::LT_SPOTLIGHT. 
- `HUGO::Radian spotOuter = HUGO::Radian(0.7f)`

    Parámetro de la luz tipo HUGO::LightType::LT_SPOTLIGHT. Ángulo cubierto por el cono exterior.
- `HUGO::Radian spotInner = HUGO::Radian(0.6f)`

    Parámetro de la luz tipo HUGO::LightType::LT_SPOTLIGHT. Ángulo cubierto por la iluminación del cono interior.
- `float shadowFarDist = 1.0f`

    Distancia máxima de la cámara a la que las sombras generadas por esta luz serán visibles.
- `HUGO::Vector4 attenuation = HUGO::Vector4(1.0f, 0.5f, 0.0f, 10000.0f)`

    Parámetro de la luz tipo HUGO::LightType::LT_DIRECTIONAL. Los valores del vector representan:
    - _Factor cuadrático_: Añade una curvatura a la fórmula de atenuación.
    - _Factor constante_: El factor constante en la fórmula de atenuación. 1.0 significa que nunca se atenúa, 0.0 es atenuación completa.
    - _Factor lineal_: El factor lineal en la fórmula de atenuación. 1 significa atenuación proporcional sobre la distancia.
    - _Rango_: El rango máximo de la luz en unidades de mundo.

## Métodos

#### Públicos

Setters de los valores anteriores:

- `inline void setDiffuse(const HUGO::Vector4& nDiff)`
- `inline void setSpecular(const HUGO::Vector4& nSpec)`
- `inline void setLightType(HUGO::LightType lightT)`
- `inline void setSpotOuter(HUGO::Radian sOuter)`
- `inline void setSpotInner(HUGO::Radian sInner)`
- `inline void setSpotFallOff(float sFallOff)`
- `inline void setSpotNearClip(float sNearClip)`
- `inline void setAttenuation(const HUGO::Vector4& nAtte)`
- `inline void setShadowFarDistance(float nShadowDistance)`
- `inline void setIndexInFrame(size_t nIndexInFrame)`

Getters de los valores anteriores:
- `inline HUGO::Vector4 getDiffuse() const`
- `inline HUGO::Vector4 getSpecular() const`
- `inline HUGO::LightType getLightType() const`
- `inline HUGO::Radian getSpotOuter() const`
- `inline HUGO::Radian getSpotInner() const`
- `inline float getSpotFallOff() const`
- `inline float getSpotNearClip() const`
- `inline HUGO::Vector4 getAttenuation() const`
- `inline float getShadowFarDistance() const`
- `inline size_t getIndexInFrame() const`