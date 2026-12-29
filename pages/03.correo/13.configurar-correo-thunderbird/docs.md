---
title: 'Configurar tu correo en Mozilla Thunderbird'
menu: 'Mozilla Thunderbird'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - thunderbird
    - windows
    - macos
    - linux
    - imap
metadata:
  description: 'Agrega un buzón de Pecmo a Thunderbird con configuración manual segura.'
---

## Resumen

Thunderbird es un cliente de correo disponible para Windows, macOS y Linux. Puedes utilizarlo para gestionar tu correo de Pecmo mediante IMAP y SMTP.

Necesitas Thunderbird instalado, una cuenta de correo activa y su contraseña.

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

## Paso 1: Agrega una cuenta de correo

1. Abre Thunderbird.
2. Si es la primera vez que lo utilizas, inicia el asistente de cuentas. Si ya tienes un buzón, abre el menú y busca la opción de agregar una cuenta de correo existente. También puedes localizarla desde **Configuración de cuentas > Operaciones sobre la cuenta**.
3. Escribe tu nombre, dirección completa y contraseña.
4. Pulsa **Continuar**.

## Paso 2: Ajusta la configuración manual

Thunderbird intentará identificar los servidores automáticamente. Elige **Configurar manualmente** si no encuentra los datos o si propone otros valores.

Rellena los servidores, puertos y seguridad según la tabla. Para entrada selecciona **IMAP**, y para salida selecciona **SMTP**.

En ambos servidores elige **Contraseña normal** como método de autenticación, sobre SSL/TLS, y escribe tu correo completo como usuario.

## Paso 3: Comprueba y guarda

1. Pulsa el botón para volver a probar la configuración (Re-test).
2. Si los ajustes se validan, pulsa **Hecho** o **Finalizar**.
3. Espera a que Thunderbird sincronice tus carpetas.

Si necesitas corregir los datos después, abre **Configuración de cuentas**, selecciona el buzón y revisa **Configuración del servidor**. Para el envío, busca **Servidor de salida (SMTP)** y verifica que se esté utilizando el servidor de Pecmo asociado a tu cuenta.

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

**Documentación de la aplicación:** [Guía oficial](https://support.mozilla.org/en-US/kb/manual-account-configuration).
