# Super Liga Pro — integración de sincronización central

## Estado al 29 de diciembre de 2026

- Rama de trabajo: `app-sync-integration-v1`
- Rama base: `integracion-licencias-pro`
- Archivo de aplicación base: `Torneos_Pro_V110.html` (se conserva sin modificar).
- Punto de integración: `index.html`, que envuelve y prepara V110 antes de iniciarlo.
- Backend: proyecto Supabase `qjyczsqnyjesytqhhhwv`.
- Edge Function `app-sync`: ACTIVE, versión desplegada 9.
- `private.app_data` continúa sin registros de Super Liga Pro; no se ha hecho una prueba real de dos dispositivos.
- No se han desplegado cambios nuevos en Supabase ni publicado esta rama.

## Componentes existentes conservados

- Estado deportivo separado por predio en `localStorage`, con `VENUES_META_KEY` y `storageKey` por predio.
- Multimedia separada del estado JSON en IndexedDB `torneos_pro_media_v49`, object store `media`.
- Claves multimedia existentes: `venue_media_<id>` y `app_branding`.
- Adaptador existente `sdk/super-liga-pro-cloud-sync.js`: usa la función central `app-sync`, carga versión remota, envía payload y multimedia y expone restauración explícita.
- Corrección añadida el 29/12: la restauración multimedia ahora reemplaza el contenido completo de IndexedDB en una sola transacción (limpia claves antiguas y valida que solo entren `venue_media_<id>` y `app_branding`), evitando mezclar imágenes locales obsoletas con la copia remota.
- Backend `app-sync`: validación de licencia, versionado optimista `expected_version`, bucket privado `app-media-private` y respuesta HTTP 409 ante conflicto.

## Integración añadida en esta rama

- `index.html` importa el adaptador existente; no se creó un segundo motor de sincronización.
- Se construye un snapshot que incluye el registro de predios, el estado de cada predio, el predio activo, configuración de marca y el paquete IndexedDB.
- La detección de instalación con datos contempla también el registro de predios y la configuración de marca, aunque todavía no haya equipos o partidos; así no se omite la configuración inicial del organizador.
- El guardado remoto se programa después del guardado local, con debounce de 1,4 segundos.
- Al recuperar conexión se reintenta la inicialización o el guardado pendiente.
- Si existe copia remota y el dispositivo no tiene datos, se pide confirmación antes de restaurarla.
- Si existen datos locales y remotos sin una referencia de sincronización previa, el usuario elige entre restaurar la nube, conservar/subir este dispositivo o decidir más tarde.
- Si otro dispositivo guardó una versión más nueva mientras este dispositivo tiene cambios locales, se detiene ante el conflicto; no se sobrescribe automáticamente.
- Se actualizó la caché PWA e incluyó el adaptador para su disponibilidad sin conexión.
- Se realizaron comprobaciones estáticas de sintaxis sobre el cargador, el HTML transformado y el adaptador.

## Corrección preparada en Licencias Pro

En la rama `central-sync-reliability-v1` del repositorio Licencias Pro:
- El SDK central ahora devuelve y conserva el paquete multimedia al cargar/guardar.
- `app-sync` limpia el objeto multimedia anterior después de confirmar que la base de datos apunta al nuevo objeto.
- El servidor elimina el campo reservado `__media_object` del payload recibido del cliente.

Estos cambios están preparados en GitHub, pero **todavía no están desplegados** en la función de Supabase versión 9.
- Verificación adicional: el código recuperado directamente de Supabase versión 9 no coincide byte a byte con `supabase/functions/app-sync/index.ts` de GitHub. La diferencia incluye la limpieza del campo reservado `__media_object` y su uso en el payload. No desplegar hasta revisar y validar esta diferencia.

## Pendiente antes de publicar

1. Desplegar primero la corrección de `app-sync` en un entorno de prueba y verificar guardados con/sin imágenes.
2. Probar con una licencia de prueba en dos dispositivos: primer inicio, restauración, cambios sucesivos y conflicto HTTP 409.
3. Verificar sincronización de todos los predios, logos, escudos y multimedia.
4. Verificar reintentos sin conexión y que los datos locales permanezcan intactos.
5. Revisar la limpieza de objetos multimedia antiguos y sus respaldos.
6. Recién después aprobar publicación y despliegue.

## Restricciones

- No modificar `main`.
- No modificar ni publicar la versión estable V107.
- No desplegar cambios en Supabase producción sin pruebas y aprobación explícita.
- No incluir `service_role` ni secretos en código cliente.
- Ante errores de red o conflictos, conservar intactos los datos locales.


## Entorno de pruebas aislado creado el 29/12/2026

- Se creó y desplegó la Edge Function independiente `app-sync-staging`, versión 1, en el mismo proyecto Supabase.
- La función de staging valida licencias contra el registro central de Licencias Pro, pero **no escribe en la tabla de producción**: utiliza exclusivamente `private.app_data_staging`.
- El almacenamiento multimedia también está separado: bucket privado `app-media-staging`. La función staging no usa `app-media-private`.
- La tabla staging tiene una fila por licencia, con payload JSON, versión y fecha de actualización; su referencia a la licencia conserva la integridad referencial.
- Comprobación posterior al despliegue: función ACTIVE; tabla y bucket staging presentes; `private.app_data` = 0 filas y `private.app_data_staging` = 0 filas.
- Se verificó estáticamente que staging usa la tabla y bucket aislados, elimina el campo reservado `__media_object` recibido desde el cliente y mantiene control optimista de versión.
- La rama de la aplicación todavía apunta a `app-sync`; **no se cambió el endpoint de Super Liga Pro**. El entorno staging no recibe tráfico de la aplicación real.

### Próxima validación necesaria

1. Crear o identificar una licencia de prueba activa para Super Liga Pro (no usar la licencia de producción del organizador).
2. Configurar una copia de prueba de la app para apuntar a `/functions/v1/app-sync-staging`.
3. Probar carga inicial, guardado de estado, multimedia, restauración y conflicto entre dos dispositivos.
4. Confirmar que los registros solo aparecen en `private.app_data_staging` y que el bucket privado de staging contiene únicamente objetos de prueba.
5. No cambiar el endpoint de producción ni desplegar la corrección en `app-sync` hasta completar esas pruebas y recibir aprobación.


## Rama de prueba funcional aislada

- Rama creada: `app-sync-staging-test`, basada en `app-sync-integration-v1`.
- Esta rama cambia únicamente el endpoint de sincronización del adaptador a `app-sync-staging`; la rama de integración original conserva su endpoint de producción.
- El adaptador acepta explícitamente solo `app-sync` o `app-sync-staging` como nombre de función.
- Se creó una licencia temporal de prueba para SLP, asociada a un cliente interno de prueba, con vencimiento de 7 días. El código se entregó al usuario en esta conversación y no se guardó en GitHub.
- La licencia de prueba no corresponde a ningún organizador y no debe utilizarse para datos reales.
- El staging sigue vacío hasta que la copia de prueba se abra y se guarden datos.
- La prueba de extremo a extremo desde dos dispositivos sigue pendiente: no afirmar sincronización real hasta completar el recorrido en ambos.
