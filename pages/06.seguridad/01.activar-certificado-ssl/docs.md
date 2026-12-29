---
title: 'Instalar y activar un certificado SSL en tu sitio web'
menu: 'Instalar certificado SSL'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - ssl
    - https
    - certificados
    - cpanel
    - seguridad
metadata:
  description: 'Aprende a comprobar e instalar un certificado SSL válido en cPanel y verificar que tu dominio funciona por HTTPS.'
---

## Resumen

Un certificado SSL/TLS permite que los visitantes se conecten a tu sitio a través de HTTPS, cifrando la comunicación entre su navegador y el servidor. Para ello debe estar instalado correctamente y cubrir el nombre de dominio que visitan.

Pecmo ofrece certificados SSL de GlobalSign como servicio adicional. Algunas cuentas también tienen AutoSSL habilitado para la emisión automática de certificados de Let's Encrypt.

## Antes de empezar

Comprueba que el dominio está agregado a tu hosting y que sus DNS apuntan al servidor que debe alojar tu sitio. Si tienes una CDN o proxy externo, revisa también el certificado que presenta ese servicio al visitante.

Si contrataste el certificado con Pecmo y necesitas que lo instalemos o renovemos, [abre un ticket de soporte](https://www.pecmo.com.mx/portal/client/plugin/support_manager/client_tickets/departments/). No necesitas realizar la instalación manual si el servicio ya está siendo gestionado por Pecmo.

## Paso 1: Consulta el estado del certificado

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. En **Seguridad**, abre **Estado de SSL/TLS** (SSL/TLS Status) o **Certificados SSL/TLS** (SSL/TLS Certificates), según la versión de cPanel.
3. Localiza el nombre del dominio y, si corresponde, de su variante con `www` y sus subdominios.
4. Revisa qué certificado aparece instalado, para qué nombres es válido y su fecha de vencimiento.

Si el dominio ya dispone de un certificado válido, no es necesario reemplazarlo únicamente para habilitar HTTPS.

## Paso 2: Prepara la instalación manual, si corresponde

Si tú administras el certificado y tu cuenta permite instalarlo, necesitarás estos elementos:

| Elemento | Descripción |
|---|---|
| Certificado (CRT) | Certificado emitido por la autoridad certificadora para el dominio |
| Clave privada (KEY) | Clave que corresponde a la solicitud con la que se emitió ese certificado |
| Paquete de CA (CABUNDLE) | Certificados intermedios de la cadena de confianza, cuando sean necesarios |

Si la autoridad certificadora requiere una solicitud de certificado (CSR), puedes generarla desde **SSL/TLS > Solicitudes de firma de certificados** cuando esté disponible. Conserva la clave privada correspondiente en un entorno seguro.

**Importante:** nunca publiques ni envíes una clave privada por correo, mensajería o un ticket ordinario. Una clave incorrecta o comprometida requiere atención antes de instalar el certificado. Si el certificado está administrado por Pecmo, solicita asistencia a través del portal.

## Paso 3: Instala el certificado

1. En **SSL/TLS**, busca **Instalar y administrar SSL para tu sitio (HTTPS)** (Manage SSL Sites).
2. Selecciona el dominio correcto.
3. Utiliza la opción de buscar o rellenar el certificado existente si ya está disponible en cPanel. Si realizas una instalación manual, completa CRT, KEY y CABUNDLE con los valores válidos correspondientes.
4. Comprueba la información y pulsa **Instalar certificado**.

En una renovación, no desinstales preventivamente un certificado que todavía funciona: instala el nuevo sobre el dominio cuando esté listo, si la interfaz lo permite. Conserva los elementos anteriores de forma segura hasta confirmar el funcionamiento.

## Paso 4: Comprueba HTTPS

Abre tu dominio con `https://`, por ejemplo `https://tudominio.com`. Comprueba que el navegador no muestra advertencias y revisa la información del certificado desde los controles de seguridad del navegador.

Prueba también la versión con www y los subdominios que se supone que están cubiertos. Un certificado para un nombre no siempre cubre otros nombres.

Una vez que HTTPS funcione correctamente, puedes activar la redirección automática desde HTTP.

## Solución de problemas

- **Certificado no coincide con el dominio:** verifica que el nombre solicitado está incluido en el certificado.
- **Certificado vencido:** consulta su fecha y contacta a Pecmo si tienes un certificado contratado pendiente de renovación.
- **Clave privada incorrecta:** verifica que corresponde al certificado emitido. No generes una clave al azar para sustituirla.
- **Cadena de certificados incompleta:** utiliza los certificados intermedios correctos de la autoridad certificadora.
- **AutoSSL no disponible:** consulta la modalidad de SSL correspondiente a tu servicio; no está habilitado para todas las cuentas.

## Artículos relacionados

- [Diferencias entre SSL y AutoSSL](/docs/seguridad/ssl-y-autossl)
- [Forzar conexiones HTTPS](/docs/seguridad/forzar-https)
- [Apuntar tu dominio a los DNS de Pecmo](/docs/dominios/apuntar-dominio-a-dns)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/security/ssl-tls/).
