# Studio VR — Deploy Checklist

## Estructura de archivos para Vercel
```
studio-vr/
├── index.html          ← renombrar studiovr_production.html
├── vercel.json         ← config de deploy
├── robots.txt          ← SEO crawl rules
├── sitemap.xml         ← SEO sitemap
├── assets/
│   ├── videos/
│   │   └── hero-drone.mp4      ← VIDEO REAL aquí (reemplaza mixkit URL)
│   └── images/
│       └── og-image.jpg        ← 1200x630px para redes sociales
└── sw.js               ← (opcional) Service Worker para PWA
```

## Pasos exactos para subir a Vercel

### 1. Preparar archivos
- Renombrar `studiovr_production.html` → `index.html`
- Reemplazar en index.html:
  - `51999999999` → tu número WhatsApp real (sin +, con código país: 51XXXXXXXXX)
  - `hola@studiovr.pe` → tu email real
  - `20XXXXXXXXX` → tu RUC real (opcional)

### 2. Activar analytics (opcional pero recomendado)
- Google Analytics: crear propiedad GA4 en analytics.google.com → copiar ID (G-XXXXXXXX) → descomentar bloque GA en index.html
- Meta Pixel: crear pixel en business.facebook.com → copiar ID → descomentar bloque Meta en index.html
- TikTok Pixel: crear en ads.tiktok.com → descomentar bloque TikTok

### 3. Deploy en Vercel (método 1 — drag & drop, más fácil)
1. Ir a vercel.com → Sign up con GitHub o email
2. Dashboard → "Add New Project" → "Browse" (sin GitHub)
3. O usar: vercel.com/new → Import → drag folder
4. ¡Listo! Vercel da URL tipo: studio-vr-xxx.vercel.app

### 4. Deploy en Vercel (método 2 — CLI, para devs)
```bash
npm i -g vercel
cd studio-vr/
vercel login
vercel --prod
```

### 5. Conectar dominio studiovr.pe
1. Comprar dominio en: nic.pe (dominio .pe peruano) o namecheap.com
2. En Vercel Dashboard → proyecto → Settings → Domains
3. Agregar "studiovr.pe" y "www.studiovr.pe"
4. Vercel da los DNS records → copiarlos en tu registrador de dominio
5. Propagación: 15 min – 48 horas
6. SSL/HTTPS: automático con Vercel ✅

### 6. Optimizar assets antes de deploy
- Video hero: comprimir con HandBrake (H.264, 720p, ~5MB máx)
- Logo: ya está embebido en base64 en el HTML
- Imágenes futuras: usar WebP y lazy loading

## Variables a reemplazar (buscar y reemplazar en index.html)
| Placeholder | Reemplazar por |
|---|---|
| `51999999999` | Tu número WA: ej `51987654321` |
| `hola@studiovr.pe` | Tu email real |
| `@studiovr.pe` | Tu usuario Instagram real |
| `@studiovr.pe` (TikTok) | Tu usuario TikTok real |
| `20XXXXXXXXX` | Tu RUC |
| `G-XXXXXXXX` | Tu GA4 ID (si usas analytics) |
| `YOUR_META_PIXEL_ID` | Tu Meta Pixel ID |

## Performance estimado (Lighthouse)
- Performance: 85-92 (main bottleneck: video + base64 logo)
- SEO: 95-100
- Accessibility: 88-94
- Best Practices: 95

## Para escalar a Next.js (cuando crezcas)
1. `npx create-next-app@latest studio-vr --typescript`
2. Mover HTML a `/app/page.tsx` como JSX
3. Mover CSS a `/app/globals.css`
4. Crear `/app/api/prices/route.ts` para el proxy de precios IA
5. Agregar Supabase para catálogo dinámico y leads
6. Deploy automático desde GitHub → Vercel

## Estructura futura con CMS
- Catálogo de productos → Supabase tabla `products`
- Leads del formulario → Supabase tabla `leads` + notificación WhatsApp vía n8n
- Blog → Sanity.io o Contentful
- Precios → API route que cachea consulta IA cada 24h
