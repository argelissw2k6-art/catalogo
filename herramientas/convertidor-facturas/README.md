# Convertidor de Facturas

PDF nativo o escaneado a Excel, con OCR y relectura opcional con IA.

Estado: versión demo publicada (`index.html`). Datos 100 % ficticios del INSEPI.

## Probarla

«Cargar ejemplo» lee tres facturas ficticias con el lector local (sin IA) y verifica RNC, NCF, proceso, orden y totales. Los PDF están en `ejemplos/`. El RNC del cliente y la tabla de proveedores salen de `datos/institucion.js`.

## IA y conexión

La lectura con IA (Google Gemini) es opcional. La clave NO va en el archivo: se pega en pantalla y se guarda solo en el navegador de quien la usa.
