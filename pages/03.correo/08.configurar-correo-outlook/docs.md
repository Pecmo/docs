---
title: 'Configurar tu correo en Outlook clásico para Windows'
menu: 'Outlook clásico para Windows'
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
  description: 'Configura una cuenta de Pecmo por IMAP y SMTP en Outlook clásico con conexión segura.'
---

## Resumen

Outlook clásico te permite enviar y recibir tus mensajes de Pecmo desde Windows. Esta guía corresponde a la aplicación que tiene la pestaña **Archivo** en la parte superior. Si no la ves, consulta [Nuevo Outlook](/docs/correo/configurar-correo-nuevo-outlook).

Antes de comenzar, verifica que el buzón ya existe y que puedes entrar a Webmail con su contraseña.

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

1. Abre Outlook clásico.
2. En la pestaña **Archivo**, selecciona **Agregar cuenta**.
3. Ingresa la dirección completa de tu correo.
4. Abre **Opciones avanzadas**, activa la opción de configuración manual y pulsa **Conectar**.
5. Selecciona **IMAP**, no Exchange ni Microsoft 365.

## Paso 2: Configura los servidores

Completa los datos de entrada y salida con la tabla anterior. En el método de cifrado selecciona **SSL/TLS** para los puertos 993 y 465.

No selecciones autenticación de contraseña segura (SPA) si aparece esa opción: Pecmo utiliza autenticación normal sobre una conexión cifrada.

Pulsa **Siguiente** y escribe la contraseña del correo cuando Outlook la solicite. Confirma que la conexión se complete.

## Paso 3: Revisa el servidor saliente si hay errores

Si Outlook no envía, abre **Archivo > Configuración de la cuenta** y selecciona la cuenta y sus opciones de servidor. En algunas versiones puedes acceder desde el panel de control de Windows, mediante **Correo (Microsoft Outlook)**.

Comprueba que SMTP requiere autenticación y utiliza las mismas credenciales que el servidor entrante. Conserva los puertos seguros de la tabla.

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

**Documentación de la aplicación:** [Guía oficial](https://support.microsoft.com/es-es/outlook/getstarted/add-an-email-account-to-outlook-for-windows).
