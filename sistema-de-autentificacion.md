# Sistema de Autenticación

Este documento detalla los mecanismos de autenticación en la aplicación *Crónicas de Mérida*, cubriendo el inicio de sesión de usuarios, la creación de cuentas y los flujos de restablecimiento de contraseñas. Para información sobre los permisos basados en roles después de la autenticación, consulta la sección [Control de Acceso Basado en Roles](https://deepwiki.com/ManuelJDonoso/Proyecto_daw/3.1-role-based-access-control).

## Descripción General

El sistema de autenticación maneja tres procesos principales:

1. Inicio de sesión de usuarios con nombre de usuario y contraseña.
2. Creación de cuentas con validación de formularios.
3. Recuperación de contraseñas mediante token enviado por correo electrónico.

Estos procesos trabajan conjuntamente para asegurar el acceso a la aplicación mientras proporcionan opciones de gestión de cuentas amigables para el usuario.

![imagen](https://github.com/user-attachments/assets/9bae03a8-3a0d-43b0-8e7e-2d0deea02424)

## Proceso de Inicio de Sesión

El formulario de inicio de sesión proporciona el punto de entrada para que los usuarios existentes se autentiquen y accedan a la aplicación.

### Interfaz del Formulario de Inicio de Sesión

La interfaz de inicio de sesión incluye:

- Campo de entrada para el nombre de usuario.
- Campo de entrada para la contraseña.
- Botón de envío.
- Enlaces para recuperación de contraseña y creación de cuenta.

![imagen](https://github.com/user-attachments/assets/f7142167-12e5-4ac7-91db-33cec49de381)


El formulario de inicio de sesión realiza una solicitud POST al controlador de inicio de sesión con los siguientes parámetros:

- `usuario`: Entrada del nombre de usuario.
- `pass`: Entrada de la contraseña.

    Acción del formulario: ./controllers/login.php
    Método: POST

## Creación de Cuenta

Los nuevos usuarios pueden crear cuentas a través del formulario de creación de cuenta. La validación del lado del cliente garantiza la integridad de los datos antes del envío.

### Validación de Creación de Cuenta

El formulario de creación de cuenta implementa validación en JavaScript que:

1. Verifica que todos los campos estén completos.
2. Confirma que las contraseñas coincidan.
3. Asegura que se acepten los términos y condiciones.

![imagen](https://github.com/user-attachments/assets/9ad2d47b-5b22-499b-83f0-169d29d279f6)

El script de validación evita el envío del formulario si alguna de estas condiciones falla, proporcionando mensajes de error apropiados para guiar al usuario.

## Sistema de Recuperación de Contraseña

El flujo de recuperación de contraseña proporciona un método seguro para que los usuarios restablezcan su contraseña cuando la olvidan.

### Flujo de Recuperación de Contraseña

![imagen](https://github.com/user-attachments/assets/8a417dc1-ceb2-4250-893f-19e6c964fc9e)

1. El usuario accede al formulario de recuperación de contraseña.
2. El usuario ingresa su dirección de correo electrónico.
3. El sistema verifica que el correo electrónico exista en la base de datos.
4. Si es válido, se genera un token único y se almacena con un tiempo de expiración.

El proceso de recuperación de contraseña genera un token seguro utilizando la función `random_bytes()` de PHP, convertido a hexadecimal. Este token se almacena en el campo `reset_token` de la tabla `usuarios`, junto con una marca de tiempo de expiración en el campo `token_expiracion`.

### Finalización del Restablecimiento de Contraseña

![imagen](https://github.com/user-attachments/assets/3ecda57d-2a5c-49ab-b745-ff4a56e54b37)


1. El usuario hace clic en el enlace del correo electrónico de recuperación, que contiene el token de restablecimiento.
2. El sistema valida el token y verifica su expiración.
3. Si es válido, se presenta al usuario un formulario para ingresar una nueva contraseña.
4. Después del envío, la contraseña se actualiza y el token se elimina.

El formulario de restablecimiento de contraseña verifica si el token es válido buscando un usuario con un token coincidente que no haya expirado.

## Consideraciones de Seguridad

El sistema de autenticación implementa varias prácticas recomendadas de seguridad:

1. Restablecimiento de contraseña basado en tokens: Utiliza tokens criptográficamente seguros para los restablecimientos de contraseña.
2. Expiración programada: Los tokens de restablecimiento expiran después de un período definido para evitar su uso indebido.
3. Validación del lado del cliente: Mejora la experiencia del usuario y reduce las solicitudes innecesarias al servidor.
4. Validación del lado del servidor: Garantiza la integridad de los datos y la seguridad en el servidor.

---