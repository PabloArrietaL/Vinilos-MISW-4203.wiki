# Estrategia de Pruebas · Vinilos App
 
> Sprint 3 · v3.0.0 · HU002 Consultar información detallada de un álbum
 
## Tabla de contenido
 
1. [Alcance de las pruebas](#1-alcance-de-las-pruebas)
2. [Objetivos de las pruebas](#2-objetivos-de-las-pruebas)
3. [Duración de las pruebas](#3-duración-de-las-pruebas)
4. [Presupuesto de pruebas](#4-presupuesto-de-pruebas)
5. [TNT (Técnicas, Niveles y Tipos) de pruebas](#5-tnt-técnicas-niveles-y-tipos-de-pruebas)
6. [Casos de prueba](#6-casos-de-prueba)
7. [Actividades](#7-actividades)
8. [Planeación y distribución del esfuerzo](#8-planeación-y-distribución-del-esfuerzo)
9. [Criterios de aceptación del sprint](#9-criterios-de-aceptación-del-sprint)
---
 
## 1. Alcance de las pruebas
 
### 1.1 Funcionalidades cubiertas
 
Esta estrategia de pruebas se centra exclusivamente en la funcionalidad implementada durante el Sprint 3 de la aplicación Vinilos (v3.0.0):
 
- **Detalle de Álbum (HU002):** pantalla que consume el endpoint `GET /albums/{id}` del backend BackVynils y muestra la información completa del álbum: portada, nombre, intérpretes, año de lanzamiento, género, sello discográfico, descripción y lista de tracks.
- **Navegación Albums Catalogue → Album Detail:** flujo desde un ítem del catálogo hasta el detalle completo del álbum, y retorno mediante el botón atrás.
- **Accesibilidad:** verificación automática de criterios de accesibilidad WCAG 2.1 sobre todas las pantallas de la aplicación mediante Espresso AccessibilityChecks.
### 1.2 Funcionalidades fuera de alcance
 
Las siguientes funcionalidades no son parte de esta estrategia:
 
- Gestión de coleccionistas.
- Comentarios y ratings.
- Búsqueda y filtros.
_Las funcionalidades de sprints anteriores (Home, Catálogo de Álbumes, Listado de Artistas y Detalle de Artista) ya fueron probadas y no son objeto de esta estrategia, salvo su uso como punto de entrada al flujo de detalle de álbum y como cobertura de regresión._
 
### 1.3 Arquitectura objeto de pruebas
 
La aplicación sigue el patrón arquitectónico MVVM con Repository y Service Adapter. Las pruebas cubren el flujo UI → ViewModel → Repository → Service Adapter dentro de la aplicación móvil, validando que los datos del álbum fluyan correctamente desde el backend hasta la interfaz de usuario.
 
La API BackVynils se considera un sistema externo ya certificado, por lo que **NO** es objeto de esta estrategia. Su disponibilidad es un prerequisito, no un elemento a validar.
 
---
 
## 2. Objetivos de las pruebas
 
- **Validar la navegación al detalle de álbum:** confirmar que al tocar un ítem del catálogo la aplicación navega correctamente a la pantalla de detalle sin crash.
- **Validar la carga correcta del detalle de álbum:** asegurar que la pantalla muestra el nombre del álbum, los intérpretes, los metadatos (año, género, sello) y la descripción provenientes del backend.
- **Validar la visualización de la lista de tracks:** verificar que los tracks del álbum se muestran correctamente en la sección correspondiente del detalle.
- **Garantizar el correcto comportamiento ante eventos del sistema:** validar que la aplicación preserva el estado en rotaciones y gestiona correctamente el back-press desde el detalle.
- **Automatizar los flujos críticos con Espresso:** implementar 5 pruebas instrumentadas que cubran la navegación, la visualización de nombre e intérpretes, los metadatos, la descripción y los tracks.
- **Verificar la accesibilidad de todas las pantallas:** integrar Espresso `AccessibilityChecks` en la suite para detectar automáticamente violaciones de accesibilidad (etiquetas faltantes, contraste insuficiente, áreas táctiles pequeñas) durante la ejecución de los tests E2E.
- **Garantizar la consistencia visual:** validar que el diseño de la pantalla cumpla con los principios de Material Design 3 y el prototipo de referencia.
---
 
## 3. Duración de las pruebas
 
- **Fecha de inicio:** _11/05/2026_
- **Fecha de finalización:** _24/05/2026_
- **Duración total:** 2 semanas
---
 
## 4. Presupuesto de pruebas
 
### 4.1 Recursos humanos
 
| Código | Recurso                          | Dedicación semanal (h) | Dedicación total (h) |
| :----: | -------------------------------- | :--------------------: | :------------------: |
| PA1    | Ingeniero de software 1 (equipo) |           4            |          8           |
| PA2    | Ingeniero de software 2 (equipo) |           4            |          8           |
 
### 4.2 Recursos computacionales
 
| Recurso              | Descripción                                                        | Costo                                  | Justificación |
| -------------------- | ------------------------------------------------------------------ | -------------------------------------- | ------------- |
| Almacenamiento local | Disco local para artefactos de prueba                              | Sin costo adicional                    | Centralizar logs, capturas y evidencias sin depender de servicios externos. |
| Docker               | Contenedores para levantar el backend BackVynils como prerequisito | Sin costo: recursos locales            | Permite levantar BackVynils en un entorno aislado y reproducible para ambos ingenieros. |
| Máquinas locales     | PCs personales de cada ingeniero                                   | Sin costo (equipos personales)         | Ejecución de suite Espresso en emulador y pruebas manuales sobre la aplicación. |
| Android Emulator     | Emulador Medium Phone API 36                                       | Sin costo (incluido en Android Studio) | Replica un dispositivo Android físico sin necesidad de hardware adicional. |
 
En esta iteración no se incurre en costos económicos asociados a servicios en la nube.
 
### 4.3 Recursos económicos para contratación
 
No se cuenta con recursos económicos para contratación externa. Todo el trabajo lo realizan los dos ingenieros del equipo con infraestructura local.
 
---
 
## 5. TNT (Técnicas, Niveles y Tipos) de pruebas
 
| ID  | Objetivo                                                                              | Tipo                                          | Nivel      | Técnica              | Herramientas               |
| :-: | ------------------------------------------------------------------------------------- | --------------------------------------------- | ---------- | -------------------- | -------------------------- |
|  1  | Validar la navegación al detalle de álbum                                             | Funcional · Caja negra · Positivas            | Aceptación | End to End           | Espresso                   |
|  2  | Validar la carga correcta del detalle de álbum                                        | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, End to End   | Emulador Android, Espresso |
|  3  | Validar la visualización de la lista de tracks                                        | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, End to End   | Emulador Android, Espresso |
|  4  | Garantizar el comportamiento ante eventos del sistema (rotación, back-press)          | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, Exploratoria | Emulador Android           |
|  5  | Automatizar los flujos críticos con Espresso                                          | Funcional · Caja negra · Positivas, negativas | Sistema    | End to End           | Espresso                   |
|  6  | Verificar la accesibilidad de todas las pantallas (WCAG 2.1)                          | No funcional · Caja blanca · Positivas, negativas | Sistema | End to End automático | Espresso AccessibilityChecks |
|  7  | Garantizar la consistencia visual con Material Design 3                               | No funcional · Caja negra                     | Aceptación | Manual, Exploratoria | Emulador Android           |
 
---
 
## 6. Casos de prueba
 
### 6.1 Tests automatizados implementados
 
Se implementaron **5 pruebas instrumentadas con Espresso** en `AlbumDetailFragmentTest.kt`, más una **verificación de accesibilidad automática** activa en todos los tests de la suite.
 
**Tests funcionales (`AlbumDetailFragmentTest.kt`):**
- **`shouldNavigateFromAlbumsCatalogueToAlbumDetail`** — navegación desde el catálogo al detalle.
- **`albumDetailShouldDisplayNameAndPerformers`** — visualización de nombre e intérpretes.
- **`albumDetailShouldDisplayMetadata`** — visualización de año, género y sello discográfico.
- **`albumDetailShouldDisplayDescription`** — visualización de la descripción del álbum.
- **`albumDetailShouldDisplayTracksList`** — visualización de la sección de tracks.
- **Tests de accesibilidad (`AccessibilityTestBase` + todos los test files):** Mediante la clase base `AccessibilityTestBase`, cada interacción de Espresso ejecuta automáticamente `AccessibilityChecks` con `setRunChecksFromRootView(true)`, verificando en toda la jerarquía de vistas: etiquetas para lectores de pantalla (`SpeakableTextPresentCheck`), tamaño de áreas táctiles (`TouchTargetSizeCheck`), contraste de texto (`TextContrastCheck`) y textos duplicados (`DuplicateSpeakableTextCheck`).
 
Los tests acceden a los componentes mediante sus IDs reales: `rvAlbums`, `scrollContent`, `tvName`, `tvPerformers`, `tvReleaseDate`, `tvGenre`, `tvRecordLabel`, `tvDescription` y `rvTracks`.
 
### 6.2 Defecto de accesibilidad detectado y corregido
 
Durante la primera ejecución con `AccessibilityChecks` activos, se detectó que el botón de navegación atrás (`AppCompatImageButton{id=-1}`) generado por `MaterialToolbar` carecía de `contentDescription` en 4 fragmentos, impidiendo que lectores de pantalla como TalkBack lo anunciasen al usuario.
 
**Corrección aplicada:** se agregó `app:navigationContentDescription="@string/cd_nav_back"` al `MaterialToolbar` en `fragment_albums_catalogue.xml`, `fragment_album_detail.xml`, `fragment_artists_list.xml` y `fragment_artist_detail.xml`. Ver detalle completo en [Informe de Accesibilidad](./Informe-de-accesibilidad.md).
 
### 6.3 Tabla de casos de prueba
 
Los casos CP-01 a CP-05 son automatizados (funcionales). CP-06 es la cobertura de accesibilidad automatizada. Los casos CP-07 a CP-12 son manuales o exploratorios.
 
| ID    | Descripción                                                       | Tipo / Nombre del test                                          | Pasos                                                                                                                                                                                                                                    | Resultado esperado                                                          |
| ----- | ----------------------------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| CP-01 | Navegación Albums Catalogue → Album Detail                        | Automatizado<br>`shouldNavigateFromAlbumsCatalogueToAlbumDetail`| 1. Abrir la app.<br>2. Tocar la card "Albums Catalogue".<br>3. Esperar hasta 10s a que `rvAlbums` tenga ítems.<br>4. Tocar el ítem en posición 0.<br>5. Verificar que `scrollContent` está visible.                                      | La pantalla de detalle se muestra sin crash.                                |
| CP-02 | El detalle muestra el nombre e intérpretes del álbum              | Automatizado<br>`albumDetailShouldDisplayNameAndPerformers`     | 1. Navegar al detalle del primer álbum.<br>2. Verificar que `tvName` es visible.<br>3. Verificar que `tvPerformers` es visible.                                                                                                           | `tvName` y `tvPerformers` visibles con contenido.                          |
| CP-03 | El detalle muestra los metadatos del álbum                        | Automatizado<br>`albumDetailShouldDisplayMetadata`              | 1. Navegar al detalle del primer álbum.<br>2. Verificar que `tvReleaseDate` es visible.<br>3. Verificar que `tvGenre` es visible.<br>4. Verificar que `tvRecordLabel` es visible.                                                         | Los tres campos de metadatos son visibles.                                  |
| CP-04 | El detalle muestra la descripción del álbum                       | Automatizado<br>`albumDetailShouldDisplayDescription`           | 1. Navegar al detalle del primer álbum.<br>2. Verificar que `tvDescription` es visible.                                                                                                                                                  | `tvDescription` visible con contenido.                                      |
| CP-05 | El detalle muestra la lista de tracks del álbum                   | Automatizado<br>`albumDetailShouldDisplayTracksList`            | 1. Navegar al detalle del primer álbum.<br>2. Verificar que `rvTracks` es visible.                                                                                                                                                       | La sección de tracks es visible en el detalle.                              |
| CP-06 | Todas las pantallas cumplen criterios de accesibilidad WCAG 2.1   | Automatizado<br>`AccessibilityChecks` (toda la suite)           | Se ejecuta automáticamente en cada interacción de Espresso sobre toda la jerarquía de vistas. Verifica: etiquetas para lectores de pantalla, tamaño de áreas táctiles (≥48×48dp), contraste de texto y textos duplicados.               | Ningún check de accesibilidad falla en ninguna pantalla de la suite.        |
| CP-07 | Los datos del detalle tienen el formato esperado                  | Manual                                                          | 1. Abrir el detalle de cualquier álbum.<br>2. Verificar: portada visible (imagen o placeholder), nombre no vacío, año de 4 dígitos, género y sello no vacíos, descripción no vacía.                                                      | Todos los campos cumplen el formato. No aparecen valores como "null".       |
| CP-08 | Back-press desde Album Detail regresa al catálogo                 | Manual                                                          | 1. Navegar al detalle de un álbum.<br>2. Presionar botón atrás del sistema.<br>3. Verificar que regresa al catálogo con el mismo scroll.                                                                                                  | La app regresa a Albums Catalogue sin crash y el estado se preserva.        |
| CP-09 | Rotación preserva el estado en Album Detail                       | Manual                                                          | 1. Abrir el detalle de un álbum.<br>2. Girar el dispositivo.<br>3. Verificar que la información del álbum permanece visible sin recargar.                                                                                                 | El detalle permanece visible y completo tras la rotación.                   |
| CP-10 | La portada muestra placeholder mientras carga la imagen           | Manual (exploratoria)                                           | 1. Entrar al detalle de un álbum con conexión lenta simulada.<br>2. Observar que aparece un placeholder antes de la portada.<br>3. Verificar que la imagen reemplaza el placeholder con fade-in.                                          | El placeholder es visible y se reemplaza suavemente.                        |
| CP-11 | La lista de tracks se muestra completa con nombre y duración      | Manual                                                          | 1. Abrir el detalle de un álbum con tracks conocidos.<br>2. Verificar que cada track muestra nombre y duración.<br>3. Verificar que no aparecen valores vacíos o "null".                                                                  | Todos los tracks muestran nombre y duración correctamente.                  |
| CP-12 | La app no se cae si el backend no está disponible al cargar detalle | Manual (negativa)                                             | 1. Navegar al catálogo con backend activo.<br>2. Detener el backend BackVynils.<br>3. Tocar un álbum para ir al detalle.<br>4. Verificar que se muestra un mensaje de error o estado vacío, no un crash.                                  | La app permanece estable, sin ANR ni force close.                           |
 
---
 
## 7. Actividades
 
| ID  | Actividad                                                              | Rol      | Horas | Descripción                                                                                                               |
| :-: | ---------------------------------------------------------------------- | -------- | :---: | ------------------------------------------------------------------------------------------------------------------------- |
| A1  | CP-07: Prueba manual del formato de datos en Album Detail              | PA1      |   1   | Verificar que todos los campos del detalle muestran datos con el formato correcto.                                        |
| A2  | CP-08, CP-09: Pruebas de back-press y rotación en Album Detail         | PA2      |   1   | Validar que el estado se preserva en eventos del sistema Android.                                                         |
| A3  | CP-10, CP-11: Pruebas exploratorias de portada y tracks                | PA1      |   1   | Revisar el comportamiento del placeholder y la lista de tracks con datos reales.                                          |
| A4  | CP-12: Prueba negativa con backend apagado                             | PA2      |   1   | Detener Docker y validar que la app permanece estable al cargar el detalle.                                               |
| A5  | Identificar y priorizar escenarios para automatización                 | PA1      |   1   | Seleccionar los 5 flujos críticos a automatizar (CP-01 a CP-05).                                                          |
| A6  | Configurar archivo de test y clase base de accesibilidad               | PA1      |   1   | Crear `AlbumDetailFragmentTest.kt` y `AccessibilityTestBase.kt`; agregar dependencia `espresso-accessibility`.            |
| A7  | Implementar CP-01: shouldNavigateFromAlbumsCatalogueToAlbumDetail      | PA1      |   1   | Implementar navegación desde catálogo y verificar scrollContent.                                                          |
| A8  | Implementar CP-02, CP-03: nombre, intérpretes y metadatos              | PA1      |   2   | Implementar `albumDetailShouldDisplayNameAndPerformers` y `albumDetailShouldDisplayMetadata`.                             |
| A9  | Implementar CP-04, CP-05: descripción y tracks                         | PA2      |   2   | Implementar `albumDetailShouldDisplayDescription` y `albumDetailShouldDisplayTracksList`.                                 |
| A10 | CP-06: Integrar AccessibilityChecks y ejecutar primera ejecución       | PA1      |   1   | Extender todas las clases de test con `AccessibilityTestBase`; ejecutar suite y analizar fallos de accesibilidad.         |
| A11 | CP-06: Corregir defectos de accesibilidad detectados                   | PA2      |   1   | Agregar `app:navigationContentDescription` en los 4 fragments afectados; verificar segunda ejecución 13/13.               |
| A12 | Ejecutar la suite completa y documentar resultados                     | PA2      |   1   | Correr los 13 tests con accesibilidad activa, capturar screenshots y generar reporte.                                     |
| A13 | Recopilar evidencias y preparar entregable                             | PA1, PA2 |   1   | Consolidar capturas, logs y reporte en `/docs/testing/sprint3/`.                                                          |
 
---
 
## 8. Planeación y distribución del esfuerzo
 
Distribución de actividades a lo largo de los 10 días hábiles del sprint. **P1** y **P2** corresponden a los dos ingenieros del equipo.
 
| Actividad                              | D1  | D2  | D3  | D4  | D5  | D6  | D7  | D8    | D9  | D10 |
| -------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :---: | :-: | :-: |
| A1: Formato de datos manual            | P1  |     |     |     |     |     |     |       |     |     |
| A2: Back-press y rotación              | P2  |     |     |     |     |     |     |       |     |     |
| A3: Explorat. portada y tracks         |     | P1  |     |     |     |     |     |       |     |     |
| A4: Backend apagado                    |     | P2  |     |     |     |     |     |       |     |     |
| A5: Priorizar automatización           |     |     | P1  |     |     |     |     |       |     |     |
| A6: Configurar tests y accesibilidad   |     |     | P1  |     |     |     |     |       |     |     |
| A7: CP-01 navegación                   |     |     |     | P1  |     |     |     |       |     |     |
| A8: CP-02, CP-03 nombre y metadatos    |     |     |     | P1  | P1  |     |     |       |     |     |
| A9: CP-04, CP-05 descripción/tracks    |     |     |     | P2  | P2  |     |     |       |     |     |
| A10: AccessibilityChecks 1ª ejecución  |     |     |     |     |     | P1  |     |       |     |     |
| A11: Correcciones de accesibilidad     |     |     |     |     |     | P2  | P2  |       |     |     |
| A12: Ejecutar suite final              |     |     |     |     |     |     |     | P2    |     |     |
| A13: Recopilar evidencias              |     |     |     |     |     |     |     |       | P1/P2 |   |
 
---
 
## 9. Criterios de aceptación del sprint
 
El sprint de pruebas se considera exitoso si se cumplen todos los siguientes criterios:
 
- **Cobertura funcional:** los 12 casos de prueba (CP-01 a CP-12) fueron ejecutados al menos una vez.
- **Automatización:** los 5 tests Espresso (`shouldNavigateFromAlbumsCatalogueToAlbumDetail`, `albumDetailShouldDisplayNameAndPerformers`, `albumDetailShouldDisplayMetadata`, `albumDetailShouldDisplayDescription`, `albumDetailShouldDisplayTracksList`) pasan al correr la suite.
- **Accesibilidad:** los 13 tests de la suite pasan con `AccessibilityChecks` activos (`setRunChecksFromRootView(true)`), sin ningún fallo de accesibilidad en ninguna pantalla.
- **Regresión:** los tests automatizados de sprints anteriores (`HomeFragmentTest`, `AlbumsCatalogueFragmentTest`, `ArtistsListFragmentTest` y `ArtistDetailFragmentTest`) siguen pasando sin modificaciones.
- **Estabilidad:** no hay bloqueantes (bugs de severidad alta) abiertos en las funcionalidades probadas.
- **Robustez:** la aplicación permanece estable ante eventos del sistema (rotación, back-press) y condiciones adversas (backend no disponible).
- **APK generado:** se genera el APK firmado v3.0.0 instalable como resultado del sprint.
