---
title: 'Configurar tu correo en el nuevo Outlook para Windows'
menu: 'Nuevo Outlook para Windows'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - outlook
    - windows
    - imap
    - correo
metadata:
  description: 'Agrega tu correo de Pecmo al nuevo Outlook mediante una cuenta IMAP.'
---

## Resumen

El nuevo Outlook para Windows tiene un diseño distinto de Outlook clásico. Si tu aplicación tiene una pestaña **Archivo**, utiliza la [guía de Outlook clásico](/docs/correo/configurar-correo-outlook).

Comprueba antes que tu dirección y contraseña funcionan en Webmail. No necesitas contratar un servicio de correo de Microsoft para utilizar el buzón de Pecmo mediante IMAP.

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

## Paso 1: Agrega una cuenta

1. Abre el nuevo Outlook y pulsa el engrane de **Configuración**.
2. En **Cuentas**, abre la sección de cuentas de correo electrónico.
3. Pulsa **Agregar cuenta** y escribe tu dirección completa.
4. Continúa con la configuración. Si el programa pregunta qué tipo de cuenta deseas, elige **IMAP**.

## Paso 2: Introduce los datos del servidor

Si la detección automática no funciona, busca la opción de configuración avanzada o manual en el asistente. Rellena los campos de entrada y salida según la tabla.

Si un campo permite un puerto por separado, introdúcelo en ese campo. Si solicita el nombre de usuario de IMAP o SMTP, usa tu dirección completa. Escribe la contraseña del buzón cuando se solicite.

Si la versión instalada no muestra una opción manual o no logra conectarse, no cambies a un tipo de cuenta incorrecto. Puedes utilizar [Outlook clásico](/docs/correo/configurar-correo-outlook) o [Thunderbird](/docs/correo/configurar-correo-thunderbird).

## Paso 3: Revisa los avisos del asistente

Microsoft puede ofrecer funciones respaldadas por su nube para cuentas de terceros. Revisa las condiciones y los avisos de sincronización que muestre la aplicación, especialmente si manejas correo empresarial confidencial. Si tu organización exige que el correo permanezca únicamente en el servidor y dispositivos autorizados, consulta sus reglas antes de aceptar.

Termina el asistente y espera a que aparezca la bandeja de entrada.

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

**Documentación de la aplicación:** [Guía oficial](https://support.microsoft.com/es-es/outlook/getstarted/add-an-email-account-to-outlook-for-windows) · [Información sobre la sincronización en la nube](https://support.microsoft.com/es-es/outlook/getstarted/sync-your-account-in-outlook-to-the-microsoft-cloud).
