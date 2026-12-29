---
title: 'Configurar tu correo en iPhone y iPad con Mail'
menu: 'Mail para iPhone y iPad'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - iphone
    - ipad
    - ios
    - imap
    - correo
metadata:
  description: 'Configura el correo de Pecmo en Apple Mail para iOS y iPadOS por IMAP.'
---

## Resumen

Puedes recibir y enviar tus mensajes de Pecmo desde la aplicación Mail incluida en iPhone y iPad. No hace falta crear otra cuenta de iCloud.

Ten a mano tu dirección completa y la contraseña de tu buzón.

## Datos de conexión

| Ajuste | Valor |
|---|---|
| Tipo de cuenta | IMAP |
| Servidor entrante | `srvdr.pecmo.com.mx` |
| Puerto IMAP | 993 |
| Seguridad IMAP | SSL/TLS |
| Servidor saliente (SMTP) | `srvdr.pecmo.com.mx` |
| Puerto SMTP | 465 |
| Seguridad SMTP | SSL/TLS |
| SMTP alternativo (si lo necesitas) | Puerto 587 con STARTTLS |
| Autenticación | Sí, con la dirección completa y contraseña del buzón |

Aunque tu correo sea `ventas@tudominio.com`, utiliza el hostname de Pecmo para ambos servidores. No sustituyas estos datos por los de Outlook, Gmail o iCloud. Si deseas usar `mail.tudominio.com`, verifica antes que el certificado del servicio de correo sea válido para ese nombre.

## Paso 1: Agrega la cuenta

1. Abre **Configuración** y busca **Apps > Mail > Cuentas de Mail**. En versiones anteriores, la ruta puede ser **Configuración > Mail > Cuentas**.
2. Pulsa **Agregar cuenta**.
3. Ingresa tu dirección si se solicita. Si no aparece Pecmo entre los proveedores, selecciona **Otra** o **Agregar otra cuenta > Cuenta de Mail**.
4. Completa tu nombre, el correo, la contraseña del buzón y una descripción, por ejemplo Pecmo.
5. Toca **Siguiente**.

## Paso 2: Configura IMAP y SMTP

Si Mail necesita datos adicionales, elige **IMAP**. En ambas secciones (correo entrante y saliente), escribe:

- Hostname: `srvdr.pecmo.com.mx`
- Usuario: tu correo completo.
- Contraseña: la contraseña del buzón.

Completa también usuario y contraseña del servidor saliente, aunque la pantalla los indique como opcionales.

Toca **Siguiente** y deja que Mail verifique la conexión. Si aparece una pregunta para continuar sin SSL, selecciona que no y revisa los datos en lugar de desactivar el cifrado. Guarda la cuenta con Mail activado.

## Paso 3: Comprueba los puertos

Si tienes problemas al enviar o recibir, abre la cuenta recién agregada desde Configuración. En los ajustes avanzados, confirma que el servidor entrante usa SSL y puerto 993. En la configuración del servidor SMTP principal, activa SSL, comprueba la autenticación mediante contraseña y el puerto 465.

Los nombres de los menús pueden variar según la versión de iOS o iPadOS.

## Comprobación final

- Envía un correo de prueba a otra dirección y comprueba que llega.
- Responde desde esa otra dirección y verifica que recibes el mensaje.
- Comprueba también el acceso a [Webmail](https://srvdr.pecmo.com.mx:2096).

## Si tienes problemas

- **Contraseña incorrecta:** verifica que escribes la dirección completa y la contraseña del buzón, no la de cPanel. Prueba primero desde Webmail.
- **Recibes, pero no puedes enviar:** confirma el servidor SMTP, el puerto, el cifrado y que la autenticación está habilitada. No mezcles el puerto 465 con STARTTLS ni el 587 con SSL/TLS implícito.
- **Advertencia de certificado:** comprueba que el hostname es exactamente `srvdr.pecmo.com.mx`. Si la advertencia continúa, no aceptes el certificado ni envíes credenciales; contacta a soporte.
- **No aparecen los mensajes:** comprueba que elegiste IMAP y espera a que termine la sincronización inicial.

## Artículos relacionados

- [Crear una cuenta de correo](/docs/correo/crear-cuenta-correo)
- [Acceder al Webmail](/docs/correo/acceder-por-webmail)
- [Diferencias entre IMAP y POP3](/docs/correo/entender-imap-pop3)
- [Cambiar la contraseña del buzón](/docs/correo/cambiar-contrasena-correo)

**Documentación de la aplicación:** [Guía oficial](https://support.apple.com/es-mx/102619).
