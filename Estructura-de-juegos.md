# Estructura de la carpeta de un juego

Para hacer un juego en HUGO, la estructura de carpetas recomendada es la siguiente:
. \
├── *CMakeLists.txt* -> Fichero de compilación de cmake \
├── *build/* -> Archivos de generación del proyecto, creados por cmake (.vcxproj, CmakeFiles/, etc.) \
├── *bin/* -> Archivos compilados del código (motor, librería del juego, api de HUGO, etc.) \
├── *resources/* -> Archivos de audio, malla, textura, animaciones, etc. \
├── *chats/* -> Archivos "mapa" con la extensión .chat, generados por el plugin de Godot \
├── *GodotProject/* -> Proyecto de godot con el plugin HugoChatEditor instalado \
├── *hugo.config* -> Archivo de configuración del juego \
└── *src/* -> Código fuente del juego \
