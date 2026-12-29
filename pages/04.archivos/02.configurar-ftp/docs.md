---
title: 'Transferir archivos por FTP seguro con FileZilla'
menu: 'FTP seguro con FileZilla'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - ftp
    - ftps
    - filezilla
    - cpanel
    - archivos
metadata:
  description: 'Crea una cuenta FTP y conecta FileZilla a Pecmo mediante FTPS cuando esté habilitado.'
---

## Resumen

FTP permite transferir archivos entre tu computadora y el hosting. Te recomendamos utilizar **FTPS**, una conexión FTP protegida con TLS, en lugar de FTP sin cifrado.

Esta guía aplica cuando FTP y su modo cifrado están habilitados para tu servicio. Si no aparecen las opciones de FTP en cPanel, utiliza el Administrador de archivos o contacta a soporte.

## Antes de empezar

Instala [FileZilla Client](https://filezilla-project.org/) desde su sitio oficial. Necesitas acceso a cPanel y una cuenta FTP autorizada para la carpeta que quieres administrar.

## Paso 1: Crea una cuenta FTP

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Abre **Cuentas de FTP** (FTP Accounts), dentro de Archivos.
3. Escribe un nombre de usuario y elige el dominio correspondiente.
4. Asigna una contraseña segura y exclusiva para esa cuenta.
5. Revisa el campo **Directorio** (Directory). Limítalo a la carpeta que realmente necesitas administrar.
6. Selecciona una cuota acorde al espacio disponible, si está permitido.
7. Pulsa **Crear cuenta de FTP**.

Por ejemplo, una cuenta limitada a la carpeta de un sitio permite acceder a sus archivos y subcarpetas sin conceder acceso a toda la cuenta de hosting. No dejes una raíz más amplia de la necesaria.

## Paso 2: Consulta los datos de conexión

En la lista de cuentas FTP, abre **Configurar cliente FTP** (Configure FTP Client) junto a la cuenta que creaste.

Para una conexión FTPS explícita, los ajustes habituales son los siguientes. Verifica el puerto y la disponibilidad del cifrado en la configuración de tu servicio.

| Ajuste | Valor |
|---|---|
| Protocolo | FTP |
| Servidor | `srvdr.pecmo.com.mx` |
| Puerto habitual | 21 |
| Cifrado | Requerir FTP explícito sobre TLS |
| Usuario | El usuario FTP completo que aparece en cPanel |
| Contraseña | La contraseña de la cuenta FTP |

El nombre de usuario FTP adicional normalmente incluye el dominio, por ejemplo `desarrollo@tudominio.com`. No es necesariamente una cuenta de correo.

Si tu servicio utiliza otro puerto o no tiene FTPS habilitado, solicita los datos correctos a Pecmo. No configures FTP sin cifrado como alternativa.

## Paso 3: Configura FileZilla

1. Abre FileZilla y selecciona **Archivo > Gestor de sitios** (Site Manager).
2. Crea un sitio nuevo e identifícalo con el nombre de tu dominio.
3. Configura el host, puerto y cifrado de la tabla.
4. En el tipo de acceso selecciona **Preguntar por la contraseña** o **Normal**, si decides guardarla de forma segura.
5. Escribe el usuario FTP y pulsa **Conectar**.

Si FileZilla muestra un aviso sobre el certificado, comprueba que el nombre del servidor y el certificado son válidos. Si no puedes verificar su identidad, cancela la conexión y contacta a soporte.

## Paso 4: Sube o descarga archivos

FileZilla muestra los archivos de tu computadora a la izquierda y los del servidor a la derecha.

- Para subir un archivo, selecciónalo localmente y transfiérelo al directorio remoto correcto.
- Para descargarlo, selecciona el archivo remoto y elige una carpeta de destino local.

Una cuenta FTP restringida puede mostrar directamente la carpeta del sitio como raíz. Verifica la ubicación antes de copiar o reemplazar archivos. Espera a que la cola de transferencias finalice.

## Solución de problemas

- **Error de autenticación:** comprueba el usuario FTP completo y su contraseña; no uses por error la contraseña de un buzón.
- **Conecta, pero no lista los archivos:** verifica que FileZilla use modo pasivo y revisa el mensaje de error antes de reportarlo a soporte.
- **No puedes escribir:** verifica los límites del directorio, sus permisos y la cuota de almacenamiento.
- **FTPS no disponible:** utiliza el Administrador de archivos o consulta si tienes SFTP habilitado.

## Artículos relacionados

- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)
- [Transferir archivos mediante SFTP](/docs/archivos/configurar-sftp)
- [Administrar permisos de archivos](/docs/archivos/permisos-archivos)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/cpanel/files/ftp-accounts/).
