# Hipertrofia (app de entrenamiento)

App web instalable (PWA). Funciona sin conexión y guarda los datos solo en el teléfono.

## Publicarla en GitHub Pages (gratis, una sola vez)
1. Crea una cuenta en github.com si no tienes.
2. Crea un repositorio nuevo, por ejemplo `hipertrofia`. Puede ser público.
3. Sube todos los archivos de esta carpeta: "Add file" → "Upload files".
4. Ve a Settings → Pages. En "Branch" elige `main` y la carpeta `/ (root)`, y guarda.
5. En 1 o 2 minutos queda en `https://TU-USUARIO.github.io/hipertrofia/`.

## Instalarla en el celular
- Android (Chrome): abre la URL → menú ⋮ → "Instalar app" o "Agregar a pantalla principal".
- iPhone (Safari): abre la URL → Compartir → "Agregar a inicio".

## Uso semanal
1. **Hoy**: ves las sesiones que te quedan. Si te quedan menos días que sesiones, la app las combina priorizando los básicos. Ajusta los días con − / +.
2. En la sesión: si una máquina está ocupada, cambia el ejercicio en el selector. Marca cada serie con ✓ y parte el temporizador de descanso.
3. **Datos → Resumen semanal**: genera el JSON y súbelo a tu Proyecto de Claude (instrucciones en `INSTRUCCIONES_PROYECTO_CLAUDE.md`).
4. **Datos → Importar ajustes**: pega el JSON que te devuelva Claude, revisa cada cambio y aplica solo los que quieras. Lo que se salga de los límites se rechaza automáticamente.
5. **Plan → Versiones**: vuelve a una versión anterior si un ajuste no te gustó.

## Importante
- Los datos viven solo en ese navegador o teléfono. Haz un respaldo cada cierto tiempo en **Datos → Respaldo completo**.
- Si actualizas `index.html`, cambia `hipertrofia-v1` por `hipertrofia-v2` en `sw.js` para que el teléfono tome la versión nueva.
