# Guía: ROSARIO + Supabase + GitHub + Netlify

Tu proyecto Supabase: `https://nnwtughfiyqyagqjpkvv.supabase.co` (la clave pública ya está puesta en `index.html`).

## Paso 1. Crear las tablas (2 min)
1. Supabase → **SQL Editor** → **New query**.
2. Pega TODO el archivo `supabase.sql` y pulsa **Run**. Debe decir "Success".
   (Si lo ejecutas otra vez no pasa nada.)

## Paso 2. Desactivar la confirmación por correo
Supabase → **Authentication** → **Sign In / Providers** → **Email** → apaga **Confirm email** → **Save**.
Así los clientes nuevos entran al instante.

## Paso 3. Crear la cuenta ADMIN (hazlo primero)
1. Abre tu página → **Ingresar** → **Crear cuenta**.
2. Correo: `lareyccolomita@gmail.com`. Elige una contraseña FUERTE (no uses `ccoloma`, está escrita en versiones viejas de la página).
3. Comprueba: Supabase → **Table Editor** → `profiles`: tu fila debe decir `role = admin`.
   - Si dice `cliente`: en SQL Editor ejecuta
     `update profiles set role='admin' where lower(email)='lareyccolomita@gmail.com';`
4. Cierra sesión y entra otra vez: ahora te lleva al **panel de administrador**.

> Importante: crea la cuenta admin antes de publicar el enlace, porque quien registre ese correo primero queda como admin.

## Paso 4. URL del sitio
Supabase → **Authentication** → **URL Configuration** → **Site URL** = la dirección de tu Netlify (ej. `https://tu-sitio.netlify.app`).

## Paso 5. Subir a GitHub y Netlify
Sube a tu repositorio estos archivos (reemplazando los anteriores):
- `index.html`
- `logo.png`
- carpeta `img/`
- carpeta `js/` (contiene `supabase.js`; sin ella nada funciona)

Netlify se actualiza solo. Luego pulsa **Ctrl+F5**.

## Qué guarda Supabase
| Dónde | Qué |
|---|---|
| Authentication → Users | correos y contraseñas (cifradas) de los usuarios |
| `profiles` | correo, nombre y rol (cliente/admin) |
| `products` | productos, precios y foto |
| `orders` | pedidos, total, estado y ruta del comprobante |
| `reports` | reportes de los clientes |
| Storage → `comprobantes` | capturas de pago (privado) |
| Storage → `evidencias` | fotos de reportes (privado) |
| Storage → `productos` | fotos de productos (público) |

## Seguridad (ya incluida)
- El total del pedido lo calcula la base de datos, no el navegador.
- Un cliente solo ve sus pedidos y no puede marcarse "pagado" ni volverse admin.
- Solo el admin sube fotos de productos y ve todos los comprobantes.
- Nunca pegues una clave `sb_secret_` o `service_role` en la página.

## Si algo falla
- **Entro como admin y veo el panel de cliente:** revisa `profiles.role` (Paso 3.3).
- **"Correo o contraseña incorrectos":** la cuenta no existe en este proyecto; créala con "Crear cuenta".
- **No se ven productos nuevos:** Ctrl+F5.
- **No suben fotos:** confirma que ejecutaste el SQL completo (crea los 3 buckets de Storage).
