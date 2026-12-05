# Lista del súper

Una app web para hacer la compra semanal repartida entre varios supermercados (Mercadona, Lidl, Aldi…).

## Qué hace

- **Pestañas por súper y «Todos»**: cada súper tiene su pestaña con lo pendiente, y «Todos» muestra la lista entera agrupada por súper.
- **Lista**: la compra de esta semana. Al escribir te sugiere productos del repositorio. Si el producto es nuevo, lo guarda y adivina la sección.
- **Repositorio**: todos tus productos. ✓ añade o quita de la lista, ★ marca un producto como habitual, y «Añadir habituales» carga la compra fija de una vez.
- **Comprando**: una guía en la tienda con filas grandes para marcar, barra de progreso y «En el carro». «Ordenar pasillos» sigue el orden en que recorres cada súper, y «Terminar compra» limpia solo lo comprado.
- **Gastos**: al terminar la compra, haz una foto de cada ticket (o elige la captura o el PDF; si fuiste a varios súpers, elige varios a la vez). Claude lee las líneas, las vincula con tus productos y lo que no estaba en el repositorio se añade como producto nuevo. Necesita una clave de la API de Anthropic, que se guarda solo en el dispositivo (la app explica cómo conseguirla). Sin clave, puedes pegar el texto del ticket o escribir los importes. Cada producto aprende cómo aparece en el ticket y guarda el último precio. Verás el total, la media por semana, el gasto por súper, por sección y por mes, lo que más compras (con subidas o bajadas de precio) y el historial de tickets.
- Con precios guardados, la Lista muestra un total estimado.
- Quitar, vaciar o terminar se puede deshacer.

## Estructura

```
index.html           La app completa (HTML + CSS + JS, sin dependencias)
firebase-config.js   Configuración de Firebase (null = solo en este dispositivo)
firestore.rules      Reglas de seguridad: solo tu cuenta y la de Belén
data/productos.json  Repositorio inicial: súpers y productos
GUIA.md              Paso a paso: GitHub Pages + Firebase para compartir
manifest.json        Para instalarla en el móvil como app
icon.svg             Icono
CLAUDE.md            Contexto para seguir iterando con Claude
```

## Usarla

1. Sube estos archivos a un repositorio de GitHub.
2. En **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`.
3. Abre `https://<tu-usuario>.github.io/<repo>/` en el móvil y usa **«Añadir a pantalla de inicio»**.

En local: `python3 -m http.server` dentro de la carpeta y abre `http://localhost:8000`. Si abres `index.html` con doble clic, no carga `productos.json`, porque el navegador bloquea `fetch` en `file://`.

## Datos

- **Con Firebase configurado** (ver `GUIA.md`): login con Google, datos en Firestore (`app/catalog`, `app/list` y `app/tickets`), compartidos en tiempo real y con soporte sin conexión.
- **Sin Firebase**: los datos se guardan en el navegador (`localStorage`, clave `super-state`). Cada dispositivo tiene su propia copia.
- La primera vez que se abre en un dispositivo (sin datos guardados), carga `data/productos.json`.
- Dentro de claude.ai (artifact), la misma app usa la base de datos compartida del artifact y se sincroniza entre dispositivos.

### Formato de `data/productos.json`

```json
{
  "stores":   [{ "id": "abc", "name": "Mercadona", "color": "#1f7a4d", "order": [] }],
  "products": [{ "id": "x1", "name": "Yerba", "store": "abc", "cat": "despensa", "staple": true }]
}
```

- `store`: el `id` de un súper, o `""` para «Cualquier súper».
- `cat`: `fruta`, `carne`, `pescado`, `lacteos`, `pan`, `despensa`, `bebidas`, `congelados`, `limpieza`, `higiene` u `otros`.
- `staple`: `true` si es habitual (★).
- `order`: orden de pasillos de ese súper (lista de `cat`). Si está vacío, usa el orden por defecto.
