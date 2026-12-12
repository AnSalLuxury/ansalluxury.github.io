# An&Sal · Web para GitHub Pages

Paquete completo y autónomo de la web de **An&Sal** (joyería elegante desde Cádiz), preparado a partir de la versión SEO aprobada. Funciona sin CodePen y sin iframes: es una sola página HTML con su CSS y su JavaScript dentro.

Las compras se hacen en **Vinted**: cada producto tiene su botón «Comprar en Vinted» con el enlace exacto de su anuncio.

**Dirección prevista de la web:** https://ansalluxury.github.io/
**Repositorio de GitHub:** `ansalluxury.github.io` (cuenta `ansalluxury`)

Ya está personalizado: el `canonical`, el `og:url`, los datos estructurados, `robots.txt` y `sitemap.xml` usan https://ansalluxury.github.io/. No hay que cambiar nada más antes de subirlo.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La web completa: diseño, productos, fotos, SEO, datos para compartir en redes y catálogo de respaldo. |
| `robots.txt` | Indica a Google y otros buscadores que pueden rastrear toda la web y dónde está el sitemap (https://ansalluxury.github.io/sitemap.xml). |
| `sitemap.xml` | Lista la dirección https://ansalluxury.github.io/ para que Google la encuentre más fácilmente. |
| `.nojekyll` | Archivo vacío. Evita que GitHub Pages procese la web con Jekyll. Súbelo aunque no se vea a simple vista. |
| `README.md` | Esta guía. |

## Cómo subir la web a GitHub (paso a paso)

1. Entra en https://github.com con la cuenta **ansalluxury**.
2. Pulsa **New repository**. En *Repository name* escribe exactamente **ansalluxury.github.io**. Marca **Public** y pulsa **Create repository**.
   - El nombre tiene que ser ese para que la web quede en https://ansalluxury.github.io/. Si el repositorio tuviera otro nombre, la dirección sería distinta y habría que cambiar el `canonical`, el `og:url`, `robots.txt` y `sitemap.xml`.
3. En el repositorio, pulsa **Add file → Upload files** y arrastra los 5 archivos de esta carpeta (`index.html`, `robots.txt`, `sitemap.xml`, `.nojekyll`, `README.md`).
   - Si `.nojekyll` no aparece al seleccionarlo, activa «mostrar archivos ocultos» en tu ordenador, o créalo en GitHub con **Add file → Create new file**, nombre `.nojekyll`, y guárdalo vacío.
4. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**. En *Build and deployment*, elige *Deploy from a branch*, rama `main` y carpeta `/ (root)`. Pulsa **Save**.
6. Espera uno o dos minutos y abre https://ansalluxury.github.io/. Comprueba las fotos, los botones de Vinted y la versión móvil.

Para cambiar algo después, edita el archivo en GitHub (lápiz) o vuelve a subirlo; la web se actualiza sola en unos minutos.

## Cómo editar los productos

Todo se cambia en `index.html`, dentro del bloque JavaScript, en la lista `const PRODUCTOS = [`. Al principio de ese bloque hay un comentario que explica cada campo.

- **Nombre:** `nombre`
- **Precio:** `precio` con punto decimal y sin símbolo (ej. `3.00`). La web lo muestra como «3,00 €». Usa siempre el precio real de Vinted.
- **Fotografía:** `imagen` (copia la dirección de la foto de tu anuncio de Vinted).
- **Enlace de Vinted:** `vintedUrl` (el enlace exacto del anuncio).
- **Ocultar un producto vendido o agotado:** cambia `visible: true` por `visible: false`. El producto deja de verse, pero su ficha se conserva. Para volver a mostrarlo, pon `visible: true`.

Ahora mismo hay 16 productos visibles y 4 ocultos (Casiopea, Oro Encadenado, Corona de Hielo y Flor de Cristal).

Si añades, quitas o cambias productos visibles, actualiza también (para que Google lea lo mismo):
- la lista `<noscript>` del HTML (busca `noscript-catalogo`);
- el bloque de datos `application/ld+json` del `<head>`.

## Después: Google Search Console

Cuando la web esté publicada en https://ansalluxury.github.io/, se podrá dar de alta en Google Search Console con el método **Prefijo de la URL** y la verificación por **etiqueta HTML**. Google te dará una línea como esta, que ya está preparada (comentada) en el `<head>` de `index.html`:

```html
<meta name="google-site-verification" content="PEGA-AQUI-TU-CODIGO-DE-GOOGLE" />
```

Solo entonces: quita los comentarios `<!--` y `-->` que la rodean y sustituye `PEGA-AQUI-TU-CODIGO-DE-GOOGLE` por el código que te dé Google. No pongas un código inventado.

Contacto: anysalluxury@gmail.com · Instagram: @anandsalluxury
