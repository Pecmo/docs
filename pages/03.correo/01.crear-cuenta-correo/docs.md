---
title: 'Crear tu primera cuenta de correo en cPanel'
menu: 'Crear una cuenta de correo'
slug: crear-cuenta-correo
published: true
visible: true
date: '2025-01-15'
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - cPanel
    - correo
    - principiantes
    - cuentas-de-correo
metadata:
  description: 'Aprende a crear una cuenta de correo con tu dominio en cPanel, asignar su contraseña y cuota de almacenamiento, y probarla desde Webmail.'
---

## Resumen

Con el servicio de hosting de Pecmo puedes crear direcciones de correo personalizadas con tu dominio, por ejemplo, `ventas@tudominio.com`, `info@tudominio.com` o `soporte@tudominio.com`.

En esta guía aprenderás a crear una cuenta desde cPanel, asignarle una contraseña y espacio de almacenamiento, y comprobar que funciona desde Webmail. El proceso suele tomar unos minutos.

## Antes de empezar

Necesitas:

- Los datos de acceso a tu cuenta de cPanel.
- Un dominio configurado en tu servicio de hosting, preparado para recibir correo en Pecmo.
- Un nombre para la cuenta de correo y espacio disponible en tu plan.

Si tu dominio todavía utiliza el correo de otro proveedor, verifica con Pecmo los registros DNS y la configuración de entrega antes de migrarlo. Crear un buzón no modifica automáticamente la ubicación donde se reciben los mensajes de todo el dominio.

## Paso 1: Entra a cPanel

1. Abre [https://srvdr.pecmo.com.mx:2083](https://srvdr.pecmo.com.mx:2083) desde tu navegador.
2. Escribe el usuario y la contraseña de tu cuenta de cPanel.
3. Pulsa **Iniciar sesión**.

También puedes utilizar `https://tudominio.com:2083`, sustituyendo el ejemplo por tu dominio. Esta dirección puede redirigirte al servidor de Pecmo. Si aparece una advertencia de certificado, utiliza directamente el hostname del servidor y no introduzcas tus credenciales mientras persista la advertencia.

Si no recuerdas tus datos, consulta [cómo ingresar a cPanel](/docs/preguntas-frecuentes/acceder-cpanel) o [recuperar tu contraseña](/docs/preguntas-frecuentes/recuperar-contrasena).

![Iniciar sesión en cPanel](01-inicio-cpanel.png)

## Paso 2: Abre la sección Cuentas de correo electrónico

1. En la pantalla principal de cPanel, localiza la sección **Correo electrónico**.
2. Abre **Cuentas de correo electrónico** (Email Accounts).
3. En el listado de tus cuentas, pulsa **Crear** (Create).

![Ir a Cuentas de Correo](02-seccion-correo.png)

## Paso 3: Configura tu cuenta de correo

Completa los siguientes campos del formulario.

### Dominio

Selecciona el dominio al que pertenecerá la cuenta. Si únicamente tienes un dominio, cPanel puede seleccionarlo automáticamente sin mostrar el campo.

### Nombre de usuario

Escribe la parte de la dirección que irá antes de la arroba (`@`).

Por ejemplo, si escribes `ventas` y eliges `tudominio.com`, tu nueva dirección será:

`ventas@tudominio.com`

Utiliza un nombre sencillo, con letras sin acentos, números o caracteres como puntos, guiones y guiones bajos, según lo permita cPanel. Evita espacios y no ingreses la dirección completa en el campo de nombre de usuario si el dominio se selecciona por separado.

### Contraseña

Selecciona la opción para establecer una contraseña ahora y asigna una contraseña única, larga y segura.

También puedes utilizar el botón **Generar** (Generate) de cPanel y guardar la contraseña resultante en un gestor de contraseñas. Asegúrate de que cumple los requisitos de seguridad de la interfaz.

No reutilices tu contraseña de cPanel ni compartas las credenciales por correo o mensajería.

![Formulario de creación de cuenta y contraseña](03-formulario-cuenta.png)

### Espacio de almacenamiento (cuota)

Por defecto, las cuentas de correo de Pecmo cuentan con una cuota de **1 GB**. Si necesitas ajustarla, pulsa **Editar configuración** (Edit Settings) en las opciones avanzadas.

Puedes establecer una cuota personalizada, por ejemplo, 500 MB o 2 GB, siempre que tu plan y la capacidad disponible lo permitan.

Si la opción **Ilimitado** (Unlimited) está disponible, significa que no asignas un límite individual al buzón. El correo seguirá sujeto al espacio total de tu servicio de hosting y a los límites aplicables.

**Importante:** asignar una cuota no aumenta el espacio contratado del hosting. Si necesitas más capacidad, consulta [cómo administrar el almacenamiento de correo](/docs/correo/liberar-espacio-correo).

### Opciones adicionales

Si aparece la casilla para enviar un correo de bienvenida con instrucciones de configuración del cliente de correo, puedes mantenerla marcada o desactivarla según lo necesites. Ese mensaje proporciona instrucciones de conexión; no es necesario enviar la contraseña del buzón por correo.

## Paso 4: Crea la cuenta

1. Revisa el dominio, el nombre de usuario, la contraseña y la cuota.
2. Pulsa **Crear** (Create).
3. Comprueba que cPanel muestra una confirmación de creación.
4. Localiza la nueva dirección en el listado de cuentas de correo electrónico.

![Confirmación de cuenta creada](04-cuenta-creada.png)

Si aparece un error, anota el mensaje exacto y revisa la sección de solución de problemas.

## Paso 5: Consulta los datos de conexión

Si quieres configurar el correo en Outlook, Gmail o Apple Mail, pulsa **Conectar dispositivos** (Connect Devices) junto a tu nueva cuenta para consultar las opciones disponibles.

En Pecmo recomendamos utilizar los siguientes datos de conexión segura:

| Ajuste | Valor |
|---|---|
| Servidor de entrada (IMAP) | `srvdr.pecmo.com.mx` |
| Puerto IMAP | 993 — SSL/TLS |
| Servidor alternativo de entrada (POP3) | `srvdr.pecmo.com.mx` |
| Puerto POP3 | 995 — SSL/TLS |
| Servidor de salida (SMTP) | `srvdr.pecmo.com.mx` |
| Puerto SMTP | 465 — SSL/TLS |
| Puerto SMTP alternativo | 587 — STARTTLS |
| Autenticación SMTP | Activada |
| Nombre de usuario | Tu dirección completa, por ejemplo, `ventas@tudominio.com` |
| Contraseña | La contraseña del buzón |

Recomendamos **IMAP** para sincronizar tus mensajes en varios dispositivos.

**Importante:** aunque tu dirección sea `ventas@tudominio.com`, el hostname de los servidores de entrada y salida debe ser `srvdr.pecmo.com.mx` como opción recomendada. Si prefieres utilizar `mail.tudominio.com`, comprueba que el servicio de correo presente un certificado válido para ese nombre. No desactives la validación de certificados.

## Paso 6: Prueba tu correo desde Webmail

1. En el listado de cuentas de cPanel, pulsa **Acceder al correo electrónico** (Check Email) junto a tu dirección.
2. Si aparece la pantalla de Webmail, pulsa **Open** (Abrir) debajo del nombre de Roundcube.
3. Confirma que puedes acceder a la bandeja de entrada.

![Acceder a Roundcube](05-roundcube.png)

También puedes abrir [https://srvdr.pecmo.com.mx:2096](https://srvdr.pecmo.com.mx:2096) e iniciar sesión utilizando la dirección completa y la contraseña de tu cuenta de correo.

Para comprobar el funcionamiento:

1. Pulsa **Redactar** (Compose).
2. Envía un mensaje de prueba a otra dirección que controles.
3. Comprueba que el mensaje llega a esa dirección.
4. Responde al mensaje y verifica que la respuesta aparece en tu bandeja de entrada.

Esto permite confirmar tanto el envío como la recepción desde un buzón externo.

## Comprobación final

- [ ] La nueva cuenta aparece en cPanel.
- [ ] El dominio y la dirección son correctos.
- [ ] Puedes iniciar sesión en Webmail con tu correo y contraseña.
- [ ] Puedes enviar y recibir mensajes.
- [ ] Conoces los datos seguros de conexión IMAP y SMTP.

## Solución de problemas comunes

**No puedo crear la cuenta.** Comprueba si la dirección ya existe, el nombre es válido, la contraseña cumple los requisitos o si el plan alcanzó el límite de cuentas. Si necesitas información sobre los límites de tu servicio, consulta a Pecmo.

**No aparece mi dominio en el formulario.** Comprueba que está añadido a tu hosting y preparado para alojar correo. Si el dominio usa DNS externos, revisa la configuración correspondiente. Consulta [cómo agregar un dominio en cPanel](/docs/dominios/agregar-dominio-cpanel).

**No puedo entrar a Webmail.** Verifica que estás utilizando la dirección de correo completa y su propia contraseña, no la contraseña de cPanel. Si necesitas restablecerla, consulta [cómo cambiar la contraseña del buzón](/docs/correo/cambiar-contrasena-correo).

**No recibo el mensaje de prueba.** Revisa las carpetas Spam y Papelera, comprueba el almacenamiento del buzón y verifica que los registros MX del dominio apuntan al servicio de correo que deseas utilizar. Consulta la [guía de problemas de envío y recepción](/docs/preguntas-frecuentes/problemas-correo).

**El buzón está lleno.** Consulta [cómo liberar espacio de correo](/docs/correo/liberar-espacio-correo). Si vas a eliminar mensajes, respalda primero los que debas conservar.

### Notas importantes

Puedes crear cuentas adicionales para diferentes departamentos o personas, hasta los límites de tu plan. Cada cuenta tiene su propia contraseña y cuota.

Si cometes un error en el nombre de la dirección, cPanel no permite renombrarla directamente. Puedes crear otra cuenta o configurar una redirección. No elimines la cuenta original hasta haber respaldado sus mensajes y confirmado que ya no la necesitas.

## Artículos relacionados

- [Entrar a tu correo desde el Webmail](/docs/correo/acceder-por-webmail)
- [Configurar tu correo en Outlook clásico para Windows](/docs/correo/configurar-correo-outlook)
- [Configurar tu correo en el nuevo Outlook](/docs/correo/configurar-correo-nuevo-outlook)
- [Configurar tu correo en Android](/docs/correo/configurar-correo-android)
- [Configurar tu correo en iPhone y iPad](/docs/correo/configurar-correo-iphone)
- [Diferencias entre IMAP y POP3](/docs/correo/entender-imap-pop3)

**Referencia técnica:** [Documentación oficial de cPanel sobre creación de cuentas de correo](https://docs.cpanel.net/cpanel/email/create-an-email-account/).

