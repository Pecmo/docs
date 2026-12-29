---
title: 'Diferencias entre IMAP y POP3'
menu: 'IMAP y POP3'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - imap
    - pop3
    - smtp
    - correo
metadata:
  description: 'Elige cómo consultar tus mensajes y configura una conexión segura con Pecmo.'
---

## Resumen

IMAP y POP3 son dos protocolos para recibir correo. SMTP se utiliza para enviarlo. Recomendamos IMAP para la mayoría de los clientes de Pecmo.

## ¿Qué protocolo debes elegir?

| Característica | IMAP | POP3 |
|---|---|---|
| Mensajes y carpetas | Permanecen en el servidor y se sincronizan | Se descargan al dispositivo |
| Varios dispositivos | Sí, es la opción más práctica | No sincroniza carpetas ni cambios entre equipos |
| Almacenamiento | Consume espacio del buzón | Depende de si la aplicación conserva copias en el servidor |

Con IMAP, si eliminas un mensaje en tu aplicación, normalmente también se elimina del servidor. Con POP3, según la configuración, los mensajes descargados pueden dejar de estar disponibles en Webmail o en otros equipos. No cambies a POP3 solo para liberar espacio sin respaldar tus mensajes.

## Datos de conexión de Pecmo

Usa el hostname del servidor como opción recomendada, tanto para recibir como para enviar correo.

| Ajuste | Valor |
|---|---|
| Servidor de entrada y salida | `srvdr.pecmo.com.mx` |
| IMAP | Puerto 993, SSL/TLS |
| POP3 | Puerto 995, SSL/TLS |
| SMTP | Puerto 465, SSL/TLS |
| SMTP alternativo | Puerto 587, STARTTLS |
| Autenticación SMTP | Activada |
| Nombre de usuario | Tu dirección de correo completa |
| Contraseña | La contraseña del buzón |

**Importante:** el hostname es distinto de tu dirección de correo. Puedes usar `ventas@tudominio.com` aunque los servidores de conexión sean `srvdr.pecmo.com.mx`.

Si deseas utilizar `mail.tudominio.com`, asegúrate de que el certificado presentado por el servicio de correo sea válido para ese nombre. Si no tienes SSL para ese nombre, conserva el hostname de Pecmo. No desactives la validación de certificados.

## ¿Cómo verificar la configuración?

En cPanel, entra a **Cuentas de correo electrónico**, busca tu buzón y pulsa **Conectar dispositivos** (Connect Devices). Consulta los datos de configuración segura.

## Artículos relacionados

- [Entrar a tu correo desde Webmail](/docs/correo/acceder-por-webmail)
- [Consultar y liberar espacio de correo](/docs/correo/liberar-espacio-correo)
