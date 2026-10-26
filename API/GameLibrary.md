# Descripción
Clase que representa la instancia de la librería dinámica del juego una vez cargada. Cabe destacar que en el archivo `GameLibrary.cpp` existen las siguientes definiciones que se emplean para manejar su implementación:

```cpp
#if defined(_WIN32) || defined(_WIN64)
    #include <windows.h>
    #define LIBRARY_HANDLE HMODULE
    #define LOAD_DYNAMIC_LIBRARY(path) LoadLibraryA(path.c_str())
    #define CLOSE_DYNAMIC_LIBRARY(handle) FreeLibrary(handle)
#else
    #include <dlfcn.h>
    #define LIBRARY_HANDLE void*
    #define LOAD_DYNAMIC_LIBRARY(path) dlopen(path.c_str(), RTLD_NOW)
    #define CLOSE_DYNAMIC_LIBRARY(handle) dlclose(handle)
#endif

struct HUGO::GameLibrary::Impl{
    LIBRARY_HANDLE gameHandle = nullptr;
};
```

# Miembros y métodos

## Privados

- `Impl *pImpl`:

    Puntero a la estructura que contiene el manejador de la librería del juego.

## Públicos

- `GameLibrary()`:

    Constructora por defecto de la clase `GameLibrary`, inicializa `pImpl` a `nullptr`.

- `GameLibrary(const std::string& gameLibraryName)`:

    Constructora de la clase `GameLibrary` que cuenta con el nombre de la librería a cargar, inicializa el miembro `gameHandle` de `pImpl` al resultado de la operación de cargar la librería dinámica de nombre dado.

- `~GameLibrary()`:

    Destructora de la clase `GameLibrary`. Descarga la librería dinámica si `pImpl` es distinto de `nullptr`.

