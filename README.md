# Campamento 2026 · ¿Quién lleva qué?

Página para repartir lo que cada uno lleva al campamento. Funciona en celular y computadora.

1. **Lista de items**: se puede editar cualquier nombre, eliminar o agregar items nuevos.
2. **¿Quién lo lleva?**: se elige al responsable de cada item (darkesthj, Esteban, Rxdrx, Rogy, Zohan).
3. **Resumen por persona**: lo que lleva cada uno y lo que falta asignar.

## Publicarla (GitHub Pages)

Repo → Settings → Pages → Source: `Deploy from a branch` → `main` / `(root)` → Save.
Queda en `https://eliascalixto.github.io/Campamento2026/`.

## Que todos editen la misma lista (Firebase, gratis)

Sin esto, cada persona ve solo sus propios cambios (se guardan en su navegador).

1. Entra a https://console.firebase.google.com → **Agregar proyecto** (puedes desactivar Analytics).
2. Menú **Compilación → Realtime Database → Crear base de datos** → elige ubicación → **Modo de prueba**.
3. En **Reglas**, deja esto y publica (cualquiera con el link puede editar solo esta lista):
   ```json
   {
     "rules": {
       "campamento2026": { ".read": true, ".write": true }
     }
   }
   ```
4. **Configuración del proyecto (⚙️) → Tus apps → Web (`</>`)** → registra la app y copia el objeto `firebaseConfig`.
5. En `index.html`, reemplaza `const FIREBASE_CONFIG = null;` por ese objeto (debe incluir `databaseURL`).
6. Haz commit y push. La etiqueta de arriba debe decir **"En vivo"**.

Para cambiar los nombres de las personas, edita `PEOPLE` en `index.html`.
