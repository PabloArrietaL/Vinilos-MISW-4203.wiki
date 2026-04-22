# Estrategia de Pruebas - Sprint 1

<html><head></head><body><h1>Estrategia de Pruebas · Vinilos App</h1>
<blockquote>
<p>Sprint 1 · HU001 Catálogo de Álbumes</p>
</blockquote>
<h2>Tabla de contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#1-alcance-de-las-pruebas">Alcance de las pruebas</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#2-objetivos-de-las-pruebas">Objetivos de las pruebas</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#3-duraci%C3%B3n-de-las-pruebas">Duración de las pruebas</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#4-presupuesto-de-pruebas">Presupuesto de pruebas</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#5-tnt-t%C3%A9cnicas-niveles-y-tipos-de-pruebas">TNT (Técnicas, Niveles y Tipos) de pruebas</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#6-casos-de-prueba">Casos de prueba</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#7-actividades">Actividades</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#8-planeaci%C3%B3n-y-distribuci%C3%B3n-del-esfuerzo">Planeación y distribución del esfuerzo</a></li>
<li><a href="https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#9-criterios-de-aceptaci%C3%B3n-del-sprint">Criterios de aceptación del sprint</a></li>
</ol>
<hr>
<h2>1. Alcance de las pruebas</h2>
<h3>1.1 Funcionalidades cubiertas</h3>
<p>Esta estrategia de pruebas se centra exclusivamente en las funcionalidades implementadas durante el Sprint 1 de la aplicación Vinilos:</p>
<ul>
<li><strong>Pantalla Home:</strong> punto de entrada de la aplicación. Muestra el nombre de la aplicación y dos accesos principales: "Albums Catalogue" y "Artists List".</li>
<li><strong>Catálogo de Álbumes (HU001):</strong> pantalla que consume el endpoint <code>GET /albums</code> del backend BackVynils y presenta la lista de álbumes en una grilla de 2 columnas, mostrando portada, título, artista principal y año de publicación.</li>
<li><strong>Navegación entre ambas pantallas:</strong> flujo Home → Albums Catalogue y retorno mediante el botón atrás del sistema o la toolbar.</li>
</ul>
<h3>1.2 Funcionalidades fuera de alcance</h3>
<p>Las siguientes funcionalidades están planificadas para sprints posteriores y <strong>NO</strong> son parte de esta estrategia:</p>
<ul>
<li>Detalle de álbum.</li>
<li>Listado y detalle de artistas.</li>
<li>Búsqueda y filtros.</li>
<li>Gestión de coleccionistas.</li>
<li>Comentarios y ratings.</li>
</ul>
<h3>1.3 Arquitectura objeto de pruebas</h3>
<p>La aplicación sigue el patrón arquitectónico MVVM con Repository y Service Adapter. Las pruebas deben cubrir el flujo completo UI → ViewModel → Repository → Service Adapter dentro de la aplicación móvil, validando que los datos se consuman y se muestren correctamente.</p>
<p>La API BackVynils se considera un sistema externo ya certificado, por lo que <strong>NO</strong> es objeto de esta estrategia de pruebas. Se asume que el backend está disponible y responde correctamente durante la ejecución de los casos de prueba; su disponibilidad es un prerequisito, no un elemento a validar.</p>
<hr>
<h2>2. Objetivos de las pruebas</h2>
<ul>
<li><strong>Validar la carga correcta del catálogo de álbumes:</strong> asegurar que la aplicación muestra correctamente los datos provenientes del backend (título, artista, portada, año) en la grilla del catálogo.</li>
<li><strong>Verificar la navegación entre Home y Albums Catalogue:</strong> confirmar que el usuario puede moverse entre ambas pantallas sin errores, caídas ni pérdida de estado.</li>
<li><strong>Garantizar el correcto comportamiento ante eventos del sistema:</strong> validar que la aplicación preserva el estado en rotaciones, gestiona correctamente el back-press y se comporta bien ante condiciones adversas (pérdida de conexión, respuestas lentas).</li>
<li><strong>Automatizar los flujos críticos con Espresso:</strong> implementar pruebas instrumentadas que cubran la carga de la lista y la navegación, permitiendo validación repetible en cada entrega.</li>
<li><strong>Garantizar la consistencia visual:</strong> validar que el diseño de las pantallas cumpla con los principios de Material Design 3 y el prototipo de referencia.</li>
</ul>
<hr>
<h2>3. Duración de las pruebas</h2>
<ul>
<li><strong>Fecha de inicio:</strong> <em>[día inicio del sprint de pruebas]</em></li>
<li><strong>Fecha de finalización:</strong> <em>[día cierre del sprint]</em></li>
<li><strong>Duración total:</strong> 2 semanas</li>
</ul>
<hr>
<h2>4. Presupuesto de pruebas</h2>
<h3>4.1 Recursos humanos</h3>

Código | Recurso | Dedicación semanal (h) | Dedicación total (h)
-- | -- | -- | --
PA1 | Ingeniero de software 1 (equipo) | 4 | 8
PA2 | Ingeniero de software 2 (equipo) | 4 | 8


<hr>
<h2>9. Criterios de aceptación del sprint</h2>
<p>El sprint de pruebas se considera exitoso si se cumplen todos los siguientes criterios:</p>
<ul>
<li><strong>Cobertura funcional:</strong> los 10 casos de prueba (CP-01 a CP-10) fueron ejecutados al menos una vez.</li>
<li><strong>Automatización:</strong> los casos CP-01, CP-02 y CP-03 están automatizados con Espresso y pasan al correr la suite.</li>
<li><strong>Estabilidad:</strong> no hay bloqueantes (bugs de severidad alta) abiertos en las funcionalidades probadas.</li>
<li><strong>Robustez:</strong> la aplicación permanece estable ante eventos del sistema (rotación, back-press) y condiciones adversas (backend no disponible).</li>
<li><strong>Evidencias:</strong> se cuenta con capturas, logs y reporte consolidado en <code>/docs/testing/</code>.</li>
<li><strong>APK generado:</strong> se genera un APK firmado instalable como resultado del sprint.</li>
</ul></body></html># Estrategia de Pruebas · Vinilos App

> Sprint 1 · HU001 Catálogo de Álbumes

## Tabla de contenido

1. [[Alcance de las pruebas](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#1-alcance-de-las-pruebas)](#1-alcance-de-las-pruebas)
2. [[Objetivos de las pruebas](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#2-objetivos-de-las-pruebas)](#2-objetivos-de-las-pruebas)
3. [[Duración de las pruebas](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#3-duraci%C3%B3n-de-las-pruebas)](#3-duración-de-las-pruebas)
4. [[Presupuesto de pruebas](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#4-presupuesto-de-pruebas)](#4-presupuesto-de-pruebas)
5. [[TNT (Técnicas, Niveles y Tipos) de pruebas](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#5-tnt-t%C3%A9cnicas-niveles-y-tipos-de-pruebas)](#5-tnt-técnicas-niveles-y-tipos-de-pruebas)
6. [[Casos de prueba](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#6-casos-de-prueba)](#6-casos-de-prueba)
7. [[Actividades](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#7-actividades)](#7-actividades)
8. [[Planeación y distribución del esfuerzo](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#8-planeaci%C3%B3n-y-distribuci%C3%B3n-del-esfuerzo)](#8-planeación-y-distribución-del-esfuerzo)
9. [[Criterios de aceptación del sprint](https://claude.ai/chat/4d0d579c-3064-45b7-a49d-3d6d22c315c4#9-criterios-de-aceptaci%C3%B3n-del-sprint)](#9-criterios-de-aceptación-del-sprint)

---

## 1. Alcance de las pruebas

### 1.1 Funcionalidades cubiertas

Esta estrategia de pruebas se centra exclusivamente en las funcionalidades implementadas durante el Sprint 1 de la aplicación Vinilos:

- **Pantalla Home:** punto de entrada de la aplicación. Muestra el nombre de la aplicación y dos accesos principales: "Albums Catalogue" y "Artists List".
- **Catálogo de Álbumes (HU001):** pantalla que consume el endpoint `GET /albums` del backend BackVynils y presenta la lista de álbumes en una grilla de 2 columnas, mostrando portada, título, artista principal y año de publicación.
- **Navegación entre ambas pantallas:** flujo Home → Albums Catalogue y retorno mediante el botón atrás del sistema o la toolbar.

### 1.2 Funcionalidades fuera de alcance

Las siguientes funcionalidades están planificadas para sprints posteriores y **NO** son parte de esta estrategia:

- Detalle de álbum.
- Listado y detalle de artistas.
- Búsqueda y filtros.
- Gestión de coleccionistas.
- Comentarios y ratings.

### 1.3 Arquitectura objeto de pruebas

La aplicación sigue el patrón arquitectónico MVVM con Repository y Service Adapter. Las pruebas deben cubrir el flujo completo UI → ViewModel → Repository → Service Adapter dentro de la aplicación móvil, validando que los datos se consuman y se muestren correctamente.

La API BackVynils se considera un sistema externo ya certificado, por lo que **NO** es objeto de esta estrategia de pruebas. Se asume que el backend está disponible y responde correctamente durante la ejecución de los casos de prueba; su disponibilidad es un prerequisito, no un elemento a validar.

---

## 2. Objetivos de las pruebas

- **Validar la carga correcta del catálogo de álbumes:** asegurar que la aplicación muestra correctamente los datos provenientes del backend (título, artista, portada, año) en la grilla del catálogo.
- **Verificar la navegación entre Home y Albums Catalogue:** confirmar que el usuario puede moverse entre ambas pantallas sin errores, caídas ni pérdida de estado.
- **Garantizar el correcto comportamiento ante eventos del sistema:** validar que la aplicación preserva el estado en rotaciones, gestiona correctamente el back-press y se comporta bien ante condiciones adversas (pérdida de conexión, respuestas lentas).
- **Automatizar los flujos críticos con Espresso:** implementar pruebas instrumentadas que cubran la carga de la lista y la navegación, permitiendo validación repetible en cada entrega.
- **Garantizar la consistencia visual:** validar que el diseño de las pantallas cumpla con los principios de Material Design 3 y el prototipo de referencia.

---

## 3. Duración de las pruebas

- **Fecha de inicio:** _[día inicio del sprint de pruebas]_
- **Fecha de finalización:** _[día cierre del sprint]_
- **Duración total:** 2 semanas

---

## 4. Presupuesto de pruebas

### 4.1 Recursos humanos

| Código | Recurso                          | Dedicación semanal (h) | Dedicación total (h) |
| :----: | -------------------------------- | :--------------------: | :------------------: |
| PA1    | Ingeniero de software 1 (equipo) |           4            |          8           |
| PA2    | Ingeniero de software 2 (equipo) |           4            |          8           |

### 4.2 Recursos computacionales

| Recurso              | Descripción                                                        | Costo                                  | Justificación                                                                                                                                                                                |
| -------------------- | ------------------------------------------------------------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Almacenamiento local | Disco local para artefactos de prueba                              | Sin costo adicional                    | Centralizar logs, capturas de pantalla y evidencias generadas durante la ejecución de pruebas, sin depender de servicios externos.                                                           |
| Docker               | Contenedores para levantar el backend BackVynils como prerequisito | Sin costo: recursos locales            | Permite levantar el backend BackVynils (sistema externo ya certificado) en un entorno aislado y reproducible, garantizando que ambos ingenieros ejecuten las pruebas contra una fuente de datos consistente. |
| Máquinas locales     | PCs personales de cada ingeniero                                   | Sin costo (equipos personales)         | Cada ingeniero ejecuta pruebas en su máquina: suite de Espresso en emulador y pruebas manuales sobre la aplicación.                                                                          |
| Android Emulator     | Emulador Medium Phone API 36                                       | Sin costo (incluido en Android Studio) | Replica un dispositivo Android físico para ejecutar pruebas E2E del frontend sin necesidad de hardware adicional.                                                                            |

En esta iteración no se incurre en costos económicos asociados a servicios en la nube: todas las actividades de prueba se realizan localmente. Al no depender de servicios externos como AWS, se garantiza control total del entorno de pruebas y se eliminan gastos operativos.

### 4.3 Recursos económicos para contratación

Para esta iteración no se cuenta con recursos económicos destinados a la contratación de servicios computacionales o personal externo. Todo el trabajo lo realizan los dos ingenieros del equipo con infraestructura local.

---

## 5. TNT (Técnicas, Niveles y Tipos) de pruebas

La siguiente tabla presenta la correspondencia entre los objetivos de prueba y las técnicas, niveles, tipos y herramientas que se aplicarán para cada uno.

| ID  | Objetivo                                                                           | Tipo                                          | Nivel       | Técnica              | Herramientas              |
| :-: | ---------------------------------------------------------------------------------- | --------------------------------------------- | ----------- | -------------------- | ------------------------- |
|  1  | Validar la carga correcta del catálogo de álbumes                                  | Funcional · Caja negra · Positivas, negativas | Aceptación  | Manual, End to End   | Emulador Android, Espresso |
|  2  | Verificar la navegación entre Home y Albums Catalogue                              | Funcional · Caja negra · Positivas            | Aceptación  | End to End           | Espresso                   |
|  3  | Garantizar el comportamiento ante eventos del sistema (rotación, back-press, errores) | Funcional · Caja negra · Positivas, negativas | Aceptación  | Manual, Exploratoria | Emulador Android           |
|  4  | Automatizar los flujos críticos con Espresso                                       | Funcional · Caja negra · Positivas, negativas | Sistema     | End to End           | Espresso                   |
|  5  | Garantizar la consistencia visual con Material Design 3                            | No funcional · Caja negra                     | Aceptación  | Manual, Exploratoria | Emulador Android           |

---

## 6. Casos de prueba

Se definen los casos de prueba que serán ejecutados durante el sprint, cubriendo tanto pruebas manuales como automatizadas. Cada caso está ligado a un objetivo de la sección 5 y a una actividad concreta de la sección 7.

| ID     | Descripción                                                   | Tipo                   | Pasos                                                                                                                                                                                                                  | Resultado esperado                                                       |
| ------ | ------------------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| CP-01  | Home se renderiza correctamente al abrir la app               | Automatizado (Espresso) | 1. Abrir la aplicación.<br>2. Verificar que el título "Vinilos" y el subtítulo son visibles.<br>3. Verificar que las cards "Albums Catalogue" y "Artists List" están presentes.                                        | Las tres aserciones pasan sin errores.                                   |
| CP-02  | Carga exitosa del catálogo de álbumes                         | Automatizado (Espresso) | 1. Tener BackVynils corriendo (prerequisito).<br>2. Abrir la app, tocar "Albums Catalogue".<br>3. Esperar a que desaparezca el progress indicator.<br>4. Verificar que el RecyclerView contiene al menos 1 álbum con título visible. | La grilla muestra al menos 1 álbum con título y subtítulo visibles.      |
| CP-03  | Navegación Home → Albums Catalogue                            | Automatizado (Espresso) | 1. En Home, tocar la card "Albums Catalogue".<br>2. Verificar que la toolbar muestra el título "Albums".<br>3. Verificar que el RecyclerView está presente.                                                            | La navegación ocurre sin crash y se muestra el título correcto.          |
| CP-04  | Los datos mostrados tienen el formato esperado                | Manual                 | 1. Abrir Albums Catalogue.<br>2. Verificar que cada ítem de la grilla tiene: portada (imagen o placeholder), título no vacío, y línea "Artista, Año" con año de 4 dígitos.                                             | Todos los ítems cumplen el formato. No aparecen valores como "null" o "undefined". |
| CP-05  | Navegación con back-press preserva el estado de Home          | Manual                 | 1. Entrar a Albums Catalogue desde Home.<br>2. Presionar botón atrás del sistema.<br>3. Verificar que regresa a Home con sus elementos intactos.                                                                       | La app regresa a Home sin crash y el estado de Home se preserva.         |
| CP-06  | Estado de carga se muestra mientras llegan los datos          | Manual                 | 1. Entrar a Albums Catalogue.<br>2. Observar que aparece el progress indicator al inicio.<br>3. Verificar que el indicator desaparece cuando la grilla está lista.                                                     | El progress indicator es visible durante la carga y se oculta al completarse. |
| CP-07  | Rotación de pantalla preserva el estado del catálogo          | Manual                 | 1. Cargar Albums Catalogue.<br>2. Girar el dispositivo.<br>3. Verificar que la grilla sigue mostrando los mismos álbumes sin volver a cargar desde el backend.                                                         | Los álbumes permanecen visibles sin spinner de recarga.                  |
| CP-08  | Grilla de 2 columnas se mantiene en distintas resoluciones    | Manual (exploratoria)  | 1. Abrir Albums Catalogue en emulador Medium Phone (API 36).<br>2. Repetir en emulador Pixel 3a (API 30).<br>3. Verificar que la grilla siempre muestra 2 columnas.                                                    | En ambas resoluciones la grilla conserva 2 columnas y los ítems son legibles. |
| CP-09  | Placeholder gris aparece mientras carga la imagen             | Manual (exploratoria)  | 1. Entrar a Albums Catalogue con conexión lenta simulada.<br>2. Observar que cada celda muestra placeholder gris antes de la imagen.<br>3. Verificar que la imagen reemplaza el placeholder con fade-in.               | El placeholder es visible y se reemplaza suavemente.                     |
| CP-10  | La app no se cae cuando el backend no está disponible         | Manual (negativa)      | 1. Detener el backend BackVynils.<br>2. Abrir la app y entrar a Albums Catalogue.<br>3. Verificar que se muestra un mensaje de error o estado vacío, no un crash.                                                      | La app permanece estable, sin ANR ni force close.                        |

---

## 7. Actividades

A continuación se describen las actividades concretas que ejecutará el equipo durante el sprint, indicando responsable y tiempo estimado. La suma de horas representa dedicación total, distribuida en varios días.

| ID  | Actividad                                                                        | Rol      | Horas | Descripción                                                                                                                           |
| :-: | -------------------------------------------------------------------------------- | -------- | :---: | ------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | CP-01: Ejecutar prueba manual de carga inicial de Home                           | PA1      |   1   | Abrir la app en emulador y verificar los elementos visuales de Home.                                                                  |
| A2  | CP-02, CP-03: Ejecutar prueba manual de carga y navegación Home → Albums Catalogue | PA2    |   1   | Validar manualmente el flujo principal antes de automatizarlo.                                                                        |
| A3  | CP-04, CP-06: Validar formato de datos y estado de carga                         | PA2      |   1   | Revisar el formato de los ítems del catálogo y el comportamiento del progress indicator.                                              |
| A4  | CP-05, CP-07: Pruebas de back-press y rotación                                   | PA2      |   1   | Validar que el estado se preserva en eventos del sistema Android.                                                                     |
| A5  | CP-08, CP-09: Pruebas exploratorias de consistencia visual                       | PA1      |   1   | Revisar la app en diferentes resoluciones y observar el comportamiento de placeholders.                                               |
| A6  | CP-10: Prueba negativa con backend apagado                                       | PA1      |   1   | Detener Docker y validar que la app permanece estable sin ANR ni crash.                                                               |
| A7  | Identificar y priorizar escenarios para automatización                           | PA1      |   1   | Seleccionar de los casos de prueba cuáles se automatizan con Espresso (priorizando CP-01, CP-02, CP-03).                              |
| A8  | Configurar dependencias Espresso en el proyecto                                  | PA1      |   1   | Agregar librerías de fragment-testing, navigation-testing, espresso-contrib al libs.versions.toml y build.gradle.                     |
| A9  | Implementar HomeFragmentTest (CP-01)                                             | PA1      |   2   | Escribir las aserciones sobre los elementos visibles de Home usando Espresso.                                                         |
| A10 | Implementar AlbumsCatalogueFragmentTest (CP-02, CP-03)                           | PA2      |   3   | Escribir las pruebas de carga del catálogo y navegación desde Home, incluyendo esperas hasta que el progress indicator desaparezca.   |
| A11 | Ejecutar la suite automatizada y documentar resultados                           | PA2      |   1   | Correr los tests, capturar screenshots de éxito y generar reporte.                                                                    |
| A12 | Recopilar evidencias y preparar entregable                                       | PA1, PA2 |   1   | Consolidar capturas, logs y reporte final en carpeta `/docs/testing/`.                                                                |

---

## 8. Planeación y distribución del esfuerzo

El siguiente diagrama de Gantt muestra la distribución de actividades a lo largo de los 10 días hábiles del sprint de pruebas. **P1** y **P2** corresponden a los dos ingenieros del equipo.

| Actividad                     | D1  | D2  | D3  | D4  | D5  | D6  | D7  | D8  | D9    | D10 |
| ----------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :---: | :-: |
| A1: Home manual               | P1  |     |     |     |     |     |     |     |       |     |
| A2: Home → Catálogo manual    | P2  |     |     |     |     |     |     |     |       |     |
| A3: Formato datos y carga     |     | P2  |     |     |     |     |     |     |       |     |
| A4: Back-press, rotación      |     |     | P2  |     |     |     |     |     |       |     |
| A5: Exploratorias visual      |     | P1  |     |     |     |     |     |     |       |     |
| A6: Backend apagado           |     |     | P1  |     |     |     |     |     |       |     |
| A7: Priorizar automat.        |     |     |     | P1  |     |     |     |     |       |     |
| A8: Configurar Espresso       |     |     |     | P1  |     |     |     |     |       |     |
| A9: HomeFragmentTest          |     |     |     |     | P1  | P1  |     |     |       |     |
| A10: CatalogueFragmentTest    |     |     |     |     | P2  | P2  | P2  |     |       |     |
| A11: Ejecutar suite           |     |     |     |     |     |     |     | P2  |       |     |
| A12: Recopilar evidencias     |     |     |     |     |     |     |     |     | P1/P2 |     |

---

## 9. Criterios de aceptación del sprint

El sprint de pruebas se considera exitoso si se cumplen todos los siguientes criterios:

- **Cobertura funcional:** los 10 casos de prueba (CP-01 a CP-10) fueron ejecutados al menos una vez.
- **Automatización:** los casos CP-01, CP-02 y CP-03 están automatizados con Espresso y pasan al correr la suite.
- **Estabilidad:** no hay bloqueantes (bugs de severidad alta) abiertos en las funcionalidades probadas.
- **Robustez:** la aplicación permanece estable ante eventos del sistema (rotación, back-press) y condiciones adversas (backend no disponible).
- **Evidencias:** se cuenta con capturas, logs y reporte consolidado en `/docs/testing/`.
- **APK generado:** se genera un APK firmado instalable como resultado del sprint.