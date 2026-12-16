# Xbox Store Locale Redirect

Userscript that redirects the Xbox Store to your country/language and adds wishlist tools. / Userscript que redirige Xbox Store a tu país/idioma y añade herramientas a la lista de deseos.

**⚡ Quick install / Instalación rápida:** **[Install / Instalar](https://github.com/g31w0fw0rld/xbox-store-locale-redirect/raw/main/xbox-store-locale-redirect.user.js)** — also on / también en [GreasyFork](https://greasyfork.org/scripts/573569) · [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Xbox_Store_Locale_Redirect).

> You need a userscript manager first: [Violentmonkey](https://violentmonkey.github.io/) (open source) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs. Step-by-step under [English](#english).
>
> Necesitas antes un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada. Pasos detallados en [Español](#español).

![The toolbar the script adds above the Xbox wishlist](docs/screenshot-wishlist.png)

*Wishlist: sort, direction, "only discounted", "remember", copy link, the redirect locale selector with its Apply button, and "Learn more". / Lista de deseos: orden, dirección, "solo con descuento", "recordar", copiar enlace, el selector de locale de redirección con su botón Aplicar, y "Saber más".*

<img src="docs/screenshot-wishlist-mobile.png" width="375" alt="The same wishlist toolbar at phone width, stacked into rows">

*The same toolbar on a phone: it stacks into rows —sort, the two checkboxes, copy link, the locale selector with Apply, and "Learn more"— above the wishlist itself. / La misma barra en un móvil: se apila en renglones —orden, las dos casillas, copiar enlace, el selector de locale con Apply y "Saber más"— sobre la propia lista.*

![The GG.deals and PCGamingWiki buttons on an Xbox game page](docs/screenshot-game-page.png)

*Game page: the GG.deals and PCGamingWiki buttons, in their own row between the header and the information block, left-aligned with the first button above. / Ficha de juego: los botones de GG.deals y PCGamingWiki, en su propia banda entre la cabecera y el bloque de información, alineados con el primer botón de arriba.*

<img src="docs/screenshot-game-page-mobile.png" width="375" alt="The two buttons split in half across the width of a phone screen">

*And on a phone the two split the width in half, each taking a side, instead of keeping the width they get on a desktop and leaving the rest of the row empty. / Y en un móvil los dos se reparten el ancho a mitades, cada uno con su lado, en vez de conservar el ancho que tienen en escritorio y dejar vacío el resto del renglón.*

## English

### What it does

**Region redirect**
- Sends Xbox Store pages to the **language and country you choose**, so you see prices and text for that region instead of the one Xbox picks for you.
- It applies **across the whole store** — catalog, searches, game pages, your wishlist — not only where the script draws something. You pick the locale once, in the wishlist toolbar, and the rest of the store follows.
- The selector offers **21 curated locales** (language + country together), so you can only choose combinations the store actually supports. `Auto` means "do not redirect" and leaves the store's own behaviour alone.
- On xbox.com the locale is the **first path segment**, so the script rewrites that part of the URL — `/en-us/` becomes whatever you picked — and leaves the rest, query parameters included, untouched.
- The redirect uses a **replace, not a new navigation**, so it leaves no extra history entry and the Back button behaves normally instead of bouncing you forward again.
- A stale or malformed saved locale is **detected and cleared** rather than used, which is what stops a bad value from redirecting in a loop. And if the store sends the page back to another locale right after a redirect, the script **does not insist for a few seconds** and leaves a warning in the console instead, so a page that does not accept that locale cannot get stuck reloading either.
- The choice is kept in a **cookie on `.xbox.com`**, so it holds across the whole store rather than just the tab you set it in.
- **Apply** saves your choice and redirects right away, wishlist included.

**Wishlist**
- **Sort** by date added, name, price or discount percentage, with an **↑ / ↓ toggle** for ascending or descending.
- **Only discounted:** hides everything that is not on sale.
- **Remember:** saves your sort and filters and reapplies them when you come back.
- **Copy link:** builds a URL that reproduces your sort and filters when opened. If the browser blocks clipboard access, it shows the URL in a dialog so you can copy it by hand.
- **"Learn more"** button with the full explanation inside the page, and a tooltip on every control — **drawn by the script itself**, not by the browser: the store has no tooltip of its own to borrow (the only one on the page belongs to Microsoft's universal header), and this toolbar is the script's own UI, so the box uses its palette, opens on keyboard focus too, and is wide enough for the long ones. The browser tooltip stays underneath as the fallback.

**Product pages**
- Adds **GG.deals** (prices and deals) and **PCGamingWiki** (compatibility and fixes) buttons as their own row between the header and the information block, left-aligned with the first button above them. Both are title searches, so **each says so in its tooltip** — the label carries the destination, the tooltip carries the uncertainty.
- **PC-playable products only.** A console-only one gets nothing; **Xbox Play Anywhere** does, because it implies PC.
- **DLC, editions and packs get them too**, and there PCGamingWiki searches the base game, which is where it documents them, so the link lands where it should. The rest of the family (Steam, GOG, Epic, IndieGala) puts its buttons on DLC and packages as well. **Apps and subscriptions get nothing**, since they are not game products at all.
- The platform comes from the page's own **"Play with" list**, whose labels Xbox does not translate. The catalog API cannot supply it: its `PlatformDependencies` field is empty for many games (Forza Horizon 5, Halo Wars 2) and misses PC games outright (Call of Duty: Warzone), while `AllowedPlatforms` says Windows.Desktop for **every** product, console-only ones included.
- The search uses the **English name**, not the title on screen. Xbox translates the page — the URL slug included — while both destinations are indexed in English, so `Forza Horizon 5: Edición Estándar` would find nothing. The name comes from **Microsoft's public catalog**, keyed by the product code in the URL, and is cached in `localStorage`.
- xbox.com is a single-page app, so when you move between games the page lags behind the URL for a moment. Nothing is inserted until the product rendered on screen matches the one in the address, so one game's platform is never paired with another's name.
- GG.deals opens on `/deals/` already filtered to the **Microsoft Store DRM** (`drm=128`), the same convention the Steam, GOG and Epic scripts use with their own, plus `minRating=0` to drop the default store-rating floor that hides part of the deals.
- GG.deals gets the **full title**, edition included, because it has a page per edition — with accents stripped, since GG.deals transliterates its index. PCGamingWiki gets **the game itself**: without packaging suffixes (Standard, Deluxe, Premium…) and, on a DLC or an edition, by its base game, which Microsoft publishes as the product group shared by every SKU of one game. That group is used only when it really appears inside the title — sometimes it is an internal name (`Boost` for *Devil May Cry 5 Special Edition*, `Minecraft Bedrock PG` for *Minecraft Education*) and searching for that would be worse than doing nothing. Names that are genuinely separate releases — Definitive, Anniversary, Special, Remastered — are left untouched.
- If the catalog does not answer, **no buttons are added**: a button that always lands on zero results is worse than no button.

**Language:** **13 languages** — Spanish, English, German, French, Italian, Dutch, Portuguese, Polish, Russian, Turkish, Japanese, Korean and Chinese. What wins is the locale you pick in the selector, so the toolbar speaks the same language as the page it sends you to instead of contradicting it; with `Auto`, or before you have picked anything, it falls back to the locale segment of the path (`/ja-jp/…`, which on `xbox.com` *is* the locale), then to `<html lang>`, then to your browser, then to English. The two are still different settings, though: one is how the script talks, the other is the store's region.

**Install:**
1. Install a userscript manager: [Violentmonkey](https://violentmonkey.github.io/) (open source, Chrome/Edge/Firefox) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs.
2. Open the installer: [xbox-store-locale-redirect.user.js](https://github.com/g31w0fw0rld/xbox-store-locale-redirect/raw/main/xbox-store-locale-redirect.user.js) (also on [GreasyFork](https://greasyfork.org/scripts/573569) and [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Xbox_Store_Locale_Redirect)).

**Sites:** all of `www.xbox.com`. The **redirect** applies store-wide; the **interface** — wishlist tools, game-page buttons — is only built on `xbox.com/…/wishlist` and `xbox.com/…/games/store/*`, and no other page is drawn on. Loading everywhere is also what makes the buttons appear without a reload: Xbox changes page without reloading, and a script injected only on those two pages never gets to run when you reach a game page from, say, `/games/browse`.

## Español

### Qué hace

**Redirección de región**
- Lleva las páginas de Xbox Store al **idioma y país que elijas**, para ver precios y textos de esa región en vez de la que Xbox decide por ti.
- Se aplica **en toda la tienda** —catálogo, búsquedas, fichas de juego, lista de deseos—, no solo donde el script pinta algo. Eliges el locale una vez, en la barra de la lista de deseos, y el resto de la tienda va detrás.
- El selector ofrece **21 locales curados** (idioma y país juntos), así que solo puedes elegir combinaciones que la tienda realmente soporta. `Auto` significa "no redirigir" y deja el comportamiento propio de la tienda.
- En xbox.com el locale es el **primer segmento de la ruta**, así que el script reescribe esa parte de la URL —el `/es-mx/` pasa a ser el que hayas elegido— y deja el resto, parámetros incluidos, tal cual.
- La redirección usa un **reemplazo, no una navegación nueva**, así que no deja una entrada extra en el historial y el botón Atrás se comporta con normalidad en vez de devolverte hacia delante.
- Un locale guardado obsoleto o mal formado se **detecta y se borra** en vez de usarse, que es lo que evita que un valor malo redirija en bucle. Y si la tienda devuelve la página a otro locale justo después de redirigir, el script **no insiste durante unos segundos** y deja un aviso en la consola, así que una página que no acepte ese locale tampoco se queda recargándose sin fin.
- La elección se guarda en una **cookie de `.xbox.com`**, así que vale para toda la tienda y no solo para la pestaña donde la pusiste.
- **Aplicar** guarda tu elección y redirige al momento, lista de deseos incluida.

**Lista de deseos**
- **Ordenar** por fecha de agregado, nombre, precio o porcentaje de descuento, con un **botón ↑ / ↓** para ascendente o descendente.
- **Solo con descuento:** oculta todo lo que no está en oferta.
- **Recordar:** guarda tu orden y tus filtros y los reaplica al volver.
- **Copiar enlace:** genera una URL que al abrirla reproduce tu orden y tus filtros. Si el navegador bloquea el portapapeles, muestra la URL en un diálogo para copiarla a mano.
- Botón **"Saber más"** con la explicación completa dentro de la página, y un tooltip en cada control —**dibujado por el propio script**, no por el navegador: la tienda no tiene tooltip propio que tomar prestado (el único de la página es el del header universal de Microsoft) y esta barra es UI del script, así que la caja usa su paleta, sale también al enfocar con el teclado y es lo bastante ancha para los avisos largos—. El del navegador se queda debajo como respaldo.

**Fichas de producto**
- Añade botones a **GG.deals** (precios y ofertas) y **PCGamingWiki** (compatibilidad y arreglos) en una banda propia entre la cabecera y el bloque de información, alineados a la izquierda con el primer botón de arriba. Los dos buscan por título, así que **cada uno lo dice en su tooltip** — la etiqueta carga el destino y el tooltip la incertidumbre.
- **Solo en lo jugable en PC.** Un producto solo de consola no los recibe; **Xbox Play Anywhere** sí, porque implica PC.
- **También en DLC, ediciones y paquetes**, y ahí PCGamingWiki busca el juego base, que es donde los documenta, así que el enlace cae donde debe. El resto de la familia (Steam, GOG, Epic, IndieGala) también pone los suyos en DLC y paquetes. **Las apps y las suscripciones no reciben nada**, porque no son producto de juego.
- La plataforma sale de la propia ficha, de la lista **"Jugar con"**, cuyos rótulos Xbox no traduce. La API de catálogo no puede darla: su campo `PlatformDependencies` viene vacío en muchos juegos (Forza Horizon 5, Halo Wars 2) y deja fuera a juegos de PC (Call of Duty: Warzone), mientras que `AllowedPlatforms` dice Windows.Desktop en **todos** los productos, también en los de solo consola.
- La búsqueda usa el **nombre en inglés**, no el título que ves en pantalla. Xbox traduce la ficha —el slug de la URL incluido— y las dos webs de destino están indexadas en inglés, así que `Forza Horizon 5: Edición Estándar` no encontraría nada. El nombre viene del **catálogo público de Microsoft**, identificando el juego por el código de producto de la URL, y se guarda en `localStorage`.
- xbox.com es una SPA, así que al moverte entre juegos la página va un momento por detrás de la URL. No se inserta nada hasta que el producto pintado en pantalla coincide con el de la dirección, así que nunca se empareja la plataforma de un juego con el nombre de otro.
- GG.deals se abre en `/deals/` ya filtrado por el **DRM de Microsoft Store** (`drm=128`), la misma convención que usan los scripts de Steam, GOG y Epic con el suyo, más `minRating=0` para quitar el mínimo de valoración de tienda que trae por defecto y esconde parte de las ofertas.
- GG.deals recibe el **título completo**, con su edición, porque tiene ficha por edición — sin acentos, porque GG.deals translitera su índice. PCGamingWiki recibe **el juego en sí**: sin sufijos de empaquetado (Standard, Deluxe, Premium…) y, en un DLC o una edición, por su juego base, que Microsoft publica como el grupo de producto que comparten todos los SKU de un mismo juego. Ese grupo solo se usa si de verdad aparece dentro del título: a veces es un nombre interno (`Boost` en *Devil May Cry 5 Special Edition*, `Minecraft Bedrock PG` en *Minecraft Education*) y buscar eso sería peor que no tocar nada. Los nombres que sí son lanzamientos aparte —Definitive, Anniversary, Special, Remastered— se dejan intactos.
- Si el catálogo no responde, **no se ponen los botones**: un botón que siempre cae en cero resultados es peor que no tenerlo.

**Idioma:** **13 idiomas** —español, inglés, alemán, francés, italiano, neerlandés, portugués, polaco, ruso, turco, japonés, coreano y chino—. Lo que manda es el locale que elijas en el selector, para que la barra hable el mismo idioma que la página a la que te lleva en vez de contradecirla; con `Auto`, o antes de que elijas nada, cae al segmento de locale de la ruta (`/ja-jp/…`, que en `xbox.com` **es** el locale), luego al `<html lang>`, luego al navegador, luego a inglés. Aun así son dos ajustes distintos: uno es cómo habla el script, el otro es la región de la tienda.

**Instalación:**
1. Instala un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto, Chrome/Edge/Firefox) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada.
2. Abre el instalador: [xbox-store-locale-redirect.user.js](https://github.com/g31w0fw0rld/xbox-store-locale-redirect/raw/main/xbox-store-locale-redirect.user.js) (también en [GreasyFork](https://greasyfork.org/scripts/573569) y [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/Xbox_Store_Locale_Redirect)).

**Sitios:** todo `www.xbox.com`. La **redirección** se aplica en toda la tienda; la **interfaz** —herramientas de la lista de deseos, botones de la ficha— solo se monta en `xbox.com/…/wishlist` y `xbox.com/…/games/store/*`, y en ninguna otra página se pinta nada. Cargar en todas es además lo que hace que los botones salgan sin recargar: Xbox cambia de página sin recargar, y un script inyectado solo en esas dos páginas nunca llega a correr cuando entras a una ficha desde, por ejemplo, `/games/browse`.

## Privacy / Privacidad

**EN:** the script declares `@grant none`, so it has no access to the userscript manager's privileged APIs. It makes exactly one kind of external request: on a game page it asks **Microsoft's own public catalog** (`displaycatalog.mp.microsoft.com`) for the English name of the product you are already looking at. That request carries only the product code from the URL, goes out with `credentials: 'omit'` so no cookie or session travels with it, and its answer is cached in `localStorage` so the same game is not asked twice. Your country/language preference is stored in its own cookie (`xbwl-locale`, domain `.xbox.com`, one year) so it applies across the whole store: the cookie holds only the locale you pick, though —like any cookie on that domain— it travels with the requests your browser already makes to `xbox.com`. The wishlist sort order and filters are stored in `localStorage`, and the redirect only changes the URL within the Xbox Store itself. Nothing is sent to third parties or to the author.

**ES:** el script declara `@grant none`, así que no tiene acceso a las APIs privilegiadas del gestor de userscripts. Hace exactamente un tipo de petición externa: en una ficha de juego pregunta al **catálogo público de Microsoft** (`displaycatalog.mp.microsoft.com`) el nombre en inglés del producto que ya estás viendo. Esa petición lleva solo el código de producto de la URL, sale con `credentials: 'omit'` así que no viaja ninguna cookie ni sesión, y su respuesta se guarda en `localStorage` para no preguntar dos veces por el mismo juego. Tu preferencia de país/idioma se guarda en una cookie propia (`xbwl-locale`, dominio `.xbox.com`, un año) para que valga en toda la tienda: la cookie contiene solo el locale que elijas, aunque —como cualquier cookie de ese dominio— viaja en las peticiones que tu navegador ya hace a `xbox.com`. El orden y los filtros de la lista de deseos se guardan en `localStorage`, y la redirección solo cambia la URL dentro de la propia Xbox Store. No se envía nada a terceros ni al autor.

## Support / Apoyar

This is part of something I'm building to grow. If it helps you and you'd like to support it, you can tip me on **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —only if you want—; and if a cause needs it more than I do, help that one instead.

Esto es parte de algo que estoy construyendo para crecer. Si te sirve y quieres apoyar, puedes invitarme un café en **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —solo si quieres—; y si hay una causa que lo necesite más que yo, ayúdala a ella.

---
Author / Autor: **g31w0fw0rld** · License / Licencia: **MIT**
