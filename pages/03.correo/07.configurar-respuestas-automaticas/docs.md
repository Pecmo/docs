---
title: 'Configurar respuestas automáticas en cPanel'
menu: 'Respuestas automáticas'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Correo
  tag:
    - autoresponders
    - cpanel
    - correo
metadata:
  description: 'Crea mensajes de ausencia, vacaciones o confirmaciones automáticas.'
---

## Resumen

Una respuesta automática permite informar a quien te escribe que no estás disponible o que has recibido su mensaje. Los mensajes recibidos siguen llegando al buzón normalmente.

## Paso 1: Abre la herramienta

Entra a [cPanel](https://srvdr.pecmo.com.mx:2083) y busca **Contestadores automáticos** o **Respuestas automáticas** (Autoresponders) en la sección de correo electrónico.

## Paso 2: Crea una respuesta

Pulsa **Añadir contestador automático** (Add Autoresponder) y completa el formulario:

| Campo | Ejemplo |
|---|---|
| Juego de caracteres | UTF-8 |
| Intervalo | 24 horas |
| Correo y dominio | Tu cuenta de correo |
| De | Tu nombre o empresa |
| Asunto | Fuera de oficina |
| Cuerpo | El mensaje que recibirá el remitente |

El intervalo indica cuánto tiempo debe transcurrir antes de volver a responder a la misma dirección. Un intervalo de 24 horas evita enviar una respuesta repetida por cada mensaje de una conversación.

### Ejemplo de mensaje

> Gracias por escribirnos. Por el momento no estamos disponibles. Atenderemos tu mensaje tan pronto como nos sea posible. Gracias por tu comprensión.

Evita incluir información privada, fechas de viaje detalladas o datos que no deban enviarse automáticamente a cualquier remitente.

## Paso 3: Define cuándo estará activa

Selecciona si la respuesta debe comenzar inmediatamente o en una fecha específica. Si se trata de unas vacaciones, establece también la fecha de finalización.

Guarda la configuración.

## Paso 4: Prueba la respuesta

Envía un mensaje desde otra cuenta y comprueba que recibes la respuesta automática. Si pruebas varias veces desde la misma dirección, recuerda el intervalo que configuraste.

Para desactivarla antes de su fecha de finalización, vuelve a la herramienta y elimina o modifica la respuesta automática.

## Artículos relacionados

- [Entrar a tu correo desde Webmail](/docs/correo/acceder-por-webmail)
- [Configurar redirecciones de correo](/docs/correo/configurar-redirecciones-correo)
