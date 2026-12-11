# Café Aroma — proyecto académico

Sitio demostrativo para una cafetería.

## Archivos incluidos
- `index.html`: página con Bootstrap y modal.
- `js/app.js`: registra los cuatro eventos del modal y cambia el estado del botón.
- `scss/styles.scss`: variables amarillo, rojo y verde, además de un mixin con márgenes, padding y colores.
- `css/styles.css`: hoja de estilos compilada.
- `package.json`: incluye los scripts `scss` y `build`.
- `scripts/build.js`: prepara los archivos para producción.
- `distri/`: versión preparada para publicar.

## Pasos
1. Instala Node.js y NPM.
2. Abre una terminal dentro de esta carpeta.
3. Ejecuta `npm install`.
4. Ejecuta `npm run scss` para compilar Sass.
5. Ejecuta `npm run build` para generar la versión de producción en `distri/`.

Abre `index.html` en un navegador con conexión a Internet. Pulsa el botón para abrir el modal. Para ver los mensajes, presiona F12 y abre la pestaña Console.

## Requisitos demostrados
- Registro en consola de `show.bs.modal`, `shown.bs.modal`, `hide.bs.modal` y `hidden.bs.modal`.
- El botón se desactiva y cambia a rojo al iniciar la apertura.
- El botón vuelve a habilitarse y recupera su color al terminar el cierre.
- Script NPM `scss`: `node-sass -o css/ scss/`.
- Variables Sass `$amarillo`, `$rojo` y `$verde`.
- Mixin con margen, padding y colores.
- CSS compilado en `css/styles.css`.
- Carpeta `distri/` con la versión de producción.

Nota: `node-sass` se usa porque aparece en las instrucciones de la actividad; es una herramienta antigua.
