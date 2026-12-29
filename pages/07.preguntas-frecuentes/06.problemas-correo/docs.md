---
title: '¿Por qué no puedo enviar o recibir correos?'
menu: 'Problemas de correo'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Preguntas frecuentes
  tag:
    - correo
    - diagnostico
    - smtp
    - imap
    - webmail
metadata:
  description: 'Diagnostica problemas de envío y recepción en tu buzón de Pecmo y verifica la configuración segura.'
---

## Respuesta rápida

La primera comprobación es entrar a [Webmail de Pecmo](https://srvdr.pecmo.com.mx:2096) y realizar una prueba de envío y recepción. Así puedes distinguir si el problema también ocurre en el servicio web o solamente en tu aplicación de correo.

## 1. Prueba desde Webmail

1. Inicia sesión con tu dirección completa y la contraseña del buzón.
2. Envía un mensaje de prueba a otra cuenta que controles.
3. Responde desde esa cuenta y comprueba que recibes el mensaje.

Si Webmail funciona y Outlook, Gmail u otra aplicación no, revisa la configuración de ese cliente. Si tampoco funciona Webmail, continúa con las siguientes comprobaciones.

## 2. Confirma los ajustes del cliente

| Ajuste | Valor recomendado |
|---|---|
| Servidor IMAP y SMTP | `srvdr.pecmo.com.mx` |
| IMAP | 993 — SSL/TLS |
| POP3 (si lo utilizas) | 995 — SSL/TLS |
| SMTP | 465 — SSL/TLS |
| SMTP alternativo | 587 — STARTTLS |
| Usuario | Dirección de correo completa |
| Autenticación SMTP | Activada |

No desactives el cifrado ni ignores advertencias de certificado. Consulta la guía específica de tu dispositivo en la [sección Correo](/docs/correo).

## 3. Revisa el almacenamiento

Si el buzón o el hosting están llenos, pueden producirse errores de recepción o envío. Revisa la cuota de la cuenta en cPanel y el espacio disponible del servicio.

Consulta [cómo liberar espacio de correo](/docs/correo/liberar-espacio-correo) antes de eliminar mensajes. Recuerda que las eliminaciones por IMAP se pueden sincronizar con tus otros equipos.

## 4. Si el correo no llega a su destino

- Comprueba que la dirección del destinatario está bien escrita.
- Revisa la carpeta de Spam o correo no deseado.
- Busca un mensaje devuelto o aviso de entrega y conserva su texto.
- Si tu cPanel ofrece la herramienta **Email Deliverability**, puedes consultar el estado de SPF y DKIM. Si tu DNS se administra fuera de Pecmo, los cambios deben publicarse en el proveedor autoritativo.

Si el problema empezó después de cambiar los nameservers o mover tu correo, comprueba los registros MX y la configuración del proveedor que debe recibir los mensajes. No sustituyas los MX o las políticas SPF de un servicio externo por otros valores sin confirmarlos.

Un destinatario o proveedor externo puede aplicar filtros propios, incluso cuando la conexión SMTP funciona.

## 5. Solicita ayuda si persiste

[Crea un ticket de soporte](/docs/preguntas-frecuentes/crear-ticket-soporte) con la dirección afectada, el nombre de la aplicación, si Webmail funciona, la fecha del incidente y el mensaje exacto de error.

Oculta el contenido privado de los mensajes y nunca incluyas contraseñas ni códigos de acceso.

## Artículos relacionados

- [Acceder a Webmail](/docs/correo/acceder-por-webmail)
- [Diferencias entre IMAP y POP3](/docs/correo/entender-imap-pop3)
- [Cambiar la contraseña de una cuenta de correo](/docs/correo/cambiar-contrasena-correo)
- [Entender los registros DNS](/docs/dominios/entender-registros-dns)

**Referencia:** [Documentación oficial](https://docs.cpanel.net/cpanel/email/email-deliverability-in-cpanel/).
