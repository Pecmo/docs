---
title: 'Forzar conexiones HTTPS en tu sitio web'
menu: 'Forzar HTTPS'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - https
    - ssl
    - redirecciones
    - cpanel
    - seguridad
metadata:
  description: 'Redirige las visitas HTTP hacia HTTPS de forma segura desde cPanel después de instalar un certificado válido.'
---

## Resumen

Una vez que tu sitio cuenta con un certificado SSL válido, puedes hacer que quienes lo visiten por HTTP sean redirigidos automáticamente a HTTPS.

No debes activar esta redirección antes de comprobar que la versión HTTPS funciona correctamente.

## Paso 1: Verifica el certificado y el sitio

Abre `https://tudominio.com` en el navegador y verifica:

- No aparecen advertencias relacionadas con el certificado.
- El certificado cubre el nombre que estás visitando.
- Las páginas, imágenes y formularios cargan correctamente.
- La administración de tu sitio también funciona por HTTPS.

Si utilizas la variante con www, pruébala. Si aún no tienes un certificado válido, consulta la guía de instalación de SSL o contacta a Pecmo.

## Paso 2: Activa la redirección en cPanel

1. Accede a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Abre la sección **Dominios** (Domains).
3. Localiza el dominio que deseas proteger.
4. Busca la opción **Forzar redireccionamiento HTTPS** (Force HTTPS Redirect).
5. Activa la opción para ese dominio únicamente.

Si el control no está disponible, comprueba el estado del certificado o consulta con soporte. No utilices una regla manual como alternativa sin conocer cómo funciona tu sitio.

## Paso 3: Verifica la redirección

Abre una ventana privada del navegador y escribe `http://tudominio.com`.

El navegador debería terminar en la dirección HTTPS correspondiente. Prueba también una URL interna y, si aplica, la variante con www.

## Si utilizas WordPress, una CDN o un proxy

Revisa primero la configuración HTTPS de tu aplicación. Si utiliza URLs absolutas que empiezan con HTTP, sigue la documentación de la aplicación para actualizarlas de forma segura y realiza un respaldo antes de modificar su base de datos.

Cuando una CDN o proxy también administra redirecciones o el cifrado entre el proxy y el servidor, evita aplicar configuraciones contradictorias. Si usas un proxy HTTPS, asegúrate de que la comunicación al servidor de origen esté protegida y que sus certificados se validen cuando corresponda.

## Solución de problemas

- **Demasiadas redirecciones:** revisa si cPanel, la aplicación o una CDN están redirigiendo la misma solicitud de forma contradictoria. Si el problema comenzó al activar la opción, desactiva ese cambio y verifica la configuración.
- **Contenido mixto:** algunos recursos de la página pueden seguir cargándose por HTTP. Corrige sus referencias para utilizar HTTPS.
- **El certificado no es válido:** no fuerces HTTPS hasta resolver la cobertura, vigencia o cadena de confianza.
- **La redirección no cambia:** prueba en una ventana privada y revisa las cachés de la aplicación y CDN.

## Artículos relacionados

- [Instalar un certificado SSL](/docs/seguridad/activar-certificado-ssl)
- [Entender SSL y AutoSSL](/docs/seguridad/ssl-y-autossl)
- [Configurar redirecciones en cPanel](/docs/dominios/configurar-redirecciones)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/domains/redirects/).
