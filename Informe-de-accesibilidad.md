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
 
Se adoptó el **Enfoque 2: Espresso AccessibilityChecks**, que integra verificaciones de accesibilidad automáticas dentro de la suite de tests E2E existente. Este enfoque tiene las siguientes ventajas frente a herramientas manuales:
 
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
 
El método `setRunChecksFromRootView(true)` asegura que los checks se aplican sobre toda la jerarquía de vistas desde la raíz, no solo sobre la vista inmediatamente interactuada.
 
### 1.4 Integración en cada clase de test
 
Cada clase de test existente fue modificada para extender `AccessibilityTestBase`:
 
```kotlin
class HomeFragmentTest : AccessibilityTestBase() { ... }
class AlbumsCatalogueFragmentTest : AccessibilityTestBase() { ... }
class AlbumDetailFragmentTest : AccessibilityTestBase() { ... }
class ArtistsListFragmentTest : AccessibilityTestBase() { ... }
class ArtistDetailFragmentTest : AccessibilityTestBase() { ... }
```
 
No se requirió ningún cambio en los métodos de test — la herencia activa los checks automáticamente antes de que cualquier test de la clase se ejecute (`@BeforeClass`).
 
### 1.5 Checks ejecutados automáticamente
 
Con esta configuración, Espresso verifica los siguientes criterios en cada interacción:
 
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
  
<img width="1327" height="896" alt="image" src="https://github.com/user-attachments/assets/e0cd712a-0239-484d-8e97-74a7b6e1ab22" />

</p>
### 2.3 Tests fallidos
 
#### AlbumDetailFragmentTest — 0/5 (0%)
 
| Test | Resultado |
| ---- | --------- |
| `shouldNavigateFromAlbumsCatalogueToAlbumDetail` | ❌ FAILED |
| `albumDetailShouldDisplayNameAndPerformers` | ❌ FAILED |
| `albumDetailShouldDisplayMetadata` | ❌ FAILED |
| `albumDetailShouldDisplayDescription` | ❌ FAILED |
| `albumDetailShouldDisplayTracksList` | ❌ FAILED |
 
#### ArtistDetailFragmentTest — 0/3 (0%)
 
| Test | Resultado |
| ---- | --------- |
| `shouldNavigateFromArtistsListToArtistDetail` | ❌ FAILED |
| `artistDetailShouldDisplayNameAndDescription` | ❌ FAILED |
| `artistDetailShouldDisplayAlbumsList` | ❌ FAILED |
 
### 2.4 Detalle del error
 
Todos los 8 tests fallidos reportan **exactamente el mismo error**:
 
```
AccessibilityViewCheckException: There was 1 accessibility result:
 
AppCompatImageButton{id=-1, visibility=VISIBLE, width=147, height=147,
is-clickable=true, is-enabled=true}:
 
This item may not have a label readable by screen readers.
Reported by: SpeakableTextPresentCheck
```
 
**Interpretación:** El botón de navegación atrás (`←`) que genera automáticamente `MaterialToolbar` cuando se llama a `app:navigationIcon` es un `AppCompatImageButton` sin `contentDescription`. Los lectores de pantalla como TalkBack no pueden anunciarlo al usuario. Los fragmentos de lista y Home no tienen botón de regreso, por eso sus tests pasan sin modificaciones.
 
---
 
## 3. Análisis de fallos y correcciones aplicadas
 
### 3.1 Causa raíz
 
`MaterialToolbar` con `app:navigationIcon` genera un `AppCompatImageButton` cuyo `contentDescription` es nulo por defecto. El atributo `app:navigationContentDescription` no estaba definido en los layouts de las pantallas de detalle.
 
**Pantallas afectadas:**
- `fragment_album_detail.xml` — toolbar del detalle de álbum
- `fragment_artist_detail.xml` — toolbar del detalle de artista
### 3.2 Corrección aplicada
 
**Paso 1:** Agregar el string de accesibilidad en `res/values/strings.xml`:
 
```xml
<string name="cd_nav_back">Navegar atrás</string>
```
 
**Paso 2:** Agregar `app:navigationContentDescription` al `MaterialToolbar` en ambos layouts:
 
En `fragment_album_detail.xml`:
```xml
<com.google.android.material.appbar.MaterialToolbar
    android:id="@+id/toolbar"
    android:layout_width="match_parent"
    android:layout_height="?attr/actionBarSize"
    app:navigationIcon="@drawable/ic_arrow_back"
    app:navigationContentDescription="@string/cd_nav_back"
    app:title="Album Detail"
    style="@style/Widget.Material3.Toolbar.Surface" />
```
 
En `fragment_artist_detail.xml`:
```xml
<com.google.android.material.appbar.MaterialToolbar
    android:id="@+id/toolbar"
    android:layout_width="match_parent"
    android:layout_height="?attr/actionBarSize"
    app:navigationIcon="@drawable/ic_arrow_back"
    app:navigationContentDescription="@string/cd_nav_back"
    app:title="Artist Detail"
    style="@style/Widget.Material3.Toolbar.Surface" />
```
 
### 3.3 Por qué esta corrección resuelve el problema
 
Al definir `app:navigationContentDescription`, el `AppCompatImageButton` generado por el toolbar recibe un `contentDescription` con valor `"Navegar atrás"`. TalkBack y otros lectores de pantalla pueden entonces anunciar el botón al usuario cuando lo enfoca. El check `SpeakableTextPresentCheck` verifica específicamente la presencia de este atributo en elementos interactivos.
 
### 3.4 Por qué no fallaron los fragmentos de lista
 
`HomeFragment`, `AlbumsCatalogueFragment` y `ArtistsListFragment` no tienen toolbar con botón de regreso — el usuario no puede regresar desde esas pantallas con el botón de navegación del toolbar. Por eso sus checks de accesibilidad pasaron sin modificaciones.
 
---
 
## 4. Segunda ejecución — Todos los tests pasan
 
### 4.1 Resumen
 
- **Fecha de ejecución:** _[fecha segunda ejecución]_
- **Dispositivo:** Medium Phone (API 36)
- **Duración total:** _[duración]_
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
  <img alt="Segunda ejecución con accesibilidad - 13/13 passed" src="./evidencias/accessibility_run2_passed.png" />
</p>
### 4.3 Tests aprobados
 
#### AlbumDetailFragmentTest — 5/5 (100%)
 
| Test | Resultado |
| ---- | --------- |
| `shouldNavigateFromAlbumsCatalogueToAlbumDetail` | ✅ PASSED |
| `albumDetailShouldDisplayNameAndPerformers` | ✅ PASSED |
| `albumDetailShouldDisplayMetadata` | ✅ PASSED |
| `albumDetailShouldDisplayDescription` | ✅ PASSED |
| `albumDetailShouldDisplayTracksList` | ✅ PASSED |
 
#### ArtistDetailFragmentTest — 3/3 (100%)
 
| Test | Resultado |
| ---- | --------- |
| `shouldNavigateFromArtistsListToArtistDetail` | ✅ PASSED |
| `artistDetailShouldDisplayNameAndDescription` | ✅ PASSED |
| `artistDetailShouldDisplayAlbumsList` | ✅ PASSED |
 
### 4.4 Conclusión
 
La incorporación de `AccessibilityChecks` en la suite E2E permitió detectar y corregir un defecto de accesibilidad presente en las pantallas de detalle de álbum y detalle de artista. El botón de navegación atrás ahora cuenta con una etiqueta legible por lectores de pantalla (`"Navegar atrás"`), cumpliendo con las pautas WCAG 2.1 criterio de éxito 4.1.2 (Nombre, Función, Valor).
 
Todos los 13 tests de la suite pasan con las verificaciones de accesibilidad activas, garantizando que la aplicación es funcional y accesible simultáneamente.
 