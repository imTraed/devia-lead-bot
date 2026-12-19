# DevIA Lead Bot · Prospección desde Google Maps

> 🔒 **Código privado.** Aquí solo se describe qué hace y cómo está construido.

Herramienta de escritorio para **conseguir clientes potenciales**: busca negocios en Google Maps por país, ciudad y categoría, guarda sus datos de contacto en un mini-CRM local y ayuda a contactarlos por WhatsApp con seguimiento.

## Qué hace

- **Captura de negocios**: eliges país, ciudad y categoría (por ejemplo "restaurantes en Ambato") y el bot recorre Google Maps. Guarda nombre, dirección, teléfono y sitio web de cada ficha.
- **Ritmo prudente**: límite diario de nuevos registros y pausas entre fichas. Si Google pide verificación, se detiene.
- **Pausar y continuar**: conserva la búsqueda y retoma donde quedó, sin repetir negocios que ya conoce.
- **Mini-CRM**: bandejas de pendientes, contactados y descartados, paginación de hasta 1.000 filas y exportación a CSV.
- **Seguimiento por WhatsApp**: abre el chat de cada prospecto en WhatsApp Web, verifica que el mensaje se envió de verdad y guarda fecha y canal en el historial. Tiene atajos de teclado para omitir, pausar o terminar.
- **Catálogo de ciudades sin conexión**: 223 cantones de Ecuador y ciudades de Latinoamérica a partir de datos abiertos (Wikipedia, GeoNames, world-cities).
- **Monitor en vivo**: panel web local que muestra lo que ve Chrome y el avance de la captura.

## Cómo está hecho

- **Python** con un servidor local y un panel web (HTML/JS).
- **Selenium** con un motor de navegación "humano": movimientos y tiempos naturales.
- **Playwright** opcional para la sesión de WhatsApp Web.
- **SQLite** para prospectos, seguimientos e historial.
- Arranque con un clic en Windows (`INICIAR.cmd`) y script de despliegue para Debian.

**Stack:** Python · Selenium · Playwright · SQLite · HTML/CSS/JS
