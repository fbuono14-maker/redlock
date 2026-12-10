# Redlock

Planilla web para registrar y consultar las estadísticas de una campaña de D&D, inspirada en el diseño tabular de la hoja compartida.

## Incluye
- Tabla general editable de jugadores y estadísticas.
- Alta, edición y eliminación de jugadores.
- Columnas iniciales: GM, PJ, PG, PE, PF, Gole, Asistencias, Lat-Tric, Acciones defensivas, AFK, Alta y Sucios.
- Rankings automáticos de goleadores, asistidores, defensores, sucios y GM.
- Búsqueda por jugador y columnas personalizadas.
- Guardado automático local e importación/exportación de respaldos JSON.

## Uso
Abrí `index.html` en un navegador moderno o publicá el repositorio con GitHub Pages. Los datos se guardan en el navegador y dispositivo actuales; exportá respaldos para conservarlos o moverlos.

## Publicación
El workflow de GitHub Actions publica el contenido de la rama `main` en GitHub Pages cuando Pages está habilitado con el origen **GitHub Actions**.

## Sobre la adaptación de la captura
La imagen permite reconocer los bloques de Jugadores, Ranking, Goleadores, Asistidores, Defensores, Sucios y GM. Algunas abreviaturas del encabezado de estadísticas están cortadas por el ancho de las celdas, por eso se cargaron como columnas iniciales editables. Podés renombrarlas o agregar/quitar columnas desde **Administrar datos**. No se copiaron nombres ni estadísticas de jugadores de la captura para evitar cargar datos de ejemplo como si fueran datos reales.

Para reproducir cada encabezado exactamente y precargar los valores reales, compartí una exportación `.xlsx` o `.csv` de la hoja. La captura no contiene suficiente detalle legible para reconstruir con seguridad todas las abreviaturas y fórmulas.
