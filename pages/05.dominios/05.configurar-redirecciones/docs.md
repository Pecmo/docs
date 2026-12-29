---
title: 'Configurar redirecciones de dominios y URL en cPanel'
menu: 'Redirecciones web'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - redirecciones
    - 301
    - 302
    - cpanel
    - dominios
metadata:
  description: 'Redirige visitantes hacia otra dirección web de forma permanente o temporal.'
---

## Resumen

Una redirección web envía al visitante de una dirección URL hacia otra. Por ejemplo, puedes redirigir `otrodominio.com` a `tudominio.com` o una página que cambió de ubicación.

No confundas las redirecciones web con cambios DNS ni redirecciones de correo.

## Tipos de redirecciones

| Tipo | Cuándo utilizarla |
|---|---|
| 301 (Permanente) | El cambio de URL es definitivo |
| 302 (Temporal) | La ubicación cambiará solo durante un periodo |

Si todavía estás probando el cambio, una redirección temporal suele ser más conveniente. Los navegadores pueden almacenar las redirecciones permanentes en caché.

## Paso 1: Abre Redireccionamientos

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. En **Dominios**, abre **Redireccionamientos** (Redirects).
3. Selecciona el tipo de redirección.

## Paso 2: Define el origen y el destino

1. Selecciona el dominio específico que quieres redirigir. Evita elegir todos los dominios públicos salvo que realmente debas aplicar el cambio a todos.
2. Si quieres redirigir solo una carpeta o ruta, escríbela en el campo correspondiente. Para redirigir el dominio completo, deja la ruta según indica la interfaz.
3. En el destino, escribe la URL completa, incluyendo `https://` si el destino ofrece HTTPS válido.
4. Elige si la regla aplicará al nombre con www, sin www o ambos, según corresponda.
5. Guarda la redirección.

La opción de redirección comodín (Wildcard Redirect) permite conservar la ruta solicitada al trasladar un sitio completo. Por ejemplo, puede enviar una visita a `otrodominio.com/servicios` hacia `tudominio.com/servicios`. Úsala únicamente si esas rutas también existen en el destino.

## Paso 3: Prueba la redirección

Abre la URL original en una ventana privada y comprueba que llega a la URL esperada. Si utilizaste www o una ruta específica, verifica también esas variantes.

El dominio de origen debe resolver hacia el servicio que ejecuta la redirección. Si apuntas sus DNS a otro proveedor, la regla de este cPanel puede no aplicarse.

**Importante:** para recibir una visita HTTPS en el dominio de origen y después redirigirla, ese nombre necesita un certificado válido. La conexión TLS ocurre antes de que el navegador reciba la redirección.

## ¿Quieres forzar HTTPS?

Para pasar las visitas de HTTP a HTTPS dentro del mismo dominio, utiliza la opción **Forzar redirección HTTPS** de la sección Dominios de cPanel, cuando esté disponible.

Primero verifica que el dominio tenga un certificado SSL válido y que la aplicación funcione correctamente por HTTPS. No fuerces esta redirección si aún no cuentas con un certificado o la aplicación ya controla las redirecciones y podría producirse un ciclo.

## Modificar o eliminar una redirección

Localiza la regla en el listado de redirecciones actuales. Si necesitas cambiarla y la interfaz no permite editarla, elimina la regla y créala nuevamente con los datos correctos.

## Solución de problemas

- **Demasiadas redirecciones:** revisa si la aplicación, una CDN o cPanel están aplicando reglas contradictorias.
- **El cambio no aparece:** prueba una ventana privada y revisa la caché del navegador o de la CDN.
- **Error de certificado:** comprueba el certificado del origen y del destino antes de enviar credenciales o continuar.
- **La ruta de destino no existe:** revisa si activaste el comodín sin que existan las mismas rutas.

## Artículos relacionados

- [Apuntar tu dominio a los DNS de Pecmo](/docs/dominios/apuntar-dominio-a-dns)
- [Crear un subdominio](/docs/dominios/crear-subdominio)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/domains/redirects/).
