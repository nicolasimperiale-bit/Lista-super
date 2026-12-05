# CLAUDE.md — Lista del súper

Contexto para seguir iterando en esta app con Claude.

## Usuario y uso

- Nicolas hace la compra semanal en Málaga repartida entre Mercadona, Lidl y Aldi, y compra casi lo mismo cada semana.
- La usa sobre todo en el **móvil**, de pie en el súper y con una mano: targets de 44 px o más, filas grandes y nada que dependa de hover.
- Interfaz en español de España (tú). Algunos productos tienen nombres rioplatenses (zapallo, papas, yerba, mila) y se respetan tal cual.

## Arquitectura

- **Un solo archivo** `index.html`: CSS en `<style>`, JS en un `<script>` dentro de un bloque `{ }`. Sin build ni dependencias, salvo Google Fonts (Archivo + Inter).
- Estado en memoria `S = { stores, products, list, tickets }`:
  - `stores[]`: `{ id, name, color, order[] }`
  - `products[]`: `{ id, name, store, cat, staple, price?, priceAt?, alias?[] }` (este es el «repositorio»). `price` es el último precio por unidad sacado de un ticket, y `alias` guarda cómo aparece en los tickets (normalizado), para vincularlo solo la próxima vez.
  - `list{}`: `{ [productId]: { qty, done } }` (la compra de esta semana)
  - `tickets[]`: `{ id, store, date:'AAAA-MM-DD', total, lines:[{ name, pid, qty, price }] }`. `price` es el importe de la línea y `pid` puede estar vacío (línea sin vincular).
- Estado de UI `UI = { tab, mode, per, q, loaded }`. `tab` es `'all'` o el id de un súper; `mode` es `list`, `repo`, `shop` o `spend` (Gastos); `per` es el periodo de Gastos (`30`, `90`, `365` o `all`). Se recuerdan en `localStorage`.
- Tickets: «Terminar compra» guarda lo comprado en `localStorage['super-bought']` (`LB`, por dispositivo) y ofrece añadir el ticket, que se rellena con esos productos. `parseTicket()` lee texto pegado (Mercadona, Lidl, Aldi: cantidad delante, precio unitario y total, líneas de peso en kg, «2 x 0,79» y descuentos). `match()` vincula cada línea por alias o por palabras en común. Al guardar se actualizan `price`, `priceAt` y `alias` del producto.
- `render()` vuelve a pintar las pestañas y la vista activa, y conserva el foco y el texto del input.
- Eventos: delegación en `document`, con `data-act` en la vista principal y `data-s` en los paneles (sheets).
- Persistencia:
  - Si `window.claude.use('db')` existe (artifact de claude.ai), guarda en tres documentos: `app/catalog` (`{stores, products}`), `app/list` (`{items}`) y `app/tickets` (`{items}`, un array). La escritura se agrupa con un debounce de 450 ms, va de una en una y escucha en vivo con `onSnapshot`.
  - Si no existe pero `window.FIREBASE_CONFIG` (de `firebase-config.js`) tiene `apiKey`, carga el SDK compat de Firebase 10.12.2 desde gstatic y pide login con Google (popup, o redirect como alternativa). Usa Firestore con los **mismos paths y la misma API** (`db.doc(path).onSnapshot/set`), con `enablePersistence` para funcionar sin señal. Si el catálogo está vacío, lo siembra desde `data/productos.json`. Las reglas (`firestore.rules`) solo admiten una lista de emails.
  - Si tampoco hay Firebase, usa `localStorage['super-state']`. La primera vez carga `data/productos.json`.
- Categorías en `CATS` (`[clave, nombre, palabras clave]`). `guess(nombre)` elige la categoría con la palabra clave más larga que coincide (sin tildes).

## Reglas al editar

- Todo texto que venga de datos pasa por `esc()` antes de entrar en HTML.
- Nada de `alert`, `confirm` ni `prompt`: se usan sheets propios y un toast con «Deshacer».
- Probar con anchos de 360 px y de 760 px, en tema claro y oscuro (`light-dark()` en `:root`).
- Mantenerlo en un solo archivo salvo que crezca mucho.

## Ideas para próximas iteraciones

- Cantidad o unidad por defecto en el producto (p. ej. «x2», «800 g»).
- Exportar o importar el repositorio y los tickets (JSON) desde la propia app.
- Leer el ticket desde una foto (OCR). Hoy se pega el texto (Texto en vivo del iPhone o ticket digital).
- Si `app/tickets` se acerca a 1 MB (unos 400 tickets), partirlo por año.
