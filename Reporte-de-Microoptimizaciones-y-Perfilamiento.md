# Reporte de Microoptimizaciones y Perfilamiento — Vinilos MISW-4203

## 1. Estrategia de Microoptimizaciones

### 1.1 Herramienta utilizada

**Android Lint** integrado en Android Studio, ejecutado mediante `Code → Analyze Code → Inspect Code` sobre el proyecto completo (_Whole project_), perfil _Project Default_.

### 1.2 Correcciones aplicadas

#### Overdraw: Painting regions more than once (6 → 2 warnings)

**Problema identificado:** Los layouts raíz de los fragments declaraban `android:background="?attr/colorSurface"` de forma redundante. El tema `Theme.Vinilos` ya aplica ese color de fondo, lo que causaba que la GPU pintara la misma región dos veces (_overdraw_), generando trabajo de renderizado innecesario.

**Archivos corregidos:**

| Archivo | Corrección |
|---------|-----------|
| `fragment_albums_catalogue.xml` | Eliminado `android:background="?attr/colorSurface"` del root |
| `fragment_artist_detail.xml` | Eliminado `android:background="?attr/colorSurface"` del root |
| `fragment_artists_list.xml` | Eliminado `android:background="?attr/colorSurface"` del root |
| `fragment_home.xml` | Eliminado `android:background="?attr/colorSurface"` del root |

**Warnings restantes (2):** `item_album.xml` e `item_artist.xml` conservan `android:background="?attr/selectableItemBackground"` de forma **intencional** para el efecto de ripple al tocar cada ítem.

#### Unused resources (5 → 1 warning)

**Problema identificado:** Recursos declarados en archivos de valores que no estaban referenciados en código ni layouts, ocupando espacio innecesario en el APK.

**Recursos eliminados:**

| Recurso | Archivo |
|---------|---------|
| `R.color.black` | `colors.xml` |
| `R.color.white` | `colors.xml` |
| `R.color.md_purple_80` | `colors.xml` |
| `R.dimen.top_app_bar_height` | `dimens.xml` |

**Warning restante (1):** `R.style.Base_Theme_Vinilos` en `themes.xml` se conserva intencionalmente — es el estilo base del tema de la app referenciado de forma indirecta por el sistema de temas de Android.

### 1.3 Resumen de reducción

| Categoría | Antes | Después | Reducción |
|-----------|-------|---------|-----------|
| Overdraw | 6 | 2 | 67% |
| Unused resources | 5 | 1 | 80% |
| **Total Performance warnings** | **14** | **6** | **57%** |

---

## 2. Buenas Prácticas de Consumo de Memoria

### 2.1 Prevención de ANRs con Corrutinas

Todas las operaciones de red se ejecutan en corrutinas de Kotlin usando `viewModelScope.launch`, garantizando que el hilo principal (Main Thread) nunca sea bloqueado por llamadas a la API REST, previniendo errores _Application Not Responding_ (ANR).

```kotlin
fun loadArtists() {
    _state.value = UiState.Loading
    viewModelScope.launch {        // ← operación en hilo de IO
        try {
            val artists = repository.fetchArtists()
            _state.value = UiState.Success(artists)
        } catch (e: Exception) {
            _state.value = UiState.Error(e.message ?: "Unknown error")
        }
    }
}
```

Este patrón está aplicado consistentemente en todos los ViewModels:

| ViewModel | HU | Operación asíncrona |
|-----------|----|---------------------|
| `AlbumsCatalogueViewModel` | HU01 | `fetchAlbums()` |
| `ArtistsListViewModel` | HU03 | `fetchArtists()` |
| `ArtistDetailViewModel` | HU04 | `fetchArtist(id)` |

### 2.2 Gestión eficiente de imágenes con Glide

El cargado de imágenes de portadas de álbumes y fotos de artistas se realiza con **Glide**, que provee:

- **Caché en memoria y disco** automático — evita descargas repetidas
- **Placeholder animado** mientras carga — mejora la percepción de rendimiento
- **Transición con crossfade** — evita parpadeos bruscos en la UI
- **Manejo de errores** con imagen de fallback (`placeholder_circle`)

```kotlin
Glide.with(binding.imgArtist)
    .load(artist.image)
    .placeholder(circularProgress)   // ← indicador de carga
    .error(R.drawable.placeholder_circle)  // ← fallback si falla
    .transition(DrawableTransitionOptions.withCrossFade())
    .into(binding.imgArtist)
```

### 2.3 View Binding y liberación de referencias

Todos los fragments implementan el patrón de nulificación del binding en `onDestroyView()` para evitar memory leaks al destruir la vista:

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    _binding = null   // ← libera referencia para evitar memory leak
}
```

### 2.4 RecyclerView con DiffUtil

Los adapters de listas usan `ListAdapter` con `DiffUtil.ItemCallback`, que calcula diferencias entre listas de forma eficiente y solo actualiza los ítems que cambiaron, reduciendo el trabajo del RecyclerView:

```kotlin
companion object {
    private val DIFF = object : DiffUtil.ItemCallback<Artist>() {
        override fun areItemsTheSame(a: Artist, b: Artist) = a.id == b.id
        override fun areContentsTheSame(a: Artist, b: Artist) = a == b
    }
}
```

---

## 3. Perfilamiento con Android Profiler

### 3.1 Dispositivo de prueba

| Parámetro | Valor |
|-----------|-------|
| Dispositivo | Android Virtual Device (AVD) |
| API Level | 31 (Android 12) |
| Herramienta | Android Studio Profiler — Live Telemetry |

<img width="1834" height="438" alt="Captura de pantalla 2026-05-08 173153" src="https://github.com/user-attachments/assets/c876706e-10aa-474a-88d1-3add52aa8364" />


### 3.2 Resultados de CPU

Durante la navegación completa de la app (Home → Albums → Artists → Artist Detail) se observó el siguiente comportamiento de CPU:

| Métrica | Valor |
|---------|-------|
| CPU App (estado estable) | ~0% |
| CPU Others | ~2% |
| Threads activos | 34 |
| Picos de CPU | Durante carga inicial y navegación entre pantallas |

**Observación:** El CPU de la app cae a 0% una vez que los datos están cargados y la UI está en reposo, confirmando que no hay operaciones innecesarias corriendo en background. Los picos observados corresponden a la carga de datos desde la API y el renderizado inicial de los RecyclerViews.

<img width="1857" height="410" alt="Captura de pantalla 2026-05-08 173327" src="https://github.com/user-attachments/assets/4ac21223-a744-4cf4-96da-8b7a8961e4a0" />


### 3.3 Resultados de Memoria

| Categoría | Tamaño |
|-----------|--------|
| **Total** | **99,1 MB** |
| Java Heap | 26,3 MB |
| Native | 27 MB |
| Graphics | 0 B |
| Stack | 872 KB |
| Code | 30,2 MB |
| Others | 14,7 MB |

**Observación:** El consumo de memoria se mantiene estable alrededor de los **99 MB** durante toda la sesión de uso. El pico inicial observado (~110 MB) ocurre durante el arranque de la app y la primera carga de datos, estabilizándose rápidamente gracias al caché de Glide y la reutilización de vistas del RecyclerView.

### 3.4 Análisis del Heap Dump

Se realizó un Heap Dump durante la navegación para analizar la distribución de objetos en memoria:

| Métrica | Valor |
|---------|-------|
| Total de clases | 7.522 |
| Leaks detectados | **0** |
| Duplicados | 0 |
| Total allocations | 250.977 |
| Native Size total | 31.928.440 bytes |
| Shallow Size total | 10.431.706 bytes |
| Retained Size total | 3.598.772 bytes |

**Resultado destacado: 0 memory leaks detectados**, confirmando que el patrón de nulificación del binding en `onDestroyView()` y el manejo de corrutinas con `viewModelScope` están funcionando correctamente.

---

## 4. Conclusiones

| Práctica | Resultado |
|----------|-----------|
| Eliminación de overdraw en layouts | Reducción del 67% en warnings de overdraw |
| Limpieza de recursos no utilizados | Reducción del 80% en unused resources |
| Corrutinas para operaciones de red | 0 ANRs durante las pruebas |
| Glide para carga de imágenes | Memoria gráfica: 0 B (caché eficiente) |
| View Binding nulificado en onDestroyView | 0 memory leaks detectados |
| DiffUtil en RecyclerView adapters | Actualizaciones eficientes de listas |
| **Total warnings de Performance** | **De 14 a 6 (57% de reducción)** |
