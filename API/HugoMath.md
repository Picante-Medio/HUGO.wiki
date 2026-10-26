# HugoMath

## Descripción

Fichero con estructuras utilizadas para lógica matemática y sus operadores.

Define las siguientes estructuras con los siguientes operadores:

## Vector2

Vector de 2 `float`. Define los operadores `+`, `-`. `+=`, `-=`, `*`, `==`, `!=` y `[]`.

A mayores tiene los siguientes métodos

- `float dot(const Vector2& other) const`

    Devuelve el resultado de una multpiplicación escalar entre ambos vectores.

- `float length() const`

    Devuelve el módulo del vector.

- `Vector2 normalized() const`

    Devuelve el vector normalizado.

## Vector3

Vector de 3 `float`. Además de los operadores anteriores también define `/`.

A mayores de los métodos anteriores (con `Vector3` en lugar de `Vector4`) también define los siguientes

- `Vector3 cross(const Vector3& other)`

    Devuelve el resultado de una multiplicación vectorial con otro vector.

- `float lengthSquared()`

    Devuelve el cuadrado del módulo del vector.

- `void normalize()`

    Normaliza el vector.

## Vector4

Vector de 4 ``float``. Define los operadores `+`, `-`, `*`, `==`, `!=` y `[]`.

A mayores define los métodos ya descritos `length()`, `normalized()` y `normalize()`.

## Quaternion

Estructura de 4 elementos para definir una rotación. Se puede conatruir con `Radian`, `Degree` o 4 `float` (sueltos o en `Vector4`). Define los operadores `==`, `!=`, `*=`, `*` y `+`.

A mayores define los siguientes métodos

- `Quaternion inverse() const`

    Devuelve el quaternion inverso.

- `Vector3 forward() const`

    Devuelve el `Vector3` que apunta en la dirección del eje z respecto a la rotación definida por el quaternion.

- `Vector3 up() const`

    Devuelve el `Vector3` que apunta en la dirección del eje y respecto a la rotación definida por el quaternion.

- `Vector3 right() const`

    Devuelve el `Vector3` que apunta en la dirección del eje x respecto a la rotación definida por el quaternion.

- `void normalize()`

    Normaliza el quaternion.

- `static Quaternion Identity()`

    Devuelve el quaternion (w = 1, x = 0, y = 0, z = 0).

- `Quaternion rotationBetweenVectors(Vector3 from, Vector3 to)`

    Devuelve la rotación en forma de quaternion que hay desde el `Vector3` `from` a `to`.

- `Quaternion lookAt(Vector3 forward, Vector3 up, Vector3 newForward)`

    Devuelve el quaternion que representa la rotación que hay desde `forward` hasta `newForward` siendo `up` el eje sobre el que se aplica la rotación.

## Radian

`float` que define un ángulo. Se puede construir con `Degree`. Define los operadores `=`, `+`, `-`, `*`, `/`, `<`, `<=`, `==`, `!=`, `>=`, `>`.

A mayores define los siguientes métodos

- `float valueDegrees() const`

    Devuelve el valor del ángulo en grados.

## Degree

`float` que define un ángulo. Se puede construir con `Radian`. Define los mismos operadores que `Radian` añadiendo `*=` y `/=`.

A mayores define los siguientes métodos

- `float valueRadians() const`

    Devuelve el valor del ángulo en radianes.