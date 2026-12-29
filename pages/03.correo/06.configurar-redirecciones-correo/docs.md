---
title: 'Configurar redirecciones de correo en cPanel'
menu: 'Redirecciones de correo'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - redirecciones
    - forwarders
    - cpanel
    - correo
metadata:
  description: 'Reenvía automáticamente mensajes de una dirección a otra.'
---

## Resumen

Una redirección permite enviar automáticamente una copia de los mensajes recibidos en una dirección a otra, por ejemplo de `ventas@tudominio.com` a `administracion@tudominio.com`.

## Paso 1: Entra a cPanel

Inicia sesión en [https://srvdr.pecmo.com.mx:2083](https://srvdr.pecmo.com.mx:2083). Busca **Redireccionadores** (Forwarders) en la sección de correo electrónico.

## Paso 2: Crea la redirección

1. Pulsa **Añadir redireccionador** (Add Forwarder).
2. En la dirección que se va a reenviar, escribe el nombre antes de la arroba.
3. Selecciona el dominio correcto.
4. Selecciona el destino de reenvío a otra dirección de correo y escribe la dirección completa.
5. Guarda pulsando **Añadir redireccionador**.

Si la dirección original tiene un buzón, normalmente conservará una copia además de reenviar el mensaje. No elimines el buzón original para ahorrar espacio sin comprobar antes qué mensajes necesitas conservar.

## Paso 3: Prueba el reenvío

Desde una cuenta diferente, envía un mensaje de prueba a la dirección original. Comprueba que llega a la dirección de destino.

## Notas y solución de problemas

- Verifica que el destino está escrito correctamente.
- Evita crear redirecciones circulares entre dos direcciones.
- Si el destino es un proveedor externo, sus filtros pueden rechazar mensajes reenviados. Revisa Spam y los avisos de entrega.
- Para quitar una redirección, vuelve a **Redireccionadores** y elimina la entrada correspondiente. No confundas esta acción con eliminar el buzón completo.

No reenvíes información confidencial a una dirección externa sin autorización.

## Artículos relacionados

- [Crear una cuenta de correo](/docs/correo/crear-cuenta-correo)
- [Configurar respuestas automáticas](/docs/correo/configurar-respuestas-automaticas)
