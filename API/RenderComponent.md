# RenderComponent

## Descripción
Componente de render con la información de la malla y del material que tiene la entidad. 

## Miembros

#### Públicos
- `std::string meshName = "cube.mesh"`

    El nombre de la mesh asociada a la entidad. Se debe usar la extensión del archivo. 
- `std::string materialName = ""`

    El nombre del material asociado a la entidad. Es la string declarada en el archivo .material de Ogre.
- `bool isVisible = true`

    La visibilidad de la malla de la entidad.

## Métodos

#### Públicos

- `inline void setMeshName(const std::string& newMeshName)`

    Setter de _meshName_.
- `inline void setMaterialName(const std::string& newMaterialName)`

    Setter de _materialName_.
- `inline std::string getMeshName() const`

    Getter de _meshName_.
- `inline std::string getMaterialName() const`

    Getter de _materialName_.