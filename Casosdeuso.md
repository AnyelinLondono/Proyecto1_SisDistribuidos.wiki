| Código | Nombre| Actores | Precondiciones | Flujo | Flujo alternativo | Postcondiciones |
|------|-------|------|------|------|------|------|
| CU001 | Enviar correo | Permite al usuario enviar un correo ingresando los datos requeridos. | Usuario/Sistema | El usuario debe tener acceso a internet y una cuenta de correo válida. | 1. El usuario ingresa los datos del correo. 
2. El sistema valida la información.
3. El sistema envía el correo. 
4. Se muestra un mensaje de confirmación. | 2 a. Si los datos son incorrectos, el sistema solicita correcciones./ 3a. Si el envío falla, se muestra un mensaje de error. | El correo es enviado correctamente o el usuario es notificado en caso de un fallo. | 
| CU002 | Validar dirección de correo | La aplicación valida que el destinatario tenga un formato de correo electrónico válido antes del envío. | Sistema | El usuario ha ingresado la dirección del destinatario. | 1. El sistema recibe la dirección ingresada y valida el formato del correo. / 3. Si el formato es válido, continúa con el envío. | 3a. Si el formato no es válido, el sistema notifica al usuario y solicita una dirección válida. | Se valida la dirección del destinatario o se notifica un error. | 
