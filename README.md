# Amigo Secreto Familiar

Primera base visual de la aplicación. Incluye una página de bienvenida y un formulario de inicio de sesión conectado a Supabase Auth.

## Requisitos
- Node.js 20 o superior
- Un proyecto de Supabase

## Ejecutar localmente
1. Descargá e instalá Node.js desde https://nodejs.org/
2. Descomprimí este proyecto.
3. Abrí una terminal dentro de la carpeta del proyecto.
4. Ejecutá `npm install`.
5. Copiá `.env.example` como `.env.local`.
6. Completá `VITE_SUPABASE_URL` y `VITE_SUPABASE_PUBLISHABLE_KEY`.
7. Ejecutá `npm run dev` y abrí la dirección local que muestra Vite.

## Seguridad y estado
- Nunca agregués claves `sb_secret_` o `service_role` al frontend ni al repositorio.
- Este primer corte solo incluye bienvenida e inicio de sesión. No incluye aún CRUD de eventos, participantes, listas, sorteo ni despliegue.
- Las Edge Functions configuradas previamente deben revisarse y probarse antes de utilizarlas con datos reales. La función `admin-manage` publicada hasta ahora solo valida el acceso; no implementa todavía operaciones administrativas.
- Los enlaces de participantes, sus permisos y el manejo privado de reservas deben completarse y probarse antes del lanzamiento.
