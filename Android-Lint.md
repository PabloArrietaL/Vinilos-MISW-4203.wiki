# Microoptimizaciones — Android Lint

## Herramienta utilizada

**Android Lint** integrado en Android Studio, ejecutado mediante `Code → Analyze Code → Inspect Code` sobre el proyecto completo (_Whole project_).

---

## Reporte inicial

Se ejecutó la inspección sobre el proyecto completo obteniendo el siguiente resultado:

**Total: 63 warnings · 1 grammar error · 183 typos**

| Categoría | Warnings |
|-----------|----------|
| Android Lint: Correctness | 32 |
| Android Lint: Internationalization | 2 |
| **Android Lint: Performance** | **14** |
| Android Lint: Usability | 1 |
| JVM languages | 4 |
| Java | 6 |
| Kotlin | 2 |
| Proofreading | 183 typos (palabras en español) |
| XML | 2 |

<img width="886" height="377" alt="Captura de pantalla 2026-05-06 175702" src="https://github.com/user-attachments/assets/05a51283-b7f3-4f4f-b300-29134503029e" />


### Detalle de Android Lint: Performance (reporte inicial)

| Subcategoría | Warnings |
|--------------|----------|
| Node can be replaced by a TextView with compound drawables | 2 |
| Obsolete SDK_INT Version Check | 1 |
| Overdraw: Painting regions more than once | 6 |
| Unused resources | 5 |
| **Total** | **14** |

---

## Acciones correctivas aplicadas

### 1. Overdraw: Painting regions more than once (6 → 2)

**Problema:** Los layouts raíz de los fragments declaraban `android:background="?attr/colorSurface"` redundantemente, ya que el tema `Theme.Vinilos` ya aplica ese mismo color de fondo. Esto causaba que la GPU pintara la misma región dos veces (_overdraw_), afectando el rendimiento de renderizado.

**Archivos afectados:**
- `fragment_albums_catalogue.xml`
- `fragment_artist_detail.xml`
- `fragment_artists_list.xml`
- `fragment_home.xml`

<img width="1845" height="430" alt="Captura de pantalla 2026-05-06 181658" src="https://github.com/user-attachments/assets/dc6fbe42-41cb-4915-854c-6958b442b548" />

**Corrección aplicada:** Se eliminó el atributo `android:background="?attr/colorSurface"` del elemento raíz de cada layout.

**Warnings restantes (2):** Los archivos `item_album.xml` e `item_artist.xml` conservan `android:background="?attr/selectableItemBackground"` de forma **intencional**, ya que este atributo es necesario para el efecto visual de ripple al tocar cada ítem de la lista.

<img width="1131" height="418" alt="Captura de pantalla 2026-05-06 182631" src="https://github.com/user-attachments/assets/729cec23-e58a-40cd-86fa-35a735c728d6" />


---

### 2. Unused resources (5 → 1)

**Problema:** Existían recursos declarados en los archivos de valores que no estaban siendo referenciados en ninguna parte del código ni los layouts.

**Recursos eliminados:**

| Recurso | Archivo |
|---------|---------|
| `R.color.black` | `colors.xml` |
| `R.color.white` | `colors.xml` |
| `R.color.md_purple_80` | `colors.xml` |
| `R.dimen.top_app_bar_height` | `dimens.xml` |

**Warning restante (1):** `R.style.Base_Theme_Vinilos` en `themes.xml` es marcado por Lint como no usado, pero se conserva intencionalmente ya que es el estilo base del tema de la aplicación y es referenciado de forma indirecta por el sistema de temas de Android.

---

## Reporte final

Tras aplicar las correcciones, **Android Lint: Performance** redujo de **14 a 6 warnings**:

| Subcategoría | Antes | Después | Acción |
|--------------|-------|---------|--------|
| Overdraw: Painting regions more than once | 6 | 2 | Eliminados backgrounds redundantes en layouts |
| Unused resources | 5 | 1 | Eliminados 4 recursos no utilizados |
| Node can be replaced by a TextView with compound drawables | 2 | 2 | Pendiente (no crítico) |
| Obsolete SDK_INT Version Check | 1 | 1 | Pertenece a librería externa |
| **Total Performance** | **14** | **6** | |

### Reducción lograda

```
Android Lint: Performance
Antes:  ████████████████████ 14 warnings
Después: ████████ 6 warnings  →  57% de reducción
```

---

## Uso de corrutinas (ANR Prevention)

Adicionalmente, como parte del manejo de recursos, todas las llamadas a la API REST se realizan mediante **corrutinas de Kotlin** usando `viewModelScope.launch`, garantizando que ninguna operación de red bloquee el hilo principal (Main Thread) y previniendo errores de tipo _Application Not Responding_ (ANR).

Este patrón está aplicado en los ViewModels de todas las HUs:

| ViewModel | HU |
|-----------|----|
| `AlbumsCatalogueViewModel` | HU01 |
| `ArtistsListViewModel` | HU03 |
| `ArtistDetailViewModel` | HU04 |

```kotlin
// Ejemplo del patrón usado en todos los ViewModels
fun loadArtists() {
    _state.value = UiState.Loading
    viewModelScope.launch {        // ← corrutina en hilo de IO
        try {
            val artists = repository.fetchArtists()
            _state.value = UiState.Success(artists)
        } catch (e: Exception) {
            _state.value = UiState.Error(e.message ?: "Unknown error")
        }
    }
}
```
<img width="670" height="390" alt="Captura de pantalla 2026-05-06 183223" src="https://github.com/user-attachments/assets/4120fb11-e042-418e-bae5-d01bcb81190d" />

---

## Pruebas E2E ejecutadas

Como parte de la iteración se ejecutaron **8 pruebas E2E con Espresso** sobre un emulador Android Virtual Device (API 31):

| Clase de prueba | Pruebas | Resultado |
|-----------------|---------|-----------|
| `HomeFragmentTest` | 1 |  1/1 |
| `AlbumsCatalogueFragmentTest` | 2 |  2/2  |
| `ArtistsListFragmentTest` | 2 |  2/2 |
| `ArtistDetailFragmentTest` | 3 |  3/3 |
| **Total** | **8** | **8 pasaron** |


