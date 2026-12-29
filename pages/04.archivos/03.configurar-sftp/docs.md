---
title: 'Transferir archivos de forma segura mediante SFTP'
menu: 'Conexión SFTP'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Archivos
  tag:
    - sftp
    - ssh
    - filezilla
    - archivos
    - seguridad
metadata:
  description: 'Aprende qué es SFTP y cómo conectarte de forma segura cuando tu plan permite acceso SSH.'
---

## Resumen

SFTP permite administrar y transferir archivos mediante una conexión SSH cifrada. No es lo mismo que FTP ni FTPS.

**Importante:** la disponibilidad de SFTP depende de que tu cuenta de hosting tenga acceso SSH autorizado. Si no sabes si tu plan lo permite, solicita confirmación y los datos de conexión a Pecmo. No necesitas habilitar SSH para utilizar el Administrador de archivos de cPanel.

## Antes de empezar

Necesitas un cliente compatible con SFTP, como FileZilla, WinSCP o Cyberduck, y una cuenta SSH autorizada.

SFTP normalmente utiliza el usuario principal de cPanel, no una cuenta FTP adicional. Nunca debes utilizar el usuario administrativo del servidor.

## Paso 1: Confirma los datos de tu acceso

| Ajuste | Valor |
|---|---|
| Protocolo | SFTP (SSH File Transfer Protocol) |
| Hostname | `srvdr.pecmo.com.mx` |
| Puerto | El puerto SSH facilitado por Pecmo (22 es el estándar) |
| Usuario | El usuario SSH autorizado de tu servicio |
| Autenticación | Contraseña, si está permitida, o clave SSH autorizada |

No supongas que Pecmo utiliza el puerto estándar ni que todos los planes permiten contraseña SSH.

Si el servidor requiere claves, puedes consultar el apartado **Acceso SSH** (SSH Access) de cPanel si está disponible. Utiliza una clave pública autorizada para tu cuenta y mantén su clave privada exclusivamente en un equipo de confianza. No compartas la clave privada ni la subas a una carpeta pública del sitio.

## Paso 2: Configura FileZilla

1. Abre **Archivo > Gestor de sitios**.
2. Crea un sitio y elige **SFTP - SSH File Transfer Protocol**.
3. Completa hostname, puerto y usuario con los datos confirmados.
4. Selecciona el método de acceso autorizado. Si utilizas una clave privada, configura el archivo de clave cuando la aplicación lo solicite.
5. Pulsa **Conectar**.

## Paso 3: Verifica la identidad del servidor

La primera conexión puede mostrar la huella de la clave del servidor (host key fingerprint).

Compárala con la huella obtenida por un canal confiable de Pecmo antes de aceptarla. Si el valor no coincide o una conexión previamente guardada advierte que cambió la clave, cancela y contacta a soporte. No aceptes automáticamente una identidad desconocida.

## Paso 4: Transfiere tus archivos

En FileZilla, selecciona la carpeta local y la carpeta remota correctas. Para el dominio principal, la raíz web normalmente es `public_html`; para otros dominios, consulta su raíz de documentos en cPanel.

Sube o descarga los archivos necesarios y revisa que la cola de transferencias termine sin errores. Una copia de los archivos no incluye por sí sola la base de datos de un sitio dinámico.

## Solución de problemas

- **Conexión rechazada o tiempo agotado:** confirma que SSH está habilitado y que el puerto es correcto.
- **Autenticación rechazada:** revisa el usuario y el método de autenticación permitido.
- **Permiso denegado:** verifica que la ruta esté autorizada para tu cuenta.
- **SSH no está incluido en tu servicio:** utiliza el Administrador de archivos o FTPS, cuando esté disponible.

## Artículos relacionados

- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)
- [Transferir archivos por FTP seguro](/docs/archivos/configurar-ftp)
- [Administrar permisos de archivos](/docs/archivos/permisos-archivos)

**Referencia:** [Documentación oficial de cPanel](https://docs.cpanel.net/knowledge-base/ftp/how-to-configure-your-sftp-client/).
