---
title: 'Consultar y liberar espacio de una cuenta de correo'
menu: 'Liberar espacio de correo'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - cuota
    - almacenamiento
    - cpanel
    - correo
metadata:
  description: 'Revisa la cuota del buzón, elimina mensajes innecesarios o amplía su capacidad.'
---

## Resumen

Cada buzón tiene un límite de almacenamiento. La cuota predeterminada en Pecmo es de 1 GB, aunque puede ajustarse según tu plan y el espacio disponible.

## Paso 1: Consulta el uso del buzón

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Abre **Cuentas de correo electrónico** (Email Accounts).
3. Localiza la dirección y consulta el espacio utilizado, la cuota asignada y el porcentaje de uso.

## Paso 2: Limpia mensajes innecesarios

1. Entra a [Webmail](https://srvdr.pecmo.com.mx:2096) y abre Roundcube.
2. Revisa los mensajes con archivos adjuntos grandes, los enviados y las carpetas de Spam y Papelera.
3. Descarga o respalda lo que debas conservar antes de eliminarlo.
4. Vacía la Papelera únicamente después de revisar su contenido.

También puedes utilizar **Uso de disco de correo electrónico** (Email Disk Usage) en cPanel, si está disponible. Esta herramienta permite revisar el uso por carpeta y borrar mensajes según criterios seleccionados.

**Advertencia:** la eliminación permanente no se puede deshacer. Si usas IMAP, se sincronizará con tus dispositivos.

## Paso 3: Aumenta la cuota si es necesario

1. En **Cuentas de correo electrónico**, pulsa **Administrar** junto a la dirección.
2. En **Almacenamiento** (Storage), cambia el espacio asignado.
3. Guarda los cambios.

El espacio del buzón forma parte del almacenamiento total de tu plan de hosting. No asignes más capacidad de la que puedes utilizar.

## Comprobación final

Verifica que el buzón tiene espacio libre y que puedes recibir un nuevo mensaje. Las cifras de uso pueden tardar un poco en actualizarse.

## Artículos relacionados

- [Entrar a tu correo desde Webmail](/docs/correo/acceder-por-webmail)
- [Diferencias entre IMAP y POP3](/docs/correo/entender-imap-pop3)
