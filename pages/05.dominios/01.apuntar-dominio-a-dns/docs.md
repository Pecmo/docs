---
title: 'Apuntar tu dominio a los DNS de Pecmo'
menu: 'Apuntar dominio a Pecmo'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - dns
    - nameservers
    - dominios
    - configuracion
metadata:
  description: 'Configura los tres servidores DNS de Pecmo y prepara tu dominio para utilizar los servicios de hosting.'
---

## Resumen

Para que tu dominio utilice los servicios de hosting de Pecmo, puedes delegar su administración DNS a nuestros servidores de nombres (nameservers). El registro de tu dominio puede permanecer con otro proveedor: cambiar el DNS no es lo mismo que transferir el dominio.

## Nameservers de Pecmo

Configura los siguientes servidores:

| Servidor | Nombre |
|---|---|
| DNS primario | `ns1.pecmo.com.mx` |
| DNS secundario | `ns2.pecmo.com.mx` |
| DNS adicional | `ns3.pecmo.com.mx` |

Introduce los nombres tal como aparecen, sin `https://`, puertos ni rutas.

## Antes de empezar

Necesitas acceso al panel del proveedor donde registraste el dominio y un servicio de hosting en Pecmo preparado para ese dominio.

Si tu dominio ya tiene un sitio web o correo en funcionamiento, toma estas precauciones antes de cambiar los nameservers:

- Guarda una copia de los registros DNS actuales, incluidos A, AAAA, CNAME, MX, TXT, CAA y otros registros utilizados.
- Confirma que la nueva zona DNS de Pecmo está creada y que conserva los registros necesarios para los servicios que no deseas migrar, como Microsoft 365, Google Workspace o aplicaciones externas.
- Si el dominio usa DNSSEC, contacta a Pecmo antes del cambio. Debe coordinarse la actualización o retirada del registro DS anterior y la nueva firma, si corresponde. Un DS incompatible puede impedir la resolución del dominio.
- Mantén activos los servicios y la zona DNS anterior durante la transición.

Si únicamente deseas apuntar tu sitio web a Pecmo y conservar la administración DNS en otro proveedor, consulta a soporte para que te indiquemos los registros y valores específicos. No cambies los nameservers si no necesitas hacerlo.

## Paso 1: Entra al panel de tu registrador

Accede a la cuenta donde contrataste el dominio y localízalo en la lista de dominios. Busca una sección llamada **Nameservers**, **Servidores de nombres**, **DNS personalizados** o similar.

No confundas esta sección con el editor de registros A o CNAME: para delegar la zona completa se cambia la lista de nameservers del registrador.

## Paso 2: Introduce los tres DNS de Pecmo

1. Selecciona la opción para utilizar servidores de nombres personalizados.
2. Sustituye la lista anterior por `ns1.pecmo.com.mx`, `ns2.pecmo.com.mx` y `ns3.pecmo.com.mx`.
3. Guarda los cambios y conserva la confirmación del proveedor.

Si el formulario limita la cantidad de servidores o solicita datos adicionales como direcciones IP, contacta a soporte antes de continuar. No inventes direcciones ni mezcles servidores de distintos proveedores que no contienen la misma zona.

## Paso 3: Verifica el cambio

Desde una terminal, puedes consultar la delegación publicada utilizando:

```bash
nslookup -type=NS tudominio.com 1.1.1.1
```

Sustituye `tudominio.com` por tu dominio real. Los tres nameservers de Pecmo deberían aparecer una vez que la delegación se haya actualizado y las cachés DNS hayan caducado.

También puedes comprobar que el dominio resuelve al servidor previsto y que los registros del correo siguen siendo correctos:

```bash
nslookup tudominio.com
nslookup -type=MX tudominio.com
```

## Paso 4: Comprueba tus servicios

Abre tu sitio y, si tienes correo, realiza una prueba de envío y recepción. Si conservas servicios externos, verifica también su funcionamiento.

La actualización puede tardar desde minutos hasta 24–48 horas o más, según los datos anteriores almacenados en caché. No existe una hora exacta en la que todos los usuarios recibirán la nueva respuesta.

## Artículos relacionados

- [Entender los registros DNS](/docs/dominios/entender-registros-dns)
- [Entender la propagación DNS](/docs/dominios/propagacion-dns)
- [Agregar un dominio en cPanel](/docs/dominios/agregar-dominio-cpanel)

**Referencia técnica:** [Documentación oficial](https://docs.aws.amazon.com/es_es/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html).
