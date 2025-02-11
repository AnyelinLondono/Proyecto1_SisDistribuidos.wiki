| Código | Nombre| Actores | Precondiciones | Flujo | Flujo alternativo | Postcondiciones |
|------|-------|------|------|------|------|------|
| CU001 | Enviar correo | Permite al usuario enviar un correo ingresando los datos requeridos. | Usuario/Sistema | El usuario debe tener acceso a internet y una cuenta de correo válida. | 1. El usuario ingresa los datos del correo.<br> 2. El sistema valida la información.<br> 3. El sistema envía el correo.<br> 4. Se muestra un mensaje de confirmación. | 2 a. Si los datos son incorrectos, el sistema solicita correcciones.<br> 3a. Si el envío falla, se muestra un mensaje de error. | El correo es enviado correctamente o el usuario es notificado en caso de un fallo. | 


