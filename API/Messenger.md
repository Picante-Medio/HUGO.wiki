## Descripción
Clase contenedora de los [[canales|Channel]] de mensajería, encargada de almacenar en dichos canales los mensajes enviados y sus callbacks asociados.

## Miembros
- `std::array<Channel, MAX_MESSAGES> channels`  
Array que almacena todos los canales de mensajería existentes, hasta un máximo de MAX_MESSAGES.

- `std::unordered_set<MsgID> activeChannels`  
Conjunto que contiene los IDs de aquellos canales en los que se ha enviado un mensaje en la iteración actual. De esta forma se evita hacer llamadas a canales que no han tenido cambios.

## Métodos
**Privados**
- `void internalEnqueue(MsgID msgID, std::shared_ptr<Message> m)`  
Encola un mensaje en el canal correspondiente y añade ese canal al conjunto de canales activos.

- `void internalSubscribe(MsgID msgID, std::function<void(std::shared_ptr<Message>)> callback)`    
Registra un callback asociado a un tipo de mensaje.

**Públicos**
- `void subscribe(std::function<void(std::shared_ptr<Message>)> callback)`  
Obtiene el tipo de mensaje que espera `callback` y llama a `internalSubscribe` para registrarlo.

- `void enqueue(const TMessage& msg)`  
Obtiene el ID del tipo de mensaje de `msg` y llama a `internalEnqueue` para encolarlo.

- `void sendAll()`  
Delega en los canales enviar cada mensaje encolado, tras lo cual vacía el conjunto de canales activos.
