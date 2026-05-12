# Informe de Accesibilidad · Vinilos App
 
> Sprint 3 · v3.0.0 · Verificación de accesibilidad con Espresso AccessibilityChecks
 
---
 
## Tabla de contenido
 
1. [Implementación de las pruebas de accesibilidad](#1-implementación-de-las-pruebas-de-accesibilidad)
2. [Primera ejecución — Resultados con fallos](#2-primera-ejecución--resultados-con-fallos)
3. [Análisis de fallos y correcciones aplicadas](#3-análisis-de-fallos-y-correcciones-aplicadas)
4. [Segunda ejecución — Todos los tests pasan](#4-segunda-ejecución--todos-los-tests-pasan)
---
 
## 1. Implementación de las pruebas de accesibilidad
 
### 1.1 Enfoque utilizado
 
Se implementó **Espresso AccessibilityChecks**, que integra verificaciones de accesibilidad automáticas dentro de la suite de tests E2E existente. Este enfoque tiene las siguientes ventajas frente a herramientas manuales:
 
- No requiere ningún test adicional: las verificaciones se ejecutan automáticamente en cada interacción de Espresso.
- Se ejecuta en el mismo ciclo de CI que los tests funcionales.
- Reporta errores con nombre exacto de la vista, check fallido y coordenadas, facilitando la corrección.
### 1.2 Dependencia agregada
 
En `libs.versions.toml`:
 
```toml
androidx-espresso-accessibility = { group = "androidx.test.espresso", name = "espresso-accessibility", version.ref = "espressoContrib" }
```
 
En `app/build.gradle.kts`:
 
```kotlin
androidTestImplementation(libs.androidx.espresso.accessibility)
```
 
### 1.3 Clase base `AccessibilityTestBase`
 
Se creó la clase `AccessibilityTestBase.kt` en `src/androidTest/java/com/app/vinilos/ui/`:
 
```kotlin
package com.app.vinilos.ui
 
import androidx.test.espresso.accessibility.AccessibilityChecks
import org.junit.BeforeClass
 
abstract class AccessibilityTestBase {
 
    companion object {
        @BeforeClass
        @JvmStatic
        fun enableAccessibilityChecks() {
            AccessibilityChecks.enable()
                .setRunChecksFromRootView(true)
        }
    }
}
```
 
El método `setRunChecksFromRootView(true)` asegura que los checks se aplican sobre toda la jerarquía de vistas desde la raíz, no solo sobre la vista inmediatamente interactuada. Esto garantiza una cobertura completa pero también implica que cualquier vista en pantalla —incluyendo toolbars con botones de navegación— es evaluada en cada interacción.
 
### 1.4 Integración en cada clase de test
 
Cada clase de test fue modificada para extender `AccessibilityTestBase`:
 
```kotlin
class HomeFragmentTest : AccessibilityTestBase() { ... }
class AlbumsCatalogueFragmentTest : AccessibilityTestBase() { ... }
class AlbumDetailFragmentTest : AccessibilityTestBase() { ... }
class ArtistsListFragmentTest : AccessibilityTestBase() { ... }
class ArtistDetailFragmentTest : AccessibilityTestBase() { ... }
```
 
No se requirió ningún cambio en los métodos de test — la herencia activa los checks automáticamente antes de que cualquier test de la clase se ejecute (`@BeforeClass`).
 
### 1.5 Checks ejecutados automáticamente
 
| Check | Qué detecta |
| ----- | ----------- |
| `SpeakableTextPresentCheck` | Elementos interactivos sin etiqueta legible por lectores de pantalla |
| `TouchTargetSizeCheck` | Áreas táctiles menores a 48×48dp |
| `TextContrastCheck` | Texto con relación de contraste insuficiente (WCAG AA) |
| `DuplicateSpeakableTextCheck` | Elementos con el mismo texto de accesibilidad en pantalla |
 
---
 
## 2. Primera ejecución — Resultados con fallos
 
### 2.1 Resumen
 
- **Fecha de ejecución:** 12 de mayo de 2026
- **Dispositivo:** Medium Phone (API 36)
- **Duración total:** 36.072s
- **Estado:** ❌ **FALLIDO**

| Suite de Pruebas              | Tests | Fallos | Éxito |
| :---------------------------- | :---: | :----: | :---: |
| `HomeFragmentTest`            |   1   |   0    | 100%  |
| `AlbumsCatalogueFragmentTest` |   2   |   0    | 100%  |
| `AlbumDetailFragmentTest`     |   5   |   5    |   0%  |
| `ArtistsListFragmentTest`     |   2   |   0    | 100%  |
| `ArtistDetailFragmentTest`    |   3   |   3    |   0%  |
| **Total**                     | **13**| **8**  | **38%** |
 
### 2.2 Evidencia
 
<p align="center">
<img width="1327" height="700" alt="image" src="https://github.com/user-attachments/assets/e11c6395-f4bd-4acd-bbf8-082bcef8322b" />
</p>

### 2.3 Detalle del error
 
Todos los 8 tests fallidos reportaron **exactamente el mismo error**:
 
```
AccessibilityViewCheckException: There was 1 accessibility result:
 
AppCompatImageButton{id=-1, visibility=VISIBLE, width=147, height=147,
is-clickable=true, is-enabled=true}:
 
This item may not have a label readable by screen readers.
Reported by: SpeakableTextPresentCheck
```
 
---
 
## 3. Análisis de fallos y correcciones aplicadas
 
### 3.1 Causa raíz
 
`MaterialToolbar` con `app:navigationIcon` genera internamente un `AppCompatImageButton` (el botón `←`) cuyo `contentDescription` es **nulo por defecto**. Con `setRunChecksFromRootView(true)`, Espresso evalúa la jerarquía completa desde el `DecorView` en cada interacción, detectando este botón en cualquier pantalla que tenga toolbar con botón de regreso — incluidas las pantallas de listado (Albums Catalogue, Artists List) cuando se hace click en un ítem para navegar al detalle.
 
### 3.2 Pantallas afectadas
 
| Fragmento | Archivo XML | Estado inicial |
| --------- | ----------- | :------------: |
| Albums Catalogue | `fragment_albums_catalogue.xml` | ❌ Sin `navigationContentDescription` |
| Album Detail | `fragment_album_detail.xml` | ❌ Sin `navigationContentDescription` |
| Artists List | `fragment_artists_list.xml` | ❌ Sin `navigationContentDescription` |
| Artist Detail | `fragment_artist_detail.xml` | ❌ Sin `navigationContentDescription` |
 
### 3.3 Corrección aplicada
 
**Paso 1:** Agregar el string de accesibilidad en `res/values/strings.xml`:
 
```xml
<string name="cd_nav_back">Navegar atrás</string>
```
 
**Paso 2:** Agregar `app:navigationContentDescription` al `MaterialToolbar` en los 4 layouts afectados:
 
```xml
<com.google.android.material.appbar.MaterialToolbar
    android:id="@+id/toolbar"
    android:layout_width="match_parent"
    android:layout_height="?attr/actionBarSize"
    app:navigationIcon="@drawable/ic_arrow_back"
    app:navigationContentDescription="@string/cd_nav_back"
    ...
    style="@style/Widget.Material3.Toolbar.Surface" />
```
 
Al definir `app:navigationContentDescription`, el `AppCompatImageButton` recibe el valor `"Navegar atrás"` desde el momento de la inflación del layout, cumpliendo el criterio de éxito WCAG 2.1 — 4.1.2 (Nombre, Función, Valor).
 
---
 
## 4. Segunda ejecución — Todos los tests pasan
 
### 4.1 Resumen
 
- **Fecha de ejecución:** 12 de mayo de 2026
- **Dispositivo:** Medium Phone (API 36)
- **Duración total:** 1m 2s 276ms
- **Estado:** ✅ **EXITOSO**

| Suite de Pruebas              | Tests | Fallos | Éxito  |
| :---------------------------- | :---: | :----: | :----: |
| `HomeFragmentTest`            |   1   |   0    |  100%  |
| `AlbumsCatalogueFragmentTest` |   2   |   0    |  100%  |
| `AlbumDetailFragmentTest`     |   5   |   0    |  100%  |
| `ArtistsListFragmentTest`     |   2   |   0    |  100%  |
| `ArtistDetailFragmentTest`    |   3   |   0    |  100%  |
| **Total**                     | **13**| **0**  | **100%** |
 
### 4.2 Evidencia
 
<p align="center">
  <img width="1197" height="750" alt="image" src="https://github.com/user-attachments/assets/e797dc09-5c34-4fcb-b5cf-6d3eba0a0f5b" />
</p>

### 4.3 Tests aprobados
 
#### AlbumDetailFragmentTest — 5/5 (100%)
 
| Test | Duración | Resultado |
| ---- | :------: | :-------: |
| `shouldNavigateFromAlbumsCatalogueToAlbumDetail` | 2s | ✅ PASSED |
| `albumDetailShouldDisplayNameAndPerformers` | 2s | ✅ PASSED |
| `albumDetailShouldDisplayMetadata` | 3s | ✅ PASSED |
| `albumDetailShouldDisplayDescription` | 3s | ✅ PASSED |
| `albumDetailShouldDisplayTracksList` | 2s | ✅ PASSED |
 
#### ArtistDetailFragmentTest — 3/3 (100%)
 
| Test | Duración | Resultado |
| ---- | :------: | :-------: |
| `shouldNavigateFromArtistsListToArtistDetail` | 5s | ✅ PASSED |
| `artistDetailShouldDisplayNameAndDescription` | 2s | ✅ PASSED |
| `artistDetailShouldDisplayAlbumsList` | 4s | ✅ PASSED |
 
#### Regresión — 5/5 (100%)
 
| Suite | Test | Resultado |
| ----- | ---- | :-------: |
| `HomeFragmentTest` | `homeShouldRenderAllElementsWhenOpened` | ✅ PASSED |
| `AlbumsCatalogueFragmentTest` | `shouldNavigateFromHomeToAlbumsCatalogue` | ✅ PASSED |
| `AlbumsCatalogueFragmentTest` | `catalogueShouldDisplayAlbumsWhenLoaded` | ✅ PASSED |
| `ArtistsListFragmentTest` | `shouldNavigateFromHomeToArtistsList` | ✅ PASSED |
| `ArtistsListFragmentTest` | `artistsListShouldDisplayArtistsWhenLoaded` | ✅ PASSED |
 
### 4.4 Conclusión
 
La incorporación de `AccessibilityChecks` en la suite E2E permitió detectar y corregir defectos de accesibilidad presentes en los toolbars de 4 fragmentos de la aplicación. La propiedad `app:navigationContentDescription="@string/cd_nav_back"` fue agregada en `fragment_albums_catalogue.xml`, `fragment_album_detail.xml`, `fragment_artists_list.xml` y `fragment_artist_detail.xml`, asegurando que el botón de navegación atrás cuente con una etiqueta legible por lectores de pantalla en todas las pantallas de la app.
 
Todos los 13 tests de la suite pasan con las verificaciones de accesibilidad activas, garantizando que la aplicación es funcional y accesible simultáneamente.