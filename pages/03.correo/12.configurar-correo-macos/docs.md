---
title: 'Configurar tu correo en macOS con Apple Mail'
menu: 'Mail para macOS'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - macos
    - apple-mail
    - imap
    - correo
metadata:
  description: 'Agrega el buzón de Pecmo a la aplicación Mail de tu Mac con IMAP y SMTP.'
---

## Resumen

Apple Mail, la aplicación de correo de macOS, permite administrar el buzón de Pecmo junto a otras cuentas. Esta guía corresponde a Mail, no a Outlook para Mac.

Antes de empezar, confirma que tu buzón está activo y puedes entrar a Webmail.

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

## Paso 1: Agrega tu buzón

1. Abre **Mail** en tu Mac.
2. En la barra de menús, selecciona **Mail > Agregar cuenta**.
3. Elige **Otra cuenta de Mail** (u Otra cuenta de correo) y continúa.
4. Ingresa tu nombre, dirección de correo completa y contraseña.
5. Pulsa **Iniciar sesión**.

## Paso 2: Introduce los servidores

Si Mail no detecta automáticamente el servicio, mostrará los campos de configuración de cuenta. Elige **IMAP** y utiliza `srvdr.pecmo.com.mx` para el servidor entrante y saliente. Completa el nombre de usuario con la dirección de correo completa.

Si aparecen campos de puerto y seguridad, usa los valores de la tabla anterior.

Continúa, selecciona Mail si se muestra la lista de aplicaciones disponibles y termina el asistente.

## Paso 3: Verifica los ajustes de servidor

Si la conexión no funciona, abre **Mail > Configuración > Cuentas** (en algunas versiones: **Preferencias > Cuentas**).

Selecciona el correo de Pecmo y abre **Configuración del servidor**. Si Mail administra los ajustes de conexión automáticamente y ha elegido valores incorrectos, desactiva esa opción para introducirlos manualmente.

Verifica SSL/TLS, los puertos 993 y 465 y la autenticación mediante contraseña. Para el servidor saliente, confirma que la cuenta SMTP elegida corresponde a Pecmo.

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

**Documentación de la aplicación:** [Guía oficial](https://support.apple.com/es-mx/guide/mac-help/mh35565/27/mac/27).
