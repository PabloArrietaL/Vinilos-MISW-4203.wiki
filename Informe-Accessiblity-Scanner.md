# Reporte Accessibility Scanner
 
> Sprint 3 · v3.0.0 · Escaneo manual con Accessibility Scanner (Google)
> Fecha de ejecución: 18 de mayo de 2026
 
---
 
## Tabla de contenido
 
1. [Metodología](#1-metodología)
2. [Home](#2-home)
3. [Albums Catalogue](#3-albums-catalogue)
4. [Album Detail](#4-album-detail)
5. [Artists List](#5-artists-list)
6. [Artist Detail](#6-artist-detail)
7. [Resumen consolidado](#7-resumen-consolidado)
8. [Correcciones aplicadas](#8-correcciones-aplicadas)
---
 
## 1. Metodología
 
Se utilizó la aplicación **Accessibility Scanner** de Google para realizar un escaneo de accesibilidad visual sobre las 5 pantallas de la aplicación Vinilos. Esta herramienta analiza la jerarquía de vistas en tiempo real e identifica oportunidades de mejora en contraste, tamaño de elementos táctiles, etiquetas de contenido y escalado de texto.
 
El escaneo se realizó sobre el emulador **Medium Phone API 36** con la aplicación en versión debug.
 
**Tipos de verificación realizadas:**
 
| Check | Descripción |
| ----- | ----------- |
| `Text contrast` | Relación de contraste entre color de texto y fondo (mínimo WCAG AA: 4.50 para texto normal) |
| `Image contrast` | Relación de contraste entre imagen y fondo (mínimo recomendado: 3.00) |
| `Item descriptions` | Elementos con texto de accesibilidad duplicado en la misma pantalla |
| `Text Scaling` | Toolbars con altura fija que no permiten escalar el texto con las preferencias del sistema |
 
---
 
## 2. Home
 
**Fecha de escaneo:** 18/05/2026 12:37  
**Estado:** ⚠️ 3 oportunidades de mejora
 
<img width="1080" height="2400" alt="screenshot_vinilos_2026-05-18-12:37:28" src="https://github.com/user-attachments/assets/a7a17c0e-618f-441a-b304-3f4d1c3a3ec5" />
 
### Hallazgos
 
| # | Tipo | Elemento | Descripción | Ratio actual | Mínimo recomendado |
|---|------|----------|-------------|:------------:|:------------------:|
| 1 | Image contrast | Ícono card Albums Catalogue `[105,1197][231,1323]` | Contraste insuficiente entre el ícono placeholder y el fondo de la card | 2.05 | 3.00 |
| 2 | Image contrast | Ícono card Artists List `[105,1449][231,1575]` | Contraste insuficiente entre el ícono placeholder y el fondo de la card | 2.05 | 3.00 |
| 3 | Text Scaling | `com.app.vinilos:id/toolbar` | El toolbar tiene altura fija y contiene un TextView con texto escalable | — | — |
 
---
 
## 3. Albums Catalogue
 
**Fecha de escaneo:** 18/05/2026 12:45  
**Estado:** ✅ 1 oportunidad de mejora (menor)
 
<img width="1080" height="2400" alt="screenshot_vinilos_2026-05-18-12:45:51" src="https://github.com/user-attachments/assets/c126366a-16f9-48f2-b683-5d1530624505" />
 
### Hallazgos
 
| # | Tipo | Elemento | Descripción |
|---|------|----------|-------------|
| 1 | Text Scaling | `com.app.vinilos:id/toolbar` | El toolbar tiene altura fija y contiene un TextView con texto escalable |
 
---
 
## 4. Album Detail
 
**Fecha de escaneo:** 18/05/2026 12:39  
**Estado:** ⚠️ 7 oportunidades de mejora
 
<img width="1080" height="2400" alt="screenshot_vinilos_2026-05-18-12:39:35" src="https://github.com/user-attachments/assets/a4efb562-eb41-4778-9da3-683cee259bc6" />
 
### Hallazgos
 
| # | Tipo | Elemento | Descripción | Ratio actual | Mínimo recomendado |
|---|------|----------|-------------|:------------:|:------------------:|
| 1 | Text contrast | Etiqueta "Released" `[143,1027][273,1066]` | Contraste de texto insuficiente | 4.44 | 4.50 |
| 2 | Text contrast | Etiqueta "Genre" `[498,1027][582,1066]` | Contraste de texto insuficiente | 4.44 | 4.50 |
| 3 | Text contrast | Etiqueta "Label" `[833,1027][910,1066]` | Contraste de texto insuficiente | 4.44 | 4.50 |
| 4 | Text contrast | `com.app.vinilos:id/tvTrackDuration` (track 1) | Contraste de texto insuficiente en duración del track | 4.44 | 4.50 |
| 5 | Text contrast | `com.app.vinilos:id/tvTrackDuration` (track 2) | Contraste de texto insuficiente en duración del track | 4.44 | 4.50 |
| 6 | Item descriptions | Toolbar title `[157,45][645,123]` | El texto "Buscando América" aparece duplicado (toolbar title y `tvName`) | — | — |
| 7 | Text Scaling | `com.app.vinilos:id/toolbar` | El toolbar tiene altura fija y contiene un TextView con texto escalable | — | — |
 
**Detalle del hallazgo de contraste:** El color `#79747E` sobre fondo `#FFFBFE` tiene ratio 4.44, apenas por debajo del mínimo WCAG AA de 4.50 para texto normal. Estos valores corresponden al color `colorOutline` de Material Design 3 sobre el color `colorBackground`.
 
**Detalle del hallazgo de Item descriptions:** El título del álbum "Buscando América" aparece tanto en el `MaterialToolbar` (title) como en el `tvName`, generando dos elementos con el mismo texto descriptivo para lectores de pantalla.
 
---
 
## 5. Artists List
 
**Fecha de escaneo:** 18/05/2026 12:46  
**Estado:** ⚠️ 2 oportunidades de mejora
 
<img width="1080" height="2400" alt="screenshot_vinilos_2026-05-18-12:46:15" src="https://github.com/user-attachments/assets/115b8428-360e-45a8-bdc1-ae5958a3cd34" />
 
### Hallazgos
 
| # | Tipo | Elemento | Descripción | Ratio actual | Mínimo recomendado |
|---|------|----------|-------------|:------------:|:------------------:|
| 1 | Image contrast | `com.app.vinilos:id/imgArtist` | Contraste insuficiente entre el placeholder del artista y el fondo | 2.05 | 3.00 |
| 2 | Text Scaling | `com.app.vinilos:id/toolbar` | El toolbar tiene altura fija y contiene un TextView con texto escalable | — | — |
 
**Nota:** El placeholder detectado (`#9CA3AF` sobre `#E5E7EB`) corresponde a la imagen del artista que no pudo cargarse desde Wikipedia (HTTP 400). El placeholder usado (`placeholder_circle`) tiene bajo contraste con el fondo blanco de la card.
 
---
 
## 6. Artist Detail
 
**Fecha de escaneo:** 18/05/2026 12:47  
**Estado:** ⚠️ 3 oportunidades de mejora
 
<img width="1080" height="2400" alt="screenshot_vinilos_2026-05-18-12:47:17" src="https://github.com/user-attachments/assets/545f9555-1136-4a04-beac-cfd2a7616d03" />
 
### Hallazgos
 
| # | Tipo | Elemento | Descripción | Ratio actual | Mínimo recomendado |
|---|------|----------|-------------|:------------:|:------------------:|
| 1 | Image contrast | `com.app.vinilos:id/imgArtist` | Contraste insuficiente entre el placeholder y el fondo | 2.05 | 3.00 |
| 2 | Item descriptions | Toolbar title `[157,45][918,123]` | El texto "Rubén Blades Bellido de Luna" aparece duplicado (toolbar title y `tvName`) | — | — |
| 3 | Text Scaling | `com.app.vinilos:id/toolbar` | El toolbar tiene altura fija y contiene un TextView con texto escalable | — | — |
 
---
 
## 7. Resumen consolidado
 
| Pantalla | Hallazgos | Críticos | Medios | Leves |
| -------- | :-------: | :------: | :----: | :---: |
| Home | 3 | 0 | 2 | 1 |
| Albums Catalogue | 1 | 0 | 0 | 1 |
| Album Detail | 7 | 0 | 5 | 2 |
| Artists List | 2 | 0 | 1 | 1 |
| Artist Detail | 3 | 0 | 1 | 2 |
| **Total** | **16** | **0** | **9** | **5** |
 
> **Crítico:** impide el uso a personas con discapacidad visual. **Medio:** dificulta el uso. **Leve:** oportunidad de mejora menor.
 
### Hallazgos por tipo
 
| Tipo | Ocurrencias | Pantallas afectadas |
| ---- | :---------: | ------------------- |
| Text Scaling en toolbar | 5 | Todas |
| Text contrast (4.44 vs 4.50) | 5 | Album Detail |
| Image contrast en placeholder | 3 | Home, Artists List, Artist Detail |
| Item descriptions duplicadas | 2 | Album Detail, Artist Detail |
 
**No se encontraron hallazgos críticos.** Todos los problemas son oportunidades de mejora. La app no tiene elementos sin etiqueta de accesibilidad, áreas táctiles insuficientes ni errores que impidan el uso a personas con discapacidad.
 
---
 
## 8. Correcciones aplicadas
 
### 8.1 Text Scaling en toolbar — todas las pantallas
 
**Problema:** `MaterialToolbar` tiene `android:layout_height="?attr/actionBarSize"` (altura fija), lo que impide que el texto del título se escale cuando el usuario aumenta el tamaño de fuente en las preferencias del sistema.
 
**Corrección:** Cambiar la altura del toolbar a `wrap_content` con una altura mínima:
 
```xml
<!-- Antes -->
<com.google.android.material.appbar.MaterialToolbar
    android:layout_height="?attr/actionBarSize"
    ... />
 
<!-- Después -->
<com.google.android.material.appbar.MaterialToolbar
    android:layout_height="wrap_content"
    android:minHeight="?attr/actionBarSize"
    ... />
```
 
Aplicar en: `fragment_home.xml`, `fragment_albums_catalogue.xml`, `fragment_album_detail.xml`, `fragment_artists_list.xml`, `fragment_artist_detail.xml`.
 
---
 
### 8.2 Text contrast — etiquetas de metadatos en Album Detail
 
**Problema:** Los textos "Released", "Genre" y "Label" usan `?attr/colorOutline` (`#79747E`) sobre `?attr/colorBackground` (`#FFFBFE`), con ratio 4.44 — justo por debajo del mínimo WCAG AA de 4.50.
 
**Corrección:** Usar un color ligeramente más oscuro para las etiquetas. En `fragment_album_detail.xml`:
 
```xml
<!-- Antes -->
<TextView
    android:text="Released"
    android:textColor="?attr/colorOutline" />
 
<!-- Después -->
<TextView
    android:text="Released"
    android:textColor="?attr/colorOnSurfaceVariant" />
```
 
`colorOnSurfaceVariant` en el tema Material 3 morado tiene mayor contraste que `colorOutline` sobre el fondo claro.
 
Lo mismo aplica para los `tvTrackDuration` en `item_track.xml`:
 
```xml
<!-- Antes -->
<TextView
    android:id="@+id/tvTrackDuration"
    android:textColor="?attr/colorOutline" />
 
<!-- Después -->
<TextView
    android:id="@+id/tvTrackDuration"
    android:textColor="?attr/colorOnSurfaceVariant" />
```
 
---
 
### 8.3 Item descriptions duplicadas — Album Detail y Artist Detail
 
**Problema:** El título del álbum/artista aparece tanto en el `MaterialToolbar` (como `app:title`) como en el `tvName` del contenido. TalkBack anuncia el mismo texto dos veces.
 
**Corrección:** Marcar el `tvName` como redundante para accesibilidad usando `importantForAccessibility`:
 
```xml
<!-- fragment_album_detail.xml -->
<TextView
    android:id="@+id/tvName"
    android:importantForAccessibility="no"
    ... />
```
 
Alternativamente, quitar el `toolbar.title = album.name` en el Fragment y dejar solo el `tvName` como fuente del título, manteniendo el toolbar con un título estático o vacío.
 
---
 
### 8.4 Image contrast en placeholders
 
**Problema:** El placeholder (`#9CA3AF` sobre `#E5E7EB`) tiene ratio 2.05, por debajo del mínimo recomendado de 3.00. Afecta a los íconos de las cards en Home y a los placeholders circulares de artistas.
 
**Corrección:** Actualizar los drawables `placeholder_square` y `placeholder_circle` con un color de relleno más oscuro que mejore el contraste, o usar el color de fondo de la card como background del placeholder para eliminar la comparación:
 
```xml
<!-- item_artist.xml -->
<ImageView
    android:id="@+id/imgArtist"
    android:background="?attr/colorSurfaceVariant"
    ... />
```
 
Con `colorSurfaceVariant` como fondo, el placeholder gris alcanza ratio > 3.00.