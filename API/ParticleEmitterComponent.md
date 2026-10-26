# ParticleEmitterComponent

## Descripción
Componente que almacena las propiedades de un emisor de partículas en el motor. Actúa como el puente de datos que el `ParticleSystem` lee y modifica para controlar el comportamiento visual de los efectos en Ogre.

*Nota de comportamiento crítica* 
- Al crear el sistema de partículas: Las propiedades de este componente NO definen el estado inicial del efecto. El sistema de partículas correspondiente se instancia basándose exclusivamente en el script de Ogre (.particle). Una vez creado, los valores por defecto definidos en dicho script de Ogre se vuelcan y sobrescriben este componente.

- Al actualizar el componente: Cualquier modificación posterior de estas variables en tiempo de ejecución SÍ se aplicará directamente sobre el emisor de Ogre a través del método `processChanges`.

## Miembros

### Públicos

- `std::string particleName`
Nombre del script de Ogre (.particle) que se utilizará para instanciar el efecto. Solo se lee durante la creación.

- `HUGO::Int quota`
Cantidad máxima de partículas que este sistema puede tener activas simultáneamente en pantalla.

- `bool sorted`
Determina si las partículas se ordenan por profundidad antes de renderizarse (útil para transparencias correctas).

- `HUGO::Vector3 direction`
Dirección hacia la que se proyectan las partículas al ser emitidas.

- `float emissionRate`
Número de partículas emitidas por segundo.

- `float timeToLive`
Tiempo de vida en segundos que durará cada partícula individual antes de desaparecer.

- `float velocityMin`
Velocidad mínima lineal con la que puede nacer una partícula.

- `float velocityMax`
Velocidad máxima lineal con la que puede nacer una partícula.

- `HUGO::Vector4 colour`
Color de las partículas en RGBA (normalizado de 0.0 a 1.0).

- `float duration`
Duración total en segundos que el emisor estará activo antes de detenerse de manera automática.

- `std::string material`
Nombre del material de Ogre aplicado a los billboards o texturas de las partículas.

- `float width`
Ancho de cada partícula individual.

- `float height`
Alto de cada partícula individual.

- `bool emitting`
Controla si el emisor está generando partículas activamente en este momento.

- `bool active`
Controla la visibilidad y actualización general del sistema de partículas completo en la escena.