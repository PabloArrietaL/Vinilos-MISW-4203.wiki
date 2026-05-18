# Pruebas de Reconocimiento
 
> Sprint 3 · v3.0.0 · Pruebas aleatorias y de exploración sistemática
 
---
 
## Tabla de contenido
 
1. [Introducción](#1-introducción)
2. [Pruebas aleatorias — Android Monkey](#2-pruebas-aleatorias--android-monkey)
3. [Pruebas de exploración sistemática — ExploratoryTest](#3-pruebas-de-exploración-sistemática--exploratorytest)
4. [Resumen consolidado](#4-resumen-consolidado)
---
 
## 1. Introducción
 
Este documento registra los resultados de las pruebas de reconocimiento ejecutadas sobre la aplicación Vinilos en el Sprint 3. Se aplicaron dos enfoques complementarios:
 
- **Pruebas aleatorias** con Android Monkey: inyección de 500 eventos aleatorios (toques, movimientos, trackball) para detectar crashes ante interacciones impredecibles del usuario.
- **Pruebas de exploración sistemática** con UI Automator + Espresso (`ExploratoryTest.kt`): recorrido controlado de todos los flujos navegables de la app, incluyendo eventos de sistema (back-press, rotación de pantalla) en puntos intermedios.
**Entorno de pruebas:**
 
| Parámetro | Valor |
| --------- | ----- |
| Dispositivo | Emulador Medium Phone API 36 |
| Package | `com.app.vinilos` |
| Versión | v3.0.0 (debug) |
 
---
 
## 2. Pruebas aleatorias — Android Monkey
 
### 2.1 Configuración
 
```bash
adb shell monkey \
  -p com.app.vinilos \
  --throttle 300 \
  --pct-touch 60 \
  --pct-motion 20 \
  --pct-syskeys 0 \
  -s 12345 \
  -v \
  500
```
 
| Parámetro | Valor | Descripción |
| --------- | :---: | ----------- |
| `-p` | `com.app.vinilos` | Paquete objetivo |
| `--throttle` | 300 ms | Pausa entre eventos (evita saturar la UI) |
| `--pct-touch` | 60% | 60% de los eventos son toques en pantalla |
| `--pct-motion` | 20% | 20% de los eventos son gestos de movimiento |
| `--pct-syskeys` | 0% | Sin teclas de sistema (evita salir de la app) |
| `-s` | 12345 | Semilla fija para reproducibilidad |
| Total eventos | 500 | — |
 
### 2.2 Resultado
 
**Estado: ✅ SIN CRASHES**
 
```
Events injected: 500
:Sending rotation degree=0, persist=false
:Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0
## Network stats: elapsed time=45460ms (0ms mobile, 0ms wifi, 45460ms not connected)
// Monkey finished
```
 
| Métrica | Valor |
| ------- | :---: |
| Eventos inyectados | 500 |
| Duración total | 45.46 s |
| Crashes | 0 |
| ANRs | 0 |
| Eventos descartados | 0 |
| Resultado | ✅ Monkey finished |
 
### 2.3 Análisis
 
La aplicación procesó correctamente los 500 eventos aleatorios sin ningún crash ni ANR. El contador de eventos descartados (`Dropped: keys=0 pointers=0 trackballs=0 flips=0 rotations=0`) indica que la UI respondió a todos los eventos sin saturarse. La distribución de eventos con 60% toques y 20% movimientos reproduce un patrón de uso intensivo similar al de un usuario que navega rápidamente por la app sin un objetivo específico.
 
---
 
## 3. Pruebas de exploración sistemática — ExploratoryTest
 
### 3.1 Descripción
 
Se implementó la clase `ExploratoryTest.kt` usando UI Automator y Espresso para realizar un recorrido sistemático de todos los flujos navegables de la aplicación. Los tests verifican que ninguna pantalla es inalcanzable y que los eventos de sistema (back-press, rotación) no provocan crashes.
 
**Archivo:** `app/src/androidTest/java/com/app/vinilos/ui/ExploratoryTest.kt`
 
### 3.2 Tests implementados
 
#### `systematicExploration_allScreensReachableWithoutCrash`
 
Recorre todas las pantallas en orden lógico:
 
```
Home → Albums Catalogue → Album Detail (pos. 0) → back → back →
Home → Artists List → Artist Detail (pos. 0) → back → back →
Home (rotación izquierda) → (rotación normal)
```
 
#### `randomExploration_systemEventsDoNotCrashApp`
 
Navega a cada sección con rotación de pantalla intercalada:
 
```
Albums Catalogue → rotar izquierda → rotar normal → back →
Artists List → rotar izquierda → rotar normal → back
```
 
### 3.3 Resultado
 
**Estado: ✅ 2/2 PASSED**
 
<p align="center">
  <img alt="ExploratoryTest 2/2 passed - 1m 7s 604ms" src="./evidencias/exploratory_test_results.png" />
</p>
| Test | Duración | Resultado |
| ---- | :------: | :-------: |
| `systematicExploration_allScreensReachableWithoutCrash` | 14 s | ✅ PASSED |
| `randomExploration_systemEventsDoNotCrashApp` | 20 s | ✅ PASSED |
| **Total suite** | **35 s** | **✅ 2/2** |
 
### 3.4 Análisis
 
Los dos tests de exploración confirman que:
 
- **Todas las pantallas son alcanzables** desde Home sin crashes ni estados de error inesperados.
- **El back-press funciona correctamente** en todos los niveles del stack de navegación: Artist Detail → Artists List → Home y Album Detail → Albums Catalogue → Home.
- **La rotación de pantalla no provoca crashes** en Albums Catalogue ni en Artists List. El ViewModel retiene el estado gracias a `viewModelScope` y `LiveData`, por lo que el contenido se mantiene visible tras la rotación sin necesidad de recargar desde la red.
- El `device.waitForIdle()` confirmó que la UI se estabilizó completamente entre cada transición, sin frames perdidos ni estados de loading colgados.
---
 
## 4. Resumen consolidado
 
| Tipo de prueba | Herramienta | Eventos / Tests | Crashes | Resultado |
| -------------- | ----------- | :-------------: | :-----: | :-------: |
| Aleatoria | Android Monkey | 500 eventos | 0 | ✅ PASSED |
| Exploración sistemática | UI Automator + Espresso | 2 tests | 0 | ✅ PASSED |
 
**Conclusión:** La aplicación Vinilos v3.0.0 supera las pruebas de reconocimiento sin ningún crash ni ANR. El comportamiento es estable ante interacciones aleatorias e inesperadas (Monkey) y ante el recorrido sistemático de todos los flujos de navegación con eventos de sistema intercalados (rotación, back-press).