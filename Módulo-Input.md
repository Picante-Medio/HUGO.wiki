# Gestor de Input con acciones
La clase Input es un gestor de entrada que permite el registro de **acciones**. Llamamos **acción** a un conjunto de teclas, representadas por una string, por ejemplo, la acción "WalkRight" podría encapsular las teclas 'D' y 'Flecha derecha'

Para registrar una acción se puede usar los siguientes métodos:
```cpp
void registerAction(std::string actionName, std::vector<HUGO::KeyCode> keys);
void registerAction(std::string actionName, HUGO::KeyCode key);
void addKeyToAction(std::string actionName, HUGO::KeyCode key);
```

`HUGO::KeyCode` es un enum que encapsula el enum SDLK, de SDL.

Para comprobar el estado de una acción o tecla se pueden usar los siguientes métodos:
```cpp
bool isKeyPressed(HUGO::KeyCode key);
bool isMouseButtonPressed(HUGO::MouseCode button);
bool isActionPressed(std::string action);

bool wasKeyJustPressed(HUGO::KeyCode key);
bool wasMouseButtonJustPressed(HUGO::MouseCode button);
bool wasActionJustPressed(std::string action);

bool wasKeyJustReleased(HUGO::KeyCode key);
bool wasMouseButtonJustReleased(HUGO::MouseCode button);
bool wasActionJustReleased(std::string action);
```

Todos estos métodos tienen un equivalente en la clase de la escena. Todas las escenas reciben una referencia al módulo de Input cuando son creadas.
