# Estadísticas de The Vindicators — puesta en marcha (una sola vez)

Cuenta, sin cookies ni datos personales: escuchas de cada tema del reproductor de la web, visitas por página y país.
Se ven en el panel privado: https://frigidairetango.com/admin/stats.html (botón "The Vindicators").

1. **Base de datos (D1):** Cloudflare → Storage & Databases → D1 → *Create database* → nombre `vindicators-listens`.
   En su pestaña **Console** pega y ejecuta `db/schema.sql` (crea las tablas `plays` y `views`).
2. **Conectarla al sitio:** Workers & Pages → proyecto de The Vindicators → Settings → Bindings → *Add* → D1 database →
   nombre de variable `LISTEN_DB` → elige `vindicators-listens`.
3. **Clave del panel:** Settings → Variables and secrets → nueva variable `ADMIN_KEY` (puede ser la misma que usas en Frigidaire Tango).
4. **Publicar:** commit + push de la carpeta completa (incluye `functions/`). Si el proyecto no está conectado a GitHub, sube la carpeta entera con Direct Upload.
5. **Comprobar:** abre el sitio, reproduce un tema más de 3 segundos y mira el panel: debe aparecer 1 visita y 1 escucha.

Notas
- `functions/assets/audio/[[path]].js` hace que los audios admitan "saltar" con la barra del reproductor (HTTP Range).
- Los temas se agrupan por disco según la carpeta del audio: `tar` = That's All Rock, `rr` = Roots Revolution, `mc` = Live at Monte Cruz, `gal` = galería.
- Si no hay `LISTEN_DB`, la web funciona igual: simplemente no guarda nada.

**Clave de solo lectura para el grupo:** crea una variable `VIEW_KEY` en este proyecto (Settings → Variables and secrets). Sirve solo para ver las estadísticas de este sitio en el panel.
