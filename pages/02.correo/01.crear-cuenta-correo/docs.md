---
title: 'Crear tu primera cuenta de correo en cPanel'
slug: crear-cuenta-correo
published: true
visible: true
template: docs
date: '2025-01-15'
# Ajusta la fecha de publicación a la real al momento de publicar

taxonomy:
  category:
    - Correo
  tag:
    - cPanel
    - correo
    - principiantes
    - cuentas-de-correo

metadata:
  description: 'Aprende a crear una cuenta de correo en cPanel paso a paso: elige dominio, usuario, contraseña y cuota, y deja tu correo listo para usarse.'

# Campos opcionales de navegación en Grav (descoméntalos si tu tema los usa)
# menu: 'Crear una cuenta de correo'
# order_by: ''
# order_dir: ''
---

## Resumen

En este artículo vas a crear una cuenta de correo con tu dominio desde cPanel. Al terminar tendrás una dirección como `ventas@tudominio.com` lista para recibir y enviar correos, y podrás leerlos desde tu navegador o configurarlos en tu computadora o celular.

El proceso toma unos 5 minutos si ya tienes a la mano tu dominio y una contraseña segura.

## Antes de empezar

Necesitas lo siguiente:

- Tus datos de acceso a **cPanel** (usuario y contraseña).
- El **dominio** o **dominio principal** ya configurado en tu hosting.
- Una idea clara del nombre de la cuenta: por ejemplo `info`, `ventas`, `soporte` o tu nombre.
- Una **contraseña segura** de al menos 12 caracteres, con mayúsculas, minúsculas, números y símbolos.

**Consejo:** evita usar acentos, la letra ñ o espacios en el nombre de usuario y en la contraseña.

## Paso 1: Entra a cPanel

1. Abre tu navegador y entra por la dirección que te enviamos en el correo de bienvenida. Normalmente es una de estas:

   - `https://tudominio.com:2083`
   - `https://tu-servidor:2083`

   [CONFIRMAR: la dirección exacta de acceso a cPanel que debemos indicar a los clientes]

2. Escribe tu usuario y contraseña de cPanel y pulsa **Iniciar sesión**.

3. Si cPanel te muestra una pantalla con secciones, estás dentro. Si no recuerdas tu contraseña, sigue el artículo de acceso a cPanel. [CONFIRMAR: ¿existe ya un artículo de acceso a cPanel / recuperar contraseña de cPanel?]

[Captura: pantalla de inicio de cPanel con el usuario y la contraseña recién escritos]

## Paso 2: Abre la sección de cuentas de correo

1. En la pantalla principal de cPanel, busca la sección **Correo electrónico**.

2. Haz clic en **Cuentas de correo electrónico** (en algunos temas aparece como **Cuentas de correo**). [CONFIRMAR: nombre exacto del menú según el tema de cPanel del servidor]

3. Se abrirá una página con el listado de tus correos actuales y, arriba o a la izquierda, el botón para crear una cuenta nueva.

[Captura: sección "Correo electrónico" de cPanel con el enlace a Cuentas de correo electrónico resaltado]

## Paso 3: Completa el formulario de creación

Pulsa el botón **Crear** (o **Crear una cuenta de correo electrónico**). Se abrirá un formulario con estos campos:

### Dominio

Elige el dominio al que pertenecerá la cuenta. Si solo tienes un dominio en el hosting, aparecerá seleccionado.

### Nombre de usuario

Escribe la parte que va antes de la `@`. Por ejemplo, si escribes `ventas` y tu dominio es `tudominio.com`, la dirección sería `ventas@tudominio.com`.

Reglas habituales para este campo:

- Solo minúsculas, números, puntos, guiones y guiones bajos.
- No empieces con un guion.
- No uses acentos, ñ, espacios ni caracteres como `@`, `/` o `!`.

[CONFIRMAR: las reglas exactas que permite el servidor para el nombre de usuario]

### Contraseña

Escribe la contraseña dos veces, o pulsa el botón **Generar** para que cPanel proponga una contraseña fuerte y luego cópiala.

**Importante:** guarda la contraseña en un lugar seguro antes de continuar. No la compartas por correo ni por mensajería.

[Captura: campo de contraseña con el medidor de fuerza y el botón para mostrarla]

### Buzón de almacenamiento (cuota)

Aquí indicas cuánto espacio puede usar esta cuenta.

- Si eliges **Ilimitado** o **Sin límite**, la cuenta comparte el espacio total del hosting. [CONFIRMAR: ¿el servidor permite cuotas ilimitadas o debemos recomendar un valor concreto?]
- Si prefieres controlar el espacio, escribe un valor en megabytes, por ejemplo `500` MB.

**Nota:** una cuota muy pequeña puede llenarse rápido si recibes muchos adjuntos. Si dudas, empieza con un valor amplio.

### Directorio (opcional)

Si tu versión de cPanel muestra este campo, puedes dejarlo vacío. Por defecto se crea una carpeta propia para la cuenta y no necesitas cambiar nada.

### Opciones adicionales

Si ves casillas como **Enviar credenciales al usuario** o similares, déjalas como estén o desmárcalas si no las necesitas. [CONFIRMAR: las casillas opcionales que muestra tu versión de cPanel]

## Paso 4: Crea la cuenta

1. Revisa que el dominio, el nombre de usuario y la contraseña estén correctos.

2. Pulsa el botón **Crear**.

3. Espera el mensaje de confirmación. Debe indicar que la cuenta se creó correctamente y mostrar la dirección completa, por ejemplo:

   `ventas@tudominio.com`

4. Si aparece un mensaje de error rojo, anota el texto exacto: te servirá para revisar la sección de problemas comunes más abajo.

[Captura: mensaje verde de confirmación después de crear la cuenta]

## Paso 5: Consulta los datos de conexión (IMAP y SMTP)

Antes de despegar de cPanel, anota los datos que necesitarás en tu computadora o celular.

1. En la tarjeta de la cuenta recién creada, pulsa **Conectar dispositivos** (en otros temas aparece como **Configurar cliente de correo**). [CONFIRMAR: nombre del botón en tu versión de cPanel]

2. Se abrirá un cuadro con las instrucciones y los datos del servidor. Los datos típicos son:

| Ajuste | Valor habitual |
|---|---|
| Servidor de entrada (IMAP) | `mail.tudominio.com` |
| Puerto IMAP | `993` con SSL/TLS |
| Servidor de salida (SMTP) | `mail.tudominio.com` |
| Puerto SMTP | `465` con SSL/TLS (o `587` con STARTTLS) |
| Usuario | La dirección completa, `ventas@tudominio.com` |
| Contraseña | La que acabas de crear |

[CONFIRMAR: el hostname real del servidor de correo y los puertos que soporta el servidor]

**Consejo:** en el usuario, escribe siempre la dirección completa con `@tudominio.com`. Muchos errores de configuración vienen de poner solo `ventas`.

## Paso 6: Prueba tu correo desde el webmail

Para comprobar que todo quedó bien, entra al webmail:

1. En la tarjeta de la cuenta, pulsa **Acceder al Webmail** o **Revisar correo**. [CONFIRMAR: nombre del botón del webmail y qué webmail está activo, Roundcube / Horde]

2. Se abrirá una pestaña nueva con el webmail de tu correo.

3. Deberías ver tu bandeja de entrada vacía y tu dirección en la esquina superior.

4. Envíate una prueba a ti mismo:

   - Pulsa **Redactar**.
   - En **Para**, escribe tu dirección `ventas@tudominio.com`.
   - Pon un asunto como `Prueba de correo` y un mensaje breve.
   - Pulsa **Enviar**.

5. Revisa tu bandeja de entrada. El mensaje debería llegar en segundos.

[Captura: bandeja de entrada del webmail mostrando el correo de prueba recibido]

## Comprobación final

Marca cada punto antes de pasar a la configuración en tu equipo:

- [ ] La cuenta aparece en el listado de **Cuentas de correo electrónico** de cPanel.
- [ ] La dirección es exactamente la que querías, con el dominio correcto.
- [ ] Puedes entrar al webmail con esa dirección y su contraseña.
- [ ] Recibiste el correo de prueba que te enviaste.
- [ ] Tienes anotados el servidor IMAP, el servidor SMTP y los puertos.

Si todo está marcado, tu cuenta ya funciona. Ahora puedes configurarla en tu computadora o en tu celular.

## Notas y advertencias

**Nota:** puedes crear varias cuentas para tu negocio, por ejemplo `info@`, `ventas@` y `soporte@`. Cada una tendrá su propia contraseña y cuota.

**Nota:** el nombre de usuario no se puede cambiar después. Si te equivocaste, elimina la cuenta y crea otra con el nombre correcto.

**Advertencia:** eliminar una cuenta de correo borra todos sus mensajes. Antes de eliminar, descarga lo que necesites conservar.

**Advertencia:** no uses la misma contraseña de cPanel en las cuentas de correo. Si una se filtra, las demás siguen protegidas.

**Advertencia:** si tu plan tiene un límite de espacio, crear muchas cuentas con cuota ilimitada puede llenar el disco del hosting y afectar tu sitio web.

## Solución de problemas comunes

**No puedo crear la cuenta y aparece un error.**
Revisa el texto del mensaje. Los casos más frecuentes:

- *El nombre de usuario ya existe*: alguien ya tiene esa dirección. Prueba con un nombre distinto.
- *Nombre de usuario no válido*: tiene acentos, ñ, espacios o un guion al inicio. Corrígelo y vuelve a intentar.
- *Límite de cuentas alcanzado*: tu plan no permite más cuentas. [CONFIRMAR: cuántas cuentas de correo incluye cada plan]

**El correo de prueba no llega a mi bandeja.**
Espera un minuto y pulsa **Actualizar** en el webmail. Revisa también la carpeta de **Correo no deseado** o **Spam**. Si envías desde fuera del hosting, puede tardar unos minutos por los filtros antipropaganda.

**No puedo entrar al webmail con mi contraseña.** 
Comprueba que estás escribiendo la contraseña de la cuenta de correo, no la de cPanel. Si no la recuerdas, en la tarjeta de la cuenta pulsa **Administrar** y luego **Cambiar contraseña**. [CONFIRMAR: ruta exacta para cambiar la contraseña de una cuenta en tu cPanel]

**Un mensaje dice que el buzón está lleno.**
La cuenta alcanzó su cuota. Vacía la papelera, borra mensajes con adjuntos grandes o aumenta la cuota desde cPanel.

**No veo mi dominio en el campo Dominio.**
El dominio todavía no está configurado correctamente en tu plan. Revisa el artículo de cómo apuntar tu dominio a los DNS del hosting.

## Siguientes pasos

Ya tienes tu cuenta de correo funcionando. Ahora puedes:

- Leer tus correos desde cualquier computadora sin configurar nada, con el webmail.
- Configurar tu cuenta en tu equipo o celular para trabajar más cómodo.

**Artículos relacionados**

- [Entrar a tu correo desde el Webmail](/documentacion/correo/acceder-por-webmail)
- [Configurar tu correo en Outlook (Windows)](/documentacion/correo/configurar-correo-outlook)
- [Configurar tu correo en Android](/documentacion/correo/configurar-correo-android)

**Palabras clave:** crear correo cPanel, cuenta de correo, email hosting, crear email con mi dominio, configurar correo del hosting
