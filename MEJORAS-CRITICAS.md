# Mejoras críticas (sin quitar funcionalidad)

Archivos que conviene mejorar por seguridad, accesibilidad, rendimiento o corrección de fallos. La funcionalidad se mantiene.

---

## 1. **header-scripts.html**

| Mejora | Motivo |
|--------|--------|
| **Eliminar el segundo `setTimeout(revealSite, 3000)`** | Hay dos llamadas a `revealSite` (línea ~50 y al final a 3 s). Si el DOM tarda, el sitio puede quedar oculto 3 s o revelarse dos veces. Dejar solo la que depende de `DOMContentLoaded`/`MainInit`. |
| **Reducir o eliminar el polling `setInterval(..., 500)` (10 repeticiones)** | `attemptMobileSync` e `injectCentralText` se ejecutan cada 500 ms hasta 10 veces. Aumenta uso de CPU y puede parpadear el nav. Ejecutar una o dos veces tras un breve delay o usar `MutationObserver` para detectar cuando el nav esté listo. |
| **Sustituir URLs absolutas por relativas o variables** | Enlaces como `https://www.vehiculoschocados.cl/page/ComoParticipar` están hardcodeados. Si cambias de dominio o usas staging, fallan. Usar rutas relativas (`/page/ComoParticipar`) o una variable de base URL. |
| **Evitar FOUC sin esconder el body 3 s** | `body { opacity: 0 }` + `revealSite` a 3 s deja pantalla en blanco en redes lentas. Mostrar el contenido en cuanto exista `vds-loaded` (p. ej. tras `MainInit`) y no depender de un timeout largo. |
| **Añadir `loading="lazy"` a imágenes del carrusel** | Las imágenes del hero son externas (postimg.cc). La primera puede seguir con preload; el resto debería ser lazy para no bloquear. |

---

## 2. **footer-scripts.html**

| Mejora | Motivo |
|--------|--------|
| **Desminificar / formatear la función `prettifyDates`** | El bloque de `prettifyDates` está en una sola línea. Imposible depurar o ajustar regex/idiomas. Formatear con saltos de línea e indentación. |
| **Revisar la eliminación de scripts (`s.remove()`)** | Se eliminan todos los `<script>` cuya `src` contiene `glo3d` o `cloudfunctions`. Si Rainworks añade después un script legítimo con esa cadena, se borrará. Acotar la condición (p. ej. solo en contenedor del visor) o usar un atributo data para marcar el script a reemplazar. |
| **Sanitizar `stock` antes de usarlo en `viewerURL`** | `stock` sale de un regex sobre `textContent`; si en el futuro el contenido incluye algo inesperado, conviene validar (solo patente chilena permitida) antes de `encodeURIComponent(stock)` en la URL del iframe. |

---

## 3. **closed-auction-event.html**

| Mejora | Motivo |
|--------|--------|
| **Cambiar `href="#"` por `href="/Events"`** | El botón "Volver a Remates" no lleva a ningún sitio. Debe apuntar a la lista de eventos, por ejemplo `/Events`, igual que en "Hidden Event Not Viewable". |

---

## 4. **contact-us.html**

| Mejora | Motivo |
|--------|--------|
| **Añadir el contenedor `#vds-hs-form` en el HTML** | El script de HubSpot usa `target: "#vds-hs-form"`, pero en el fragmento no existe ese `id`. El formulario no se renderiza. Añadir `<div id="vds-hs-form"></div>` donde debe aparecer el formulario (p. ej. dentro de `.formwrap` o después de `.cards`). |
| **Cargar el script de HubSpot con protocolo explícito** | `src="//js-eu1.hsforms.net/..."` puede fallar en algunos entornos. Usar `https://` para evitar errores en file:// o contextos mixtos. |

---

## 5. **site-header.html**

| Mejora | Motivo |
|--------|--------|
| **Dar `type="button"` al botón del video** | El botón "Ver video" no tiene `type="button"`. En algunos navegadores dentro de un formulario podría interpretarse como submit. Añadir `type="button"`. |
| **Añadir `title` al iframe del video cuando se asigna `src`** | El iframe tiene `title="Visor 3D"` en otro archivo; aquí cuando se abre el modal se asigna `src` pero no un título descriptivo. Mejorar accesibilidad con un title que describa el contenido (p. ej. "Video cómo participar"). |

---

## 6. **help.html**

| Mejora | Motivo |
|--------|--------|
| **Completar el contenido del FAQ** | El archivo está resumido: falta la lista real de preguntas/respuestas (garantía, exhibición, contraseña, correo, etc.). Sin eso la página de ayuda queda vacía. Restaurar el contenido completo que pegaste en su momento. |
| **Corregir el enlace "aquí" de recuperar contraseña** | Si en el contenido hay un enlace "aquí" con `href="#"`, debe apuntar a la URL real de "¿Olvidó su contraseña?" (p. ej. la que usa Rainworks para reset de contraseña). |

---

## 7. **terms-and-conditions.html**

| Mejora | Motivo |
|--------|--------|
| **Incluir el texto completo de las secciones 1–9** | El archivo actual tiene solo la estructura; faltan los párrafos completos de Costos, Estado de vehículos, Multas, PROSE, Plazos, Reglas de oferta, Garantía, Transferencia, Anulación. Es crítico para validez legal y transparencia. |

---

## 8. **sobre-nosotros.html**

| Mejora | Motivo |
|--------|--------|
| **Restaurar estilos y bloques completos** | Métricas, values-container, history-section y estilos largos están abreviados o comentados. La página puede verse rota o sin secciones. Incluir CSS y HTML completos. |
| **Usar rutas relativas en CTA** | Enlaces como `/Listing` y `/page/ComoParticipar` están bien si el sitio es un solo dominio; si en algún momento usas subdominio o path base, conviene que sean relativos (ya lo son) y que no dependan de `vehiculoschocados.cl` hardcodeado en otros archivos. |

---

## 9. **hidden-event-not-viewable.html** y **lot-not-viewable.html**

| Mejora | Motivo |
|--------|--------|
| **Mantener `/Events` y `/Browse` como relativos** | Ya usan rutas relativas; está bien. Si en el CMS de Rainworks se puede configurar "página de listado de eventos" y "página de browse", usar esas URLs evita roturas si la plataforma cambia rutas. Documentar cuál es la URL correcta en cada entorno. |

---

## 10. **homepage-announcement.html**

| Mejora | Motivo |
|--------|--------|
| **Sustituir `@import` de fuentes por `<link>` en head** | `@import url('https://fonts.googleapis.com/...')` dentro de un `<style>` bloquea el renderizado. Si este bloque va en el CMS y el head está en Header Scripts, en Header Scripts ya cargas Inter; aquí podrías quitar el @import y usar solo la familia `font-family: 'Inter', ...` para no duplicar la petición y no bloquear. |
| **Reducir `!important` en animaciones** | Si hay conflictos con otros estilos, preferir aumentar especificidad (clases más concretas) en lugar de `!important` en animaciones, para facilitar mantenimiento. |

---

## 11. **social-networking-scripts.html**

| Mejora | Motivo |
|--------|--------|
| **Manejar fallo de carga de AddToAny** | Si `page.js` de AddToAny no carga (red, bloqueador), la clase `a2a-ready` no se añade y los botones quedan ocultos para siempre. Añadir `onerror` o un `setTimeout` que tras unos segundos muestre los botones aunque sea sin estilos de AddToAny, o un mensaje "Compartir" con enlace a la URL actual. |
| **Considerar `rel="noopener"` en enlaces que abran en nueva pestaña** | AddToAny suele abrir ventanas; si en el futuro añades enlaces propios que usen `target="_blank"`, deben llevar `rel="noopener"` por seguridad. |

---

## 12. **registration-copy.html** y **sign-in-copy.html**

| Mejora | Motivo |
|--------|--------|
| **Asegurar que los enlaces de cuenta sean relativos** | `Account/Register` y rutas de "Mi cuenta" deben ser relativas al sitio (ej. `/Account/Register`) para que funcionen en cualquier dominio. Comprobar que Rainworks no los reescriba mal. |
| **Evitar duplicar bloques `.vds-paycard` en varios CMS** | Sign-In, User Verification y Closed Auction repiten el mismo bloque de estilos. No quita funcionalidad, pero si un día cambias el estilo dorado, hay que tocar varios archivos. Considerar un solo snippet de estilos compartido o que el tema global (Header Scripts) ya defina `.vds-paycard`. |

---

## 13. **robots.txt** (en `cms/robots.txt`)

| Mejora | Motivo |
|--------|--------|
| **Usar mayúscula en `User-agent:`** | La especificación suele mostrar `User-agent:` con U mayúscula. Algunos crawlers son sensibles. Poner `User-agent: *`. |
| **No bloquear por error rutas que quieras indexar** | `Disallow: /Account/` con `Allow: /Account/Register` está bien; asegurarse de que no exista otra regla que impida indexar listados de eventos o catálogo si quieres que aparezcan en buscadores. |

---

## Resumen prioritario

| Prioridad | Archivo | Acción principal |
|-----------|---------|-------------------|
| Alta | **contact-us.html** | Añadir `<div id="vds-hs-form"></div>` y protocolo `https://` en script HubSpot. |
| Alta | **closed-auction-event.html** | Cambiar `href="#"` a `href="/Events"` en "Volver a Remates". |
| Alta | **header-scripts.html** | Quitar segundo `setTimeout(revealSite, 3000)` y reducir polling de `attemptMobileSync`. |
| Media | **footer-scripts.html** | Formatear `prettifyDates` y acotar la eliminación de scripts. |
| Media | **help.html** | Completar FAQ y corregir enlace "aquí" de contraseña. |
| Media | **terms-and-conditions.html** | Incluir texto legal completo. |
| Media | **sobre-nosotros.html** | Restaurar estilos y secciones completas. |
| Baja | **site-header.html** | `type="button"` en botón de video. |
| Baja | **homepage-announcement.html** | Quitar @import duplicado de Inter si ya se carga en Header. |
| Baja | **social-networking-scripts.html** | Fallback si AddToAny no carga. |

Si quieres, puedo aplicar primero las mejoras de prioridad alta en los archivos concretos (contact-us, closed-auction-event, header-scripts) sin quitar funcionalidad.
