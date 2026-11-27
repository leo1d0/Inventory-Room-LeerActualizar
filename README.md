# Inventory – Lee y actualiza datos con Room

**ULEAM · Aplicaciones Móviles Nativas (Paralelo A)**
**Estudiante:** Leonardo David Ortiz Satizabal · **Fecha:** 27/11/2026

App Inventory (Kotlin + Jetpack Compose + Room) del codelab
[Lee y actualiza datos con Room](https://developer.android.com/codelabs/basic-android-kotlin-compose-update-data-room).

## Funciones
- La lista de artículos se lee desde Room con `Flow` → `StateFlow` (HomeViewModel).
- Detalle de un artículo (`ItemDetailsViewModel.getItemStream`).
- **Sell**: `reduceQuantityByOne()` resta una unidad con `@Update`.
- **Edit**: `ItemEditViewModel.updateItem()` guarda los cambios.
- **Delete**: elimina con `@Delete`, previa confirmación.

## Contenido
- `Inventory_RoomLeerActualizar_codigo.zip`: proyecto completo de Android Studio (descomprimir y abrir la carpeta).
- `Resultado_RoomLeerActualizar_Leonardo_Ortiz.pdf`: informe.

## Verificación
`gradlew :app:assembleDebug :app:testDebugUnitTest` → **BUILD SUCCESSFUL** (pruebas unitarias aprobadas).
