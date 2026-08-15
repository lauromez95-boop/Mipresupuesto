MI PRESUPUESTO v9 - REPARACIÓN DEFINITIVA DEL ERROR INTERNO

Correcciones:
- El Panel de control ya no llama a color() ni tone() para su indicador de ahorro.
- Cada bloque del panel se renderiza de forma independiente: un fallo secundario no bloquea toda la app.
- Se desactiva y limpia la caché antigua de la PWA para evitar que iPhone siga ejecutando versiones previas.
- El encabezado muestra v9 para comprobar que se ha cargado la versión correcta.

MUY IMPORTANTE:
- NO se borra localStorage.
- NO cambia la clave `mi_presupuesto_data`.
- NO se borran gastos, sueldo, gastos fijos ni histórico.
- Solo se elimina la caché de archivos de la app, no tus datos.

ACTUALIZAR GITHUB:
1. Sustituye index.html y sw.js.
2. Haz Commit changes.
3. Espera 1-2 minutos.
4. Abre en Safari:
   https://lauromez95-boop.github.io/Mipresupuesto/?v=9
5. Comprueba que arriba aparece “v9”.
6. Cierra la app de la pantalla de inicio y vuelve a abrirla.
