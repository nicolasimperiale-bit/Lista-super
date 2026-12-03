# CLAUDE.md — Lista del súper

Contexto para seguir iterando en esta app con Claude.

## Usuario y uso

- Nicolas hace la compra semanal en Málaga repartida entre Mercadona, Lidl y Aldi, y compra casi lo mismo cada semana.
- La usa sobre todo en el **móvil**, de pie en el súper y con una mano: targets de 44 px o más, filas grandes y nada que dependa de hover.
- Interfaz en español de España (tú). Algunos productos tienen nombres rioplatenses (zapallo, papas, yerba, mila) y se respetan tal cual.

## Arquitectura

- **Un solo archivo** `index.html`: CSS en `<style>`, JS en un `<script>` dentro de un bloque `{ }`. Sin build ni dependencias, salvo Google Fonts (Archivo + Inter).
- Estado en memoria `S = { stores, products, list }`:
  - `stores[]`: `{ id, name, color, order[] }`
  - `products[]`: `{ id, name, store, cat, staple }` (este es el «repositorio»)
  - `list{}`: `{ [productId]: { qty, done } }` (la compra de esta semana)
- Estado de UI `UI = { tab, mode, q, loaded }`. `tab` es `'all'` o el id de un súper; `mode` es `list`, `repo` o `shop`. Ambos se recuerdan en `localStorage`.
- `render()` vuelve a pintar las pestañas y la vista activa, y conserva el foco y el texto del input.
- Eventos: delegación en `document`, con `data-act` en la vista principal y `data-s` en los paneles (sheets).
- Persistencia:
  - Si `window.claude.use('db')` existe (artifact de claude.ai), guarda en dos documentos: `app/catalog` (`{stores, products}`) y `app/list` (`{items}`). La escritura se agrupa con un debounce de 450 ms, va de una en una y escucha en vivo con `onSnapshot`.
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
- Precio por producto y total estimado por súper.
- Exportar o importar el repositorio (JSON) desde la propia app.
- Historial de compras y «lo que más compras».
