# HStringUtils

## Descripción

Clase de utilidades estáticas para realizar operaciones comunes sobre string. Proporciona funciones auxiliares para dividir cadenas utilizando un delimitador y para transferir el contenido de una cadena vaciando la original.

Su propósito es centralizar operaciones frecuentes de manipulación de texto y evitar la repetición de lógica en distintas partes del motor.

## Métodos

### Públicos

- `static std::vector<std::string_view> split(...)`

  ```cpp
  static std::vector<std::string_view> split(
      std::string_view str, // Cadena a dividir
      char delim            // Carácter delimitador
  );
  ```

  Divide una cadena en múltiples fragmentos utilizando el carácter especificado como separador. Devuelve un vector de `std::string_view` que referencia directamente las subcadenas originales, evitando copias de memoria y mejorando el rendimiento.

- `static std::string killSwitch(...)`

  ```cpp
  static std::string killSwitch(
      std::string& str // Cadena cuyo contenido se transferirá
  );
  ```

  Devuelve una copia del contenido actual de la cadena proporcionada y, posteriormente, vacía la cadena original. Resulta útil cuando se desea consumir o transferir temporalmente el contenido de una cadena garantizando que esta quede limpia tras la operación.
