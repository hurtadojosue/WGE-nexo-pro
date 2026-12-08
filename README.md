# NEXO PRO — WAKANDA GLOBAL EMPIRE

Aplicación web progresiva inicial en español, diseñada para móvil Android.

## Archivos
- `index.html`: aplicación y módulos funcionales.
- `manifest.json`: configuración instalable PWA.
- `sw.js`: caché básica para funcionamiento offline.

## Cómo publicar en GitHub
1. Descomprime este ZIP.
2. En el repositorio `WGE-nexo-pro`, entra en **Agregar archivo → Cargar archivos**.
3. Sube `index.html`, `manifest.json` y `sw.js` a la raíz del repositorio.
4. Confirma los cambios.
5. En GitHub abre **Configuración → Pages** y configura publicar desde la rama principal (`main`) y carpeta raíz (`/root`).
6. Abre la URL de GitHub Pages en Chrome Android y usa **Instalar aplicación** o **Añadir a pantalla de inicio**.

## Funciones incluidas
- Módulos independientes de negocio y creación de nuevas categorías.
- Catálogos con imagen, descripción, precio, costo y existencias.
- Directorio de clientes.
- Pedidos/ventas con estados y abonos.
- Préstamos con capital, interés, total, abonos, saldo y vencimiento.
- Comprobantes imprimibles.
- Registro de gastos e informes.
- Catálogo general y compartir texto por el menú de compartir del teléfono.
- Exportación y restauración de respaldo JSON.

## Importante: almacenamiento y sincronización
Esta versión guarda los datos localmente en el navegador de este dispositivo. **Todavía no sincroniza con Supabase ni con otros dispositivos.** Antes de usarla con información real, descarga respaldos periódicos. La conexión Supabase requiere crear y probar el esquema SQL, configurar autenticación y credenciales públicas del proyecto; nunca se debe poner una clave `service_role` en el navegador.

## Limitaciones de esta versión
- El logotipo geométrico es provisional; falta integrar el emblema gráfico final de pantera negra aprobado.
- Los comprobantes se imprimen mediante el navegador.
- La generación de PDF usa la opción de imprimir/guardar como PDF del navegador.
- No incluye todavía sincronización multiusuario ni copias automáticas en la nube.
