## Descripción
Clase que almacena los mensajes enviados de un tipo concreto, y los callbacks registrados para ese tipo de mensaje.

## Miembros
- `std::queue<std::shared_ptr<Message>> messages`  
Contiene los mensajes enviados en la iteración actual.

- `std::vector<std::function<void(std::shared_ptr<Message>)>> callbacks`  
Almacena los punteros a función que han de llamarse por cada mensaje encolado.

## Métodos
**Públicos**
- `void sendMessages()`  
Por cada mensaje contenido en la cola, llama a cada callback registrado pasando ese mensaje como parámetro. Al terminar con un mensaje lo elimina de la cola.

 - `void subscribeCallback(std::function<void(std::shared_ptr<Message>)> callback)`   
Añade `callback` al vector de callbacks.

- `void enqueueMessage(std::shared_ptr<Message> msg)`  
Añade el mensaje `msg` a la cola.
