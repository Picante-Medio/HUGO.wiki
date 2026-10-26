# ErrorOrType

## Descripción
`ErrorOrType` es una clase plantilla que representa el resultado de una función que puede producir un valor o un error. Almacena el valor o el error mediante `std::variant`, junto con un indicador que señala si el resultado es válido.

## Miembros 

### Privado
-   `std::variant<ErrorT, T> info`   
Almacena el error `ErrorT` o el valor `T`.

### Protegido
-   `bool error`   
Indica si el resultado es válido.

## Métodos
### Públicos
-   `explicit ErrorOrType(ErrorT err)`   
    Construye un objeto que contiene error.
-   `explicit ErrorOrType(T value)`   
    Construye un objeto que contiene valor válido.
-   `bool isError()`   
    Indica si el objeto tiene valor válido.
-   `inline ErrorT getError()`   
    Devuele el error almacenado.
-   `virtual inline T getValue()`   
    Devuelve el valor almacenado.

***

# ErrorOrVoid
```cpp
class ErrorOrVoid : public ErrorOrType<std::monostate>
```
## Descripción
`ErrorOrVoid` es una clase heredada de `ErrorOrrType` para las funciones que no devuelven ningún valor. 

## Métodos
### Públicos
- `inline ErrorOrVoid()`   
    Constructor por defecto, crea un objeto sin error.
- `inline ErrorOrVoid(StringError err)`   
    Construye un objeto con el mensaje de error.


***

# Error
```cpp
struct Error 
{
	virtual ~Error() = default;
	virtual std::string description() = 0;
};
```
## Descripción
Estructura utilizado para representar errores.
## Métodos
- `virtual std::string description() = 0`   
Metodo virtual que devuelve una descipción del error.

***

# StringError
```cpp
struct StringError : Error 
{
	std::string errorMessage;
	StringError(const std::string& error) : errorMessage(error) {};
	StringError() {};
	std::string description() override { return errorMessage; }
};
```
## Descripción
Tipo de `Error` que almacena un mensaje de error en forma de cadena de texto.
## Miembros
- `std::string errorMessage`   
Mensaje descriptivo del error.
### Métodos
-   `StringError(const std::string& error)`   
    Construye un error a partir de un mensaje.
-   `StringError()`   
    Constructor por defecto.
-   `std::string description()`    
    Devuelve el contenido de `errorMessage`.