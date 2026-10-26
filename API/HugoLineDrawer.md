# LineDrawer

## Descripción

Estructura auxiliar destinada al dibujo de líneas de depuración en el mundo 3D. 

- **Nota:** Actualmente la implementación se encuentra deshabilitada y el código está comentado, por lo que la función de dibujo no genera ninguna representación visual.

## Miembros

#### Privados

* `Ogre::ManualObject* mLines`

  ```cpp
  Ogre::ManualObject* mLines;
  ```

  Puntero al objeto de Ogre encargado de almacenar la geometría de las líneas a renderizar. Actualmente se encuentra comentado y no forma parte de la compilación activa.

## Métodos

### Públicos

* `void draw(...)`

  ```cpp
  void draw(
      Vector3 from,  // Punto inicial de la línea
      Vector3 to,    // Punto final de la línea
      Vector3 color  // Color RGB de la línea
  );
  ```

  Añade una línea de depuración entre los puntos especificados utilizando el color indicado. Los parámetros se convertirían a los tipos de Ogre y se registrarían en un `Ogre::ManualObject` para su posterior renderizado.

  Actualmente el método no realiza ninguna operación efectiva debido a que toda la lógica de integración con Ogre está comentada.
