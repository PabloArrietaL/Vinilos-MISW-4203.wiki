# Bitácora Semana 3: Definición Técnica y Arquitectura

**Fecha:** 13 de abril de 2026  
**Hora:** 7:00 PM - 8:15 PM  
**Participantes:**
* Pablo Arrieta
* Tales Losada

---

## 1. Objetivo de la reunión
Definir los lineamientos técnicos del proyecto, incluyendo el patrón de arquitectura, los patrones de diseño para la gestión de datos y la estrategia de ramificación en Git para el inicio de la fase de desarrollo.

## 2. Puntos tratados
En esta sesión se establecieron los pilares técnicos para el inicio de la construcción de la app:

* **Arquitectura:** Se confirma el uso de **MVVM (Model-View-ViewModel)** para separar la lógica de negocio de la UI.
* **Patrones de Datos:** Implementación del patrón **Repository** como fuente única de verdad y **Service Adapter** para el consumo de la API REST.
* **Gestión de Versiones:** Adopción estricta de **Gitflow** (ramas feature, develop y main).
* **Entorno Local:** Configuración del backend mediante **Docker** utilizando el repositorio de BackVynils.

## 3. Acuerdos alcanzados
* Toda nueva funcionalidad debe nacer de una rama `feature/` y ser integrada a `develop` mediante Pull Request.
* Uso de Kotlin como lenguaje principal bajo los estándares de Google.
* Las pruebas de integración con la API se realizarán sobre el contenedor de Docker local.

## 4. Tareas Asignadas
- [x] Configuración del README con instrucciones de Docker (Pablo Arrieta).
- [ ] Creación del esqueleto del proyecto en Android Studio con carpetas MVVM (Pablo Arrieta).
- [ ] Documentación de contratos de la API para los Adapters (Tales Losada).
- [ ] Mapeo de modelos de datos para HU01 y HU02 (Tales Losada).

---
*Esta bitácora documenta la transición de la fase de planeación visual a la definición técnica de desarrollo.*