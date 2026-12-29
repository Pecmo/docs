---
title: 'Activar la autenticación de dos factores en cPanel'
menu: 'Autenticación de dos factores'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - 2fa
    - autenticacion
    - cpanel
    - seguridad
metadata:
  description: 'Protege el acceso a cPanel con una contraseña y un código temporal generado por una aplicación autenticadora.'
---

## Resumen

La autenticación de dos factores (2FA) agrega una protección adicional al inicio de sesión en cPanel. Además de tu contraseña, necesitas un código temporal generado por una aplicación autenticadora.

Esta función requiere que Pecmo la tenga habilitada en tu cuenta. Si no aparece, contacta a soporte para consultar su disponibilidad.

## Antes de empezar

Instala una aplicación confiable compatible con códigos TOTP (por ejemplo, Google Authenticator, Microsoft Authenticator o una aplicación equivalente).

Protege tu teléfono con bloqueo de pantalla y configura un método seguro de recuperación de tu aplicación autenticadora. Si dependes de un único dispositivo, considera cómo recuperarás el acceso cuando lo cambies o pierdas.

## Paso 1: Abre la configuración de 2FA

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Busca **Autenticación de dos factores** (Two-Factor Authentication) en Seguridad.
3. Pulsa **Configurar autenticación de dos factores** (Set Up Two-Factor Authentication).

## Paso 2: Vincula la aplicación autenticadora

1. Abre tu aplicación autenticadora.
2. Selecciona la opción para agregar una cuenta mediante código QR.
3. Escanea el código que muestra cPanel. Si utilizas introducción manual, escribe la clave y el identificador que te proporciona la interfaz.
4. Localiza el código de seis dígitos generado por la aplicación.

El código QR y la clave de configuración son secretos. No guardes capturas en ubicaciones públicas ni los compartas con terceros, incluso si afirman ser personal de soporte.

## Paso 3: Completa la activación

1. Introduce el código temporal en cPanel antes de que expire.
2. Pulsa **Configurar autenticación de dos factores** (Configure Two-Factor Authentication).
3. Comprueba que cPanel indica que la configuración fue exitosa.

Cuando vuelvas a iniciar sesión, deberás introducir tu contraseña y el código temporal vigente.

## Paso 4: Mantén tu acceso seguro

Si cambias de teléfono, transfiere o recupera primero tus credenciales de autenticación de manera segura. Si reconfiguras 2FA desde cPanel, la configuración previa deja de ser válida.

Si perdiste tu dispositivo y no puedes entrar, contacta a Pecmo mediante el portal de clientes. Será necesario verificar que tienes autorización sobre la cuenta antes de gestionar su recuperación. No envíes contraseñas ni códigos de autenticación en un ticket.

## Si el código no funciona

- Revisa que elegiste la entrada correspondiente a tu cuenta.
- Activa la fecha y hora automáticas del teléfono.
- Espera al siguiente código si el anterior acaba de expirar.
- Si persiste el error, contacta a soporte.

**Importante:** activar 2FA en cPanel no implica activar automáticamente 2FA en Webmail, el portal de clientes, tu CMS, FTP o integraciones API. Cada servicio tiene sus propios mecanismos de acceso.

## Artículos relacionados

- [Proteger tu cuenta de hosting](/docs/seguridad/proteger-cuenta-hosting)
- [Cambiar la contraseña de una cuenta de correo](/docs/correo/cambiar-contrasena-correo)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/security/two-factor-authentication-for-cpanel/).
