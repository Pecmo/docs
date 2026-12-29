---
title: 'Crear un subdominio en cPanel'
menu: 'Crear un subdominio'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - subdominios
    - dns
    - cpanel
    - dominios
metadata:
  description: 'Crea un sitio o aplicación independiente bajo tu dominio y comprueba su configuración DNS.'
---

## Resumen

Un subdominio es un nombre que precede al dominio principal. Por ejemplo, `blog.tudominio.com` o `tienda.tudominio.com`. Puede utilizarse para alojar un blog, una tienda, documentación u otra aplicación.

Normalmente no es necesario comprar un subdominio por separado: se crea dentro de un dominio que ya administras, sujeto a las condiciones de tu plan de hosting.

## Paso 1: Verifica el dominio

Asegúrate de que el dominio está configurado en tu cuenta y que puedes administrar su DNS. Elige un nombre que no esté utilizado por otro servicio. Evita cambiar nombres como mail, webmail, cpanel o autodiscover, que pueden tener una función especial.

## Paso 2: Crea el subdominio

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Abre **Dominios** (Domains).
3. Selecciona **Crear un nuevo dominio**. En versiones anteriores de cPanel puede existir una opción separada llamada **Subdominios**.
4. Escribe el nombre completo, por ejemplo `blog.tudominio.com`.
5. Si el subdominio tendrá su propio contenido, desmarca la opción de compartir la raíz de documentos y revisa el directorio asignado.
6. Confirma la creación.

Evita reutilizar la carpeta de otro sitio si deseas una aplicación independiente.

## Paso 3: Revisa el registro DNS

Si el dominio utiliza los nameservers de Pecmo, cPanel normalmente prepara los registros necesarios. Puedes verificarlos en el Editor de zonas.

Si el DNS lo administra otro proveedor, tendrás que crear allí el registro A o CNAME indicado por Pecmo. No crees un nuevo registro NS para el subdominio, salvo que quieras delegar su administración DNS de forma independiente.

Puedes verificarlo con:

```bash
nslookup blog.tudominio.com
```

## Paso 4: Publica el contenido

Identifica la raíz de documentos del subdominio en cPanel y sube los archivos o instala la aplicación en esa carpeta.

Para probar un sitio estático, puedes colocar un archivo HTML de prueba en esa raíz. Abre la dirección del subdominio y comprueba que aparece el contenido esperado.

## Paso 5: Verifica SSL

Un certificado para `tudominio.com` no necesariamente incluye `blog.tudominio.com`. Verifica que el certificado cubra el nombre del subdominio.

Si tu cuenta tiene AutoSSL habilitado, comprueba su estado. Si no cuentas con un certificado aplicable, contacta a Pecmo antes de forzar el uso de HTTPS.

## Solución de problemas

- **No resuelve el subdominio:** revisa dónde se administra el DNS y que el registro exista.
- **Muestra el sitio principal:** revisa si comparte su raíz de documentos.
- **No puedes crearlo:** puede existir un registro o nombre reservado, o tu plan puede tener límites.
- **Hay advertencias de HTTPS:** verifica el nombre incluido en el certificado SSL; no ignores la advertencia.

## Artículos relacionados

- [Entender los registros DNS](/docs/dominios/entender-registros-dns)
- [Agregar un dominio en cPanel](/docs/dominios/agregar-dominio-cpanel)
- [Subir archivos con el Administrador de archivos](/docs/archivos/subir-archivos-administrador-archivos)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/domains/domains/create-a-new-domain/134/).
