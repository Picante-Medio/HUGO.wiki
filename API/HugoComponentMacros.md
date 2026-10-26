# HugoComponentMacros

## Descripción

Fichero con las macros necesarias para registrar de forma automatizada la información de los componentes en `ComponentFactory`.

## Macros

- `HCOMPONENT(COMPONENT_NAME)`

    Sirve para registrar en la fábrica de componentes un componente con el nombre `COMPONENT_NAME`.

- `SERIALIZED_MEMBER(TYPE, NAME)`
- `DEFAULT_SERIALIZED_MEMBER(TYPE, NAME, INIT_VALUE)`

    Sirven para registrar los nombres (`NAME`) de los parámetros de un componente y su tipo (`TYPE`) para que la fábrica sepa cómo construirlos. El segundo además les da un valor por defecto al construirlos (`INIT_VALUE`).

- `END_HCOMPONENT()`

    Sirve para indicar el fin de los parámetros de un componente.