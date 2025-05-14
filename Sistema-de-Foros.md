# Sistema de Foros

## Propósito y Alcance

El Sistema de Foros en *Crónicas de Mérida* proporciona una plataforma de discusión integral donde los usuarios pueden participar en conversaciones organizadas a través de una estructura jerárquica de contenido. Este documento detalla la implementación técnica, estructura y funcionalidad del sistema de foros.

Para información sobre los roles de usuario y permisos que afectan el acceso al foro, consulta las secciones de [Gestión de Usuarios](#) y [Control de Acceso Basado en Roles](#).

## Arquitectura del Sistema

El Sistema de Foros sigue un patrón MVC típico con vistas, controladores e interacciones con la base de datos. Implementa un diseño responsivo de tres secciones con carga dinámica de contenido basada en las selecciones del usuario.

### Diagrama del Componente del Foro

![imagen](https://github.com/user-attachments/assets/1f2ea7ac-3ec1-40e5-bc8a-cb916e61dc23)

## Estructura de Contenido

![imagen](https://github.com/user-attachments/assets/5112e61e-570a-4e34-9eb2-62ef10a4ce3b)

El foro implementa una estructura jerárquica de tres niveles para organizar las discusiones:

| Entidad    | Descripción                                 | Tabla de Base de Datos |
|------------|---------------------------------------------|------------------------|
| Categorías | Unidades de organización de nivel superior  | `categorias`           |
| Temas      | Asuntos de discusión específicos dentro de categorías | `temas`      |
| Publicaciones | Contribuciones individuales de usuarios dentro de temas | `publicaciones` |
| Me Gusta   | Apreciación de los usuarios a publicaciones específicas | `me_gustas` |

## Implementación de la Interfaz de Usuario

La interfaz del foro se divide en tres secciones principales que se cargan dinámicamente y pueden ser redimensionadas por los usuarios:

![imagen](https://github.com/user-attachments/assets/64a23329-310e-4cd5-b13d-e8fdd45b66ba)

Diseño de tres secciones

1. Sección Categorías (izquierda): Enumera todas las categorías disponibles con controles de moderación para los administradores
1. Sección de temas (centro): muestra los temas dentro de la categoría seleccionada
1. Sección de publicaciones (derecha): muestra las publicaciones dentro del tema seleccionado

El diseño utiliza flexibilidad CSS y redimensionamiento impulsado por JavaScript para permitir a los usuarios ajustar el ancho de cada sección según su preferencia.

## Permisos Basados en Roles

El foro implementa un sistema de permisos basado en roles que determina qué acciones pueden realizar los usuarios:

| Rol          | Crear Categorías | Crear Temas | Crear Publicaciones | Eliminar Contenido Propio | Eliminar Cualquier Contenido | Alternar Permisos |
|--------------|------------------|-------------|---------------------|---------------------------|-----------------------------|-------------------|
| Visitante    | ❌               | ❌          | ❌                  | ❌                        | ❌                          | ❌                |
| Jugador      | ❌               | ✅          | ✅                  | ✅                        | ❌                          | ❌                |
| Moderador    | ❌               | ✅          | ✅                  | ✅                        | ✅                          | ✅                |
| Administrador| ✅               | ✅          | ✅                  | ✅                        | ✅                          | ✅                |

## Funcionalidad Principal

### Gestión de Categorías

Los administradores pueden:

- Crear nuevas categorías mediante un formulario sencillo.
- Eliminar categorías existentes (con confirmación).
- Alternar si los usuarios pueden crear temas dentro de las categorías.

### Gestión de Temas

Los usuarios (según los permisos) pueden:

- Ver temas dentro de una categoría.
- Crear nuevos temas (si está permitido para esa categoría).
- Eliminar sus propios temas.
- Alternar si los usuarios pueden publicar en sus temas.

Los moderadores y administradores pueden adicionalmente:

- Eliminar cualquier tema.
- Alternar los permisos de publicación para cualquier tema.

### Gestión de Publicaciones

Los usuarios (según los permisos) pueden:

- Ver publicaciones dentro de un tema.
- Crear nuevas publicaciones (si está permitido para ese tema).
- Eliminar sus propias publicaciones.
- Dar "Me Gusta" o quitar "Me Gusta" a publicaciones.

Los moderadores y administradores pueden:

- Eliminar cualquier publicación.
* Alternar permisos de publicación para cualquier tema

**Detalles de implementación**:

Listado de temas en 
``src/www/views/forum.php
54-94``
Formulario de creación de temas en 
``src/www/views/forum.php``
``98-114``
Registros de permisos 
``src/www/controladores/forum.php``
``30-36``

**Gestión de puestos**

Los usuarios (según los permisos) pueden:

* Ver publicaciones dentro de un tema
* Crear nuevas publicaciones (si está permitido para ese tema)
* Eliminar sus propias publicaciones
* Me gusta o me gustan las publicaciones

Los moderadores y administradores pueden:

* Eliminar cualquier publicación

Detalles de implementación:

Publicar listado en 
``src/www/views/forum.php``
``138-192``
Formulario de creación de publicaciones en 
``src/www/views/forum.php``
``195-209``
Funcionalidad similar/diferente en 
``src/www/controladores/forum.php``
``76-108``

## Esquema de base de datos


El sistema de foros se basa en cuatro tablas principales de bases de datos:

![imagen](https://github.com/user-attachments/assets/20082587-c73d-4bf3-80de-f32fd53bc8d7)

## Interacciones front-end

El sistema de foros incluye la funcionalidad de JavaScript para mejorar la experiencia del usuario:

1. Alternancia de sección: los usuarios pueden mostrar/ocultar la sección de categorías
1. Cambio de tamaño de la sección: los usuarios pueden ajustar el ancho de cada columna usando controladores de arrastre
1. Conmutación de formularios: Los formularios de creación de temas y publicaciones se pueden mostrar/ocultar

Estas características se implementan en el archivo que se incluye en la parte inferior de la vista del foro.

## Flujo de datos

![imagen](https://github.com/user-attachments/assets/fd8c9e0f-029d-4fca-a25d-d185d05e3090)

## Creación de contenido

El foro implementa formularios para crear nuevos contenidos en cada nivel de la jerarquía:

1. Creación de categorías: Formulario simple en la parte inferior de la sección de categorías (solo para administradores)
1. Creación de temas: Alternar formulario en la sección de temas con campos de título y contenido
1. Creación de publicaciones: Alternar formulario en la sección de publicaciones con el campo de contenido

Cada formulario se envía al punto de conexión del controlador adecuado para procesar la creación.

## Consideraciones de seguridad

El sistema de foros implementa varias medidas de seguridad:

1. Saneamiento de entradas: todo el contenido mostrado se procesa para evitar ataques XSShtmlspecialchars()
1. Comprobaciones de permisos: el acceso a la funcionalidad está restringido en función de los roles de usuario
1. Diálogos de confirmación: Las acciones destructivas (como la eliminación) requieren confirmación
1. Instrucciones preparadas: todas las consultas de base de datos utilizan instrucciones preparadas PDO para evitar la inyección de código SQL

## Puntos de Integración

El sistema de foros se integra con otras partes de la aplicación:

1. Administración de usuarios: Los roles de usuario determinan los permisos de acceso al foro
1. Sistema de autenticación: el estado de inicio de sesión del usuario afecta a las acciones disponibles
1. Enrutamiento de núcleo: Se accede al foro a través del router principal a través del parámetro "pag=forum"