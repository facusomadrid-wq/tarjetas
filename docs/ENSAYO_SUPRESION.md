# Ensayo de supresión completa de una tarjeta

Guion para hacer **una vez**, con una tarjeta **inventada**, el procedimiento de «Supresión completa» (derecho de supresión,
art. 17 RGPD) antes de necesitarlo de verdad. Así, el día que una persona pida borrar sus datos del todo, ya sabrás cuánto
tarda, qué pide GitHub y dónde pueden quedar copias.

- **Quién:** quien administra la cuenta `facusomadrid-wq` de GitHub.
- **Dónde:** el panel desde el móvil (pasos 1–3) y **un ordenador** con `git` y `git filter-repo` (pasos 4–9).
- **Cuánto:** unos 45 minutos, más la espera de la respuesta de GitHub Support (días).
- **Cuándo:** un día sin tarjetas pendientes de publicar ni de retirar. Mientras dure, **nadie publica ni retira nada**.
- Esta carpeta `docs/` no se publica en GitHub Pages (el workflow la salta), pero el repositorio es público: no escribas aquí
  datos reales ni los resultados del ensayo con datos de nadie.

El procedimiento de referencia es el apartado «Supresión completa (historial de Git)» del `README.md` del panel
(repositorio `Tarjetas-de-visita`). Este guion lo sigue paso a paso y añade qué comprobar en cada uno.

> ⚠ Reescribir el historial y subirlo a la fuerza **no se puede deshacer en GitHub** (solo con la copia del paso 4). Por eso
> se ensaya con una tarjeta inventada y con calma. Si algo no sale como dice el guion, para y pregunta antes de seguir.

## Datos de la tarjeta de ensayo (todos inventados)

| Campo | Valor |
|---|---|
| Nombre | `Ensayo Supresión` |
| Cargo | `Prueba de supresión` |
| Teléfono | `600 000 001` |
| Correo de trabajo | `ensayo@example.org` |
| Consentimiento | la fecha de hoy |
| Enlace (slug) | `ensayo-supresion` (apúntalo: en el guion es `<slug>`) |

No uses nunca el nombre, teléfono o correo de una persona real. El enlace no se podrá reutilizar después (el panel lo guarda
como retirado).

## Antes de empezar

- [ ] Apunta la fecha y la hora de inicio.
- [ ] En el ordenador: `git --version` funciona e instala [`git filter-repo`](https://github.com/newren/git-filter-repo)
      (`git filter-repo --version` debe responder).
- [ ] Avisa a quien use el panel de que no publique ni retire nada hasta que termines.

## 1. Publicar la tarjeta de ensayo (panel, móvil)

- [ ] Panel → «Nueva tarjeta» con los datos de la tabla → «Guardar» → «Publicar». **No** la envíes por correo.
- [ ] Espera a «✓ Ya está en internet» y abre `https://facusomadrid-wq.github.io/tarjetas/<slug>/`: se ve la tarjeta.
- [ ] Ábrela una vez en tu móvil y «Añadir a pantalla de inicio» (para comprobar luego que la copia sin conexión se retira).

## 2. Ver lo que queda en el historial (GitHub, móvil u ordenador)

- [ ] Apunta el enlace del commit: en GitHub, repositorio `tarjetas` → «Commits» → el de «Publica la tarjeta «<slug>»».
- [ ] Abre `https://github.com/facusomadrid-wq/tarjetas/blob/<sha>/<slug>/contacto.vcf` (con el sha de ese commit):
      se ven el teléfono y el correo inventados. **Esto es lo que la retirada sola no borra.**

## 3. Retirar la tarjeta (panel, móvil)

- [ ] Panel → la tarjeta de ensayo → «Retirar» → confirmar. Espera a «✓ Ya no está en internet».
- [ ] `…/tarjetas/<slug>/` da «Esta tarjeta ya no está vigente» (404).
- [ ] Abre la tarjeta desde el icono de la pantalla de inicio **con conexión**: debe salir «Esta tarjeta ya no está vigente»
      y no volver a enseñarse sin conexión. Después quita el icono.
- [ ] En la hoja del panel, la fila de la tarjeta ya no tiene teléfono ni correo (nombre, cargo y consentimiento se quedan
      como justificante hasta el plazo de 1 año).
- [ ] El enlace del paso 2 (`…/blob/<sha>/<slug>/contacto.vcf`) **todavía** enseña los datos: es lo que se borra a continuación.

## 4. Copia de seguridad y lista de commits (ordenador)

```bash
git clone --mirror https://github.com/facusomadrid-wq/tarjetas.git tarjetas-copia.git
git -C tarjetas-copia.git log --all --format=%H -- '<slug>/' > commits-<slug>.txt
```

- [ ] `commits-<slug>.txt` tiene al menos 2 líneas (publicar y retirar).
- [ ] Guarda la copia solo en tu ordenador; se borra en el paso 9.

## 5. Quitar la carpeta de todo el historial (ordenador)

```bash
git clone https://github.com/facusomadrid-wq/tarjetas.git tarjetas-limpio && cd tarjetas-limpio
git filter-repo --path '<slug>/' --invert-paths
git log --all --oneline -- '<slug>/'      # no debe salir nada
ls                                         # siguen recursos/, plantilla/, las demás tarjetas…
npm test                                   # las pruebas del sitio siguen en verde
```

- [ ] `git log … -- '<slug>/'` no saca nada y las demás tarjetas siguen ahí.
- [ ] `npm test` en verde. Si falla, **no subas nada**: para y pregunta.

## 6. Subir el historial nuevo (ordenador)

- [ ] Si `main` tiene protección contra «force push» (Settings → Branches), desactívala un momento.

```bash
git remote add origin https://github.com/facusomadrid-wq/tarjetas.git
git push --force origin main
```

- [ ] Vuelve a activar la protección si la quitaste.
- [ ] En GitHub → Actions: el workflow «Publicar tarjetas en GitHub Pages» se ha ejecutado tras el push y está en verde
      (si no, «Run workflow»).
- [ ] En la rama `gh-pages` no está la carpeta `<slug>/` y las demás tarjetas reales se siguen viendo en su enlace.
- [ ] En el panel: abre la lista y pulsa «¿Ha llegado a internet?» en una tarjeta real: responde bien (el panel lee la
      cabeza nueva de `main`; no necesita cambios).

## 7. Forks y copias (GitHub)

- [ ] Insights → Forks: apunta si hay alguno. Las copias de otras personas no se borran desde aquí; si las hay, se
      mencionan a GitHub Support en el paso 8.

## 8. Pedir a GitHub que borre sus copias en caché

Los commits antiguos siguen abiertos por su enlace directo hasta que GitHub los purga.

- [ ] Escribe a GitHub Support (support.github.com → «Remove sensitive data», según la guía oficial «Removing sensitive data
      from a repository») con: el repositorio, la lista de `commits-<slug>.txt` y los forks del paso 7. Indica que es un
      **ensayo con datos inventados** (así sabes qué piden y cuánto tardan sin exponer a nadie).
- [ ] Apunta la fecha del envío y, cuando llegue, la de la respuesta.

## 9. Comprobar y limpiar

- [ ] Tras la respuesta de Support: el enlace del paso 2 (`…/blob/<sha>/<slug>/contacto.vcf`) ya no enseña los datos
      (da 404). Prueba también `https://github.com/facusomadrid-wq/tarjetas/commit/<sha>` con otro sha de la lista.
- [ ] `…/tarjetas/<slug>/` sigue dando 404.
- [ ] Borra `tarjetas-copia.git`, `commits-<slug>.txt` y `tarjetas-limpio` del ordenador.
- [ ] Todo clon antiguo del repositorio (en este u otros ordenadores) aún lleva la carpeta: bórralo y vuelve a clonar.
- [ ] Avisa de que ya se puede volver a publicar y retirar.

## Qué apuntar al terminar (sin datos personales)

- Fecha, duración de los pasos 1–7 y días hasta la respuesta de GitHub Support.
- Qué paso costó más o no salió como decía el guion (para corregir este guion y el README del panel).
- Si había protección de rama o forks.

Con eso, el día de una petición real se repiten los pasos 3–9 con el enlace de la persona (sin los pasos 1–2) y se le
responde dentro del mes.
