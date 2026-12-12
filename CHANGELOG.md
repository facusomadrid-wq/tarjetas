# Cambios

Formato basado en «Keep a Changelog». Fechas en AAAA-MM-DD.

## [0.3.0] - 2026-12-12 — La tarjeta de ejemplo deja de publicarse · PENDIENTE DE PUBLICAR

En la rama de trabajo: se publica al fusionar en `main` (el workflow reconstruye `gh-pages`). **Vuelta atrás:** revertir el
commit y fusionar (el ejemplo vuelve a publicarse).

### Cambiado
- `.github/workflows/pages.yml`: la carpeta `ejemplo/` (tarjeta ficticia «Nombre Ejemplo») ya no se copia al sitio; sigue en
  el repositorio solo para las pruebas (`npm run ejemplo` y la prueba de coherencia no cambian). Tras publicar, su enlace
  `…/tarjetas/ejemplo/` da 404 y, si alguien la tenía guardada, su service worker la retira solo. Las tarjetas reales no cambian.
- `package.json` pasa a 0.3.0.

### Pruebas
- Nueva (`tests/unidad/sitio.test.js`): la lista de carpetas que el workflow no publica incluye `ejemplo`, `herramientas`,
  `tests`, `plantilla`, `node_modules`, `docs` y `_site`, y al simular el paso «Preparar la carpeta del sitio» el ejemplo no sale.

## [0.2.1] - 2026-11-24 — Workflow de Pages fijado por SHA (WEB-1) · PUBLICADA el 24/11/2026

Fusionada en `main` el 24/11/2026 (PR #1, `0f17181`): el workflow la publicó al fusionar (reconstruye `gh-pages`). Las
tarjetas no cambiaron. **Vuelta atrás:** revertir el commit. (Corregido el 12/12/2026: decía «sin publicar».)

### Seguridad
- `.github/workflows/pages.yml`: `actions/checkout` fijada por el SHA del commit de la etiqueta `v4`
  (`11d5960a326750d5838078e36cf38b85af677262`, v4.4.0) en vez de por la etiqueta, como en el resto de apps (SC-03).
  Es el único workflow que publica algo de cara al público.
- Prueba nueva: toda acción `uses:` de los workflows va fijada por un SHA de 40 cifras con su versión en un comentario.
- `package.json` pasa a 0.2.1 (decía 0.1.0 aunque el CHANGELOG ya iba por la 0.2.0).

## [0.2.0] - 2026-10-19 — Rediseño claro

Nota (12/12/2026): `package.json` siguió en 0.1.0 hasta la 0.2.1. Este apartado no recogía tres cambios del mismo día,
añadidos abajo («Publicación» y «Pruebas»).

### Publicación
- El workflow deja de usar las acciones de Pages (`configure-pages`, `upload-pages-artifact`, `deploy-pages`) y publica en
  la rama **`gh-pages`** (*Settings → Pages → Deploy from a branch → `gh-pages` / (root)*): el repositorio no ofrecía
  «GitHub Actions» como origen de Pages (`966bb85`). Lo que se publica no cambia.
- Primera tarjeta real publicada desde el panel de Apps Script (Fase 2), con un commit propio en `main` (`099431f`).

### Cambiado
- La tarjeta se ve **siempre en claro**, también si el móvil está en modo oscuro: sin reglas
  `prefers-color-scheme: dark` (tarjeta, raíz, 404 y página de retirada), `color-scheme: light` y
  `theme-color` claro (`#f3f4f6`, también en el manifest).
- Aspecto de tarjeta física: fondo gris muy claro y recuadro blanco centrado (máx. 440 px) con esquinas
  redondeadas y sombra suave; logo a color arriba con el filete rojo de 3 px; nombre grande en gris muy
  oscuro; cargo en verde de la familia FAC (`#007A3D`, 5,4:1; el `#00A94E` puro solo da 3,1:1 como texto);
  «FAC-USO Madrid» discreto con marca verde; teléfono y correo en lista con icono, etiqueta y valor.
- Botones: «Guardar contacto» principal en rojo `#E71615` con texto blanco (4,6:1) y Llamar / Correo /
  Compartir / Mostrar QR en rejilla 2x2 con borde fino, todos ≥ 44 px. El pie va dentro del recuadro.
- La pantalla del QR tiene siempre fondo blanco.

### Eliminado
- `recursos/logo-blanco.png` y su variante `<picture>`: el logo es siempre el de color.

### Pruebas
- Unitarias: sin modo oscuro en CSS/raíz/404, contraste AA de los colores de texto del diseño.
- La prueba del repositorio admite otras carpetas de tarjeta además del ejemplo (las que publica el panel): cada una solo
  con los 5 archivos generados y un `sw.js` de la plantilla; el ejemplo debe coincidir con la plantilla (`7adb919`). Antes,
  la primera tarjeta publicada desde el panel habría hecho fallar la publicación.
- Navegador: con el sistema en oscuro la tarjeta, el QR, la raíz y la 404 siguen claros y con el logo a
  color; contraste AA medido sobre los estilos calculados; recuadro, botón principal y pie.

## [0.1.0] - 2026-10-19 — Fase 1

### Añadido
- Plantilla pura `generarTarjeta(datos, opciones)` que genera `index.html`, `contacto.vcf` (vCard 3.0),
  `manifest.webmanifest`, `sw.js` y `qr.svg`, con validación estricta y escapado de todos los datos.
- Librería QR `qrcode-generator` 2.0.4 (MIT) copiada en `plantilla/vendor/` con su licencia.
- Recursos compartidos: estilos, script de la tarjeta, logo oficial (color y blanco) e iconos.
- Página de tarjeta mobile first con modo claro y oscuro, botones Guardar contacto, Llamar, Correo,
  Compartir y Mostrar QR, CSP y `noindex,nofollow`.
- Funcionamiento sin conexión con service worker por tarjeta y retirada automática al detectar 404.
- Raíz neutra, `robots.txt` con `Disallow: /`, `404.html` y `.nojekyll`.
- Herramientas `emitir.js`, `retirar.js` y `ejemplo.js`.
- Tarjeta de ejemplo ficticia en `ejemplo/`.
- Workflow de GitHub Pages con las acciones oficiales fijadas por etiqueta de versión mayor (`@v4`, `@v5`, `@v3`; no por SHA,
  eso llegó en la 0.2.1). Sustituido el mismo día por la publicación en la rama `gh-pages` (ver 0.2.0).
- Pruebas unitarias (`npm test`) y de navegador con Playwright (`npm run test:navegador`).
