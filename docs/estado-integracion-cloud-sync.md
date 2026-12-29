# Super Liga Pro — integración de sincronización central

## Estado al 29 de diciembre de 2026

- Rama de trabajo: `app-sync-integration-v1`
- Rama base: `integracion-licencias-pro`
- Archivo de aplicación base: `Torneos_Pro_V110.html`
- Backend: proyecto Supabase `qjyczsqnyjesytqhhhwv`
- Edge Function `app-sync`: ACTIVE, versión 9.
- El código fuente de `supabase/functions/app-sync/index.ts` en la rama `central-sync-reliability-v1` coincide exactamente con el código desplegado de la versión 9.

## Componentes existentes que se conservan

- Estado deportivo separado por predio en `localStorage`, con `VENUES_META_KEY` y `storageKey` por predio.
- Multimedia separada del estado JSON en IndexedDB `torneos_pro_media_v49`, object store `media`.
- Claves multimedia existentes: `venue_media_<id>` y `app_branding`.
- Backend `app-sync`: carga y guardado por licencia, versionado optimista `expected_version`, paquete multimedia privado y respuesta HTTP 409 ante conflicto.
- Bucket privado `app-media-private`.

## Trabajo añadido en esta rama

- `sdk/super-liga-pro-cloud-sync.js`: adaptador específico que reutiliza el IndexedDB existente y envía/recibe el paquete multimedia junto con el payload de la aplicación.
- El adaptador no incluye claves secretas, no borra medios locales, no fuerza restauraciones y no sobrescribe conflictos.
- La función `save` requiere una carga previa (`load`) para obtener la versión remota; evita inicializar o sobrescribir datos sin resolver antes el estado remoto.

## Pendiente antes de integrar en la aplicación

1. Conectar el adaptador a `Torneos_Pro_V110.html` en esta rama, sin tocar `main` ni la rama estable.
2. Construir un snapshot que incluya el registro de predios y el estado de cada predio, no solo el predio activo.
3. Implementar una decisión explícita en el primer inicio: restaurar remoto o conservar/subir local. No descartar datos locales automáticamente.
4. Programar guardado remoto después del guardado local, con debounce y reintento al recuperar conexión.
5. Mostrar estado de sincronización y detenerse ante HTTP 409; nunca resolver conflictos sobrescribiendo automáticamente.
6. Probar con una licencia de prueba en dos dispositivos, incluyendo imágenes y logos, antes de cualquier publicación.
7. Diseñar limpieza de objetos multimedia antiguos con período de gracia y verificación de referencias. No ejecutar borrados durante las pruebas.

## Restricciones

- No modificar `main`.
- No modificar ni publicar la versión estable V107.
- No desplegar cambios en Supabase producción sin pruebas y aprobación explícita.
- No poner `service_role` ni secretos en código cliente.
- Ante errores de red o conflictos, conservar intactos los datos locales.
