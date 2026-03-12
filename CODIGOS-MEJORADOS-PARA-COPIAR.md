# Códigos completos mejorados — copiar y pegar en Rainworks

Los **originales** están guardados en la carpeta **`respaldo-original/cms/`** (no los borres).

Debajo va el contenido completo de cada archivo **que fue mejorado**. Abre en Rainworks la página indicada, borra el contenido actual y pega el bloque correspondiente.

---

## 1. Contact Us (español)

**Pegar en:** CMS > Contact Us (español)

```
<section id="vds-contact-page">
<div class="title"><h2>Contáctenos</h2></div>
<div class="cards">
<div aria-label="Contacto telefónico" class="card"><span class="i">📞</span><h4>CONTACT CENTER</h4><p><a href="tel:+56989323397">+56 9 8932 3397</a><br />(WhatsApp)</p></div>
<div aria-label="Ubicación de bodega" class="card"><span class="i">📍</span><h4>BODEGA</h4><p>Arturo Prat 6457<br />Noviciado, Pudahuel</p></div>
<div aria-label="Ubicación de oficina" class="card"><span class="i">🏢</span><h4>OFICINA</h4><p>Américo Vespucio 2880, Piso 7<br />Santiago, Chile</p></div>
<div aria-label="Horario de atención" class="card"><span class="i">🕘</span><h4>HORARIO</h4><p>Lun a Vie — 9:30 a 17:00 hrs</p></div>
</div>
<div class="formwrap" id="vds-hs-form"></div>
</section>
<!-- HubSpot embed -->
<script charset="utf-8" type="text/javascript" src="https://js-eu1.hsforms.net/forms/shell.js"></script>
<script>
  hbspt.forms.create({
    region: "eu1",
    portalId: "25288879",
    formId: "793ac361-61e5-4fd7-ab96-b307168e81e9",
    target: "#vds-hs-form"
  });
</script>
```

**Mejoras:** Contenedor `#vds-hs-form` para que el formulario HubSpot se vea; script con `https://` en lugar de `//`.

---

## 2. Closed Auction Event (español)

**Pegar en:** CMS > Closed Auction Event (español)

```
<style type="text/css">:root {
    --vds-acento: #4bc0f9;
    --vds-texto: #2e2e2e;
    --vds-fondo: #f8fafc;
  }

  .vds-paycard {
    max-width: 820px;
    margin: 30px auto;
    background: var(--vds-fondo);
    border: 2px solid #ffc107;
    border-radius: 14px;
    padding: 32px 28px;
    font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    color: var(--vds-texto);
    box-shadow: 0 6px 24px rgba(255, 193, 7, 0.4);
    transition: transform .2s ease, box-shadow .2s ease;
  }

  .vds-paycard:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(255, 193, 7, 0.6);
  }

  .vds-paycard h1 {
    color: #053247;
    font-weight: 800;
    font-size: 1.8rem;
    text-align: center;
    margin-bottom: 14px;
  }

  .vds-paycard p {
    font-size: 1.05rem;
    line-height: 1.6;
    margin: 10px 0;
  }

  .vds-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-weight: 700;
    border-radius: 999px;
    padding: 12px 24px;
    font-size: 1.05rem;
    text-decoration: none;
    transition: all .2s ease;
    box-shadow: 0 3px 12px rgba(0, 0, 0, .08);
  }

  .vds-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, .12);
  }

  .vds-btn--wa {
    background: #25D366;
    color: #fff;
    border: none;
  }

  .vds-btn--pay {
    background: var(--vds-acento);
    color: #053247;
    border: 1px solid #b9e6fb;
  }

  .vds-btnwrap {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    justify-content: center;
    margin-top: 22px;
  }
</style>
<div class="vds-paycard">
<h1>🔨 Remate Finalizado</h1>

<p style="text-align: center; font-size: 1.1rem; line-height: 1.7;">Este evento de remate ha concluido.</p>

<p style="text-align: center;">Agradecemos tu participación.</p>

<div class="vds-btnwrap"><a aria-label="Volver a los remates" class="vds-btn vds-btn--pay" href="/Events" target="_self">Volver a Remates </a></div>
</div>
```

**Mejoras:** El botón "Volver a Remates" ahora enlaza a `href="/Events"` en lugar de `#`.

---

## 3. Site Header (español)

**Pegar en:** CMS > Site Header (español)

```
<div class="vds-site-header-safe">
<div class="vds-header-row"><a class="vds-header-btn" href="https://wa.me/56989323397" target="_blank">📞 <strong>Contact Center:</strong> +56 9 8932 3397 </a><button type="button" class="vds-header-btn" id="vdsOpenVideo">▶ <strong>¿Cómo participar?</strong> Ver video</button> <a class="vds-header-btn" href="https://www.google.com/maps/dir/?api=1&amp;destination=Arturo+Prat+6457,+Noviciado,+Pudahuel" target="_blank"> 📍 <strong>Cómo llegar</strong> </a></div>
</div>

<div class="vds-modal" id="vdsModal">
<div class="vds-modal__dialog"><button class="vds-modal__close" id="vdsClose">&times;</button>

<div class="vds-modal__frame"><iframe allow="autoplay; encrypted-media" id="vdsPlayer"></iframe></div>
</div>
</div>
<style type="text/css">.vds-site-header-safe {
    text-align: center;
    margin: 10px auto 15px;
    font-family: Arial, Helvetica, sans-serif;
    max-width: 1200px;
    padding: 0 10px;
  }

  .vds-header-row {
    display: flex;
    justify-content: space-between;
    gap: 10px;
  }

  .vds-header-btn {
    flex: 1;
    text-align: center;
    background: #f4f6f8;
    border: 1px solid #d6dce3;
    border-radius: 6px;
    padding: 10px 12px;
    font-size: 15px;
    color: #2c3e50;
    font-weight: 600;
    display: inline-block;
    text-decoration: none;
    transition: background .15s ease, transform .02s ease;
    white-space: nowrap;
  }

  .vds-header-btn:hover {
    background: #eef2f6;
  }

  .vds-header-btn:active {
    transform: translateY(1px);
  }

  /* MODAL */
  .vds-modal {
    position: fixed;
    inset: 0;
    display: none;
    z-index: 9999;
  }

  .vds-modal.is-open {
    display: block;
  }

  .vds-modal__backdrop {
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,.5);
  }

  .vds-modal__dialog {
    position: relative;
    width: min(92vw, 900px);
    margin: 6vh auto;
    background: #fff;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 10px 40px rgba(0,0,0,.25);
  }

  .vds-modal__close {
    position: absolute;
    right: 8px;
    top: 6px;
    font-size: 26px;
    background: transparent;
    border: none;
    cursor: pointer;
  }

  .vds-modal__frame {
    aspect-ratio: 16 / 9;
    width: 100%;
  }

  iframe {
    width: 100%;
    height: 100%;
    border: 0;
  }

  @media (max-width: 768px) {
    .vds-header-row {
      flex-direction: column;
    }
  }
</style>
<script>
(function(){
  var VIDEO_ID = "2BLLkGCIQWI";
  var openBtn = document.getElementById("vdsOpenVideo");
  var modal = document.getElementById("vdsModal");
  var closeBtn = document.getElementById("vdsClose");
  var player = document.getElementById("vdsPlayer");

  function openModal() {
    modal.classList.add("is-open");
    player.src = "https://www.youtube.com/embed/" + VIDEO_ID + "?autoplay=1&rel=0";
  }

  function closeModal() {
    modal.classList.remove("is-open");
    player.src = "";
  }

  openBtn.addEventListener("click", openModal);
  closeBtn.addEventListener("click", closeModal);
  modal.addEventListener("click", function(e){
    if (e.target === modal) closeModal();
  });

  document.addEventListener("keydown", function(e){
    if (e.key === "Escape") closeModal();
  });

})();
</script>
```

**Mejoras:** El botón "Ver video" tiene `type="button"` para evitar envíos accidentales si está dentro de un formulario.

---

## 4. robots.txt

**Pegar en:** CMS / configuración de robots.txt (donde lo edites en Rainworks)

```
User-agent: *
Disallow: /aspnet_client/
Disallow: /bin/
Disallow: /App_GlobalResources/
Disallow: /signalr/
Allow: /Account/Register
Disallow: /Account/
Disallow: /RealTime/
Disallow: /Listing/CreateListingPage1
Disallow: /Listing/AddWatch
Disallow: /Listing/History
Disallow: /Listing/Action

# leave this line blank

Sitemap: https://www.vehiculoschocados.cl/sitemap.xml
```

**Mejoras:** Primera línea con `User-agent:` (U mayúscula) según la especificación.

---

## 5. Header Scripts (español)

**Pegar en:** CMS > Header Scripts (español)

El archivo es largo. **Abre el archivo `cms/header-scripts.html`** en tu editor, selecciona todo (Ctrl+A) y copia. Pégalo en Header Scripts en Rainworks.

**Mejoras aplicadas:**
- Eliminado el segundo `setTimeout(revealSite, 3000)` que dejaba la página oculta hasta 3 segundos.
- El polling de `attemptMobileSync` e `injectCentralText` ya no se ejecuta 10 veces cada 500 ms; solo se ejecuta 2 veces (a los 400 ms y a los 1000 ms), reduciendo uso de CPU y parpadeos.

---

## Resumen

| Dónde en Rainworks        | Archivo en tu proyecto (copiar de ahí)   |
|---------------------------|------------------------------------------|
| Contact Us (español)      | `cms/contact-us.html` o bloque arriba    |
| Closed Auction Event      | `cms/closed-auction-event.html` o bloque |
| Site Header (español)     | `cms/site-header.html`                   |
| Header Scripts (español)  | `cms/header-scripts.html`                |
| robots.txt                 | `cms/robots.txt` o bloque arriba         |

**Respaldo de originales:** `respaldo-original/cms/` — conservar siempre.
