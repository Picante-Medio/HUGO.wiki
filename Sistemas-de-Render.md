El renderizado usa la librería externa de Ogre3D. En vez de tener un único sistema centralizado entre Ogre y HUGO, se ha optado por varios sistemas atómicos que se comunican con Ogre. Dichos sistemas son:

## CameraSystem
Usa el componente de CameraComponent para crear cámaras, manipularlas, y actualizarlas en base a su posición en HUGO y a los valores del componente.

## LightSystem
Sistema encargado de controlar las luces con el LightComponent. Usando el transform cambia su posición y rotación.

## RenderSystem
Sistema encargado de la gestión de las mallas de Ogre. Se usa el componente de MeshComponent.

## UISystem
Sistema encargado de la gestión de la interfaz de OgreOverlay. Existen componentes auxiliares como SliderComponent, ButtonComponent, InputFieldComponent, PanelComponent, ProgressBarComponent, TextComponent.

## ParticleSystem
Sistema encargado de la gestión de sistemas de partículas de Ogre. Se usa el componente de ParticleEmitterComponent.