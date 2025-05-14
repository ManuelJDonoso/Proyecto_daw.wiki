## Arquitectura del Sistema

El sistema sigue una arquitectura MVC simplificada:

- **Modelo**: Manejo de datos y lógica de negocio.
- **Vista**: Interfaz de usuario y presentación.
- **Controlador**: Gestión de las solicitudes y coordinación entre modelo y vista.

El archivo `index.php` actúa como enrutador central, dirigiendo las solicitudes basadas en el parámetro `pag`.