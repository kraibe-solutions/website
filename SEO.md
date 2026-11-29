# SEO kraibe.cl

Auditoría del 2026-11-29 sobre `main` (ea52e9a) y el sitio vivo.

## Bloqueo principal: main no llega al sitio

- El workflow `Deploy VPS` falla en las 6 últimas corridas (12-06 a 18-11-2026). El log de la última dice: `error: can't connect without a private SSH key or password`, o sea que el secreto de la llave SSH llega vacío.
- El sitio vivo es idéntico al `index.html` del commit 462d461 (16-10-2026). No tiene el botón de WhatsApp del PR #2, y `articulo-cultura-seguridad.html` da 404.
- Nada de esta rama tendrá efecto en Google hasta que se publique. Al reparar el secreto, cada merge a `main` publica automáticamente.

## Auditoría por página

| Punto | index | calculadora | artículo |
|---|---|---|---|
| Title antes | 54 caracteres, sin ciudad | Sin servicio ni ciudad | Muy largo |
| Title ahora | Con servicio y Concepción | Con servicio | 47 caracteres |
| Meta description antes | Larga | No existía | Larga, con cifra sin fuente |
| Meta description ahora | 135 | 138 | 132 |
| h1 | 1, correcto | 1, correcto | 1, correcto |
| Open Graph antes | No | No | Sí, sin imagen |
| Open Graph ahora | Completo | Completo | Completo |
| Canonical antes | No | No | Sí |
| Canonical ahora | Sí | Sí | Sí |
| JSON-LD antes | No | No | Article, con logo inexistente |
| JSON-LD ahora | LocalBusiness | No requiere | Article, con logo que existe |
| Imágenes sin alt | 0 | 0 (sin imágenes) | 0 (sin imágenes) |
| Contacto | Formulario y WhatsApp | WhatsApp al final | Solo correo |

Sitio completo:

| Punto | Antes | Ahora |
|---|---|---|
| sitemap.xml | 404 | 3 URLs indexables |
| robots.txt | 404 | Permite todo y declara el sitemap |
| www y sin www | Ambos responden 200 (duplicado) | Canonical a `https://kraibe.cl`. Falta el 301 en nginx |
| Páginas por comuna | No había | 5 borradores con noindex |

El formulario no guarda el lead: arma un texto y abre WhatsApp. Si la persona no tiene WhatsApp o no presiona enviar, el contacto se pierde. No hay medición de conversiones en el código.

## Velocidad (Lighthouse 12 móvil, servidor local, una corrida)

| Página | Rendimiento antes / ahora | LCP antes / ahora | Peso antes / ahora | SEO antes / ahora |
|---|---|---|---|---|
| index | 92 / 92 | 2,7 s / 2,7 s | 91 / 92 KiB | 100 / 100 |
| calculadora | 100 / 100 | 0,9 s / 0,9 s | 20 / 21 KiB | 90 / 100 |
| artículo | 100 / 100 | 1,1 s / 1,1 s | 24 / 24 KiB | 100 / 100 |
| comunas/chiguayante | 95 (nueva) | 2,4 s | 82 KiB | 69, por el noindex del borrador |

Mide el código, no el VPS. Pendiente en la portada: Google Fonts bloquea el primer render.
Accesibilidad sin corregir, porque toca diseño: contraste y orden de encabezados en las tres páginas, campos sin etiqueta en la calculadora.

## Datos estructurados

`SecurityService` no existe en el vocabulario de schema.org, por eso se usa `LocalBusiness` con `areaServed` (las 5 comunas) y servicios en `makesOffer`. Las páginas por comuna usan `Service` y `BreadcrumbList`.

## Qué completar antes de mergear

1. `index.html`, JSON-LD: `telephone` y `openingHours`. El sitio ya muestra +56 9 5171 5595 y "Lunes a Viernes, 9:00–18:00 · SOC 24/7"; confirmar si son los definitivos. Formato del horario: `Mo-Fr 09:00-18:00`.
2. Cada archivo en `comunas/`: sectores, caso, fotos o testimonio reales, cobertura y visita técnica. Revisar también que cada servicio descrito se preste en esa comuna.
3. Por cada comuna terminada: quitar el `noindex`, agregar la URL a `sitemap.xml` y enlazarla desde la portada.

Buscar lo pendiente: `git -C C:\Users\gabri\Projects\wt\website-feat-seo-local grep -n "COMPLETAR" -- "*.html"`

## Afirmaciones existentes que requieren respaldo

No se modificaron. Conviene respaldarlas o retirarlas antes de atraer tráfico:

- Portada: "99.9% Disponibilidad garantizada" y "<60s Tiempo de respuesta".
- Portada: "Administración Pastene y Rojo" aparece como cliente; la guía de marca solo lista como verificados Rozto, Footline y Vía del Río Villuco.
- Artículo: reparto 30 / 35 / 35 sin fuente y "años de operación SOC".
- Calculadora: "Enlace directo con Carabineros"; además la UF de respaldo es fija ($38.500) si falla la API.

## Lo que no es código

### Perfil de Google Business
1. Crear o reclamar el perfil de SE Kraibe y verificarlo.
2. Mismo nombre, dirección, teléfono y horario que el sitio.
3. Definir como zona de servicio las 5 comunas. Mostrar la dirección solo si se atiende público en la oficina.
4. Elegir la categoría entre las que ofrece Google, subir fotos reales y enlazar `https://kraibe.cl/`.

### Reseñas reales
1. Pedirlas a clientes actuales con el enlace directo del perfil.
2. Sin incentivos, sin redactarlas por el cliente y sin cuentas propias.
3. Responder todas. Para usarlas en el sitio, pedir autorización por escrito.

### Search Console
1. Crear la propiedad de dominio `kraibe.cl` (requiere un TXT en DNS, lo hace Gabriel).
2. Enviar `https://kraibe.cl/sitemap.xml` después de publicar.
3. Inspeccionar la portada y pedir indexación. Revisar cobertura y consultas cada mes.
4. Probar la portada en la Prueba de resultados enriquecidos de Google.

### Servidor
1. Reparar el secreto SSH del deploy.
2. Redirección 301 de `www.kraibe.cl` a `kraibe.cl`.
3. Al publicar, confirmar que `robots.txt`, `sitemap.xml`, `assets/`, `css/` y `comunas/` responden 200. Evaluar si `SEO.md` debe quedar excluido de lo que sirve nginx.
