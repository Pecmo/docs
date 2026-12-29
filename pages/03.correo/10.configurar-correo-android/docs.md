---
title: 'Configurar tu correo en Android con Gmail'
menu: 'Gmail para Android'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - android
    - gmail
    - imap
    - correo
metadata:
  description: 'Añade una cuenta de correo de Pecmo a Gmail para Android utilizando IMAP y SMTP seguros.'
---

## Resumen

La aplicación Gmail de Android permite agregar direcciones de otros proveedores, incluido Pecmo. Puedes consultar tu correo empresarial sin crear otra dirección de Gmail.

Necesitas la aplicación Gmail actualizada, tu dirección de correo completa y su contraseña.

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

## Paso 1: Agrega tu dirección

1. Abre Gmail en tu teléfono o tablet.
2. Toca la imagen de tu perfil, en la esquina superior derecha.
3. Elige **Agregar otra cuenta**.
4. Selecciona **Otra** (Other).
5. Introduce la dirección de Pecmo.
6. Elige **Personal (IMAP)** y escribe la contraseña.

## Paso 2: Configura el servidor entrante

Escribe `srvdr.pecmo.com.mx` como servidor IMAP. Si Gmail muestra los campos avanzados, configura el puerto 993 y la seguridad SSL/TLS.

El nombre de usuario debe ser toda tu dirección de correo.

## Paso 3: Configura el servidor saliente

Usa también `srvdr.pecmo.com.mx` para SMTP y habilita la opción de inicio de sesión si aparece. Verifica el puerto 465 con SSL/TLS o el 587 con STARTTLS.

Continúa y elige las opciones de sincronización y notificaciones que prefieras.

## Paso 4: Personaliza la cuenta

Escribe un nombre para identificar la cuenta y el nombre que deseas que aparezca al enviar mensajes. Una vez creada, selecciona tu perfil para cambiar entre tus diferentes buzones.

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

**Documentación de la aplicación:** [Guía oficial](https://support.google.com/mail/answer/6078445?co=GENIE.Platform%3DAndroid&hl=es-419).
