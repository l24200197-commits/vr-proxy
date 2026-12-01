# vr-proxy · Proxy inverso en Vercel

`vercel.json` reenvía `/api/*` hacia `https://TU-DOMINIO.duckdns.org/api/*` (Nginx → FastAPI). Así GitHub Pages (HTTPS) no hace peticiones HTTP (Mixed Content) y el tramo Vercel→EC2 también va cifrado.

1. Edita `vercel.json` y sustituye `vr-alumno.duckdns.org` por tu dominio.
2. Sube este repositorio a GitHub y, en Vercel: *Add New → Project → Import* → Framework Preset **Other** → Deploy.
3. Prueba: `https://PROYECTO.vercel.app/api/health` → `{"status":"ok"}`.

Los WebSockets **no** pasan por Vercel. CORS lo gestiona solo FastAPI (no se duplica aquí). No se activa caché de datos.
