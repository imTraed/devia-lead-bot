# DevIA Lead Bot

Prospecting tool that finds businesses on Google Maps, stores them in a local mini-CRM and helps you reach them on WhatsApp with follow-up tracking.

[English](#english) | [Español](#español)

> **Private code.** This repository only describes what the tool does and how it is built.
>
> **Código privado.** Este repositorio solo describe qué hace la herramienta y cómo está construida.

<p align="center">
  <img src="screenshots/prospeccion.png" alt="Prospecting panel" width="90%">
</p>
<p align="center">
  <img src="screenshots/whatsapp.png" alt="WhatsApp panel" width="66%">
  <img src="screenshots/mobile.png" alt="Mobile view" width="22%">
</p>

---

## English

### What it does

- **Business capture**: pick country, city and category (for example "restaurants in Quito") and the bot goes through Google Maps, saving name, address, phone and website of each listing.
- **Careful pace**: daily limit of new records and pauses between listings. If Google asks for verification, it stops.
- **Pause and resume**: keeps the search and continues where it left off, skipping businesses it already knows.
- **Mini-CRM**: pending, contacted and discarded inboxes, pages of up to 1,000 rows and CSV export.
- **WhatsApp follow-up**: opens each prospect's chat in WhatsApp Web, checks that the message was really sent and stores date and channel in the history. Keyboard shortcuts to skip, pause or finish.
- **Offline city catalog**: more than 8,000 places, including the 223 cantons of Ecuador and cities across Latin America, built from open data (Wikipedia, GeoNames, world-cities).
- **Live monitor**: local web panel that shows what Chrome sees and the progress of the capture.

### How it is built

- **Python** with a local server and a web panel (HTML, CSS, JavaScript).
- **Selenium** with a "human" browsing engine: natural movements and timing.
- **Playwright** (optional) for the WhatsApp Web session.
- **SQLite** for prospects, follow-ups and history.
- One-click start on Windows (`INICIAR.cmd`) and a deploy script for Debian.

**Stack:** Python, Selenium, Playwright, SQLite, HTML, CSS, JavaScript

---

## Español

### Qué hace

- **Captura de negocios**: eliges país, ciudad y categoría (por ejemplo "restaurantes en Quito") y el bot recorre Google Maps guardando nombre, dirección, teléfono y sitio web de cada ficha.
- **Ritmo prudente**: límite diario de registros nuevos y pausas entre fichas. Si Google pide verificación, se detiene.
- **Pausar y continuar**: conserva la búsqueda y retoma donde quedó, sin repetir negocios que ya conoce.
- **Mini-CRM**: bandejas de pendientes, contactados y descartados, páginas de hasta 1.000 filas y exportación a CSV.
- **Seguimiento por WhatsApp**: abre el chat de cada prospecto en WhatsApp Web, verifica que el mensaje se envió de verdad y guarda fecha y canal en el historial. Atajos de teclado para omitir, pausar o terminar.
- **Catálogo de ciudades sin conexión**: más de 8.000 localidades, incluidos los 223 cantones de Ecuador y ciudades de Latinoamérica, a partir de datos abiertos (Wikipedia, GeoNames, world-cities).
- **Monitor en vivo**: panel web local que muestra lo que ve Chrome y el avance de la captura.

### Cómo está hecho

- **Python** con un servidor local y un panel web (HTML, CSS, JavaScript).
- **Selenium** con un motor de navegación "humano": movimientos y tiempos naturales.
- **Playwright** (opcional) para la sesión de WhatsApp Web.
- **SQLite** para prospectos, seguimientos e historial.
- Arranque con un clic en Windows (`INICIAR.cmd`) y script de despliegue para Debian.

**Tecnologías:** Python, Selenium, Playwright, SQLite, HTML, CSS, JavaScript
