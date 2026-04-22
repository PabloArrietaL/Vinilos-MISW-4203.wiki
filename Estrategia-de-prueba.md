# Estrategia de Pruebas - Sprint 1

Este documento detalla la estrategia de pruebas para las funcionalidades implementadas en el Sprint 1 de la aplicación Vinilos.

---

## 1. Alcance de las pruebas

### 1.1 Funcionalidades cubiertas
* **Pantalla Home:** Punto de entrada de la aplicación. Muestra el nombre de la aplicación y dos accesos principales: “Albums Catalogue” y “Artists List”.
* **Catálogo de Álbumes (HU001):** Pantalla que consume el endpoint `GET /albums` del backend BackVynils y presenta la lista de álbumes en una grilla de 2 columnas, mostrando portada, título, artista principal y año de publicación.
* **Navegación entre ambas pantallas:** Flujo Home → Albums Catalogue y retorno mediante el botón atrás del sistema o la toolbar.

### 1.2 Funcionalidades fuera de alcance
* Detalle de álbum.
* Listado y detalle de artistas.
* Búsqueda y filtros.
* Gestión de coleccionistas.
* Comentarios y ratings.

### 1.3 Arquitectura objeto de pruebas
La aplicación sigue el patrón arquitectónico **MVVM con Repository y Service Adapter**. Las pruebas cubren el flujo completo UI → ViewModel → Repository → Service Adapter. La API BackVynils se considera un sistema externo ya certificado.

---

## 2. Tipos de pruebas y herramientas

| Tipo de prueba | Técnica | Herramienta |
| :--- | :--- | :--- |
| **Pruebas de interfaz (UI)** | Manual / Exploratoria | Dispositivo físico / Emulador |
| **Pruebas funcionales** | Caja negra basada en casos de prueba | Android Toolset |
| **Pruebas de regresión** | Automatización de pruebas de UI | **Espresso** |
| **Pruebas de robustez** | Stress / Monkey testing | ADB Monkey |

---

## 3. Casos de prueba (CP)

| ID | Escenario | Resultado esperado |
| :--- | :--- | :--- |
| **CP-01** | Carga inicial del catálogo | Al entrar, se visualizan los álbumes en grilla de 2 columnas. |
| **CP-02** | Navegación Home -> Catálogo | Al pulsar "Albums Catalogue", se abre la pantalla de lista. |
| **CP-03** | Navegación de retorno | El botón físico atrás o la flecha de la toolbar regresan al Home. |
| **CP-04** | Formato de datos en catálogo | Cada item muestra: portada, título, artista y año. |
| **CP-05** | Estado de carga (Loading) | Se visualiza un indicador de carga mientras la API responde. |
| **CP-06** | Manejo de error de red | Si el backend falla, se muestra un mensaje de error o estado vacío. |
| **CP-07** | Persistencia de estado (Rotación) | La lista no se pierde ni se reinicia al rotar la pantalla. |
| **CP-08** | Navegación a pantalla vacía | El botón "Artists List" debe llevar a una pantalla en construcción o vacía. |
| **CP-09** | Back-press desde Home | Pulsar "Atrás" en el Home debe minimizar o cerrar la aplicación. |
| **CP-10** | Robustez con ADB Monkey | La aplicación no debe cerrarse inesperadamente ante eventos aleatorios. |

---

## 4. Planeación y distribución del esfuerzo

Distribución de actividades durante los 10 días del sprint (P1 y P2 corresponden a los dos ingenieros):

| Actividad | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A1: Home manual | P1 | | | | | | | | | |
| A2: Home→Catálogo manual | P2 | | | | | | | | | |
| A3: Formato datos y carga | | P2 | | | | | | | | |
| A4: Back-press, rotación | | | P2 | | | | | | | |
| A5: Exploratorias visual | | P1 | | | | | | | | |
| A6: Backend apagado | | | P1 | | | | | | | |
| A7: Priorizar automat. | | | | | P1 | | | | | |
| A8: Configurar Espresso | | | | | P1 | | | | | |
| A9: HomeFragmentTest | | | | | | P1 | P1 | | | |
| A10: CatalogueFragmentTest | | | | | | P2 | P2 | P2 | | |
| A11: Ejecutar suite | | | | | | | | | P2 | |
| A12: Recopilar evidencias | | | | | | | | | | P1/P2 |

---

## 5. Criterios de aceptación del sprint
1. **Cobertura funcional:** Los 10 casos de prueba (CP-01 a CP-10) fueron ejecutados al menos una vez.
2. **Automatización:** Los casos CP-01, CP-02 y CP-03 están automatizados con Espresso y pasan al correr la suite.
3. **Estabilidad:** No existen defectos críticos o "blockers" abiertos (Crashes).

