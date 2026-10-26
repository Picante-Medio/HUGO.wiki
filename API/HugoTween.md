# ITween

## Descripción
Clase base para que TweenComponent tenga una lista abstracta a punteros de ITween

## Miembros

#### Públicos
- `virtual HUGO::ErrorOrType<bool> tweenParameter(HUGO::IScene& scene, HUGO::Float dt) = 0`

    Método abstracto que interpola un parámetro del componente de una entidad dentro de scene. Se le pasa el delta del frame.

# Tween\<ClassType, InterpType> : ITween

## Descripcion
Objeto que está contenido dentro de la lista de TweenComponent, y que es utilizado por TweenSystem. Su función principal es interpolar el parámetro de un componente, de un valor A a un valor B, siguiendo un método de interpolación de HugoEasings.

**ClassType:** Componente cuyo parámetro se va a retocar.

**InterpType:** El tipo de objeto que el Tween va a interpolar (ej: float, int, Quaternion, Vector3...). Se puede usar con cualquier tipo siempre y cuando tenga operadores de ***multiplicación por escalar*** y de ***suma con el mismo tipo***.
    
## Miembros

#### Privados
- `InterpType ClassType::* m_parameterMemberPt`

    Puntero a parámetro miembro del componente que se está retocando.
- `EntityID m_componentEntity`

    Entidad a la que se le está retocando el componente.
- `InterpType m_from`

    Valor desde el que comienza la interpolación del parámetro del componente.
- `InterpType m_to`

    Valor en el que termina la interpolación del parámetro del componente.
- `HUGO::Float m_totalTime`

    Duración de la interpolación del Tween.
- `HUGO::Float m_currentTime`

    Tiempo actual de la interpolación.
- `EasingType m_easingType`

    Objeto de tipo HugoEasings, que controla el tipo de interpolación del Tween. Es de tipo templatizado ya que Tween se declara dentro de TweenFactory\<EasingType>. Para más información, ver TweenFactory.

#### Públicos
- `inline Tween(ClassType& componentToTween, InterpType ClassType::* parameterMemberPt, InterpType from, InterpType to, HUGO::Float time)`
    Constructor

- `HUGO::ErrorOrType<bool> tweenParameter(HUGO::IScene& scene, HUGO::Float dt)`
    
    Interpola un parámetro del componente de una entidad dentro de scene. Se le pasa el delta del frame. Se usan los parámetros de Tween para todo ello.

# TweenFactory\<EasingType>
## Descripción
Factoría que crea y devuelve un ITween con los parámetros para la interpolación del parámetro del componente de una entidad.

## Miembros
#### Públicos

- `static std::shared_ptr<ITween> makeTween<ClassType, InterpType>(ClassType& componentToTween, InterpType ClassType::* parameterMemberPt, InterpType from, InterpType to, HUGO::Float time)`

    Método de la factoría que crea el Tween y lo devuelve. Se usa para añadir ITweens a la lista de Tweens de TweenComponent.