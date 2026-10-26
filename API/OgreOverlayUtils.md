# OgreOverlayUtils

## Descripción

Conjunto de utilidades para la gestión de elementos de interfaz basados en el sistema de overlays de Ogre. Facilita la obtención o creación automática de overlays, contenedores y elementos visuales, encapsulando además el manejo de errores mediante `ErrorOrType`.

Estas funciones garantizan que los recursos solicitados existan antes de ser utilizados y permiten registrar automáticamente elementos dentro de contenedores u overlays cuando sea necesario.

## Métodos

### Públicos

- 
  ```cpp
  static HUGO::ErrorOrType<Ogre::Overlay*> getOverlay(
      const std::string& name // Nombre del overlay
  );
  ```
  Obtiene un overlay existente mediante su nombre. Si no existe, crea automáticamente una nueva instancia a través del `OverlayManager`. Devuelve un error si el nombre es inválido o si la creación falla.

- 
  ```cpp
  static HUGO::ErrorOrType<Ogre::OverlayElement*> getElement(
      const std::string& name,                    // Nombre del elemento
      bool isTextArea = false,                    // Indica si debe crearse como TextArea
      Ogre::OverlayContainer* containerToAdd = nullptr // Contenedor donde se añadirá opcionalmente
  );
  ```
  Obtiene un elemento de overlay existente o crea uno nuevo si todavía no ha sido registrado. Puede generar elementos de tipo panel o área de texto y añadirlos automáticamente a un contenedor especificado.

- 
  ```cpp
  static HUGO::ErrorOrType<Ogre::OverlayContainer*> getContainer(
      const std::string& name,          // Nombre del contenedor
      Ogre::Overlay* overlayToAdd = nullptr // Overlay donde se añadirá opcionalmente
  );
  ```
  Obtiene un contenedor de overlay a partir de su nombre. Si el elemento asociado existe y es un `OverlayContainer`, devuelve una referencia válida. Opcionalmente puede añadirse al overlay especificado si todavía no pertenece a ningún padre. Devuelve un error si el elemento no es un contenedor válido.

