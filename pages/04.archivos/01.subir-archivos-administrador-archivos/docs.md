---
title: 'Subir archivos con el Administrador de archivos de cPanel'
menu: 'Administrador de archivos'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - cpanel
    - archivos
    - public_html
    - principiantes
metadata:
  description: 'Aprende a localizar la carpeta de tu sitio web, subir archivos y comprobar que se publicaron correctamente.'
---

## Resumen

El Administrador de archivos de cPanel te permite consultar, subir, descargar y organizar los archivos de tu hosting directamente desde el navegador, sin instalar un programa adicional.

## Antes de empezar

Necesitas tus datos de acceso a cPanel, los archivos que deseas subir y conocer el dominio en el que se publicarán.

Si vas a modificar un sitio que ya está funcionando, descarga una copia de los archivos que reemplazarás. Si el sitio utiliza una base de datos, considera también respaldarla y exportarla por separado antes de realizar cambios importantes.

## Paso 1: Abre el Administrador de archivos

1. Entra a [https://srvdr.pecmo.com.mx:2083](https://srvdr.pecmo.com.mx:2083) e inicia sesión.
2. En la sección **Archivos**, pulsa **Administrador de archivos** (File Manager).
3. Verás las carpetas de tu cuenta a la izquierda y el contenido de la carpeta seleccionada a la derecha.

## Paso 2: Identifica la carpeta del sitio

El dominio principal normalmente utiliza la carpeta `public_html`.

| Carpeta | Función habitual |
|---|---|
| `public_html` | Archivos públicos del dominio principal |
| Carpeta raíz de otro dominio | Archivos de un dominio adicional o subdominio |
| Directorio principal de la cuenta | Archivos privados y carpetas de servicios |

Si tienes más de un dominio, abre **Dominios** (Domains) en cPanel para consultar su raíz de documentos (Document Root). No asumas que todos los sitios comparten `public_html`.

**Importante:** los archivos publicados en la raíz web pueden estar accesibles desde Internet. No subas allí respaldos, contraseñas, claves privadas ni documentos que deban mantenerse confidenciales.

## Paso 3: Sube tus archivos

1. Entra en la carpeta de destino.
2. Pulsa **Cargar** (Upload) en la barra de herramientas.
3. Arrastra los archivos a la ventana o utiliza el botón para seleccionarlos.
4. Espera a que la transferencia termine por completo.
5. Regresa al Administrador de archivos y comprueba que los archivos aparecen.

Para subir una carpeta completa, puedes comprimirla en ZIP, cargar el archivo y extraerlo desde cPanel. Consulta la guía de archivos comprimidos.

Si cPanel pregunta si deseas sobrescribir un archivo, revisa su nombre y destino. No confirmes hasta tener una copia anterior si necesitas conservarla.

## Paso 4: Comprueba el resultado

Abre tu sitio en el navegador. Si subiste un archivo llamado `prueba.html` en la raíz web del dominio principal, la dirección sería `https://tudominio.com/prueba.html`, siempre que tu dominio cuente con HTTPS válido. Elimina el archivo de prueba al terminar.

Una página de inicio estática suele llamarse `index.html`. En sitios PHP es común encontrar `index.php`. No reemplaces estos archivos sin identificar primero qué aplicación se está ejecutando.

## Otras acciones útiles

- **Descargar:** guarda una copia de un archivo en tu computadora.
- **Copiar:** crea otra copia dentro de tu cuenta.
- **Mover:** cambia su ubicación.
- **Cambiar nombre:** modifica su nombre sin cambiar el contenido.
- **Configuración (Settings):** permite mostrar archivos ocultos, como `.htaccess`.

Evita modificar archivos ocultos o del sistema si no sabes para qué sirven.

## Solución de problemas

- **No aparece el archivo:** vuelve a cargar la lista del Administrador de archivos y comprueba la carpeta.
- **El navegador muestra un error 404:** verifica la raíz del dominio y el nombre exacto del archivo, incluidas las mayúsculas.
- **No se completa la carga:** revisa el espacio libre de tu cuenta. Si el archivo es demasiado grande para subirlo por el navegador, considera FTPS o SFTP, si están habilitados.
- **Ves una versión anterior del sitio:** prueba una recarga completa del navegador y revisa la caché de tu aplicación.

## Artículos relacionados

- [Transferir archivos con FTP seguro](/docs/archivos/configurar-ftp)
- [Comprimir y descomprimir archivos](/docs/archivos/comprimir-descomprimir-archivos)
- [Consultar el espacio del hosting](/docs/archivos/liberar-espacio-disco)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/cpanel/files/file-manager/).
