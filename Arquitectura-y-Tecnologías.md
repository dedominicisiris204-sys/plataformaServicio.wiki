# Arquitectura y Stack Tecnológico

El sistema se diseñó bajo una **arquitectura por capas (MVC)** que separa la interfaz de usuario, la lógica de negocio y el acceso a datos.

## 🧱 Estructura de Capas
### Detalle del Backend (Spring Boot)
* **Controladores (`controlador`):** `UsuarioControlador` y `MensajeControlador` interceptan las peticiones HTTP JSON.
* **Servicios (`servicio`):** `UsuarioServicio` y `MensajeServicio` procesan la lógica de negocio y validaciones.
* **Repositorios (`repositorio`):** `UsuarioRepository` y `MensajeRepository` gestionan las operaciones CRUD mediante Spring Data JPA.

---

## 🛠️ Tecnologías Utilizadas

| Componente | Tecnología |
| :--- | :--- |
| **Lenguaje Core** | Java 21 |
| **Framework Backend** | Spring Boot / Spring Data JPA |
| **Base de Datos** | MySQL |
| **Frontend** | HTML5, CSS3, JavaScript (Fetch API / JSON) |
| **Gestión de Dependencias** | Maven |
| **Control de Versiones** | Git / GitHub |