# Analizador de Credenciales y Ofertas Técnicas

Análisis de compras menores: valida credenciales por oferente, compara precios por ítem con el cumplimiento técnico, sugiere la adjudicación y genera el Excel (registro de participantes, análisis de precios, ficha de adjudicación y lugares ocupados).

Estado: versión demo publicada (`index.html`). Datos 100 % ficticios del INSEPI.

## Probarla

El botón «Cargar ejemplo» llena la compra menor ficticia INSEPI-DAF-CM-2026-0003 con tres oferentes y cuatro ítems (uno no cumple técnico y otro tiene la TSS vencida).

Archivos de ejemplo:

- `ejemplos/oferta_tecnologias_arrecife_azul.pdf`: oferta y credenciales ficticias de un oferente, para «Extraer de los soportes» y «Verificar contra soportes».
- `ejemplos/matriz_evaluacion_tecnica.pdf`: matriz ficticia para «Leer y aplicar cumple técnico».

## IA y conexión

La IA (Google Gemini) es opcional. La clave NO va en el archivo: cada persona la pega en pantalla y se guarda solo en su navegador (botón «borrar clave» para quitarla). Al usar la IA, los PDF que elijas se envían a Google.
