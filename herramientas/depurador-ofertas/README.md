# Depurador de Ofertas

Detecta en una oferta técnica en PDF los datos personales protegidos por la Ley 172-13 (cédula, pasaporte, seguridad social, teléfono, correo, nacimiento, domicilio, cuenta bancaria, estado civil), los suprime y exporta el PDF depurado junto con un registro en Excel. Los nombres y el contenido técnico se conservan.

Estado: versión demo publicada (`index.html`). Datos 100 % ficticios del INSEPI.

## Probarla

El botón «Cargar ejemplo» arma en el navegador una oferta inventada de Tecnologías Arrecife Azul para el proceso INSEPI-CCC-CP-2026-0002. Es la misma de `ejemplos/oferta_tecnica_arrecife_azul_demo.pdf`, que también se puede arrastrar a la pantalla.

- Página 1: el teléfono, el correo y la dirección de la empresa también se detectan; se desmarcan si no se quieren suprimir.
- Página 3: «Edificio…» en la experiencia es un falso positivo a propósito, para desmarcarlo.
- Página 4: es una imagen sin texto (copia de cédula). La detección no aplica y hay que marcarla a mano arrastrando el cursor.

## Alcance

El PDF depurado sale como imagen: el texto suprimido deja de existir en el archivo. La detección es por patrones, así que siempre hace falta una revisión visual antes de publicar. Si una dirección continúa en otra línea, la segunda línea se marca a mano.

## IA y conexión

No usa IA. Necesita internet solo para cargar las librerías pdf.js, jsPDF y SheetJS desde cdnjs.
