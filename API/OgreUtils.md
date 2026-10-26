# OgreUtils

## Descripción

Conjunto de utilidades estáticas para realizar conversiones entre los tipos propios del motor HUGO y los tipos equivalentes utilizados por Ogre3D. Incluye conversiones para estructuras matemáticas, elementos de interfaz gráfica y tipos de iluminación.

Su objetivo es aislar las dependencias con Ogre y proporcionar una capa de interoperabilidad entre ambos sistemas.

## Métodos

### Públicos

#### Conversión de tipos matemáticos

- 
  ```cpp
  static Ogre::Vector3 vector3ToOgre(
      const HUGO::Vector3& vec3 // Vector del motor a convertir
  );
  ```
  Convierte un objeto `HUGO::Vector3` en un `Ogre::Vector3` copiando directamente sus componentes espaciales.

- 
  ```cpp
  static Ogre::Quaternion quaternionToOgre(
      const HUGO::Quaternion& q // Cuaternión del motor a convertir
  );
  ```
  Convierte un `HUGO::Quaternion` a un `Ogre::Quaternion`, preservando la orientación representada por sus componentes.

- 
  ```cpp
  static Ogre::Radian radianToOgre(
      const HUGO::Radian& radian // Ángulo en radianes
  );
  ```
  Convierte una instancia de `HUGO::Radian` al tipo `Ogre::Radian`.

- 
  ```cpp
  static Ogre::Degree degreeToOgre(
      const HUGO::Degree& degree // Ángulo en grados
  );
  ```
  Convierte una instancia de `HUGO::Degree` al tipo `Ogre::Degree`.

#### Conversión de tipos de interfaz gráfica

- 
  ```cpp
  static Ogre::GuiMetricsMode toOgre(
      HUGO::UIMetricsMode mode // Modo de métricas del motor
  );
  ```
  Convierte un valor de `HUGO::UIMetricsMode` a su equivalente en Ogre.

- 
  ```cpp
  static Ogre::GuiHorizontalAlignment toOgre(
      HUGO::UIHorizontalAlignment align // Alineación horizontal del motor
  );
  ```
  Convierte un valor de alineación horizontal del motor a su equivalente en Ogre.

- 
  ```cpp
  static Ogre::GuiVerticalAlignment toOgre(
      HUGO::UIVerticalAlignment align // Alineación vertical del motor
  );
  ```
  Convierte un valor de alineación vertical del motor a su equivalente en Ogre.

* 
  ```cpp
  static HUGO::UIMetricsMode toHugo(
      Ogre::GuiMetricsMode mode // Modo de métricas de Ogre
  );
  ```
  Convierte un valor de `Ogre::GuiMetricsMode` al tipo equivalente utilizado por el motor.

- 
  ```cpp
  static HUGO::UIHorizontalAlignment toHugo(
      Ogre::GuiHorizontalAlignment align // Alineación horizontal de Ogre
  );
  ```
  Convierte una alineación horizontal de Ogre a su representación en HUGO.

- 
  ```cpp
  static HUGO::UIVerticalAlignment toHugo(
      Ogre::GuiVerticalAlignment align // Alineación vertical de Ogre
  );
  ```
  Convierte una alineación vertical de Ogre a su representación en HUGO.

#### Conversión de tipos de iluminación

- `static Ogre::Light::LightTypes toOgre(...)`
  ```cpp
  static Ogre::Light::LightTypes toOgre(
      HUGO::LightType type // Tipo de luz del motor
  );
  ```
  Convierte un valor de `HUGO::LightType` al tipo de luz equivalente utilizado por Ogre.