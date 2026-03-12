# Depuración: lotes mezclados en todos los eventos (Vedisa Remates / Rainworks)

## El problema

- Al crear un **nuevo evento** de remate, el sistema muestra **todos** los vehículos de la base, no solo los asignados a ese evento.
- No se puede usar bien "Próximas subastas": futuros y pasados se mezclan.
- **Causa indicada por Rainworks:** alguna **personalización** (no un bug del core). Posible origen: CMS, scripts o vistas custom.

## Objetivo de este repo

Replicar aquí el código relevante de Rainworks/Vedisa para localizar **dónde se pierde el filtro por evento** (event ID) y corregirlo.

---

## Estructura para pegar tu código

Pega cada bloque en el archivo que corresponda. Si no existe, lo creamos.

| Qué pegar | Archivo / carpeta |
|-----------|--------------------|
| **Header Scripts** (CMS) | `cms/header-scripts.html` o `.js` |
| **Footer Scripts** (CMS) | `cms/footer-scripts.html` o `.js` |
| **Otras páginas CMS** (Sobre nosotros, Términos, etc.) | `cms/nombre-pagina.html` |
| **Vistas / templates** de listados de lotes o eventos | `vistas/` (indica nombre del archivo en Rainworks) |
| **Código servidor** (C#, PHP, etc.) que liste lotes o eventos | `servidor/` |
| **Queries o lógica de “eventos” y “lotes”** | `servidor/` o `vistas/` según corresponda |
| **Custom Content Pages** (contenido que muestre subastas/lotes) | `cms/custom-content/` |

---

## Dónde suele estar el fallo

Algo está haciendo que, al mostrar un evento, en vez de:

- **Correcto:** `lotes WHERE event_id = [id del evento actual]`
- **Incorrecto:** `todos los lotes` o `lotes sin filtrar por event_id`

Revisaremos sobre todo:

1. **Header Scripts / Footer Scripts**  
   Código que reemplace o modifique la lista de lotes en el DOM o que llame a APIs que devuelvan todos los lotes.

2. **Vistas de catálogo / listado de lotes**  
   Templates que listen lotes sin usar el `event_id` en la query o en el modelo.

3. **Páginas de “Próximas subastas” o “Eventos”**  
   Cualquier vista que muestre eventos y sus lotes; que no mezcle eventos por no filtrar por `event_id`.

4. **Importación CSV**  
   Si al importar se asigna mal el `event_id` a los lotes (todo a un solo evento o a ninguno), también explicaría la mezcla.

---

## Cómo seguir

1. **Pega el código por partes** (CMS primero, luego vistas, luego servidor) en los archivos de esta estructura.
2. **Indica** qué parte es (ej: “esto es Header Scripts del admin”, “esta es la vista del listado de lotes”).
3. **Buscaremos** referencias a eventos, lotes, event ID, y cualquier lugar donde se listen lotes sin filtrar por evento.
4. **Propuesta de cambio** para que los lotes queden atados a un solo evento y “Próximas subastas” funcione bien.

Cuando pegues el primer bloque (por ejemplo Header Scripts o Footer Scripts), dime “listo” y seguimos con el análisis concreto.

---

## Análisis del primer lote (CMS recibido)

**Archivos guardados en `cms/`:** homepage-announcement, site-header, terms-and-conditions, sign-in-copy, registration-copy, sobre-nosotros, contact-us, help, user-verification-copy, social-networking-scripts, site-footer, **header-scripts**, **footer-scripts**.

**Revisión (eventos/lotes):** Header Scripts solo reorganiza DOM (búsqueda, enlaces, carrusel); no pide ni filtra lotes. Footer Scripts: prettifyDates, panelLook, glo3dEmbed; ninguno cambia qué lotes se listan. Resto del CMS: solo presentación.

**Siguiente:** vistas/templates que listen lotes, y si puedes código servidor (queries con event_id, CSV).
