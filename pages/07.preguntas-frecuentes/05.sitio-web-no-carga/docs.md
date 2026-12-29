---
title: '¿Por qué no puedo acceder a mi sitio web?'
menu: 'Mi sitio web no carga'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Preguntas frecuentes
  tag:
    - sitio-web
    - diagnostico
    - dns
    - ssl
    - hosting
metadata:
  description: 'Identifica si un problema de acceso se relaciona con el dominio, DNS, SSL, almacenamiento o la aplicación.'
---

## Respuesta rápida

Un sitio que no carga puede deberse a problemas del dominio, DNS, certificado SSL, configuración del sitio, almacenamiento o conectividad. Antes de realizar cambios, identifica el mensaje exacto del navegador.

## 1. Comprueba la dirección y la conexión

Prueba la dirección completa de tu sitio. Abre una ventana privada y, si puedes, prueba desde otro dispositivo o una red diferente, por ejemplo datos móviles.

Si el problema ocurre únicamente en una red o equipo, puede deberse a una caché, resolución DNS local o configuración de conectividad.

## 2. Revisa el dominio

Si registraste, renovaste o cambiaste recientemente los DNS del dominio, comprueba su estado en el proveedor donde lo administras.

Puedes consultar sus servidores DNS:

```bash
nslookup -type=NS tudominio.com
```

Si lo delegaste a Pecmo, esperamos que aparezcan `ns1.pecmo.com.mx`, `ns2.pecmo.com.mx` y `ns3.pecmo.com.mx` una vez actualizado el cambio. Consulta la [guía de propagación DNS](/docs/dominios/propagacion-dns) antes de realizar modificaciones adicionales.

## 3. Identifica el mensaje de error

| Mensaje habitual | Qué revisar |
|---|---|
| Dominio no encontrado o NXDOMAIN | Estado del dominio y registros DNS |
| Tiempo de espera agotado | Conectividad, resolución y disponibilidad del servicio |
| Advertencia de certificado | Vigencia, nombre y cadena del certificado SSL |
| 403 Forbidden | Permisos, reglas de acceso y archivos del sitio |
| 404 Not Found | Ruta, nombre del archivo y raíz de documentos |
| 500 Internal Server Error | Configuración o errores de la aplicación y servidor |
| Demasiadas redirecciones | Reglas HTTP/HTTPS, aplicación, proxy o CDN |

Un código de error puede tener varias causas. La tabla es una guía de diagnóstico, no una indicación para cambiar automáticamente configuraciones del servidor.

## 4. Comprueba cPanel y el almacenamiento

Intenta entrar a [cPanel](https://srvdr.pecmo.com.mx:2083). Si tienes acceso, revisa el espacio disponible, la raíz del dominio y si los archivos del sitio siguen presentes.

Si cPanel o tu aplicación muestran registros de errores, revisa los mensajes correspondientes al momento del fallo. Evita publicar información sensible de esos registros.

No elimines archivos, cambies permisos a 777 ni restaures una copia sin confirmar antes qué provocó el problema.

## 5. Solicita ayuda

Si el sitio sigue sin cargar, [crea un ticket de soporte](/docs/preguntas-frecuentes/crear-ticket-soporte) con la URL exacta, el mensaje de error, la hora aproximada en que comenzó y las comprobaciones que ya hiciste.

Si existe una advertencia de seguridad, no ignores el certificado ni introduzcas credenciales.

## Artículos relacionados

- [Apuntar un dominio a Pecmo](/docs/dominios/apuntar-dominio-a-dns)
- [Instalar un certificado SSL](/docs/seguridad/activar-certificado-ssl)
- [Consultar y liberar espacio del hosting](/docs/archivos/liberar-espacio-disco)

**Referencia:** [Documentación oficial](https://docs.cpanel.net/cpanel/the-cpanel-interface/getting-started-in-cpanel/).
