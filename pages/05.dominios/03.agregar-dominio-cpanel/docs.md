---
title: 'Agregar un dominio adicional en cPanel'
menu: 'Agregar dominio adicional'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - dominios
    - cpanel
    - hosting
    - document-root
metadata:
  description: 'Añade un dominio a tu hosting y configura una raíz de documentos independiente para su sitio.'
---

## Resumen

Si tu plan de hosting permite alojar múltiples dominios, puedes agregar un dominio adicional y publicar otro sitio web desde la misma cuenta de cPanel.

Agregar un dominio en cPanel no registra, compra ni renueva ese dominio. Debes contar con el registro correspondiente.

## Antes de empezar

- Asegúrate de que el dominio está registrado y tienes autorización para utilizarlo.
- Verifica que tu plan dispone de dominios adicionales.
- Decide si el dominio tendrá un sitio propio o compartirá contenido con otro.
- Si el dominio ya tiene correo o un sitio activo, coordina la migración antes de modificar sus DNS.

## Paso 1: Abre la sección Dominios

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Localiza la sección **Dominios** (Domains).
3. Pulsa **Crear un nuevo dominio** (Create a New Domain).
4. Si tu versión pregunta por el tipo de dominio, elige la opción de dominio registrado.
5. Escribe el nombre completo, por ejemplo `otrodominio.com`, sin el protocolo ni una ruta.

## Paso 2: Elige la raíz de documentos

Si el dominio tendrá un sitio independiente, desmarca **Compartir la raíz de documentos** (Share document root), cuando la opción esté disponible.

Revisa la carpeta propuesta por cPanel. Esta será la raíz web del nuevo dominio. Evita seleccionar una carpeta que ya contiene otro sitio, a menos que quieras compartir su contenido deliberadamente.

Si deseas publicar el mismo contenido bajo otro dominio, la opción de compartir raíz puede ser útil. Si deseas enviar al visitante a una URL distinta, puedes utilizar una redirección en lugar de compartir archivos.

Algunas instalaciones de cPanel crean también un subdominio interno asociado; conserva los valores sugeridos salvo que exista un motivo concreto para cambiarlos.

Confirma la creación.

## Paso 3: Configura los DNS

Si quieres utilizar la administración DNS de Pecmo, sigue la guía para [apuntar el dominio a nuestros DNS](/docs/dominios/apuntar-dominio-a-dns).

Si el dominio conserva DNS externos, solicita a Pecmo las direcciones y registros que necesita y configúralos con el proveedor autoritativo. No olvides conservar los registros de correo y servicios que seguirán funcionando fuera del hosting.

## Paso 4: Publica tu sitio

En **Dominios**, identifica la raíz de documentos (Document Root). Abre esa carpeta desde el Administrador de archivos y sube el contenido del nuevo sitio.

Si utiliza una aplicación con base de datos, configura también su base de datos según la documentación de esa aplicación.

## Paso 5: Comprueba el certificado SSL

El dominio recién agregado requiere un certificado válido para ofrecer HTTPS sin advertencias.

Pecmo ofrece certificados SSL como servicio y algunas cuentas cuentan con AutoSSL habilitado. Si tu plan no dispone de AutoSSL ni tiene un certificado que cubra el dominio nuevo, consulta a soporte sobre su contratación o instalación. No actives una redirección obligatoria a HTTPS hasta verificar el certificado.

## Solución de problemas

- **No puedes crear otro dominio:** verifica el límite de tu plan y solicita una ampliación si la necesitas.
- **Aparece otro sitio:** revisa si seleccionaste compartir la raíz o si los DNS apuntan a otro servidor.
- **El dominio no carga:** consulta la delegación, sus registros y la propagación.
- **Advertencia SSL:** comprueba la cobertura y vigencia del certificado.

## Artículos relacionados

- [Apuntar tu dominio a DNS](/docs/dominios/apuntar-dominio-a-dns)
- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)
- [Crear un subdominio](/docs/dominios/crear-subdominio)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/domains/domains/create-a-new-domain/134/).
