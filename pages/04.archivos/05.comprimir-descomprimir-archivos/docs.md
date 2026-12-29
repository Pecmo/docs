---
title: 'Comprimir y descomprimir archivos en cPanel'
menu: 'Archivos comprimidos'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - zip
    - compresion
    - cpanel
    - archivos
metadata:
  description: 'Crea y extrae archivos ZIP desde cPanel para transferir carpetas completas de forma práctica.'
---

## Resumen

El Administrador de archivos permite reunir varios archivos en un comprimido y extraerlos posteriormente. Es útil para descargar una copia de una carpeta, publicar archivos o trasladar conjuntos de documentos.

ZIP es una opción práctica por su amplia compatibilidad. Los formatos disponibles pueden variar según la configuración del servidor.

## Antes de empezar

Verifica que tienes espacio suficiente para guardar tanto el archivo comprimido como su contenido extraído. Conserva una copia de cualquier archivo del sitio que pueda ser reemplazado.

## Paso 1: Comprime archivos y carpetas

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083) y abre el **Administrador de archivos**.
2. Localiza los archivos o carpetas que deseas comprimir.
3. Selecciónalos y pulsa **Comprimir** (Compress).
4. Elige **ZIP** cuando aparezca la lista de formatos.
5. Asigna el nombre y la ruta de destino del archivo, preferentemente fuera de la carpeta pública del sitio.
6. Confirma y espera a que termine.

Si deseas conservar una copia local, descarga el ZIP a tu computadora y verifica que puedes abrirlo.

**Atención:** un ZIP que contiene archivos de configuración, credenciales o respaldos nunca debe permanecer accesible desde Internet. Usa una carpeta privada de tu cuenta y guárdalo en un lugar seguro.

## Paso 2: Sube un ZIP al servidor

Si tienes una carpeta comprimida en tu computadora:

1. Abre la carpeta de destino en el Administrador de archivos.
2. Pulsa **Cargar** y selecciona el ZIP.
3. Espera a que la carga concluya.
4. Regresa a la lista de archivos.

Si vas a publicar o actualizar un sitio, utiliza una carpeta temporal privada para inspeccionar el contenido antes de mover los archivos a la raíz web.

## Paso 3: Extrae su contenido

1. Selecciona el archivo ZIP.
2. Pulsa **Extraer** (Extract).
3. Indica la carpeta de destino.
4. Confirma y revisa el resultado de la extracción.

Comprueba que el comprimido no creó una carpeta adicional inesperada dentro del destino. Si los archivos ya existen, la extracción puede reemplazarlos; por eso conviene extraer primero en un directorio vacío.

Usa únicamente archivos de fuentes confiables y revisa lo que contienen antes de publicar scripts o configuraciones.

## Paso 4: Revisa y libera espacio

Verifica que los archivos extraídos estén completos y, si forman parte de un sitio, que este funcione correctamente. Una vez confirmada la transferencia, elimina únicamente las copias temporales que no necesites y que ya tengas respaldadas.

Un ZIP de los archivos del sitio **no es necesariamente un respaldo completo del hosting**: puede no incluir bases de datos, cuentas de correo ni configuraciones del servicio.

## Solución de problemas

- **No aparece la opción Extraer:** comprueba que seleccionaste un archivo en un formato compatible.
- **Se interrumpe la extracción:** revisa el espacio disponible y que el comprimido no esté dañado.
- **Los archivos no están en la ubicación esperada:** revisa las carpetas internas antes de moverlos.
- **El sitio dejó de funcionar:** restaura los archivos respaldados en lugar de seguir sobrescribiendo contenido.

## Artículos relacionados

- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)
- [Consultar el espacio de almacenamiento](/docs/archivos/liberar-espacio-disco)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/cpanel/files/file-manager/).
