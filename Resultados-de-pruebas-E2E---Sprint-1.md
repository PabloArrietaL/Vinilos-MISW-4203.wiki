# Resultados de Pruebas E2E - Sprint 1

Este documento detalla los resultados de la ejecución de las pruebas de extremo a extremo (E2E) automatizadas, validando la integración entre la interfaz de usuario, los ViewModels y el consumo de datos.

---

## 1. Resumen de Ejecución
Las pruebas se realizaron utilizando **Espresso** y **ActivityScenarioRule** para simular la interacción real del usuario con la aplicación.

* **Fecha de ejecución:** 24 de abril de 2026
* **Dispositivo:** Medium Phone (API 36)
* **Estado Final:** ✅ **EXITOSO**

| Suite de Pruebas | Casos Ejecutados | Éxito |
| :--- | :---: | :---: |
| `HomeFragmentTest` | 1 | 100% |
| `AlbumsCatalogueFragmentTest` | 2 | 100% |

---

## 2. Detalle de Pruebas Automatizadas

### 2.1 HomeFragmentTest
Valida que la pantalla de bienvenida renderice correctamente todos sus componentes base.
* **Test:** `homeShouldRenderAllElementsWhenOpened`
* **Validaciones:** Se verificó la presencia del título "Vinilos", el subtítulo Hero y las tarjetas de navegación "Albums Catalogue" y "Artists List".
* **Resultado:** ✅ PASSED

### 2.2 AlbumsCatalogueFragmentTest
Valida el flujo de navegación y la carga dinámica de datos desde la API.
* **Test:** `shouldNavigateFromHomeToAlbumsCatalogue`
  * **Acción:** Clic en la tarjeta de álbumes desde el Home.
  * **Validación:** El sistema cambia a la vista de catálogo y muestra el título "Albums".
  * **Resultado:** ✅ PASSED

* **Test:** `catalogueShouldDisplayAlbumsWhenLoaded`
  * **Acción:** Navegación y espera de carga de red (Timeout 10s).
  * **Validación:** Uso de `waitForRecyclerViewItems` para asegurar que el `RecyclerView` (`rvAlbums`) se llene con al menos 1 ítem proveniente del backend.
  * **Resultado:** ✅ PASSED

---

## 3. Evidencias de Ejecución

A continuación se muestra el reporte de Android Studio que confirma la correcta ejecución de los métodos de prueba mencionados:

<p align="center">
<img width="1381" height="363" alt="Captura de pantalla 2026-04-24 a la(s) 6 13 34 p m" src="https://github.com/user-attachments/assets/6c3a7b9d-fa27-4224-9582-77e8d827c868" />
</p>

---

## 4. Notas Técnicas de Implementación
* **Manejo de Asincronía:** Se implementó una `ViewAction` personalizada (`waitForRecyclerViewItems`) para manejar el tiempo de respuesta de la API externa, evitando falsos negativos por latencia de red.
* **Matcher Personalizado:** Se desarrolló `hasMinimumItemCount` para validar que el adaptador del `RecyclerView` contenga datos reales después de la sincronización.
* **Entorno:** Se confirmó la conectividad con el contenedor de Docker de BackVynils durante la ejecución.

