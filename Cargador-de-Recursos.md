El cargador de mallas y animaciones del motor HUGO se encuentra en la clase `ConfigGenerator`, de la que se crea una instancia antes de inicializar el CORE del motor.

`ConfigGenerator` se encarga de recorrer recursivamente la carpeta `Resources/` a la altura de la raíz de los proyectos de los juegos y, con el contenido de esta, crea un archivo `resources.cfg` para la librería OGRE3D. Además, también crea un archivo `plugins.cfg` con los nombres de todos los plugins de OGRE3D que tiene como dependencia el motor.

Gracias a esta clase, los recursos de mallas, animaciones, texturas y materiales son registrados antes de la creación de la ventana cada ejecución.
