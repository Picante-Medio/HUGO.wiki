## Descripción
Struct vacío. El usuario debe proveer la implementación para cada tipo de mensaje que quiera utilizar.

# MessageHandler
## Descripción
Clase encargada de proveer de un ID único a cada tipo de mensaje creado.

## Métodos
**Privados**
- `static inline MsgID MSGCounter()`  
Contiene una variable estática que sirve de contador. Cada vez que se invoca, devuelve el valor del contador como ID y aumenta en uno la cuenta.

**Públicos**
- `template <typename T> static inline MsgID getMsgID()`  
Devuelve el ID para el tipo de mensaje `<T>`. Contiene la variable estática `id` que se inicializa llamando a `MSGCounter()`.
