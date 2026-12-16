# ARTIFIRA: guía de envío y pruebas

## Estructura
```
index.html      Landing completa (SEO, GEO, JSON-LD, formulario, cookies, textos legales)
api/contact.js  Función serverless (Vercel) con Nodemailer: notificación + autorespuesta
contact.php     Alternativa para hosting con PHP
.env.example    Variables necesarias
package.json    {"dependencies":{"nodemailer":"^6.9.0"}}
```

## Elige el modo de envío
En `index.html`, bloque `CONFIG`, cambia `mode`:

| Modo | Cuándo | Doble envío |
|---|---|---|
| `api` | Vercel (o Netlify adaptando la función) | Sí, completo |
| `php` | Hosting con PHP | Sí, con `mail()` (puede caer en spam) |
| `web3forms` | GitHub Pages, sin backend | Solo notificación en el plan gratuito. La autorespuesta puede requerir plan de pago [PENDIENTE DE CONFIRMAR en web3forms.com] |

GitHub Pages no ejecuta servidor: allí solo funciona `web3forms`, o apunta `endpoints.api` a una función desplegada en Vercel y activa CORS con `ALLOWED_ORIGIN`.

## Prueba en local
1. `npm init -y && npm i nodemailer` y `npm i -g vercel`.
2. Copia `.env.example` a `.env` y rellena SMTP (para Gmail, una contraseña de aplicación).
3. `vercel dev` y abre `http://localhost:3000`.
4. Envía el formulario con un email tuyo distinto de kachkvira@gmail.com. Espera al menos 4 segundos antes de pulsar Enviar.
5. Comprueba:
   - **Notificación:** llega a kachkvira@gmail.com con todos los campos, fecha, hora e IP. Al pulsar Responder, el destinatario es el email del usuario (Reply-To).
   - **Autorespuesta:** llega al email del usuario con el asunto «✓ Hemos recibido tu consulta en ARTIFIRA - Plataforma de Ferias».
6. Pruebas negativas: envía con la casilla de privacidad sin marcar (error visible y accesible); rellena `website_url` desde las DevTools (no envía nada); envía en menos de 4 s (mensaje de espera).
7. Sin Vercel: `php -S localhost:8000`, pon `mode:"php"` y repite.

## Producción
1. Sube el repo a GitHub e impórtalo en Vercel.
2. En Settings → Environment Variables añade todas las del `.env.example`.
3. Redespliega y repite las pruebas con un email real. Revisa spam y, para evitarlo, configura SPF/DKIM de tu dominio.
4. Sustituye `https://artifira.example/` por tu dominio en canonical y JSON-LD.

## Antes de publicar
- Rellena los marcadores `[PENDIENTE DE CONFIRMAR: ...]` (titular, DPD, proveedores, conservación, cookies analíticas, fechas y plazos de cada feria).
- Las fichas marcadas «ilustrativo» son ejemplos: sustitúyelas por convocatorias verificadas.
- Valida el JSON-LD en validator.schema.org y el Rich Results Test de Google.
- Los textos legales son una base de trabajo; deben ser revisados por un profesional antes de uso real.
