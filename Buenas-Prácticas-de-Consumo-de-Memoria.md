# Buenas Prácticas de Consumo de Memoria · Vinilos App
 
> Sprint 3 · v3.0.0 · Análisis de la implementación Android (Kotlin + MVVM)
 
---
 
## Tabla de contenido
 
1. [Introducción](#1-introducción)
2. [Prevención de memory leaks en ViewBinding](#2-prevención-de-memory-leaks-en-viewbinding)
3. [Observadores de LiveData con viewLifecycleOwner](#3-observadores-de-livedata-con-viewlifecycleowner)
4. [Corrutinas con viewModelScope](#4-corrutinas-con-viewmodelscope)
5. [Inicialización diferida con lazy](#5-inicialización-diferida-con-lazy)
6. [Singletons para recursos compartidos](#6-singletons-para-recursos-compartidos)
7. [ListAdapter con DiffUtil](#7-listadapter-con-diffutil)
8. [Encapsulamiento de LiveData (MutableLiveData privado)](#8-encapsulamiento-de-livedata-mutablelivedata-privado)
9. [Gestión de imágenes con Glide](#9-gestión-de-imágenes-con-glide)
10. [Sealed class UiState como alternativa a null](#10-sealed-class-uistate-como-alternativa-a-null)
11. [Inyección de dependencias vía Factory](#11-inyección-de-dependencias-vía-factory)
12. [Arquitectura Single Activity](#12-arquitectura-single-activity)
13. [Resumen](#13-resumen)
---
 
## 1. Introducción
 
Este documento describe las buenas prácticas de consumo de memoria aplicadas en el desarrollo de la aplicación Vinilos, construida con Kotlin, arquitectura MVVM, Navigation Component y la librería Glide para carga de imágenes.
 
El manejo incorrecto de memoria en Android es una de las causas más comunes de crashes (`OutOfMemoryError`), ANRs y degradación del rendimiento en producción. Las prácticas documentadas aquí buscan garantizar que los recursos se liberen oportunamente cuando no son necesarios, evitando referencias a contextos destruidos, fugas de memoria en observadores y creación innecesaria de objetos.
 
---
 
## 2. Prevención de memory leaks en ViewBinding
 
### Descripción
 
En Android, los Fragments tienen dos ciclos de vida distintos: el del Fragment en sí y el de su View. Cuando el Fragment se desapila del back stack, su view es destruida pero el Fragment puede permanecer en memoria. Si se guarda una referencia directa al binding (que a su vez referencia todas las vistas del layout), se crea una fuga de memoria que retiene innecesariamente todo el árbol de vistas.
 
La solución es declarar el binding como **nullable**, anularlo en `onDestroyView()` y accederlo solo a través de una propiedad no-nula que garantiza seguridad mientras la view existe.
 
### Aplicación en el proyecto
 
Este patrón se aplica consistentemente en los **5 fragments** de la aplicación.
 
**`HomeFragment.kt`**
```kotlin
class HomeFragment : Fragment() {
 
    private var _binding: FragmentHomeBinding? = null  // nullable
    private val binding get() = _binding!!             // acceso seguro mientras existe
 
    override fun onCreateView(...): View {
        _binding = FragmentHomeBinding.inflate(inflater, container, false)
        return binding.root
    }
 
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null   // ← libera referencia al árbol de vistas
    }
}
```
 
El mismo patrón se repite en:
- `AlbumsCatalogueFragment.kt`
- `AlbumDetailFragment.kt`
- `ArtistsListFragment.kt`
- `ArtistDetailFragment.kt`
### Por qué importa
 
Sin `_binding = null` en `onDestroyView()`, el binding retiene referencias a todas las vistas del layout, lo que a su vez retiene el Context de la Activity. Si el Fragment es retenido en el back stack, esto impide que el Garbage Collector libere el árbol de vistas, aumentando el heap de la aplicación con cada navegación.
 
---
 
## 3. Observadores de LiveData con viewLifecycleOwner
 
### Descripción
 
Al observar un `LiveData` desde un Fragment, es fundamental pasar `viewLifecycleOwner` (y no `this`) como `LifecycleOwner`. La razón: el Fragment puede sobrevivir a su View (por ejemplo, al navegar hacia atrás en el stack). Si se usa `this` (el Fragment), el observer sigue activo incluso cuando la View ya no existe, causando crashes al intentar actualizar vistas destruidas y fugas de memoria.
 
### Aplicación en el proyecto
 
Todos los fragments del proyecto usan `viewLifecycleOwner` de forma consistente.
 
**`AlbumsCatalogueFragment.kt`**
```kotlin
viewModel.state.observe(viewLifecycleOwner) { state ->   // ← viewLifecycleOwner, no 'this'
    when (state) {
        is UiState.Loading -> { ... }
        is UiState.Success -> {
            adapter.submitList(state.data)
        }
        is UiState.Error -> { ... }
    }
}
```
 
**`ArtistDetailFragment.kt`**
```kotlin
viewModel.state.observe(viewLifecycleOwner) { state ->   // ← correcto
    when (state) {
        is UiState.Loading -> { ... }
        is UiState.Success -> { ... }
        is UiState.Error   -> { ... }
    }
}
```
 
### Por qué importa
 
Usando `viewLifecycleOwner`, el observer se desregistra automáticamente cuando la View del Fragment se destruye (`onDestroyView`). Esto garantiza que las actualizaciones de LiveData nunca intenten modificar vistas que ya no existen.
 
---
 
## 4. Corrutinas con viewModelScope
 
### Descripción
 
Las corrutinas de Kotlin permiten ejecutar operaciones asíncronas (como peticiones HTTP) sin bloquear el hilo principal. Lanzar corrutinas con `viewModelScope` garantiza que se cancelen automáticamente cuando el ViewModel es destruido, evitando fugas de memoria y operaciones en segundo plano innecesarias.
 
### Aplicación en el proyecto
 
Todos los ViewModels usan `viewModelScope.launch` para sus operaciones asíncronas.
 
**`AlbumsCatalogueViewModel.kt`**
```kotlin
fun loadAlbums() {
    _state.value = UiState.Loading
    viewModelScope.launch {        // ← se cancela automáticamente con el ViewModel
        try {
            val albums = repository.fetchAlbums()
            _state.value = UiState.Success(albums)
        } catch (e: Exception) {
            _state.value = UiState.Error(e.message ?: "Unknown error")
        }
    }
}
```
 
**`AlbumDetailViewModel.kt`**
```kotlin
fun loadAlbum(albumId: Int) {
    _state.value = UiState.Loading
    viewModelScope.launch {        // ← cancelación automática garantizada
        try {
            val album = repository.fetchAlbum(albumId)
            _state.value = UiState.Success(album)
        } catch (e: Exception) {
            _state.value = UiState.Error(e.message ?: "Unknown error")
        }
    }
}
```
 
El mismo patrón se aplica en `ArtistsListViewModel.kt` y `ArtistDetailViewModel.kt`.
 
### Por qué importa
 
Si se usara un `CoroutineScope` manual sin cancelarlo, la corrutina seguiría ejecutándose aunque el usuario saliera de la pantalla, intentando actualizar un LiveData cuyo observer ya no existe e incluso pudiendo provocar crashes o consumir memoria y red innecesariamente.
 
---
 
## 5. Inicialización diferida con lazy
 
### Descripción
 
El delegado `lazy` de Kotlin permite crear objetos solo cuando se acceden por primera vez. Para objetos costosos de construir (como un cliente HTTP o una instancia de Retrofit), esto evita pagar el costo de construcción al arranque de la aplicación cuando aún no son necesarios.
 
### Aplicación en el proyecto
 
**`RetrofitClient.kt`** — el objeto `Retrofit` y los servicios API se inicializan con `lazy`:
 
```kotlin
object RetrofitClient {
 
    private val retrofit by lazy {     // ← creado solo la primera vez que se accede
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(okHttp)
            .addConverterFactory(MoshiConverterFactory.create(moshi))
            .build()
    }
 
    val albumApi: AlbumApiService by lazy {    // ← creado solo cuando se necesite
        retrofit.create(AlbumApiService::class.java)
    }
 
    val artistApi: ArtistApiService by lazy {  // ← creado solo cuando se necesite
        retrofit.create(ArtistApiService::class.java)
    }
}
```
 
**`ServiceLocator.kt`** — los repositories también se crean de forma diferida:
 
```kotlin
object ServiceLocator {
    val albumRepository: AlbumRepository by lazy {    // ← instanciado bajo demanda
        AlbumRepository(RetrofitClient.albumApi)
    }
 
    val artistRepository: ArtistRepository by lazy {  // ← instanciado bajo demanda
        ArtistRepository(RetrofitClient.artistApi)
    }
}
```
 
### Por qué importa
 
Sin `lazy`, `RetrofitClient` construiría el `OkHttpClient`, el `Moshi`, el `Retrofit` y los dos `ApiService` en el momento en que la clase se cargue por primera vez, aunque el usuario no haya navegado a ninguna pantalla que los necesite. Con `lazy`, cada objeto se crea en el momento exacto en que se requiere por primera vez y se reutiliza en todas las llamadas posteriores.
 
---
 
## 6. Singletons para recursos compartidos
 
### Descripción
 
`RetrofitClient` y `ServiceLocator` son declarados como `object` en Kotlin, lo que garantiza que exista **una única instancia** durante todo el ciclo de vida de la aplicación. Esto evita crear múltiples instancias de `OkHttpClient` (que internamente mantiene un pool de conexiones y threads) o múltiples repositories apuntando a distintos clientes HTTP.
 
### Aplicación en el proyecto
 
**`RetrofitClient.kt`**
```kotlin
object RetrofitClient {      // ← singleton garantizado por Kotlin
    private val okHttp = OkHttpClient.Builder()
        .addInterceptor(logging)
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(15, TimeUnit.SECONDS)
        .build()
    // ...
}
```
 
**`ServiceLocator.kt`**
```kotlin
object ServiceLocator {      // ← singleton garantizado por Kotlin
    val albumRepository: AlbumRepository by lazy { ... }
    val artistRepository: ArtistRepository by lazy { ... }
}
```
 
Los fragments acceden al repository a través del ServiceLocator:
 
**`AlbumsCatalogueFragment.kt`**
```kotlin
private val viewModel: AlbumsCatalogueViewModel by viewModels {
    AlbumsCatalogueViewModel.Factory(ServiceLocator.albumRepository)  // ← instancia única
}
```
 
### Por qué importa
 
`OkHttpClient` internamente mantiene un pool de conexiones TCP, un pool de threads y una caché de respuestas. Crear múltiples instancias multiplicaría estos recursos, aumentando significativamente el consumo de memoria y el número de threads activos. El patrón singleton garantiza que todos los fragments compartan el mismo cliente HTTP y los mismos repositories.
 
---
 
## 7. ListAdapter con DiffUtil
 
### Descripción
 
`ListAdapter` es la versión optimizada de `RecyclerView.Adapter` que internamente usa `DiffUtil` para calcular la diferencia entre la lista antigua y la nueva en un thread de background. Solo actualiza (rebindea) las vistas cuyos datos han cambiado realmente, evitando `notifyDataSetChanged()` que reenlaza y redibuja todas las vistas sin distinción.
 
### Aplicación en el proyecto
 
**`AlbumAdapter.kt`**
```kotlin
class AlbumAdapter(
    private val onClick: (Album) -> Unit
) : ListAdapter<Album, AlbumAdapter.VH>(DIFF) {   // ← hereda de ListAdapter
 
    companion object {
        private val DIFF = object : DiffUtil.ItemCallback<Album>() {
            override fun areItemsTheSame(a: Album, b: Album) = a.id == b.id       // compara identidad
            override fun areContentsTheSame(a: Album, b: Album) = a == b          // compara contenido (data class)
        }
    }
}
```
 
**`TrackAdapter.kt`**
```kotlin
class TrackAdapter : ListAdapter<Track, TrackAdapter.TrackViewHolder>(DiffCallback) {
 
    companion object DiffCallback : DiffUtil.ItemCallback<Track>() {
        override fun areItemsTheSame(oldItem: Track, newItem: Track) = oldItem.id == newItem.id
        override fun areContentsTheSame(oldItem: Track, newItem: Track) = oldItem == newItem
    }
}
```
 
**`ArtistAdapter.kt`** sigue el mismo patrón con `DiffUtil.ItemCallback<Artist>`.
 
La actualización de la lista se realiza con `submitList()`:
 
**`AlbumsCatalogueFragment.kt`**
```kotlin
is UiState.Success -> {
    adapter.submitList(state.data)   // ← DiffUtil calcula el diff en background
}
```
 
### Por qué importa
 
`notifyDataSetChanged()` marca todas las vistas como inválidas y fuerza la recreación completa del RecyclerView: cada `ViewHolder` se rebindea, se remeasure y se redibuja aunque sus datos no hayan cambiado. Con `DiffUtil`, solo se actualizan las posiciones que realmente cambiaron, reduciendo significativamente el trabajo de la GPU y el tiempo en el main thread. Además, `ListAdapter` maneja la lista internamente como una copia inmutable, evitando condiciones de carrera si se modifica la lista original.
 
---
 
## 8. Encapsulamiento de LiveData (MutableLiveData privado)
 
### Descripción
 
Exponer un `MutableLiveData` directamente permitiría que cualquier clase externa (fragments, otros ViewModels) modificara el estado de la UI desde fuera del ViewModel, rompiendo el flujo unidireccional de datos y potencialmente causando actualizaciones inesperadas. El patrón correcto es declarar el `MutableLiveData` como `private` y exponer solo la interfaz de solo lectura `LiveData`.
 
### Aplicación en el proyecto
 
Este patrón se aplica en los **4 ViewModels** de la aplicación.
 
**`AlbumsCatalogueViewModel.kt`**
```kotlin
private val _state = MutableLiveData<UiState<List<Album>>>(UiState.Loading)  // ← privado, solo ViewModel escribe
val state: LiveData<UiState<List<Album>>> = _state                           // ← público, solo Fragment lee
```
 
**`AlbumDetailViewModel.kt`**
```kotlin
private val _state = MutableLiveData<UiState<Album>>(UiState.Loading)
val state: LiveData<UiState<Album>> = _state
```
 
**`ArtistsListViewModel.kt`** y **`ArtistDetailViewModel.kt`** aplican el mismo patrón.
 
### Por qué importa
 
Además de garantizar la correctitud del flujo de datos, este patrón evita fugas de memoria indirectas: si un Fragment pudiera escribir en el `MutableLiveData` directamente, podría hacerlo después de que el Fragment haya sido destruido (por ejemplo, desde un callback asíncrono), causando actualizaciones en un observer ya desregistrado y posibles referencias colgantes.
 
---
 
## 9. Gestión de imágenes con Glide
 
### Descripción
 
La carga de imágenes remotas es una de las operaciones con mayor impacto en memoria en apps Android. Glide gestiona automáticamente caché de memoria (LRU en RAM) y caché de disco, redimensiona las imágenes al tamaño exacto de la vista, y cancela peticiones de imágenes cuando la vista que las solicitó es destruida.
 
### Aplicación en el proyecto
 
**Carga lifecycle-aware en `AlbumDetailFragment.kt`:**
```kotlin
Glide.with(requireContext())            // ← Glide observa el ciclo de vida del Fragment
    .load(album.cover)
    .transition(DrawableTransitionOptions.withCrossFade())
    .into(ivCover)
```
 
**Placeholder animado + fallback en `AlbumAdapter.kt`:**
```kotlin
val circularProgress = CircularProgressDrawable(binding.root.context).apply {
    strokeWidth = 5f
    centerRadius = 30f
    setColorSchemeColors(...)
    start()
}
 
Glide.with(binding.imgCover)
    .load(glideUrl)
    .placeholder(circularProgress)               // ← muestra animación mientras carga
    .error(R.drawable.placeholder_square)        // ← fallback si falla la carga
    .transition(DrawableTransitionOptions.withCrossFade())
    .into(binding.imgCover)
```
 
El mismo patrón se aplica en `ArtistAdapter.kt` con `.error(R.drawable.placeholder_circle)`.
 
**`GlideUrl` con User-Agent para imágenes externas (`ArtistAdapter.kt`, `AlbumAdapter.kt`):**
```kotlin
val glideUrl = if (artist.image.isNotEmpty()) {
    GlideUrl(
        artist.image.trim(),
        LazyHeaders.Builder()
            .addHeader("User-Agent", "Mozilla/5.0")
            .build()
    )
} else null
```
 
### Por qué importa
 
Sin Glide u otra librería equivalente, cargar imágenes manualmente en Android implicaría gestionar manualmente: descargas HTTP en background threads, decodificación de bitmaps, redimensionado para evitar `OutOfMemoryError`, caché de dos niveles (memoria y disco), y cancelación de peticiones cuando el RecyclerView hace scroll. Glide maneja todo esto automáticamente. En particular, al pasar `requireContext()` o la vista directamente, Glide detecta cuando el Fragment o la Activity son destruidos y cancela automáticamente las peticiones pendientes, evitando intentar actualizar vistas inexistentes.
 
---
 
## 10. Sealed class UiState como alternativa a null
 
### Descripción
 
El uso de `null` para representar estados (sin datos, error, cargando) es una fuente frecuente de `NullPointerException` y código defensivo con múltiples `if (x != null)`. Las sealed classes de Kotlin permiten modelar todos los estados posibles de forma exhaustiva y type-safe, eliminando la necesidad de referencias nulas.
 
### Aplicación en el proyecto
 
**`UiState.kt`**
```kotlin
sealed class UiState<out T> {
    data object Loading : UiState<Nothing>()         // ← sin datos, sin nulls
    data class Success<T>(val data: T) : UiState<T>() // ← datos garantizados no-null
    data class Error(val message: String) : UiState<Nothing>()
}
```
 
Todos los ViewModels inicializan el estado con `UiState.Loading` en lugar de `null`:
 
**`AlbumDetailViewModel.kt`**
```kotlin
private val _state = MutableLiveData<UiState<Album>>(UiState.Loading)  // ← nunca null
```
 
Los fragments consumen el estado con `when` exhaustivo, sin necesidad de comprobaciones de nulidad:
 
**`AlbumDetailFragment.kt`**
```kotlin
viewModel.state.observe(viewLifecycleOwner) { state ->
    when (state) {
        is UiState.Loading -> showLoading()   // ← el compilador garantiza exhaustividad
        is UiState.Success -> showAlbum(state.data)
        is UiState.Error   -> showError(state.message)
    }
}
```
 
### Por qué importa
 
El uso de `data object` para `Loading` (en lugar de un objeto regular) garantiza que existe **una única instancia** de `UiState.Loading` en memoria — no se crea un nuevo objeto cada vez que se emite el estado de carga. `data class Success` aprovecha la igualdad estructural de Kotlin para que `DiffUtil` pueda comparar estados sin boxing adicional.
 
---
 
## 11. Inyección de dependencias vía Factory
 
### Descripción
 
Instanciar dependencias (como repositories) directamente dentro del constructor del ViewModel acoplaría fuertemente el ViewModel a una implementación concreta y dificultaría su liberación por el Garbage Collector. El patrón `ViewModelProvider.Factory` permite inyectar dependencias desde el Fragment, donde el ciclo de vida es conocido.
 
### Aplicación en el proyecto
 
Todos los ViewModels implementan una clase `Factory` interna:
 
**`AlbumsCatalogueViewModel.kt`**
```kotlin
class AlbumsCatalogueViewModel(
    private val repository: AlbumRepository   // ← inyectado, no instanciado aquí
) : ViewModel() {
    // ...
 
    class Factory(private val repository: AlbumRepository) : ViewModelProvider.Factory {
        @Suppress("UNCHECKED_CAST")
        override fun <T : ViewModel> create(modelClass: Class<T>): T =
            AlbumsCatalogueViewModel(repository) as T
    }
}
```
 
**`AlbumDetailViewModel.kt`** — la Factory también recibe el `albumId`, evitando que el ViewModel lo guarde innecesariamente como campo mutable:
 
```kotlin
class AlbumDetailViewModel(
    private val repository: AlbumRepository,
    albumId: Int              // ← parámetro de construcción, no campo de clase
) : ViewModel() {
 
    init { loadAlbum(albumId) }   // ← usado solo en init, no almacenado
 
    class Factory(
        private val repository: AlbumRepository,
        private val albumId: Int
    ) : ViewModelProvider.Factory {
        override fun <T : ViewModel> create(modelClass: Class<T>): T =
            AlbumDetailViewModel(repository, albumId) as T
    }
}
```
 
El Fragment crea el ViewModel pasando las dependencias necesarias:
 
**`AlbumDetailFragment.kt`**
```kotlin
private val viewModel: AlbumDetailViewModel by viewModels {
    AlbumDetailViewModel.Factory(ServiceLocator.albumRepository, args.albumId)
}
```
 
### Por qué importa
 
El sistema de ViewModels de Android mantiene el ViewModel vivo mientras el Fragment esté en el back stack (incluso si la View se destruye). La Factory garantiza que el repository inyectado sea el singleton del `ServiceLocator`, evitando crear instancias adicionales del `AlbumRepository` y su `OkHttpClient` asociado. Adicionalmente, el `albumId` se pasa como parámetro de construcción y no se almacena como campo de clase en el ViewModel (ver `AlbumDetailViewModel`), reduciendo el footprint del objeto en heap.
 
---
 
## 12. Arquitectura Single Activity
 
### Descripción
 
La aplicación usa una única `MainActivity` y todas las pantallas son `Fragment`s gestionados por el Navigation Component. Esto reduce significativamente el número de objetos de gran tamaño (Activity, Window, DecorView) que Android debe mantener en memoria simultáneamente.
 
### Aplicación en el proyecto
 
**`MainActivity.kt`**
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // Sin lógica adicional — toda la navegación la gestiona NavController
    }
}
```
 
Las 5 pantallas de la app son Fragments, no Activities:
- `HomeFragment`
- `AlbumsCatalogueFragment`
- `AlbumDetailFragment`
- `ArtistsListFragment`
- `ArtistDetailFragment`

### Por qué importa
 
Cada `Activity` en Android mantiene en memoria su propia instancia de `Window`, `DecorView`, `ViewRootImpl` y el árbol de vistas completo. Con Single Activity, solo existe uno de estos árboles en todo momento. Los Fragments comparten la `Window` de la Activity y su overhead es significativamente menor. El Navigation Component gestiona automáticamente el back stack de Fragments, añadiendo y quitando Views del árbol según sea necesario.
 
---
 
## 13. Resumen
 
La siguiente tabla consolida todas las prácticas identificadas, los archivos donde se aplican y el problema de memoria que resuelven:
 
| # | Práctica | Archivos | Problema que resuelve |
|---|----------|----------|-----------------------|
| 1 | `_binding = null` en `onDestroyView()` | Todos los Fragments | Fuga del árbol de vistas al destruir el Fragment |
| 2 | `observe(viewLifecycleOwner)` | Todos los Fragments | Observer activo después de destruir la View |
| 3 | `viewModelScope.launch` | Todos los ViewModels | Corrutinas huérfanas después de destruir el ViewModel |
| 4 | `by lazy` en RetrofitClient y ServiceLocator | `RetrofitClient.kt`, `ServiceLocator.kt` | Construcción prematura de objetos costosos |
| 5 | `object` singleton | `RetrofitClient.kt`, `ServiceLocator.kt` | Instancias duplicadas de OkHttpClient |
| 6 | `ListAdapter` + `DiffUtil` | `AlbumAdapter.kt`, `TrackAdapter.kt`, `ArtistAdapter.kt` | Rebind completo del RecyclerView en cada actualización |
| 7 | `MutableLiveData` privado | Todos los ViewModels | Escrituras externas al ViewModel que rompen el flujo |
| 8 | `Glide.with(context/view)` lifecycle-aware | `AlbumAdapter.kt`, `ArtistAdapter.kt`, `AlbumDetailFragment.kt`, `ArtistDetailFragment.kt` | Peticiones de imagen activas tras destruir la vista |
| 9 | `sealed class UiState` con `data object Loading` | `UiState.kt`, todos los ViewModels | Creación de objetos de estado innecesarios y nulls |
| 10 | `ViewModelProvider.Factory` con inyección | Todos los ViewModels | Instancias duplicadas de repositories y API services |
| 11 | Single Activity + Navigation Component | `MainActivity.kt`, `nav_graph.xml` | Múltiples instancias de Window y árbol de vistas |
 