# Descripción
Módulo a modo de singleton que inicializa y destruye la instancia de `MiniAudioEngine`, necesaria para reproducir sonido en la librería `MiniAudio`.

# Miembros y métodos

## Privados

- `std::unique_ptr<ma_engine> m_maEngine`:

    Puntero a la `MiniAuidoEngine` proporcionada por la librería `MiniAudio`.

- `MiniaudioModule()`:
    
    Constructor de la clase `MiniAuidoModule`. Inicializa puntero `m_maEngine` con el método `ma_engine_init` de `MiniAuido`.

- `static std::unique_ptr<MiniaudioModule> instanceInternal`:

    Instancia estática de la clase protegida como miembro privado.

## Públicos

- `static MiniaudioModule& instance()`:
    
    Devuelve una referencia al valor al que apunta `instanceInternal`.

- `static void destroyInstance()`:

    Resetea el puntero `instanceInternal`, borrando la instancia actual de `MiniAuidoModule`.

- `~MiniaudioModule()`:

    Destruye la instancia de `MiniAudioEngine` con el método `ma_engine_uninit` de `MiniAuido`.

- `ma_engine& getMiniaudioEngine()`:

    Devuelve una referencia al valor al que apunta `m_maEngine`.
