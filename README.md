# Controlate
<!--
  Copyright (c) 2026 Pablo Daniel De Luca
  Ink318 Software
  Email: dress318@gmail.com
  Todos los derechos reservados.
-->

# Formulario de pedidos por WhatsApp

Página web de un solo archivo (`index.html`, con el CSS y el JavaScript adentro) para recibir pedidos de **venta y reparación de controles remotos**.

El cliente escanea un QR, completa el formulario y, al tocar el botón, se abre WhatsApp con el pedido ya escrito y dirigido al número del negocio. No usa servidor, base de datos ni cuentas: funciona en cualquier hosting estático.

## Cómo funciona

1. El cliente elige **Comprar un control** o **Reparar el mío**.
2. Completa nombre, teléfono, dirección y qué necesita.
3. Toca el botón: se abre WhatsApp con un mensaje como este:

```
*Nuevo pedido*
Tipo: Reparación
Nombre: ...
Teléfono: ...
Dirección: ...
Detalle: ...
```

4. El cliente toca **enviar** y el pedido llega al WhatsApp del negocio.

> WhatsApp no permite que una página web mande el mensaje sin que la persona lo confirme, ni adjuntar fotos automáticamente. Por eso el aviso en pantalla le pide al cliente que mande la foto del control en el mismo chat.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página completa (HTML, CSS y JS) |
| `README.md` | Este documento |

## Cambiar el número de WhatsApp

Abrí `index.html`, buscá la línea `var NUMERO = "..."` dentro del bloque `<script>` y poné el número con código de país, sin `+` ni espacios (ejemplo para Argentina: `5491112345678`).

## Publicarlo gratis con GitHub Pages

1. Subí `index.html` y `README.md` a un repositorio **público**.
2. Entrá a **Settings → Pages**.
3. En **Source** elegí **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guardá. En un minuto la página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
5. Generá un QR con esa dirección y listo.

## Seguridad

- No subas nunca archivos con claves o contraseñas (por ejemplo `.env`) a un repositorio público.
- El número de WhatsApp queda visible en el código de la página, porque es público por naturaleza.

## Autor y licencia

Copyright (c) 2026 Pablo Daniel De Luca — Ink318 Software  
Contacto: dress318@gmail.com

Todos los derechos reservados. No se permite copiar, modificar ni redistribuir este código sin autorización escrita del autor.
