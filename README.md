# Compras en Claro: catálogo de herramientas de compras públicas (demo)

Versiones de demostración publicadas con GitHub Pages. Institución ficticia de todos los ejemplos: Instituto Nacional de Servicios Públicos Integrados (INSEPI). Sus datos están en `datos/institucion.json` (y `datos/institucion.js` para cargarlos desde un HTML).

## Estructura

- `index.html`: página de inicio del catálogo (provisional).
- `recorrido/index.html`: recorrido de un proceso completo que encadena las demos con un caso ficticio. Cada demo acepta `?ejemplo=1` (carga su ejemplo al abrir) y `?recorrido=N` (muestra el enlace de vuelta al paso N).
- `herramientas/<herramienta>/index.html`: versión demo vigente de cada herramienta.
- `herramientas/<herramienta>/ejemplos/`: datos ficticios para probarla.
- `datos/institucion.json` y `datos/institucion.js`: nombre, siglas, firmantes, códigos y colores del INSEPI. Toda herramienta demo debe tomar estos valores en lugar de escribirlos a mano.

Cada herramienta queda en `https://<usuario>.github.io/catalogo/herramientas/<herramienta>/`.

## Reglas del entorno demo

1. Nada de datos reales: ni expedientes, proveedores, montos, personas ni códigos de procesos verdaderos.
2. Nada institucional: sin logotipos, nombres, correos internos ni enlaces a producción.
3. Normativa en genérico, salvo donde la referencia concreta sea lo que se muestra.
4. Ninguna clave de IA dentro del HTML: se pide en pantalla y se guarda en el navegador.
5. Archivos generados sin metadatos de autor ni de aplicación.
6. Esta es una rama propia de demostración: los cambios bajan de producción a la demo, no al revés.

Las automatizaciones (Power Automate y Listas) no viven aquí; se muestran desde el sitio de SharePoint con capturas.
