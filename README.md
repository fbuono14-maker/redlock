# Redlock

Panel web en español para registrar jugadores y estadísticas de una campaña de D&D.

## Funciones
- Alta, edición y eliminación de jugadores.
- Campos iniciales de estadísticas editables y campos personalizados.
- Resumen del grupo, fichas de personajes y tabla comparativa.
- Guardado automático en el almacenamiento local del navegador.
- Importación y exportación de copias JSON.

## Uso local
Abrí `index.html` en un navegador moderno. No requiere instalación ni servidor. Los datos quedan guardados en ese navegador y dispositivo; usá **Exportar copia** para respaldarlos o moverlos.

## Publicación
El repositorio incluye un workflow de GitHub Pages. En **Settings → Pages**, seleccioná **GitHub Actions** como fuente. Después de ejecutar el workflow, GitHub publicará el sitio en la URL Pages del repositorio.

## Importante: adaptar a tu planilla
La aplicación incluye campos habituales y permite crear estadísticas personalizadas. Para replicar exactamente las tablas y columnas de tu Google Sheets, hace falta una exportación `.xlsx` o `.csv` de la hoja (o acceso de lectura). La conexión disponible no pudo leer el documento enlazado, así que no se inventaron columnas específicas.

## Privacidad y copias
Esta versión guarda datos en `localStorage` del navegador. No sincroniza automáticamente entre dispositivos ni comparte los cambios con otros jugadores. Exportá copias JSON periódicamente.