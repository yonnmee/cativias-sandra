# Sandra Empanadas · Página de pedidos

Página estática (HTML, CSS y JavaScript puro, sin dependencias ni compilación) para pedir empanadas en La Romana, RD. El pedido se envía por WhatsApp.

Responde siempre en español, con explicaciones cortas y sin tecnicismos.

## Reglas

- Todo el sitio vive en `pedir/`. No muevas ni crees archivos del sitio fuera de esa carpeta.
- Nombres de archivo siempre en minúsculas.
- **Nada llega a `main` sin confirmación explícita de la persona.** Cada cambio en `main` se publica solo en https://cativias-sandra.vercel.app. Trabaja en una rama, explica qué cambió y pregunta antes de fusionar.
- No cambies precios, textos, horario ni teléfono si no te lo piden.
- En cambios de diseño, no toques la lógica de `pedir/app.js`.

## Archivos

- `pedir/index.html`: estructura, ventanas y textos.
- `pedir/styles.css`: diseño. Los colores y efectos están como variables en `:root`.
- `pedir/app.js`: productos, carrito, cuentas, administrador y mensaje de WhatsApp.

## Datos del negocio

- WhatsApp: `18098132962` (visible como 809-813-2962). Está en `NEGOCIO` de `app.js` y también escrito en `index.html`: si cambia, actualiza los dos.
- Horario: lunes a sábado de 8:00 a. m. a 6:00 p. m.; domingo de 8:00 a. m. a 3:00 p. m. Está en `NEGOCIO.horario` y en los textos del encabezado y del pie de `index.html`.
- Precios en RD$. Se cambian en `PRODUCTOS_POR_DEFECTO` de `app.js`.
- Los cambios del panel de administrador solo se guardan en ese navegador (`localStorage`); no cambian lo que ven los clientes. Un navegador con productos guardados desde el panel seguirá mostrando los suyos aunque cambie `app.js`.

## Diseño: Liquid Glass

Premium, minimalista, cálido, al estilo de una app de iPhone.

- Paleta: Ivory `#FCF9F2`, Cream `#F2EFE7`, Sand `#EDE6D5`, Golden Amber `#BE8B21`, Soft Gold `#C79D45`, Antique Gold `#8F7B2F`, Olive Green `#5C6635`, Deep Olive `#465B36`, Dark Text `#1F211A`.
- Cristal (desenfoque 20–24 px, saturación 150–170 %) en encabezado, pestañas, barra inferior y ventanas. Superficies ivory y cream en tarjetas y formularios.
- Bordes redondeados de 20–28 px y transiciones de 250–350 ms.
- Contraste mínimo de 4.5:1 en textos pequeños: texto oscuro sobre botones dorados y blanco sobre el dorado oscurecido del encabezado.

## Antes de dar un cambio por terminado

- Revisa la página a 320, 375 y 1200 px de ancho: nada debe salirse ni cortarse.
- Comprueba que se pueda agregar un producto, abrir "Ver mi pedido" y que el enlace apunte a `wa.me/18098132962`. No envíes mensajes reales.
- Si algo no se pudo probar, dilo.
