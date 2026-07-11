# Guía de Implementación y Despliegue Local

Sigue estos pasos para clonar, configurar y ejecutar la **Plataforma de Servicios** en tu entorno local.

## 🛠️ Requisitos Previos
Asegúrate de tener instalado:
* Java JDK 21
* MySQL Server
* Maven
* IDE de preferencia (IntelliJ IDEA o VS Code)

## 1. Configuración de la Base de Datos 🗄️
1. Abre tu gestor de MySQL (ej. MySQL Workbench) y crea la base de datos:
   ```sql
   CREATE DATABASE plataforma_servicios;
spring.datasource.url=jdbc:mysql://localhost:3306/plataforma_servicios
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA
spring.jpa.hibernate.ddl-auto=update