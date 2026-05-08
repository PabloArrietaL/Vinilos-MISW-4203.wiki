# Resultados de Pruebas E2E - Sprint 2

Este documento detalla los resultados de la ejecución de las pruebas de extremo a extremo (E2E) automatizadas, validando la integración entre la interfaz de usuario, los ViewModels y el consumo de datos para las nuevas funcionalidades de Artistas.

---

## 1. Resumen de Ejecución
Las pruebas se realizaron utilizando **Espresso** y **ActivityScenarioRule** para simular la interacción real del usuario con la aplicación.

* **Fecha de ejecución:** 8 de mayo de 2026
* **Dispositivo:** Medium Phone (API 36)
* **Estado Final:** ✅ **EXITOSO**

| Suite de Pruebas | Casos Ejecutados | Éxito |
| :--- | :---: | :---: |
| `HomeFragmentTest` | 1 | 100% |
| `AlbumsCatalogueFragmentTest` | 2 | 100% |
| `ArtistsListFragmentTest` | 2 | 100% |
| `ArtistDetailFragmentTest` | 3 | 100% |

---

## 2. Detalle de Pruebas Automatizadas

### 2.1 ArtistsListFragmentTest
Valida el flujo de navegación hacia la lista de artistas y la carga correcta desde el servicio.
* **Test:** `shouldNavigateFromHomeToArtistsList`
  * **Acción:** Clic en la tarjeta de navegación de Artistas en el Home.
  * **Validación:** El sistema cambia a la vista de lista de artistas y muestra el título "Artists".
  * **Resultado:** ✅ PASSED

* **Test:** `artistsListShouldDisplayArtistsWhenLoaded`
  * **Acción:** Carga de la lista y espera de respuesta de red.
  * **Validación:** Verificación de que el `RecyclerView` contenga al menos un elemento de artista.
  * **Resultado:** ✅ PASSED

### 2.2 ArtistDetailFragmentTest
Valida la profundidad del detalle de un artista seleccionado y la consistencia de sus datos.
* **Test:** `shouldNavigateFromArtistsListToArtistDetail`
  * **Acción:** Clic en un ítem de la lista de artistas.
  * **Validación:** Transición exitosa a la vista de detalle del artista seleccionado.
  * **Resultado:** ✅ PASSED

* **Test:** `artistDetailShouldDisplayNameAndDescription`
  * **Acción:** Carga de la vista de detalle.
  * **Validación:** Comprobación de que el nombre y la biografía coincidan con el registro del backend.
  * **Resultado:** ✅ PASSED

* **Test:** `artistDetailShouldDisplayAlbumsList`
  * **Acción:** Desplazamiento en la vista de detalle.
  * **Validación:** Verificación de que la lista de álbumes asociados al artista sea visible y contenga datos.
  * **Resultado:** ✅ PASSED

---

## 3. Evidencias de Ejecución

A continuación se referencia el reporte de Android Studio que confirma la correcta ejecución de los 8 métodos de prueba mencionados (incluyendo regresión):

<p align="center">
<img width="1340" height="511" alt="Captura de pantalla 2026-05-08 a la(s) 12 29 36 p m" src="https://github.com/user-attachments/assets/8cbab251-577c-4b29-8da9-2c36eb5bccff" />
</p>

---

## 4. Notas Técnicas de Implementación
* **Pruebas de Regresión:** Se ejecutaron con éxito las pruebas del Sprint 1 (`Home` y `AlbumsCatalogue`) para asegurar que el nuevo flujo de navegación no introdujo errores en funcionalidades previas.
* **Optimización de Esperas:** Se reutilizó la `ViewAction` personalizada `waitForRecyclerViewItems` para manejar la latencia en el listado de artistas y sus álbumes asociados.
* **Entorno:** Se confirmó la estabilidad de las pruebas contra el contenedor de Docker de BackVynils durante toda la suite.