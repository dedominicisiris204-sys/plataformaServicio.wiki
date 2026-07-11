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
2. Ejecución del Proyecto 🚀
Abre la terminal en la raíz del proyecto.

Compila y descarga las dependencias usando Maven:

Intento
mvn clean install
Corre la aplicación Spring Boot. Una vez levantado el servidor, acceda desde su navegador web a:

http://localhost:8080

---

### 💡 Pasos para cargar esto en tu GitHub:
1. Entra a tu repositorio de GitHub.
2. Ve a la pestaña **"Wiki"** (en la barra superior, al lado de *Insights* o *Actions*). Si no te aparece, ve a *Settings* ➡️ activa la casilla *Wikis*.
3. Haz clic en **"Create the first page"**. Esa será tu página **Home**. Pega el texto de la *Página 1*.
4. A la derecha, haz clic en **"New Page"** para crear las siguientes páginas (`Descripcion-del-Proyecto`, `Arquitectura-y-Tecnologias`, etc.) y pega los contenidos correspondientes. 

¡Con esto van a dejar una presentación impecable para el profesor Narcizo y el trabajo final