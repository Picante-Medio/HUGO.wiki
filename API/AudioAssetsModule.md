# AudioAssetsModule

## Descripción

Módulo singleton encargado de gestionar de forma centralizada todos los recursos de audio del motor. Permite registrar archivos de sonido mediante escaneo automático de directorios, asignar identificadores únicos a cada recurso y consultar posteriormente la información asociada a través de nombres o IDs.

Además, proporciona herramientas de depuración para verificar el estado de los recursos registrados y generar informes detallados sobre los archivos de audio disponibles.

## Miembros

### Privados

- `std::unordered_map<std::string, std::shared_ptr<AudioAssetInfo>> nameToAsset`
  Mapa que asocia el nombre lógico de cada recurso de audio con su información completa.

- `std::unordered_map<HUGO::AudioID, std::string> idToName`
  Mapa inverso que permite localizar un recurso a partir de su identificador único.

- `std::string basePath`
  Ruta base utilizada para localizar y registrar archivos de audio.

- `HUGO::AudioID nextID`
  Contador interno utilizado para generar identificadores únicos para cada recurso registrado.

- `std::vector<std::string> supportedExtensions`
  Lista de extensiones de archivo soportadas durante el escaneo automático de recursos.

- `static std::unique_ptr<AudioAssetsModule> instanceInternal`
  Instancia interna utilizada para implementar el patrón Singleton.

## Métodos

### Privados

- 
  ```cpp
  bool isSupportedAudioFile(
      const std::string& filename // Nombre del archivo
  ) const;
  ```
  Comprueba si un archivo posee una extensión compatible con el sistema de audio.

- 
  ```cpp
  std::string generateName(
      const std::string& relativePath // Ruta relativa del recurso
  ) const;
  ```
  Genera automáticamente un nombre lógico para un recurso de audio a partir de su ruta relativa, eliminando directorios, extensiones y normalizando el texto a minúsculas.

- 
  ```cpp
  void scanDirectoryRecursive(
      const std::string& currentPath, // Directorio actual
      const std::string& relativeRoot // Directorio raíz del escaneo
  );
  ```
  Recorre recursivamente un directorio registrando todos los archivos de audio compatibles encontrados en la jerarquía de carpetas.
---
### Públicos

- 
  ```cpp
  ~AudioAssetsModule();
  ```
  Destructor del módulo. Libera todos los recursos registrados y limpia las estructuras internas.

- 
  ```cpp
  static AudioAssetsModule& instance();
  ```
  Devuelve la instancia global del módulo.

- 
  ```cpp
  static void destroyInstance();
  ```
  Destruye explícitamente la instancia singleton y libera toda la memoria asociada.

#### Registro de recursos

- 
  ```cpp
  HUGO::AudioID registerAudio(
      const std::string& name,     // Nombre lógico del recurso
      const std::string& filepath  // Ruta relativa o absoluta del archivo
  );
  ```
  Registra un archivo de audio y le asigna un identificador único. Si el recurso ya existe, devuelve el identificador previamente registrado.

- 
  ```cpp
  size_t scanAndRegisterAll();
  ```
  Escanea recursivamente el directorio base y registra automáticamente todos los archivos compatibles encontrados.

  Al finalizar genera un archivo de depuración con el listado completo de recursos detectados.

- 
  ```cpp
  void clear();
  ```
  Elimina todos los recursos registrados y reinicia los contadores internos.

#### Consulta de recursos

- 
  ```cpp
  AudioAssetInfo* getAsset(
      const std::string& name // Nombre del recurso
  ) const;
  ```
  Obtiene la información asociada a un recurso utilizando su nombre lógico.

- 
  ```cpp
  AudioAssetInfo* getAsset(
      HUGO::AudioID id // Identificador del recurso
  ) const;
  ```
  Obtiene la información asociada a un recurso utilizando su identificador único.

- 
  ```cpp
  HUGO::AudioID getID(
      const std::string& name // Nombre del recurso
  ) const;
  ```
  Devuelve el identificador asociado al recurso indicado.

- 
  ```cpp
  std::vector<std::string> getAllNames() const;
  ```
  Devuelve una lista con los nombres de todos los recursos registrados.

- 
  ```cpp
  bool exists(
      const std::string& name // Nombre del recurso
  ) const;
  ```
  Comprueba si existe un recurso registrado con el nombre indicado.

- 
  ```cpp
  bool exists(
      HUGO::AudioID id // Identificador del recurso
  ) const;
  ```
  Comprueba si existe un recurso registrado con el identificador indicado.

- 
  ```cpp
  size_t size() const;
  ```
  Devuelve el número total de recursos de audio actualmente registrados.

#### Configuración

- 
  ```cpp
  void setBasePath(
      const std::string& path // Ruta base de recursos
  );
  ```
  Define la ruta raíz desde la que se realizarán los procesos de escaneo y registro automático.

- 
  ```cpp
  const std::string& getBasePath() const;
  ```
  Devuelve la ruta base actualmente configurada.

#### Depuración

- 
  ```cpp
  bool saveToDebugFile(
      const std::string& filename = "AudioAssetsDebug.log"
  ) const;
  ```
  Genera un informe de depuración con todos los recursos registrados, sus identificadores, rutas y estado de existencia en disco.

  El archivo generado incluye además un resumen estadístico de los recursos encontrados y los posibles archivos faltantes.
  
  El archivo tiene el siguiente formato: 
    ``` log
    AUDIO ASSETS DEBUG
    ========================================
    Generated: Apr 12 2026 22:40:15
    Base Path: ../Resources/audios/
    Total Assets: 2
    ========================================

    1. lucky
    ID: 0
    Path: ../Resources/audios//music\lucky.mp3
    SUCCESS

    2. risa
    ID: 1
    Path: ../Resources/audios//sfx\risa.wav
    SUCCESS

    ========================================
    SUMMARY
    ========================================
    Total Assets: 2
    Files Found: 2
    Files Missing: 0
    ========================================
    ```
    Dicho módulo se inicializa en ```Core```. 
