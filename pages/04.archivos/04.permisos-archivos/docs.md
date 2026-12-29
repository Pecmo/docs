---
title: 'Administrar los permisos de archivos y carpetas'
menu: 'Permisos de archivos'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - permisos
    - cpanel
    - linux
    - archivos
metadata:
  description: 'Entiende los permisos de Linux y aprende a modificarlos correctamente desde cPanel.'
---

## Resumen

Los permisos determinan quién puede leer, modificar o ejecutar un archivo o acceder a una carpeta. Una configuración incorrecta puede provocar errores de acceso o dejar archivos innecesariamente expuestos.

## Cómo funcionan los permisos

En Linux, los permisos se organizan en tres grupos:

- **Propietario:** usuario dueño del archivo.
- **Grupo:** usuarios que pertenecen a su grupo.
- **Otros:** los usuarios restantes.

| Permiso | Valor | En archivos | En carpetas |
|---|---:|---|---|
| Lectura (r) | 4 | Leer contenido | Listar nombres |
| Escritura (w) | 2 | Modificar contenido | Crear y eliminar entradas, junto con acceso |
| Ejecución (x) | 1 | Ejecutar el archivo | Acceder y atravesar la carpeta |

Una combinación de lectura y escritura suma 6; lectura y ejecución suma 5. Por eso los permisos suelen expresarse como tres cifras.

## Permisos habituales

| Permiso | Uso habitual |
|---|---|
| 644 | Archivos normales del sitio |
| 755 | Carpetas del sitio |
| 600 o 640 | Algunos archivos privados, según la aplicación |

Estos valores son orientativos. El programa que utilizas, la propiedad del archivo y la configuración del servidor determinan qué permisos son apropiados.

**Importante:** no uses permisos 777 como solución a un error. Otorgan escritura a todos los grupos y pueden exponer tu sitio.

## Paso 1: Identifica el archivo o carpeta

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Abre el **Administrador de archivos**.
3. Navega hasta el elemento que deseas revisar.
4. Consulta la columna de permisos y anota el valor original.

## Paso 2: Modifica únicamente lo necesario

1. Selecciona el elemento.
2. Pulsa **Permisos** (Permissions) o **Cambiar permisos** (Change Permissions).
3. Marca las casillas de lectura, escritura o ejecución según el valor que requieras.
4. Comprueba el número resultante y guarda.

Por ejemplo, para un archivo que realmente deba usar 644, el propietario tendrá lectura y escritura, y el grupo y otros tendrán lectura.

No cambies permisos masivamente ni apliques la misma combinación a todos los archivos y carpetas de una aplicación. Conserva los permisos específicos de archivos de configuración y credenciales. Los permisos no sustituyen las restricciones de acceso web.

## Paso 3: Verifica el funcionamiento

Comprueba que tu sitio sigue cargando y que la función que necesitabas reparar ahora funciona. Si el cambio provoca un problema, restaura el valor original.

## Solución de problemas

- **Error 403:** puede deberse a permisos, propiedad, reglas del servidor o ausencia de un índice. No significa automáticamente que necesites más permisos.
- **Permission denied:** revisa que estés trabajando en una carpeta autorizada y que tengas permiso de escritura.
- **No puedes cambiar los permisos:** puede que el archivo pertenezca a otro usuario o que tu aplicación requiera una configuración especial. Contacta a soporte si no puedes resolverlo.

## Artículos relacionados

- [Administrador de archivos de cPanel](/docs/archivos/subir-archivos-administrador-archivos)
- [Transferir archivos por FTP seguro](/docs/archivos/configurar-ftp)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/cpanel/files/file-manager/).
