# Super Liga Pro

Aplicación PWA de gestión de torneos.

## Publicación
- La página publicada es `index.html`.
- `index.html` carga la versión estable `Torneos_Pro_V107.html` y aplica el módulo de conexión central de Licencias Pro.
- Se conserva `Torneos_Pro_V107.html` como archivo base sin modificar para poder volver atrás.

## Licencias y sincronización
- La activación se valida en Supabase mediante la Edge Function `license-validate`, usando la clave pública del proyecto.
- La información de cada organizador se sincroniza mediante `app-sync`, separada por licencia.
- El SDK reutilizable está documentado en el repositorio `Licencias-pro` dentro de `sdk/licencias-pro-sync.js`.
- La app mantiene guardado local para trabajar con rapidez y conserva los archivos multimedia en IndexedDB; la sincronización incluye el almacenamiento local de la app y los medios guardados en IndexedDB.
- La sincronización rechaza copias superiores a 3,5 MB antes de enviarlas (el servidor admite hasta 4 MB), para evitar fallos por tamaño. En ese caso los datos siguen guardados localmente; hay que reducir imágenes/escudos o separar los archivos multimedia en almacenamiento remoto antes de habilitar copias mayores.
- Los guardados se versionan para detectar ediciones simultáneas. Si hay conflicto, los cambios locales permanecen en el dispositivo y se conserva una copia local de recuperación. Si un dispositivo no tiene metadatos de sincronización pero sí datos reales, no se restaura la nube automáticamente: se muestra el conflicto para evitar pérdida silenciosa.

## Recuperación
- El Panel Maestro ofrece descarga de copias JSON y restauración protegida.
- La app crea una copia local de recuperación antes de reemplazar datos por una versión más nueva de la nube.
- No borrar los datos del navegador ni desinstalar la PWA antes de verificar que la primera sincronización haya terminado.

## Seguridad
No incluir claves `service_role` ni claves secretas en el código cliente. Solo se utiliza la clave pública del proyecto; la validación y el acceso a datos privados se realizan en las Edge Functions.
