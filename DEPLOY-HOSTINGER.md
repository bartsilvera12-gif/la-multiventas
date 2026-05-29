# Desplegar en Hostinger (Node.js)

Esta app es **TanStack Start (SSR)**: no alcanza con subir HTML, necesita un
**proceso Node escuchando en un puerto**. El puente que hace eso es
[`scripts/node-server.mjs`](scripts/node-server.mjs), arrancado por el shim
CommonJS [`app.cjs`](app.cjs).

## Por qué daba 403 Forbidden

Cuando la app Node **no arranca** (o no existe el bundle compilado), Passenger no
toma la request y el servidor web cae a servir la carpeta del sitio, que está vacía
o con el listado deshabilitado → **403**. Las dos causas típicas:

1. **Startup file en `.mjs`.** Passenger arranca CommonJS de forma confiable, pero
   un entry ESM (`.mjs`) puede fallar al cargar **sin log útil**. Por eso el startup
   file oficial es **`app.cjs`** (CommonJS), que hace `import()` dinámico del
   servidor real.
2. **Falta el build.** Si no existe `dist/server/server.js`, no hay SSR que servir.

Para confirmar que Passenger **sí** llega al proceso Node, ahora hay un healthcheck:
`GET /api/health` responde JSON aunque falte el bundle SSR.

---

## Estrategia oficial (una sola)

| Campo en hPanel → Node.js | Valor |
| --- | --- |
| **Node version** | 20.x o superior |
| **Application root** | la carpeta de tu app (ej. `~/lyamultiventas`) |
| **Application URL** | tu dominio (ej. `lyamultiventas.com`) |
| **Application startup file** | `app.cjs` |
| **Build command** | `npm run build:node` |
| **Start command** | `npm start` (= `node app.cjs`) |

- **`dist/` NO se commitea** (está en `.gitignore`). El build lo genera Hostinger
  con su propio Build command e inyecta sus variables `VITE_*` en ese momento.
- `npm run build:node` produce **`dist/client/`** (assets) y
  **`dist/server/server.js`** (bundle SSR con todas las dependencias adentro).
- `npm start` corre `node app.cjs`, que levanta `scripts/node-server.mjs`, sirve
  los estáticos de `dist/client` y manda el resto al SSR.

### Variables de entorno mínimas

En hPanel → Node.js → **Environment variables** (ver
[`src/backend/env.ts`](src/backend/env.ts)):

- `NODE_ENV` = `production`
- `ADMIN_SESSION_SECRET` (mínimo 32 caracteres)
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- + las `VITE_*` / Postgres que ya uses

> Sin estas, la tienda arranca igual pero cae a datos de ejemplo (mock) y el panel
> admin no funciona. **No** las pongas en el repo.

---

## Flujo de despliegue

### A) Por Git con build en el servidor (recomendado)

1. `git push` a `main` (sin `dist/`).
2. En hPanel hacé el **pull** del repo.
3. Asegurate de que el **Build command** sea `npm run build:node` y ejecutalo
   (botón **Run build** / **Build**). Esto crea `dist/`.
4. **Restart** de la app Node (un pull NO reinicia el proceso).

### B) Si tu plan NO puede compilar (poca RAM) — subir `dist/` a mano

El bundle SSR ya incluye todas las dependencias, así que en el servidor no hace
falta `node_modules`:

1. En tu PC:
   ```bash
   npm ci
   npm run build:node
   ```
2. Subí a la carpeta de la app (Administrador de archivos o FTP/SSH) **solo**:
   - `dist/` (completa)
   - `app.cjs`
   - `scripts/node-server.mjs`
   - `package.json`
3. Startup file `app.cjs` y **Restart**.

> No subas `dist/` por git: se mantiene fuera del repo a propósito.

---

## Verificar que está vivo

Con la app corriendo (local o en Hostinger):

```bash
curl -i https://TU-DOMINIO/api/health
```

Respuesta esperada (200):

```json
{ "ok": true, "runtime": "node", "ts": "...", "hasDistClient": true, "hasDistServer": true }
```

- `hasDistServer: false` → faltó `npm run build:node`. La tienda dará 500 claro
  (no 403 mudo) hasta que compiles.
- Si `/api/health` **no** responde pero `/` da 403 → Passenger no está arrancando
  `app.cjs`: revisá el startup file y los registros de la app en hPanel.

---

## Probar localmente

```bash
npm ci
npm run build:node
npm start                       # http://localhost:3000

curl -i  http://localhost:3000/api/health
curl -I  http://localhost:3000/
curl -I  http://localhost:3000/admin/login
```

El servidor toma el puerto de `process.env.PORT` (que Hostinger/Passenger inyecta,
sea número o socket) o usa `3000` por defecto.

---

## Nota sobre Vercel

El repo sigue soportando Vercel con `npm run vercel-build` (genera
`.vercel/output/`). Los cambios de Hostinger **no** rompen ese flujo.
