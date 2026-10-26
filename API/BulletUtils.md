# BulletUtils

## Descripción

Clase de utilidades estáticas para realizar conversiones entre los tipos matemáticos propios del motor (`HUGO::Vector3` y `HUGO::Quaternion`) y sus equivalentes en la librería Bullet Physics (`btVector3` y `btQuaternion`).

Centraliza las conversiones de datos entre ambos sistemas para garantizar consistencia y evitar duplicación de código al sincronizar transformaciones, posiciones y orientaciones entre el motor y el sistema de físicas.

## Métodos

### Públicos

- `static btVector3 vector3ToBullet(...)`

  ```cpp
  static btVector3 vector3ToBullet(
      const HUGO::Vector3& vec3 // Vector del motor a convertir
  );
  ```

  Convierte un objeto `HUGO::Vector3` en un `btVector3` de Bullet copiando directamente sus componentes `x`, `y` y `z`.

- `static HUGO::Vector3 btVector3ToVector3(...)`

  ```cpp
  static HUGO::Vector3 btVector3ToVector3(
      const btVector3& vec3 // Vector de Bullet a convertir
  );
  ```

  Convierte un objeto `btVector3` de Blulet en un `HUGO::Vector3` utilizando los componentes obtenidos mediante `getX()`, `getY()` y `getZ()`.

- `static btQuaternion quaternionToBullet(...)`

  ```cpp
  static btQuaternion quaternionToBullet(
      const HUGO::Quaternion& q // Cuaternión del motor a convertir
  );
  ```

  Convierte un cuaternión del motor (`HUGO::Quaternion`) a un `btQuaternion` de Bullet, preservando sus componentes de orientación.

- `static HUGO::Quaternion btQuaternionToQuaternion(...)`

  ```cpp
  static HUGO::Quaternion btQuaternionToQuaternion(
      const btQuaternion& q // Cuaternión de Bullet a convertir
  );
  ```

  Convierte un `btQuaternion` de Bullet en un `HUGO::Quaternion`, copiando los componentes de rotación obtenidas desde la API de Bullet.

