El manejo de errores se hará a través de las siguientes clases
```cpp
struct Error {
    virtual std::string description() = 0;
};

template<typename T>
class ErrorOrType {
    bool isError;
    std::variant<Error, T> info;

public:
    ErrorOrType(Error err) : isError(true), info(err) {}
    ErrorOrType(T value) : isError(false), info(value) {}

    bool isError() {return isError; }
    Error getError() {return std::get<Error>(info); };
    Error getValue() {return std::get<T>(info); };
};
```

ErrorOrValue es una clase con variantes. De esta manera si no comprobamos primero que el error existe, se lanzará una excepción en tiempo de ejecución. Además, acceder a un valor sin usar `std::get` lanza un warning.

Si queremos crear errores específicos, podemos heredar de `Error` en vez de heredar de `ErrorOrValue,` implementando el método `description()`. Propongo dejar error como clase virtual pura y crear tipos de errores para el manejo. Un tipo útil para tener en el motor sería el StringError, para errores que solo necesitan descripción: 
```cpp
struct StringError {
    std::string errorDesc;
    std::string description() override { return errorDesc; }
}
```

Ahora una llamada a un método que devuelva error se ve así:
```cpp
//Este método lanza un error
ErrorOrType<int> fiveOrError() {
    ...
    if(...) return ErrorOrType<int>(StringError{"something bad has hapenned"});
    else return ErrorOrType<int>(5);
}

//Este método maneja un error pero no interrumpe el programa
void foo() {
    ErrorOrType<int> maybeFive = fiveOrError();

    if(maybeFive.isError()) {
        std::cout << "Five was not five\n Error: " << maybeFive.getError();
        return;
    }
    std::cout << "Five is " << maybeFive.getValue() << "!\n";
}
```

Como se pueden crear variantes de error, se pueden comparar errores con sus tipos para tratarlos de forma especial usando condicionales y `std::dynamic_cast`
```cpp
void foo() {
    ErrorOrType<int> maybeFive = fiveOrError();

    if(maybeFive.isError())
        if(std::dynamic_cast<CoolError>(maybeFive.getError())
            std::cout << "There was an error, but a very cool one!: " << maybeFive.getError();

        else 
            std::cout << "Five was not five\n Error: " << maybeFive.getError();

        return;
    }
    std::cout << "Five is " << maybeFive.getValue() << "!\n";
}
```
