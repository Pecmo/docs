---
title: 'Crear y descargar copias de seguridad desde cPanel'
menu: 'Copias de seguridad'
published: true
visible: true
taxonomy:
  category:
    - docs
    - Seguridad
  tag:
    - backup
    - respaldos
    - cpanel
    - seguridad
metadata:
  description: 'Genera respaldos completos o parciales de tu hosting, descárgalos y consérvalos de manera segura.'
---

## Resumen

Una copia de seguridad te permite conservar datos importantes y prepararte para errores, cambios accidentales o problemas con tu sitio.

Te recomendamos mantener copias propias fuera del servidor, incluso si tu servicio de hosting dispone de respaldos. Consulta a Pecmo la disponibilidad y condiciones de recuperación incluidas en tu plan.

## Tipos de respaldo

| Tipo | Qué conserva |
|---|---|
| Respaldo completo | Una copia de la cuenta de cPanel según las opciones disponibles, que puede incluir archivos, bases de datos, correo y configuraciones |
| Respaldo parcial | Componentes seleccionados, como el directorio principal o una base de datos |
| Copia ZIP de una carpeta | Únicamente los archivos seleccionados |

Un ZIP de `public_html` no incluye por sí solo la base de datos ni los buzones de correo.

## Antes de empezar

Comprueba cuánto espacio libre tienes. El respaldo puede necesitar almacenamiento temporal y fallar si tu cuenta está cerca de su cuota. Si no hay suficiente espacio, consulta con Pecmo en lugar de borrar datos importantes o repetir el proceso insistentemente.

## Paso 1: Abre el Asistente de copias de seguridad

1. Entra a [cPanel](https://srvdr.pecmo.com.mx:2083).
2. En **Archivos**, busca **Asistente de copias de seguridad** (Backup Wizard) o **Copias de seguridad** (Backup).
3. Elige **Respaldar** (Back Up).

La disponibilidad de estas funciones depende de la configuración de tu plan.

## Paso 2: Genera un respaldo completo

1. Selecciona **Copia de seguridad completa** (Full Backup).
2. Si deseas descargarla desde cPanel, selecciona **Directorio principal** (Home Directory) como destino, siempre que dispongas de espacio.
3. Define una dirección de notificación si la interfaz te ofrece esa opción.
4. Pulsa **Generar copia de seguridad** (Generate Backup).
5. Espera a que termine. El tiempo depende del tamaño de tu cuenta.

No repitas la solicitud si la primera generación sigue en proceso. Si el respaldo falla, revisa el mensaje y el almacenamiento antes de intentar de nuevo.

## Paso 3: Descarga y conserva el respaldo

Cuando esté listo, descárgalo desde el listado de copias disponibles o la ubicación indicada en cPanel. Habitualmente será un archivo comprimido con extensión `.tar.gz`.

Comprueba que la descarga está completa y que puedes abrir el archivo y revisar su contenido sin publicar datos privados. Conserva al menos una copia fuera del hosting, en almacenamiento protegido al que solo tengan acceso las personas autorizadas.

Una vez que hayas confirmado la descarga y conservación de tu respaldo, puedes eliminar únicamente la copia temporal que generaste en el servidor para liberar espacio. No elimines respaldos administrados por el proveedor ni copias que todavía necesitas.

## Copias parciales y restauración

El Asistente de copias de seguridad también puede ofrecer descargas y restauraciones parciales del directorio principal, bases de datos y otros componentes disponibles.

Una restauración puede sobrescribir archivos o datos actuales. Antes de realizarla, genera un respaldo del estado actual y confirma qué componente necesitas recuperar.

**Importante:** la restauración automática de un respaldo completo normalmente requiere acceso a WHM. Si necesitas recuperar una cuenta completa, solicita asistencia a Pecmo y especifica la fecha del respaldo y los datos que deseas restaurar.

## Recomendaciones

- Genera copias adicionales antes de actualizar tu CMS, migrar un dominio o cambiar configuraciones importantes.
- Conserva varias versiones de tus datos, especialmente si tu sitio cambia con frecuencia.
- Protege los respaldos: pueden contener información de usuarios, credenciales, claves y bases de datos.
- Nunca dejes un respaldo en una carpeta pública del sitio.
- Revisa periódicamente que tus copias pueden utilizarse y que tienes un procedimiento de recuperación.

## Artículos relacionados

- [Consultar y liberar espacio en tu hosting](/docs/archivos/liberar-espacio-disco)
- [Comprimir y descomprimir archivos](/docs/archivos/comprimir-descomprimir-archivos)
- [Proteger tu cuenta de hosting](/docs/seguridad/proteger-cuenta-hosting)

**Referencia técnica:** [Documentación oficial](https://docs.cpanel.net/cpanel/files/backup-wizard/).
