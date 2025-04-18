# Diseño

## Diseño pantallas Figma
https://www.figma.com/design/OnYgVFO4G9Sq1ehAZiaLd2/Roots?node-id=7-94

## Diagrama de Casos de Uso

![Diagrama de Casos de Uso](https://github.com/PUJ-ICM-2312/Roots/blob/main/Imageneswiki/casos_de_uso.png)
El actor principal es el **Usuario**, quien puede realizar varias acciones dentro del sistema.

### Casos de Uso Principales
- **Bienvenida:** Punto de entrada a la aplicación.
- **Inicio de Sesión:** Requerido para acceder a otras funcionalidades.
  - *Extiende a:* Publicar Inmueble, Pagar suscripción, Abrir Mapa.
- **Visualizar Inmuebles [Swipe]:** Permite a los usuarios ver diferentes propiedades y realizar diversas acciones:
  - **Guía al Inmueble**
  - **Chatear con Publicador**
  - **Obtener Información de Contacto**
  - **Compartir Inmueble**
  - **Agregar Favorito**

## Diagrama de Clases

![Diagrama de Clases](https://github.com/PUJ-ICM-2312/Roots/blob/main/Imageneswiki/clases.png)

Estructura de clases del sistema:

### Clases Principales
- **Usuario:** Contiene información del usuario, incluyendo credenciales, propiedades publicadas y favoritas.
- **Inmueble:** Representa las propiedades con atributos como dirección, precio, número de habitaciones y fotos.
- **Tarjeta:** Información de pago de los usuarios.
- **Tipo_Inmueble:** Define el tipo de propiedad (Apartamento, Casa, etc.).
- **Tipo_Publicacion:** Indica si la propiedad está en arriendo o venta.

### Relaciones
- Un **Usuario** puede tener múltiples **Inmuebles** y una relación con **Tarjeta**.
- Un **Inmueble** tiene un **Tipo_Inmueble** y un **Tipo_Publicacion**.

---