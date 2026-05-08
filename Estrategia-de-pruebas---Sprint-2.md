# Estrategia de Pruebas · Vinilos App
 
 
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
 
Esta estrategia de pruebas se centra exclusivamente en las funcionalidades implementadas durante el Sprint 2 de la aplicación Vinilos (v2.0.0):
 
- **Listado de Artistas (HU002):** pantalla que consume el endpoint `GET /musicians` del backend BackVynils y presenta la lista de artistas en una grilla de 2 columnas, mostrando foto y nombre.
- **Detalle de Artista (HU003):** pantalla que consume `GET /musicians/{id}` y muestra la información completa: nombre, descripción y álbumes asociados del artista.
- **Navegación Home → Artists List:** flujo desde la pantalla Home hasta el listado de artistas mediante la card "Artists List".
- **Navegación Artists List → Artist Detail:** flujo desde un ítem del listado hasta el detalle completo del artista, y retorno mediante el botón atrás.
### 1.2 Funcionalidades fuera de alcance
 
Las siguientes funcionalidades están planificadas para sprints posteriores y **NO** son parte de esta estrategia:
 
- Detalle de álbum.
- Gestión de coleccionistas.
- Comentarios y ratings.
- Búsqueda y filtros.
_Las funcionalidades del Sprint 1 (Home y Catálogo de Álbumes) ya fueron probadas y no son objeto de esta estrategia, salvo su uso como punto de entrada a los flujos de artistas._
 
### 1.3 Arquitectura objeto de pruebas
 
La aplicación sigue el patrón arquitectónico MVVM con Repository y Service Adapter. Las pruebas cubren el flujo UI → ViewModel → Repository → Service Adapter dentro de la aplicación móvil.
 
La API BackVynils se considera un sistema externo ya certificado, por lo que **NO** es objeto de esta estrategia. Su disponibilidad es un prerequisito, no un elemento a validar.
 
---
 
## 2. Objetivos de las pruebas
 
- **Validar la carga correcta del listado de artistas:** asegurar que la aplicación muestra los datos del backend (nombre, foto) en la grilla de artistas.
- **Validar la carga correcta del detalle de artista:** verificar que al seleccionar un artista se muestran su nombre, descripción y lista de álbumes asociados.
- **Verificar la navegación entre pantallas del flujo de artistas:** confirmar que el usuario puede navegar Home → Artists List → Artist Detail y regresar sin errores ni pérdida de estado.
- **Garantizar el comportamiento ante eventos del sistema:** validar que la aplicación preserva el estado en rotaciones y gestiona correctamente el back-press en las nuevas pantallas.
- **Automatizar los flujos críticos con Espresso:** implementar pruebas instrumentadas que cubran la carga del listado, la navegación al detalle y la visualización de nombre, descripción y álbumes del artista.
- **Garantizar la consistencia visual:** validar que el diseño de las nuevas pantallas cumpla con los principios de Material Design 3 y el prototipo de referencia.
---
 
## 3. Duración de las pruebas
 
- **Fecha de inicio:** _[día inicio sprint 2]_
- **Fecha de finalización:** _[día cierre sprint 2]_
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
|  1  | Validar la carga correcta del listado de artistas                                     | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, End to End   | Emulador Android, Espresso |
|  2  | Validar la carga correcta del detalle de artista                                      | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, End to End   | Emulador Android, Espresso |
|  3  | Verificar la navegación entre pantallas del flujo de artistas                         | Funcional · Caja negra · Positivas            | Aceptación | End to End           | Espresso                   |
|  4  | Garantizar el comportamiento ante eventos del sistema (rotación, back-press)          | Funcional · Caja negra · Positivas, negativas | Aceptación | Manual, Exploratoria | Emulador Android           |
|  5  | Automatizar los flujos críticos con Espresso                                          | Funcional · Caja negra · Positivas, negativas | Sistema    | End to End           | Espresso                   |
|  6  | Garantizar la consistencia visual con Material Design 3                               | No funcional · Caja negra                     | Aceptación | Manual, Exploratoria | Emulador Android           |
 
---
 
## 6. Casos de prueba
 
### 6.1 Tests automatizados implementados
 
Se implementaron **5 pruebas instrumentadas con Espresso**, distribuidas en 2 archivos:
 
- **`ArtistsListFragmentTest.kt`** — 2 tests: navegación desde Home y carga del listado.
- **`ArtistDetailFragmentTest.kt`** — 3 tests: navegación al detalle, nombre/descripción y álbumes.
Los tests acceden a los componentes mediante sus IDs reales: `rvArtists` (RecyclerView del listado), `scrollContent` (contenedor del detalle), `tvName`, `tvDescription` y `tvAlbums`.
 
### 6.2 Tabla de casos de prueba
 
Los casos CP-01 a CP-05 son automatizados. Los casos CP-06 a CP-12 son manuales o exploratorios.
 
| ID    | Descripción                                                  | Tipo / Nombre del test                                     | Pasos                                                                                                                                                                                                              | Resultado esperado                                                      |
| ----- | ------------------------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| CP-01 | Artists List se renderiza y es visible al navegar desde Home | Automatizado<br>`shouldNavigateFromHomeToArtistsList`      | 1. Abrir la app.<br>2. Tocar la card "Artists List".<br>3. Verificar que `rvArtists` está visible.<br>4. Verificar que el título "Artists" aparece en la toolbar.                                                  | `rvArtists` visible y título correcto. Navegación sin crash.            |
| CP-02 | Carga exitosa del listado de artistas                        | Automatizado<br>`artistsListShouldDisplayArtistsWhenLoaded`| 1. Tener BackVynils corriendo (prerequisito).<br>2. Navegar a Artists List.<br>3. Esperar hasta 10s a que `rvArtists` tenga ítems.<br>4. Verificar que contiene al menos 1 artista.                               | La grilla muestra al menos 1 artista.                                   |
| CP-03 | Navegación Artists List → Artist Detail                      | Automatizado<br>`shouldNavigateFromArtistsListToArtistDetail` | 1. Navegar a Artists List.<br>2. Esperar a que carguen los artistas.<br>3. Hacer click en el ítem en posición 0.<br>4. Verificar que `scrollContent` está visible.                                              | La pantalla de detalle se muestra sin crash.                            |
| CP-04 | El detalle muestra nombre y descripción del artista          | Automatizado<br>`artistDetailShouldDisplayNameAndDescription` | 1. Navegar a Artists List.<br>2. Hacer click en el ítem en posición 0.<br>3. Verificar que `tvName` es visible.<br>4. Verificar que `tvDescription` es visible.                                                | `tvName` y `tvDescription` visibles con contenido.                     |
| CP-05 | El detalle muestra la lista de álbumes del artista           | Automatizado<br>`artistDetailShouldDisplayAlbumsList`      | 1. Navegar a Artists List.<br>2. Hacer click en el ítem en posición 0.<br>3. Verificar que `tvAlbums` es visible.                                                                                                  | La sección de álbumes es visible en el detalle.                         |
| CP-06 | Los datos del listado tienen el formato esperado             | Manual                                                     | 1. Abrir Artists List.<br>2. Verificar que cada ítem tiene foto (o placeholder) y nombre no vacío.                                                                                                                 | Todos los ítems cumplen el formato. No aparecen valores como "null".    |
| CP-07 | Back-press desde Artist Detail regresa a Artists List        | Manual                                                     | 1. Navegar a Artists List.<br>2. Tocar un artista.<br>3. Presionar botón atrás.<br>4. Verificar que regresa al listado.                                                                                            | La app regresa a Artists List sin crash.                                |
| CP-08 | Back-press desde Artists List regresa a Home                 | Manual                                                     | 1. Navegar a Artists List desde Home.<br>2. Presionar botón atrás.<br>3. Verificar que regresa a Home con sus elementos intactos.                                                                                  | La app regresa a Home sin crash.                                        |
| CP-09 | Rotación preserva el estado en Artists List                  | Manual                                                     | 1. Cargar Artists List.<br>2. Girar el dispositivo.<br>3. Verificar que la grilla sigue mostrando los mismos artistas sin recargar.                                                                                | Los artistas permanecen visibles sin spinner de recarga.                |
| CP-10 | Rotación preserva el estado en Artist Detail                 | Manual                                                     | 1. Abrir el detalle de un artista.<br>2. Girar el dispositivo.<br>3. Verificar que la información permanece visible.                                                                                               | El detalle permanece visible y completo tras la rotación.               |
| CP-11 | Placeholder aparece mientras carga la foto del artista       | Manual (exploratoria)                                      | 1. Entrar a Artists List con conexión lenta simulada.<br>2. Observar placeholder antes de la foto.<br>3. Verificar que la foto reemplaza el placeholder con fade-in.                                               | El placeholder es visible y se reemplaza suavemente.                   |
| CP-12 | La app no se cae si el backend no está disponible            | Manual (negativa)                                          | 1. Detener el backend BackVynils.<br>2. Navegar a Artists List.<br>3. Verificar que la app muestra error o estado vacío, no un crash.                                                                              | La app permanece estable, sin ANR ni force close.                       |
 
---
 
## 7. Actividades
 
| ID  | Actividad                                                              | Rol      | Horas | Descripción                                                                                                          |
| :-: | ---------------------------------------------------------------------- | -------- | :---: | -------------------------------------------------------------------------------------------------------------------- |
| A1  | CP-06: Prueba manual de carga inicial de Artists List                  | PA1      |   1   | Navegar a Artists List y verificar el formato de los datos (foto, nombre).                                           |
| A2  | CP-07, CP-08: Pruebas de back-press en el flujo de artistas            | PA2      |   1   | Validar que el back-press funciona correctamente en Artist Detail y Artists List.                                    |
| A3  | CP-09, CP-10: Pruebas de rotación en ambas pantallas                   | PA2      |   1   | Verificar que el estado se preserva en rotación en Artists List y Artist Detail.                                     |
| A4  | CP-11, CP-12: Pruebas exploratorias y negativa                         | PA1      |   1   | Revisar placeholders con conexión lenta y validar estabilidad sin backend.                                           |
| A5  | Identificar y priorizar escenarios para automatización                 | PA1      |   1   | Seleccionar los 5 flujos críticos a automatizar (CP-01 a CP-05).                                                     |
| A6  | Configurar nuevos archivos de test en el proyecto                      | PA1      |   1   | Crear `ArtistsListFragmentTest.kt` y `ArtistDetailFragmentTest.kt` en `src/androidTest`.                            |
| A7  | Implementar ArtistsListFragmentTest (CP-01, CP-02)                     | PA1      |   2   | Implementar `shouldNavigateFromHomeToArtistsList` y `artistsListShouldDisplayArtistsWhenLoaded`.                    |
| A8  | Implementar ArtistDetailFragmentTest (CP-03, CP-04, CP-05)             | PA2      |   3   | Implementar `shouldNavigateFromArtistsListToArtistDetail`, `artistDetailShouldDisplayNameAndDescription` y `artistDetailShouldDisplayAlbumsList`. |
| A9  | Ejecutar la suite completa y documentar resultados                     | PA2      |   1   | Correr los 5 tests nuevos + tests del Sprint 1, capturar screenshots y generar reporte.                             |
| A10 | Recopilar evidencias y preparar entregable                             | PA1, PA2 |   1   | Consolidar capturas, logs y reporte en `/docs/testing/sprint2/`.                                                    |
 
---
 
## 8. Planeación y distribución del esfuerzo
 
Distribución de actividades a lo largo de los 10 días hábiles del sprint. **P1** y **P2** corresponden a los dos ingenieros del equipo.
 
| Actividad                   | D1  | D2  | D3  | D4  | D5  | D6  | D7  | D8    | D9  | D10 |
| --------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :---: | :-: | :-: |
| A1: Artists List manual     | P1  |     |     |     |     |     |     |       |     |     |
| A2: Back-press              | P2  |     |     |     |     |     |     |       |     |     |
| A3: Rotación pantallas      |     | P2  |     |     |     |     |     |       |     |     |
| A4: Explorat. y negativa    |     | P1  |     |     |     |     |     |       |     |     |
| A5: Priorizar automat.      |     |     | P1  |     |     |     |     |       |     |     |
| A6: Configurar archivos     |     |     | P1  |     |     |     |     |       |     |     |
| A7: ArtistsListTest         |     |     |     | P1  | P1  |     |     |       |     |     |
| A8: ArtistDetailTest        |     |     |     | P2  | P2  | P2  |     |       |     |     |
| A9: Ejecutar suite          |     |     |     |     |     |     | P2  |       |     |     |
| A10: Recopilar evidencias   |     |     |     |     |     |     |     | P1/P2 |     |     |
 
---
 
## 9. Criterios de aceptación del sprint
 
El sprint de pruebas se considera exitoso si se cumplen todos los siguientes criterios:
 
- **Cobertura funcional:** los 12 casos de prueba (CP-01 a CP-12) fueron ejecutados al menos una vez.
- **Automatización:** los 5 tests Espresso (`shouldNavigateFromHomeToArtistsList`, `artistsListShouldDisplayArtistsWhenLoaded`, `shouldNavigateFromArtistsListToArtistDetail`, `artistDetailShouldDisplayNameAndDescription`, `artistDetailShouldDisplayAlbumsList`) pasan al correr la suite.
- **Regresión:** los tests automatizados del Sprint 1 (`HomeFragmentTest` y `AlbumsCatalogueFragmentTest`) siguen pasando sin modificaciones.
- **Estabilidad:** no hay bloqueantes (bugs de severidad alta) abiertos en las funcionalidades probadas.
- **Robustez:** la aplicación permanece estable ante eventos del sistema (rotación, back-press) y condiciones adversas (backend no disponible).
- **Evidencias:** se cuenta con capturas, logs y reporte consolidado en `/docs/testing/sprint2/`.
- **APK generado:** se genera el APK firmado v2.0.0 instalable como resultado del sprint.