---
title: 'Entender los certificados SSL y AutoSSL en Pecmo'
menu: 'SSL y AutoSSL'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - ssl
    - autossl
    - globalsign
    - https
    - seguridad
metadata:
  description: 'Conoce las diferencias entre los certificados SSL de GlobalSign y la emisión automática mediante AutoSSL.'
---

## ¿Qué es un certificado SSL?

Un certificado SSL/TLS permite identificar el servidor para el nombre de dominio correspondiente y establecer una comunicación cifrada mediante HTTPS. Ayuda a proteger datos en tránsito, pero no reemplaza las actualizaciones, los respaldos ni una configuración segura de tu sitio.

Un certificado DV (validación de dominio) acredita el control sobre los nombres certificados; no constituye por sí solo una validación de la identidad empresarial ni una garantía de que todo el sitio sea seguro.

## Opciones en Pecmo

| Modalidad | Características |
|---|---|
| Certificado SSL contratado | Pecmo ofrece certificados de GlobalSign como servicio adicional; se emiten y renuevan conforme a la modalidad contratada |
| AutoSSL | Función de cPanel que puede emitir y renovar certificados automáticamente; está habilitada en cuentas seleccionadas de Pecmo |

Ambas modalidades pueden ofrecer una conexión HTTPS cifrada y confiable cuando el certificado está bien emitido, instalado y vigente. La diferencia no significa que una conexión sea necesariamente menos cifrada únicamente porque el certificado se haya emitido automáticamente.

La cobertura de los dominios, el proceso de validación, la gestión y las condiciones dependen del producto o servicio correspondiente.

## ¿Qué cubre el certificado?

Antes de solicitar o instalar uno, identifica los nombres que necesitas proteger:

- El dominio principal, por ejemplo `tudominio.com`.
- La variante `www.tudominio.com`, si la utilizas.
- Los subdominios donde tienes sitios o aplicaciones.
- Un nombre de servidor de correo propio, si vas a usarlo en los clientes de correo y el certificado se presentará también en ese servicio.

Un certificado wildcard para `*.tudominio.com` puede cubrir subdominios de primer nivel, como `blog.tudominio.com`, pero no necesariamente el dominio principal ni subdominios de niveles adicionales. Verifica los nombres incluidos en el certificado específico.

## ¿Cómo sé si tengo AutoSSL?

Entra a [cPanel](https://srvdr.pecmo.com.mx:2083) y abre **Estado de SSL/TLS** o la sección de certificados SSL/TLS.

La lista permite revisar el tipo de certificado y su estado. Si tu cuenta tiene AutoSSL habilitado, es posible que también veas controles para consultar o solicitar su ejecución, dependiendo de los permisos.

No solicites AutoSSL para sustituir deliberadamente un certificado contratado sin revisar antes su configuración con Pecmo.

## ¿Qué sucede si vence el certificado?

Los visitantes pueden recibir advertencias de seguridad si el certificado vence o deja de ser válido.

Si contrataste un certificado con Pecmo, revisa su fecha de vencimiento y el estado del servicio en el portal. Ponte en contacto con nosotros antes de que venza si necesitas gestionar una renovación.

AutoSSL intenta renovar los certificados que administra, pero la validación puede fallar debido a DNS incorrectos, restricciones de la autoridad certificadora u otras condiciones. Si observas un error persistente, contacta a soporte.

## ¿Necesito SSL en mi dominio para usar el correo?

Aunque tu dominio no tenga un certificado contratado, puedes configurar tus aplicaciones de correo mediante los puertos cifrados de Pecmo utilizando `srvdr.pecmo.com.mx` como hostname.

No uses un nombre de servidor que presente un certificado inválido ni desactives sus comprobaciones de seguridad.

## ¿Cómo contrato o consulto mi certificado?

Entra al [Portal de Clientes de Pecmo](https://www.pecmo.com.mx/portal/) o [crea un ticket de soporte](https://www.pecmo.com.mx/portal/client/plugin/support_manager/client_tickets/departments/) para consultar la cobertura y modalidad adecuada para tu dominio.

## Artículos relacionados

- [Instalar y activar un certificado SSL](/docs/seguridad/activar-certificado-ssl)
- [Forzar conexiones HTTPS](/docs/seguridad/forzar-https)
- [Diferencias entre IMAP y POP3](/docs/correo/entender-imap-pop3)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/security/ssl-tls-status/).
