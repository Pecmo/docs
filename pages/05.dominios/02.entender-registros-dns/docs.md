---
title: 'Entender y administrar los registros DNS en cPanel'
menu: 'Registros DNS'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - dns
    - zone-editor
    - cpanel
    - dominios
metadata:
  description: 'Conoce los registros A, AAAA, CNAME, MX y TXT, y aprende cuándo modificar la zona DNS de tu dominio.'
---

## Resumen

Los DNS permiten que un dominio dirija a los usuarios hacia los servicios correspondientes: página web, correo y otras aplicaciones. La zona DNS contiene los registros que indican dónde están esos servicios.

Cuando el dominio utiliza los nameservers de Pecmo, normalmente puedes administrar sus registros desde el Editor de zonas de cPanel, según los permisos de tu plan.

## Tipos de registros más utilizados

| Tipo | Función | Ejemplo ilustrativo |
|---|---|---|
| A | Asocia un nombre con una dirección IPv4 | `tudominio.com → 192.0.2.10` |
| AAAA | Asocia un nombre con una dirección IPv6 | `tudominio.com → 2001:db8::10` |
| CNAME | Crea un alias que apunta a otro nombre DNS | `www → tudominio.com` |
| MX | Establece los servidores que reciben correo de un dominio | `10 mail.tudominio.com` |
| TXT | Publica información de texto, como verificaciones, SPF y DKIM | Valor facilitado por el proveedor |
| NS | Identifica a los servidores de nombres de una zona | `ns1.pecmo.com.mx` |
| CAA | Define restricciones sobre quién puede emitir certificados para el dominio | Política definida por el titular |

Las direcciones IP de ejemplo están reservadas para documentación. No las copies en tu configuración real.

## Paso 1: Identifica dónde se administra el DNS

Si el dominio utiliza los nameservers de Pecmo, su zona DNS puede gestionarse desde cPanel. Si usa otro proveedor, como Cloudflare o los DNS de tu registrador, debes editar los registros con ese proveedor.

Modificar registros en un editor que no corresponde al DNS autoritativo no hará que el cambio se publique en Internet.

## Paso 2: Abre el Editor de zonas

1. Accede a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. Dentro de **Dominios**, selecciona **Editor de zonas** (Zone Editor).
3. Localiza tu dominio y pulsa **Administrar** (Manage).
4. Identifica el registro que necesitas consultar o modificar.

Antes de realizar cambios, guarda una copia de los valores y prioridades originales. Si necesitas un tipo de registro que no aparece, contacta a soporte.

## Paso 3: Agrega o modifica un registro

1. Selecciona **Agregar registro** o **Editar**, según corresponda.
2. Indica el nombre, tipo, TTL y valor solicitados.
3. Para un MX, especifica también su prioridad.
4. Revisa que no hayas duplicado accidentalmente el nombre o el dominio.
5. Guarda los cambios.

El valor debe proceder de Pecmo o del proveedor de la aplicación que deseas conectar. No utilices la IP de otro cliente ni obtengas una dirección al azar.

## Precauciones importantes

- **A y AAAA:** un registro IPv6 antiguo puede dirigir a algunos visitantes a un servidor incorrecto.
- **CNAME:** un alias normalmente no puede coexistir con otros registros del mismo nombre. No lo utilices en la raíz del dominio si tu proveedor no ofrece una función válida de alias para ese caso.
- **MX:** las prioridades numéricas menores se prefieren. El nombre de destino debe resolver a un servidor de correo; no sustituyas los MX de un servicio externo sin confirmarlo.
- **TXT:** conserva los valores de verificación, DKIM y DMARC necesarios. Debe existir una sola política SPF por nombre; no crees otra política SPF sin revisar la que ya existe.
- **NS:** editar registros NS dentro de cPanel no sustituye necesariamente el cambio de delegación en el registrador.

## Paso 4: Verifica el resultado

Puedes consultar un registro utilizando una terminal:

```bash
nslookup -type=MX tudominio.com
nslookup -type=TXT tudominio.com
```

Para consultar el nombre concreto de un subdominio, sustituye el dominio por ese nombre.

Si el cambio está en caché, espera a que expire su TTL y consulta de nuevo. Verifica también el funcionamiento real de la web o del correo.

## Artículos relacionados

- [Apuntar tu dominio a los DNS de Pecmo](/docs/dominios/apuntar-dominio-a-dns)
- [Entender la propagación DNS](/docs/dominios/propagacion-dns)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/domains/zone-editor/).
