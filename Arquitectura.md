# Arquitectura del Sistema

Esta sección describe la estructura técnica de la aplicación **Vinilos**, detallando la organización de sus componentes, la distribución de paquetes y la lógica de clases bajo el patrón **MVVM**.

---

## 1. Diagrama de Componentes
El diagrama de componentes muestra la interacción entre la aplicación móvil, el sistema de gestión de datos y los servicios externos. Se destaca la separación entre la interfaz de usuario y el consumo de la API a través de adaptadores.
<p align="center">
<img height="600" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/c8c6b63c-ef9f-42d2-8f08-0ba9d92b8361" />
</p>

---

## 2. Diagrama de Paquetes
La organización de paquetes sigue los principios de la arquitectura limpia, agrupando las clases por su responsabilidad dentro del patrón MVVM.
<p align="center">
<img width="800" alt="Diagrama de paquetes" src="https://github.com/user-attachments/assets/6686cfa0-f04b-4689-ba30-c07e6a859599" />
</p>

* **ui:** Contiene las Activities, Fragments y Adapters de la interfaz.
* **viewmodels:** Actúa como puente entre los datos y la vista, manteniendo el estado de la UI.
* **models:** Define las entidades de negocio (Álbum, Artista, Coleccionista).
* **repositories:** Implementa el patrón Repository para centralizar el acceso a datos.

---

## 3. Diagrama de Clases
Detalla la estructura interna de los objetos de negocio y cómo se relacionan los ViewModels con los Repositorios para obtener la información de los álbumes y artistas.
<p align="center">
<img height="600" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/bf3c6224-af76-4d0d-a82a-a647d11c3fb6" />
</p>

### Puntos clave:
* **Entidades:** Definición de atributos para Álbumes, Artistas y Comentarios.
* **Patrón Repository:** Desacoplamiento de la fuente de datos.

---

## 🏗️ Patrones de Arquitectura Aplicados
* **MVVM (Model-View-ViewModel):** Para facilitar las pruebas unitarias y separar la lógica de presentación.
* **Repository:** Para gestionar la lógica de datos (Local vs Remoto) de forma transparente a la UI.
* **Service Adapter:** Para encapsular la lógica de comunicación con la API externa.
