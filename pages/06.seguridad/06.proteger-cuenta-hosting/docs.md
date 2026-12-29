---
title: 'Proteger tu cuenta de hosting: buenas prácticas de seguridad'
menu: 'Proteger tu cuenta de hosting'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - seguridad
    - contrasenas
    - hosting
    - cpanel
metadata:
  description: 'Aplica medidas básicas de seguridad para proteger tu cPanel, aplicaciones web, archivos y correo.'
---

## Resumen

La seguridad de tu hosting depende también de cómo proteges las credenciales, mantienes tus aplicaciones actualizadas y administras el acceso a los datos. Estos hábitos ayudan a reducir riesgos sin necesidad de configurar herramientas complejas.

## 1. Utiliza contraseñas únicas

- Usa contraseñas largas y difíciles de adivinar. Un gestor de contraseñas puede generarlas y almacenarlas de forma segura.
- Evita reutilizar la contraseña de cPanel en el portal de clientes, las cuentas de correo o tu sitio web.
- Si sospechas que una credencial se filtró, cambia la contraseña afectada desde un dispositivo confiable y actualiza las aplicaciones que la utilizan.

Nunca envíes contraseñas, códigos 2FA ni claves privadas por correo o mensajería.

## 2. Activa la autenticación adicional

Si está disponible en tu servicio, configura [la autenticación de dos factores en cPanel](/docs/seguridad/autenticacion-dos-factores-cpanel). Activa MFA también en las demás aplicaciones que permitan hacerlo.

Mantén actualizado el correo de recuperación de tus cuentas y conserva un método seguro para recuperar el acceso.

## 3. Mantén tu sitio actualizado

Actualiza el CMS, sus extensiones, módulos y plantillas siguiendo las indicaciones de sus desarrolladores.

Antes de realizar una actualización importante, crea un respaldo, revisa los requisitos de compatibilidad y, cuando sea posible, prueba los cambios en un entorno separado.

Retira extensiones y aplicaciones que ya no utilizas una vez identificado su propósito. Evita instalar software de fuentes desconocidas.

## 4. Limita los accesos

No compartas el usuario principal de cPanel si otra persona únicamente necesita acceder a los archivos de un sitio. Cuando tu plan lo permita, crea una cuenta FTP limitada al directorio correspondiente y utiliza conexiones cifradas.

Revisa periódicamente usuarios de aplicaciones, cuentas FTP y otros accesos. Revoca aquellos que ya no sean necesarios.

Utiliza permisos de archivos adecuados y evita configuraciones amplias como 777.

## 5. Usa conexiones seguras

Accede a cPanel mediante [https://srvdr.pecmo.com.mx:2083](https://srvdr.pecmo.com.mx:2083) y a Webmail mediante [https://srvdr.pecmo.com.mx:2096](https://srvdr.pecmo.com.mx:2096).

No introduzcas credenciales si el navegador o cliente de correo muestra errores de certificado. Verifica la dirección y contacta a soporte si la advertencia persiste.

Protege tu sitio web con un certificado SSL válido y verifica su vencimiento.

## 6. Conserva respaldos

Descarga copias de seguridad antes de cambios importantes y con una frecuencia acorde a tu sitio. Guarda versiones fuera del servidor en almacenamiento privado.

Consulta la [guía de copias de seguridad](/docs/seguridad/copias-de-seguridad) y comprueba periódicamente que puedes recuperar tus datos.

## 7. Reconoce mensajes sospechosos

Desconfía de mensajes que exijan pagos urgentes, soliciten confirmar contraseñas o afirmen que tu dominio será suspendido si no abres un enlace.

En lugar de seguir un enlace inesperado, abre directamente el [Portal de Clientes de Pecmo](https://www.pecmo.com.mx/portal/) desde una dirección conocida y consulta tus servicios y tickets.

## ¿Qué hago si sospecho que mi sitio fue comprometido?

- Contacta a Pecmo mediante un [ticket de soporte](https://www.pecmo.com.mx/portal/client/plugin/support_manager/client_tickets/departments/).
- Si es seguro hacerlo, cambia las credenciales afectadas desde un equipo confiable.
- Guarda los avisos, fechas y mensajes de error; no publiques secretos ni información de clientes.
- Evita borrar indiscriminadamente archivos, registros o evidencia que pueda ayudar a determinar el origen del problema.
- No restaures una copia sin verificar su fecha, estado y posible impacto en los datos actuales. Una recuperación debe corregir también la causa del incidente.

## Artículos relacionados

- [Instalar un certificado SSL](/docs/seguridad/activar-certificado-ssl)
- [Crear copias de seguridad](/docs/seguridad/copias-de-seguridad)
- [Activar la autenticación de dos factores](/docs/seguridad/autenticacion-dos-factores-cpanel)
- [Administrar permisos de archivos](/docs/archivos/permisos-archivos)

**Referencia técnica:** [Documentación oficial](https://www.cisa.gov/secure-our-world).
