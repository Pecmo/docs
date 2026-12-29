---
title: '¿Qué sucede si mi hosting se queda sin espacio?'
menu: 'Mi hosting se quedó sin espacio'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Preguntas frecuentes
  tag:
    - disco
    - cuota
    - hosting
    - correo
    - archivos
metadata:
  description: 'Reconoce los efectos de una cuota de hosting agotada y aprende cuándo liberar almacenamiento o ampliar tu plan.'
---

## Respuesta rápida

Cuando tu hosting se acerca o alcanza su límite de almacenamiento, algunas operaciones pueden fallar. Es importante liberar espacio de forma segura o revisar la capacidad del servicio antes de que afecte tus datos.

El límite de espacio del hosting y la cuota individual de cada buzón son conceptos diferentes. Puedes tener un buzón lleno aunque todavía quede espacio en el plan, o un buzón con cuota disponible dentro de un hosting que ya agotó su almacenamiento.

## ¿Qué problemas pueden aparecer?

- No puedes subir archivos nuevos al sitio.
- El sitio o su aplicación muestran errores al intentar guardar datos.
- Los mensajes de correo pueden rechazarse o dejar de recibirse.
- Las actualizaciones del CMS o copias de seguridad pueden fallar.

Los efectos exactos dependen de la configuración del servicio y la aplicación.

## 1. Identifica qué límite alcanzaste

Entra a [cPanel](https://srvdr.pecmo.com.mx:2083) y consulta **Uso de disco**.

Si solo falla un buzón, revisa **Cuentas de correo electrónico** y su cuota asignada. Si está disponible, comprueba también el uso de archivos o inodos, ya que algunas cuentas pueden tener límites en la cantidad de archivos.

## 2. Libera espacio de forma segura

Empieza por archivos temporales que hayas identificado, instaladores que ya no utilices o copias antiguas que hayas descargado y verificado fuera del servidor.

- Para la web, sigue la [guía de uso del espacio en disco](/docs/archivos/liberar-espacio-disco).
- Para un buzón, sigue la [guía de limpieza de correo](/docs/correo/liberar-espacio-correo).
- Revisa la papelera antes de vaciarla, porque la eliminación permanente no se puede deshacer fácilmente.

No borres carpetas del sistema, archivos de configuración, bases de datos o grupos completos de mensajes sin conocer su función y conservar una copia si la necesitas.

Si el hosting está lleno, generar un respaldo completo dentro de la misma cuenta puede requerir espacio adicional y fallar. Consulta a soporte si no puedes descargar o respaldar los elementos importantes de manera segura.

## 3. ¿Cuándo debo ampliar mi plan?

Si la capacidad utilizada corresponde a información necesaria para tu negocio, la solución puede ser aumentar el almacenamiento en lugar de eliminar datos.

Entra al [Portal de Clientes](https://www.pecmo.com.mx/portal/) o crea un ticket para consultar las opciones de ampliación disponibles para tu servicio.

Una vez que tengas espacio, verifica el funcionamiento del sitio y realiza pruebas de correo. Si algunos mensajes fueron rechazados antes de liberar espacio, puede ser necesario que sus remitentes los envíen nuevamente.

## Artículos relacionados

- [Consultar y liberar espacio de tu hosting](/docs/archivos/liberar-espacio-disco)
- [Crear y descargar copias de seguridad](/docs/seguridad/copias-de-seguridad)
- [Crear un ticket de soporte](/docs/preguntas-frecuentes/crear-ticket-soporte)

**Referencia:** [Documentación oficial](https://docs.cpanel.net/cpanel/files/disk-usage/).
