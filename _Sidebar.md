# Descripciones

## Introducción
- **[[Página inicial|HOME]]**
- **[[Estructura de aplicación|Estructura-de-aplicación]]**
- **[[Estructura de archivos de los juegos|Estructura-de-juegos]]**

## Arquitectura
- **[[Arquitectura ECS|ECS]]**

## Sistemas base
- **[[Audio|Sistema-de-Audio]]**
- **[[Render|Sistemas-de-Render]]**
- **[[Jerarquía|TransformSystem]]**

## Módulos base
- **[[Físicas con Bullet|Módulo-Físicas]]**
- **[[Input|Módulo-Input]]**

## Otras herramientas
- **[[Integración de lua|Integracion-lua]]**
- **[[Plugin de Godot|HugoChatEditor]]**
- **[[Cargador de recursos|Cargador-de-Recursos]]**

## Más sobre el código
- **[[Convenciones de estilo|Convenciones-codigo]]**

# API
### Core
- **[[Clase Core|Core]]**
- **[[Clase IInput|IInput]]**
- **[[Clase Input|Input]]**
- **[[Clase GameLibrary|GameLibrary]]**
- **[[SceneManager]]**
- **[[ChatParser]]**

### ECS

- **[[Clase Scene|Scene]]**
- **[[Clase Component|Component]]**
- **[[Clase ComponentEvent|ComponentEvent]]**
- **[[Clase ComponentEventFunctionHandle|ComponentEventFunctionHandle]]**
- **[[Clase ComponentTuple|ComponentTuple]]**
- **[[Clase Query|Query]]**
- **[[Clase System|System]]**

### Sparse-set

- **[[Clase DenseList|DenseList]]**
- **[[Clase IComponentDenseTable|IComponentDenseTable]]**
- **[[Clase IEntityTable|IEntityTable]]**

### Reflexión

- **[[HugoComponentMacros]]**
- **[[HugoSystemMacros]]**
- **[[Clase SystemFactory|SystemFactory]]**
- **[[Clase ComponentFactory|ComponentFactory]]**
- **[[Estructura FieldData|FieldData]]**
- **[[HugoParsingVariant]]**

### Utilidades

- **[[BulletUtils]]**
- **[[HStringUtils]]**
- **[[HugoMath]]**
- **[[HugoLineDrawer]]**
- **[[HugoVirtualTimer]]**
- **[[OgreOverlayUtils]]**
- **[[OgreUtils]]**

### Mensajería
- **[[Channel]]**
- **[[Message]]**
- **[[Messenger]]**

### Interpolación

- **[[HugoTween]]**

### Manejo de Errores
- **[[HugoError]]**

### Módulos

- **[[AudioAssetsModule]]**
- **[[De audio|MiniAudioModule]]**
- **[[De físicas|BulletModule]]**
- **[[De render|OgreModule]]**

### Físicas

- **[[Clase HUGODispatcher|HugoDispatcher]]**
- **[[Clase HUGOMotionState|HugoMotionState]]**
- **[[Clase OgreBulletDebugger [Deprecated]|[Deprecated] OgreBulletDebugger]]**

### Lua

- **[[Clase LuaBinder|LuaBinder]]**

### Componentes

- **[[AnimationComponent]]**
- **[[AudioComponent]]**
- **[[AudioListenerComponent]]**
- **[[Audio3DInfoComponent]]**
- **[[ButtonComponent]]**
- **[[CameraComponent]]**
- **[[ColliderComponent]]**
- **[[InputFieldComponent]]**
- **[[LightComponent]]**
- **[[PanelComponent]]**
- **[[ParentComponent]]**
- **[[ParticleEmitterComponent]]**
- **[[ProgressBarComponent]]**
- **[[RenderComponent]]**
- **[[RigidBodyComponent]]**
- **[[SliderComponent]]**
- **[[TextComponent]]**
- **[[TransformComponent]]**
- **[[TweenComponent]]**
- **[[WorldTransformComponent]]**


### Sistemas

- **[[AudioSystem]]**
- **[[CameraSystem]]**
- **[[LightSystem]]**
- **[[ParticleSystem]]**
- **[[PhysicsGizmoSystem]]**
- **[[RenderSystem]]**
- **[[TransformSystem]]**
- **[[TweenSystem]]**
- **[[UISystem]]**
- **[[ConsoleSystem]]**
