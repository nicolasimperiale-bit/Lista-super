# Guía: publicar la app y compartirla con Belén

Son dos partes. Con la **A** ya tienes la app en el móvil, con los datos guardados en cada dispositivo. Con la **B** la lista pasa a estar en la nube y la compartes con Belén en tiempo real.

Tiempo aproximado: 15 minutos la A y 20 minutos la B. Es más cómodo hacerlo desde el ordenador.

---

## Parte A — Subir la app a GitHub Pages

### A1. Crear el repositorio
1. Entra en https://github.com con tu cuenta (`nicolasimperiale-bit`).
2. Arriba a la derecha, **+ → New repository**.
3. Nombre: `lista-super`. Visibilidad: **Public** (GitHub Pages gratis lo necesita). No marques «Add a README».
4. **Create repository**.

### A2. Subir los archivos
1. Descomprime `lista-super-repo.zip` en tu ordenador.
2. En el repo vacío, toca **uploading an existing file**.
3. Arrastra **todo el contenido** de la carpeta: `index.html`, `firebase-config.js`, `firestore.rules`, `manifest.json`, `icon.svg`, `README.md`, `CLAUDE.md`, `GUIA.md` y la carpeta `data`.
4. Abajo, **Commit changes**.

> Comprueba que `data/productos.json` quedó dentro de la carpeta `data`. Si se subió suelto, la app no encontrará tus productos.

### A3. Activar GitHub Pages
1. En el repo, **Settings → Pages**.
2. En *Build and deployment*: Source **Deploy from a branch**, Branch **main** y carpeta **/ (root)**. **Save**.
3. Espera 1 o 2 minutos y recarga. Aparece la URL:
   `https://nicolasimperiale-bit.github.io/lista-super/`

### A4. Instalarla en el móvil
- **iPhone (Safari):** abre la URL → botón Compartir → **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre la URL → menú ⋮ → **Instalar app** o **Añadir a pantalla de inicio**.

En este punto la app ya funciona, pero cada móvil tiene su propia lista. La parte B la hace compartida.

---

## Parte B — Backend con Firebase para compartir con Belén

Firebase es el servicio de Google que guarda la lista en la nube. El plan gratuito (Spark) sobra para esto: permite unas 50.000 lecturas y 20.000 escrituras al día.

Cómo queda: tú y Belén entráis con vuestra cuenta de Google. Solo esos dos emails pueden leer o escribir. Lo que marca uno lo ve el otro al instante, y funciona aunque en el súper haya poca cobertura (se sincroniza al recuperar señal).

### B1. Crear el proyecto
1. Ve a https://console.firebase.google.com y entra con tu cuenta de Google.
2. **Crear un proyecto** → nombre `lista-super` → continuar.
3. Google Analytics: **desactívalo** (no hace falta) → **Crear proyecto**.

### B2. Crear la base de datos (Firestore)
1. Menú izquierdo: **Compilación (Build) → Firestore Database → Crear base de datos**.
2. Ubicación: `europe-southwest1 (Madrid)` o `eur3 (Europe)`. No se puede cambiar después.
3. Modo: **producción** → **Crear**.

### B3. Pegar las reglas de seguridad
1. Dentro de Firestore, pestaña **Reglas**.
2. Borra lo que hay y pega el contenido de `firestore.rules`.
3. Cambia `TU_EMAIL@gmail.com` y `EMAIL_DE_BELEN@gmail.com` por vuestros Gmail reales, **en minúsculas**.
4. **Publicar**.

### B4. Activar el login con Google
1. Menú: **Compilación → Authentication → Comenzar**.
2. Pestaña **Método de inicio de sesión** → **Google** → **Habilitar** → elige tu email como correo de asistencia → **Guardar**.
3. Pestaña **Configuración → Dominios autorizados → Agregar dominio** → escribe `nicolasimperiale-bit.github.io` → **Agregar**.

### B5. Conectar la app con Firebase
1. Arriba a la izquierda, engranaje ⚙ → **Configuración del proyecto**.
2. En *Tus apps*, toca el icono **`</>`** (Web).
3. Apodo: `Lista súper`. **No** marques Firebase Hosting → **Registrar app**.
4. Verás un bloque `const firebaseConfig = { apiKey: ..., authDomain: ..., ... }`. Copia lo que hay entre llaves.
5. En GitHub, abre `firebase-config.js` → icono del lápiz (Edit) y cambia
   ```js
   window.FIREBASE_CONFIG = null;
   ```
   por
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "…",
     authDomain: "lista-super-xxxx.firebaseapp.com",
     projectId: "lista-super-xxxx",
     storageBucket: "…",
     messagingSenderId: "…",
     appId: "…"
   };
   ```
6. **Commit changes**. Espera 1 o 2 minutos a que GitHub Pages se actualice.

> La `apiKey` de Firebase **no es secreta**: solo identifica el proyecto y es normal que quede en un repo público. La seguridad la ponen las reglas del paso B3.

### B6. Primera entrada
1. Abre la app (recarga la página o cierra y abre la app instalada).
2. Toca **Entrar con Google** y elige tu cuenta.
3. La primera vez que la base de datos está vacía, la app **sube sola tu repositorio** (`data/productos.json`, con tus 3 súpers, 65 productos y la lista de esta semana).
4. En **+ Súper** verás «Conectado como tu@gmail.com» y el botón **Cerrar sesión**.

### B7. Belén
1. Pásale la URL `https://nicolasimperiale-bit.github.io/lista-super/`.
2. Que la instale en su móvil (paso A4) y entre con **su** Gmail, el que pusiste en las reglas.
3. Prueba: tú añades algo y a ella le aparece en un segundo.

---

## Si algo falla

| Síntoma | Solución |
|---|---|
| Al entrar sale `auth/unauthorized-domain` | Falta el paso B4.3 (dominio autorizado). |
| «Esta cuenta no está autorizada para la lista» | El email no coincide con el de `firestore.rules`. Revísalo en minúsculas y vuelve a **Publicar** las reglas. |
| En iPhone, desde el icono de inicio, el login no vuelve a la app | Abre la URL una vez en Safari, entra allí y luego vuelve a abrir la app desde el icono. |
| No aparecen mis productos | Revisa que exista `data/productos.json` en el repo (dentro de `data/`). |
| Cambié algo en GitHub y no se ve | Espera 2 minutos y recarga. En la app instalada, ciérrala del todo y ábrela de nuevo. |
| Quiero volver al modo sin nube | Pon `window.FIREBASE_CONFIG = null;` en `firebase-config.js`. |

---

## Tus datos actuales

`data/productos.json` tiene tu repositorio tal como estaba en Claude el 1/12/2026 a las 15:55. Si sigues editando en la versión de Claude antes de migrar, pide a Claude que lo vuelva a exportar.

Una vez en Firebase, la fuente de verdad es Firestore. Puedes verla y editarla a mano en **Firestore Database → Datos → colección `app`** (documentos `catalog` y `list`).

## Seguir iterando

Adjunta el repo `lista-super` a una sesión de Claude y pide cambios. `CLAUDE.md` le da todo el contexto (arquitectura, reglas e ideas pendientes).
