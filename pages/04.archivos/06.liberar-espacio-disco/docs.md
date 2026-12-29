---
title: 'Consultar y liberar espacio en tu hosting'
menu: 'Uso del espacio en disco'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - disco
    - cuota
    - almacenamiento
    - cpanel
    - archivos
metadata:
  description: 'Identifica qué archivos, correo y bases de datos ocupan espacio y libera almacenamiento sin afectar el servicio.'
---

## Resumen

El espacio de tu plan de hosting se utiliza para almacenar los archivos de tus sitios, las cuentas de correo y otros datos, incluidas las bases de datos. Revisar su uso periódicamente ayuda a evitar errores al cargar archivos o recibir mensajes.

## Paso 1: Consulta el espacio utilizado

1. Inicia sesión en [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Revisa el panel de estadísticas y localiza **Uso de disco** (Disk Usage).
3. En la sección **Archivos**, abre la herramienta **Uso de disco** para consultar el desglose.

Si está disponible, revisa también **Uso de archivos** (File Usage), que cuenta archivos y carpetas. Tener espacio libre en gigabytes no significa necesariamente que no exista un límite en el número de archivos.

## Paso 2: Identifica qué ocupa más

La herramienta muestra un resumen por carpetas y permite ayudarte a localizar directorios que utilizan mucha capacidad.

| Elemento | Qué revisar |
|---|---|
| Archivos web | Imágenes, videos, descargas y archivos temporales |
| Correo electrónico | Mensajes grandes y cuotas de buzones |
| Respaldos y comprimidos | Copias antiguas, duplicadas o temporales |
| Bases de datos | Tamaño y tablas de la aplicación |
| Papelera | Archivos eliminados que aún se conservan |

Los valores pueden tardar en actualizarse. No elimines una carpeta únicamente porque ocupa mucho espacio.

## Paso 3: Libera espacio de forma segura

Empieza por aquello que hayas generado tú y puedas identificar:

- Descarga respaldos o ZIP antiguos a un destino privado y verifica su integridad antes de quitar la copia del servidor.
- Elimina archivos de prueba, instalaciones duplicadas o instaladores que ya no utilices, tras comprobar que no forman parte de un sitio activo.
- Revisa la papelera del Administrador de archivos y elimina definitivamente solo lo que ya no necesites.
- Utiliza la guía de [limpieza de buzones de correo](/docs/correo/liberar-espacio-correo) para gestionar mensajes y adjuntos.

Si tu sitio acumula archivos de caché o registros propios de una aplicación, utiliza las herramientas de limpieza de esa aplicación o consulta a su administrador.

**No elimines directamente** carpetas del sistema, archivos de correo, bases de datos, archivos de configuración ni directorios de tu aplicación sin entender su función. No borres tablas de una base de datos para ganar espacio sin realizar un respaldo verificable.

## Paso 4: Comprueba la capacidad

Vuelve a consultar el Uso de disco y verifica que el espacio disponible aumentó. Comprueba que puedes abrir tu sitio, subir archivos y recibir correo después de la limpieza.

Si tu cuenta se encuentra constantemente cerca de su límite, contacta a Pecmo para revisar si necesitas ampliar el almacenamiento. Conviene actuar antes de alcanzar el límite para evitar interrupciones y problemas al realizar respaldos.

## Artículos relacionados

- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)
- [Comprimir y descomprimir archivos](/docs/archivos/comprimir-descomprimir-archivos)
- [Consultar y liberar espacio de una cuenta de correo](/docs/correo/liberar-espacio-correo)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/cpanel/files/disk-usage/).
