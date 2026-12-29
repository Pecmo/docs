---
title: 'Entender la propagación DNS y verificar un cambio'
menu: 'Propagación DNS'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Dominios
  tag:
    - dns
    - ttl
    - propagacion
    - dominios
metadata:
  description: 'Comprende por qué un cambio de DNS puede tardar en reflejarse y cómo consultar el estado de tu dominio.'
---

## Resumen

Cuando modificas los DNS de un dominio, no todos los usuarios reciben inmediatamente los nuevos datos. Esto se debe a que los resolutores DNS almacenan temporalmente respuestas anteriores para acelerar las consultas.

A este periodo de actualización se le conoce comúnmente como propagación DNS.

## ¿Cuánto tarda?

Un cambio puede reflejarse en minutos o tardar 24–48 horas o más, especialmente al cambiar los nameservers del dominio. El plazo depende del registrador, el TTL anterior, las cachés de los resolutores y el tipo de cambio.

| Cambio | De qué depende su visibilidad |
|---|---|
| Nameservers | Actualización de la delegación y cachés de NS |
| A, AAAA o CNAME | TTL anterior de ese registro |
| MX | TTL anterior y comportamiento de los sistemas de correo |
| Registro nuevo | También puede influir la caché de respuestas de inexistencia |

El TTL (Time to Live) indica durante cuánto tiempo puede conservarse en caché una respuesta. Por ejemplo, 3600 segundos equivale a una hora. Un cambio de TTL no acorta retroactivamente el tiempo que ya tenían las respuestas almacenadas.

## ¿Cómo compruebo si el cambio ya está aplicado?

### 1. Consulta los nameservers

En una terminal de Windows, macOS o Linux que tenga nslookup disponible, ejecuta:

```bash
nslookup -type=NS tudominio.com 1.1.1.1
```

Si estás delegando el dominio a Pecmo, el resultado esperado será:

- `ns1.pecmo.com.mx`
- `ns2.pecmo.com.mx`
- `ns3.pecmo.com.mx`

Sustituye el dominio de ejemplo por el real.

### 2. Consulta una respuesta DNS en diferentes resolutores

```bash
nslookup tudominio.com 1.1.1.1
nslookup tudominio.com 8.8.8.8
```

Si estás cambiando correo, también puedes consultar los MX:

```bash
nslookup -type=MX tudominio.com 1.1.1.1
```

Si conoces los valores esperados, compara las respuestas. No todos los resolutores tienen exactamente el mismo estado de caché.

### 3. Consulta directamente los servidores de Pecmo

Cuando el dominio ya tiene su zona creada en Pecmo, puedes consultar un registro directamente:

```bash
nslookup -type=A tudominio.com ns1.pecmo.com.mx
nslookup -type=A tudominio.com ns2.pecmo.com.mx
nslookup -type=A tudominio.com ns3.pecmo.com.mx
```

Estas consultas permiten distinguir una respuesta del servidor DNS de una almacenada por un resolutor. Si los servidores de Pecmo no responden coherentemente cuando deberían, contacta a soporte en lugar de seguir modificando los registros.

## ¿Qué puedo hacer mientras se actualiza?

- No cambies repetidamente los nameservers o registros sin determinar la causa del problema.
- Mantén el proveedor anterior activo mientras sea necesario para atender el tráfico que aún lo utiliza.
- Sigue accediendo a tu cPanel desde [https://srvdr.pecmo.com.mx:2083](https://srvdr.pecmo.com.mx:2083) si tu cuenta ya está activa.
- Para correo en Pecmo, utiliza [Webmail](https://srvdr.pecmo.com.mx:2096) si tu buzón ya existe. Esto no implica que todos los mensajes externos ya se estén entregando a Pecmo.
- Si aparece un error SERVFAIL después de cambiar los nameservers, revisa con soporte la zona y la configuración DNSSEC en vez de desactivar la validación.

## ¿Puedo acelerar el proceso?

Para cambios futuros planificados, considera reducir el TTL de los registros que vayas a modificar con suficiente antelación, si tu proveedor permite hacerlo. Consulta a soporte si se trata de una migración importante.

Limpiar la caché de tu equipo o probar con otra red puede ayudarte a comprobar el estado desde otro lugar, pero no acelera globalmente las cachés de Internet.

## Cuándo solicitar ayuda

Si el dominio no resuelve correctamente desde distintos resolutores después del plazo previsto, proporciona a soporte el nombre del dominio, el cambio realizado, la hora aproximada y los resultados de las consultas.

## Artículos relacionados

- [Apuntar tu dominio a los DNS de Pecmo](/docs/dominios/apuntar-dominio-a-dns)
- [Entender los registros DNS](/docs/dominios/entender-registros-dns)

**Referencia técnica:** [Documentación oficial](https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/).
