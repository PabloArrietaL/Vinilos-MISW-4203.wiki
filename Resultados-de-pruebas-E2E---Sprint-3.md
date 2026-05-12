# Resultados de Pruebas E2E - Sprint 3
 
Este documento detalla los resultados de la ejecución de las pruebas de extremo a extremo (E2E) automatizadas, validando la integración entre la interfaz de usuario, los ViewModels y el consumo de datos para la nueva funcionalidad de Detalle de Álbum (HU002).
 
---
 
## 1. Resumen de Ejecución
 
Las pruebas se realizaron utilizando **Espresso** y **ActivityScenarioRule** para simular la interacción real del usuario con la aplicación.
 
* **Fecha de ejecución:** 12 de mayo de 2026
* **Dispositivo:** Medium Phone (API 36)
* **Duración total:** 1 min 40 s 435 ms
* **Estado Final:** ✅ **EXITOSO**

| Suite de Pruebas             | Casos Ejecutados | Éxito |
| :--------------------------- | :--------------: | :---: |
| `HomeFragmentTest`           |        1         | 100%  |
| `AlbumsCatalogueFragmentTest`|        2         | 100%  |
| `AlbumDetailFragmentTest`    |        5         | 100%  |
| `ArtistsListFragmentTest`    |        2         | 100%  |
| `ArtistDetailFragmentTest`   |        3         | 100%  |
| **Total**                    |      **13**      | **100%** |
 
---
 
## 2. Detalle de Pruebas Automatizadas
 
### 2.1 AlbumDetailFragmentTest
 
Valida el flujo de navegación hacia el detalle de un álbum y la correcta visualización de todos sus campos de información.
 
* **Test:** `shouldNavigateFromAlbumsCatalogueToAlbumDetail`
  * **Acción:** Clic en el primer ítem de la grilla del catálogo de álbumes.
  * **Validación:** El sistema navega a la pantalla de detalle y el contenedor `scrollContent` es visible.
  * **Resultado:** ✅ PASSED
* **Test:** `albumDetailShouldDisplayNameAndPerformers`
  * **Acción:** Carga de la vista de detalle del primer álbum.
  * **Validación:** Verificación de que `tvName` y `tvPerformers` son visibles con contenido.
  * **Resultado:** ✅ PASSED
* **Test:** `albumDetailShouldDisplayMetadata`
  * **Acción:** Carga de la vista de detalle del primer álbum.
  * **Validación:** Comprobación de que los campos `tvReleaseDate`, `tvGenre` y `tvRecordLabel` son visibles.
  * **Resultado:** ✅ PASSED
* **Test:** `albumDetailShouldDisplayDescription`
  * **Acción:** Carga de la vista de detalle del primer álbum.
  * **Validación:** Verificación de que `tvDescription` es visible con contenido.
  * **Resultado:** ✅ PASSED
* **Test:** `albumDetailShouldDisplayTracksList`
  * **Acción:** Carga de la vista de detalle del primer álbum.
  * **Validación:** Verificación de que el `RecyclerView` de tracks (`rvTracks`) es visible.
  * **Resultado:** ✅ PASSED
### 2.2 Pruebas de Regresión
 
Se ejecutaron con éxito todas las suites de sprints anteriores para confirmar que la implementación del detalle de álbum no introdujo errores en funcionalidades previas.
 
#### HomeFragmentTest
 
* **Test:** `homeShouldRenderAllElementsWhenOpened`
  * **Acción:** Apertura de la aplicación.
  * **Validación:** Verificación de que el título, subtítulo y las cards de navegación son visibles en Home.
  * **Resultado:** ✅ PASSED
#### AlbumsCatalogueFragmentTest
 
* **Test:** `shouldNavigateFromHomeToAlbumsCatalogue`
  * **Acción:** Clic en la card "Albums Catalogue" desde Home.
  * **Validación:** El sistema navega al catálogo y muestra el título "Albums" con el `RecyclerView` visible.
  * **Resultado:** ✅ PASSED
* **Test:** `catalogueShouldDisplayAlbumsWhenLoaded`
  * **Acción:** Carga del catálogo de álbumes y espera de respuesta de red.
  * **Validación:** Verificación de que el `RecyclerView` contiene al menos un álbum.
  * **Resultado:** ✅ PASSED
#### ArtistsListFragmentTest
 
* **Test:** `shouldNavigateFromHomeToArtistsList`
  * **Acción:** Clic en la card "Artists List" desde Home.
  * **Validación:** El sistema navega al listado de artistas y muestra el título "Artists".
  * **Resultado:** ✅ PASSED
* **Test:** `artistsListShouldDisplayArtistsWhenLoaded`
  * **Acción:** Carga del listado de artistas y espera de respuesta de red.
  * **Validación:** Verificación de que el `RecyclerView` contiene al menos un artista.
  * **Resultado:** ✅ PASSED
#### ArtistDetailFragmentTest
 
* **Test:** `shouldNavigateFromArtistsListToArtistDetail`
  * **Acción:** Clic en el primer ítem del listado de artistas.
  * **Validación:** Transición exitosa a la vista de detalle del artista seleccionado.
  * **Resultado:** ✅ PASSED
* **Test:** `artistDetailShouldDisplayNameAndDescription`
  * **Acción:** Carga de la vista de detalle de un artista.
  * **Validación:** Comprobación de que `tvName` y `tvDescription` son visibles con contenido.
  * **Resultado:** ✅ PASSED
* **Test:** `artistDetailShouldDisplayAlbumsList`
  * **Acción:** Carga de la vista de detalle de un artista.
  * **Validación:** Verificación de que la sección `tvAlbums` es visible con datos.
  * **Resultado:** ✅ PASSED
---
 
## 3. Evidencias de Ejecución
 
A continuación se referencia el reporte de Android Studio que confirma la correcta ejecución de los 13 métodos de prueba (5 nuevos de detalle de álbum + 8 de regresión):
 
<p align="center"> 
<img width="1337" height="568" alt="Captura de pantalla 2026-05-12 a la(s) 8 12 31 a m" src="https://github.com/user-attachments/assets/e95e1463-593b-407a-b019-dcc489b7e995" />
</p>

---
 
## 4. Notas Técnicas de Implementación
 
* **Pruebas de Regresión:** Se ejecutaron con éxito las pruebas de los Sprints 1 y 2 (`HomeFragmentTest`, `AlbumsCatalogueFragmentTest`, `ArtistsListFragmentTest` y `ArtistDetailFragmentTest`) para asegurar que la implementación del detalle de álbum no introdujo regresiones en flujos previos.
* **Patrón de navegación:** Los tests del `AlbumDetailFragmentTest` siguen el mismo patrón de dos pasos que `ArtistDetailFragmentTest`: primero cargan el listado padre (`rvAlbums`) con `waitForRecyclerViewItems`, luego navegan al detalle con `RecyclerViewActions.actionOnItemAtPosition`.
* **Optimización de esperas:** Se reutilizó la `ViewAction` personalizada `waitForRecyclerViewItems` para manejar la latencia de red al cargar el catálogo de álbumes antes de navegar al detalle.
* **Entorno:** Se confirmó la estabilidad de las pruebas contra el contenedor de Docker de BackVynils durante toda la suite de 13 tests en el emulador Medium Phone API 36.
 