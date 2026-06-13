# Guía para compartir la página con cuentas de usuario

Esta página puede funcionar de dos formas. Hoy está en **modo local** (cada
navegador guarda lo suyo). Para que puedas pasar un link a otras personas y que
cada una tenga su propia cuenta con sus cervezas probadas, hay que hacer dos
cosas, ambas gratis:

1. **Firebase** (Google): guarda las cuentas y los datos de cada persona.
2. **GitHub Pages**: publica la página y te da el link para compartir.

Sigue las partes en orden. La PARTE A la haces tú (necesita tu login de Google);
en la PARTE B yo te ayudo con los comandos.

---

## PARTE A — Crear la base de datos (Firebase)

### A1. Crear el proyecto
1. Entra a https://console.firebase.google.com con tu cuenta Google.
2. Clic en **"Crear un proyecto"** (o "Add project").
3. Ponle un nombre, por ejemplo `cervezas-chile`. Acepta los términos.
4. En el paso de Google Analytics puedes **desactivarlo** (no hace falta). Clic en
   **"Crear proyecto"** y espera unos segundos.

### A2. Registrar la app web y copiar la configuración
1. En la pantalla principal del proyecto, clic en el ícono **`</>`** (Web).
2. Ponle un apodo (ej. `web`). **No** marques "Firebase Hosting". Clic en
   **"Registrar app"**.
3. Te mostrará un bloque de código con `const firebaseConfig = { ... }`.
   **Copia ese bloque completo** (las llaves con apiKey, authDomain, etc.).
   Guárdalo: lo vamos a pegar en la página.

### A3. Activar el inicio de sesión por correo
1. Menú izquierdo: **Compilación (Build) → Authentication → Comenzar**.
2. Pestaña **"Sign-in method"** (Método de acceso).
3. Clic en **"Correo electrónico/contraseña"**, actívalo (**Habilitar**) y guarda.

### A4. Crear la base de datos Firestore
1. Menú izquierdo: **Compilación (Build) → Firestore Database → Crear base de datos**.
2. Elige una ubicación (ej. `southamerica-east1` o `us-central1`). Siguiente.
3. Empieza en **"modo de producción"** (lo dejamos seguro con reglas). Crear.

### A5. Poner las reglas de seguridad
1. Dentro de Firestore, pestaña **"Reglas" (Rules)**.
2. Borra lo que haya y pega exactamente esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      match /{sub=**} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

3. Clic en **"Publicar"**.

> Estas reglas hacen que **cada persona solo pueda ver y editar SUS propios
> datos**. Nadie puede leer las cervezas de otro.

### A6. (Importante) Autorizar el dominio donde se publica
Cuando tengas el link de GitHub Pages (Parte B), vuelve aquí:
**Authentication → Settings → Authorized domains → Add domain** y agrega
`almendrito.github.io` (o el dominio que te quede). Sin esto, el login no
funcionará desde el link público (sí funciona en local).

---

## Pegar la configuración en la página

Cuando tengas el bloque `firebaseConfig` de la PARTE A2, dímelo y yo lo pego en
`index.html`. O, si lo quieres hacer tú: abre `index.html`, busca la línea

```js
const FIREBASE_CONFIG = null;
```

y reemplázala por tu bloque, así:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza....",
  authDomain: "cervezas-chile.firebaseapp.com",
  projectId: "cervezas-chile",
  storageBucket: "cervezas-chile.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123...:web:abc..."
};
```

Con eso, al abrir la página ya aparece la pantalla de login.

> Tranquilo: estas claves de Firebase **son públicas por diseño** (van en el
> navegador). La seguridad está en las reglas de la PARTE A5, no en ocultar la
> config.

---

## PARTE B — Publicar la página (GitHub Pages)

### B1. Crear el repositorio (lo haces tú)
1. Entra a https://github.com/new con tu cuenta `Almendrito`.
2. Nombre del repositorio: `cervezas-chile`.
3. Marca **Público**. No agregues README ni nada. Clic en **"Create repository"**.

### B2. Subir la página (lo hago yo)
Avísame cuando el repo exista y yo corro los comandos de git para subir
`index.html`. Quedará publicado.

### B3. Activar Pages (lo haces tú)
1. En el repo: **Settings → Pages**.
2. En "Build and deployment" → Source: **Deploy from a branch**.
3. Branch: **main**, carpeta **/ (root)**. Guardar.
4. Espera ~1 minuto. Arriba aparecerá el link, del tipo
   `https://almendrito.github.io/cervezas-chile/`.

Ese es el link que compartes. No olvides la PARTE A6 (autorizar el dominio).

---

## Cómo lo usarán las otras personas
1. Abren el link.
2. Clic en "Crear cuenta", ponen su nombre, correo y una contraseña.
3. Marcan sus cervezas probadas, les ponen nota y comentarios.
4. Cada uno ve solo lo suyo. Pueden entrar después desde el celular o el
   computador con el mismo correo y contraseña.

## Costos
Todo esto entra de sobra en los planes **gratuitos** de Firebase (Spark) y
GitHub Pages para un grupo de amigos. No se cobra nada salvo que tuvieras
miles de usuarios muy activos.
