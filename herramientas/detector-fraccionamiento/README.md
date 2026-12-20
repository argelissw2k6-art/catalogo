# Detector de Fraccionamiento

Evalúa una solicitud contra la base de solicitudes antes de registrarla: acumula por rubro (clase UNSPSC) en una ventana de 3 meses y avisa si el acumulado exige una modalidad mayor.

Estado: versión demo publicada (`index.html`). Datos 100 % ficticios del INSEPI.

## Probarla

El botón «Cargar ejemplo» carga la base ficticia y una solicitud nueva de compra menor que, sumada a dos compras del mismo rubro, da «Grave» (exige comparación de precios). La pestaña «Auditoría» recalcula toda la base.

Archivos de ejemplo:

- `ejemplos/base_solicitudes_demo.csv`: base de solicitudes ficticia (12 ítems).
- `ejemplos/solicitud_nueva_demo.csv`: la solicitud nueva del ejemplo, para el botón «Cargar ítems desde CSV/Excel».

## IA y conexión

No usa IA ni internet. Los umbrales vienen cargados como valores de referencia y se pueden cambiar en «Ajustes».
