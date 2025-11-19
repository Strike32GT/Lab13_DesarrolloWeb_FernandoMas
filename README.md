# Lab13_FernandoMas_DesarrolloWEB

👤 **Fernando MAs**

Proyecto desarrollado para el curso de **Desarrollo_WEB** con el profesor **Coello**.

- 📅 **Fecha:** 19/11/2025
- ⏰ **Hora:** 11:41 (UTC-05:00)

---

## 🚀 Tecnologías utilizadas

- 🌱 **Spring Boot** (framework principal para construir los microservicios)
- 🐘 **Java 21** (lenguaje de programación)
- 🧩 **Maven** (gestor de dependencias y build)
- 🐬 **MySQL** (base de datos relacional)
- 📦 **XAMPP / phpMyAdmin** (entorno para administrar MySQL gráficamente)

### 📚 Dependencias principales

- 🧬 **Lombok**
  - Reduce código boilerplate (getters, setters, etc.).
- 🐬 **MySQL Driver** (`mysql-connector-j`)
  - Permite conectarse desde Spring Boot a la base de datos MySQL.
- ♻️ **Spring Boot DevTools**
  - Soporta reinicio automático y mejora la experiencia de desarrollo.

---

## 🧱 Arquitectura general del proyecto

El proyecto está organizado como una aplicación de microservicios dentro de la carpeta `microservices-app`:

- `categoria-service/`
  - Microservicio encargado de la **gestión de categorías**.
- `producto-service/`
  - Microservicio encargado de la **gestión de productos**.
- (Otros servicios o componentes pueden agregarse en la misma estructura si es necesario.)

Cada microservicio es una aplicación Spring Boot independiente, con su propio `pom.xml`, configuración y modelos.

---

## 🗂️ Estructura básica de carpetas (por servicio)

Ejemplo usando `categoria-service` (similar para `producto-service`):

- `categoria-service/`
  - `src/main/java/com/microservices/`
    - `model/`
      - `Categoria.java` → Entidad JPA que representa la tabla de **categorías** en la base de datos.
    - `controller/`
      - `CategoriaController.java` → Controlador REST que expone las APIs de categorías.
    - `repository/`
      - `CategoriaRepository.java` → Interfaz que extiende `JpaRepository` para operaciones CRUD.
    - `service/` (si aplica)
      - Clases de lógica de negocio asociadas al dominio.
    - `CategoriaServiceApplication.java` → Clase principal de Spring Boot.
  - `src/main/resources/`
    - `application.properties` → Configuración de puerto, nombre del servicio, conexión a MySQL y JPA.
  - `pom.xml` → Configuración Maven y dependencias del microservicio.

Para `producto-service` la estructura es análoga:

- `producto-service/`
  - `model/Producto.java` → Entidad JPA para productos.
  - `service/ProductoService.java` → Lógica de negocio para productos.
  - `controller/` y `repository/` → Exponen y persisten los datos de productos.
  - `application.properties` → Configuración específica del servicio.
  - `pom.xml` → Dependencias (Spring Boot, JPA, MySQL Driver, Lombok, DevTools, etc.).

---

## 🌐 APIs y formato de respuesta

- Todas las APIs REST expuestas por los microservicios responden en **formato JSON**.
- Ejemplos de endpoints típicos (forma general):
  - `GET /api/categorias` → Lista todas las categorías.
  - `GET /api/categorias/{id}` → Obtiene una categoría por su ID.
  - `POST /api/categorias` → Crea una nueva categoría.
  - `PUT /api/categorias/{id}` → Actualiza una categoría existente.
  - `DELETE /api/categorias/{id}` → Elimina una categoría.
  - De forma similar para `producto-service` con rutas como `/api/productos`.

---

## ▶️ Flujo de ejecución del programa

1. **Levantar la base de datos MySQL**
   - Iniciar **XAMPP**.
   - Encender el módulo de **MySQL**.
   - Verificar/crear la base de datos (por ejemplo `db_categoria`, `db_producto`, según configuración) en **phpMyAdmin**.

2. **Configurar las propiedades de cada microservicio**
   - En `src/main/resources/application.properties` de cada servicio:
     - `spring.datasource.url` → URL JDBC a la BD MySQL.
     - `spring.datasource.username` y `spring.datasource.password` → credenciales.
     - `spring.jpa.hibernate.ddl-auto` → estrategia de generación de tablas (por ejemplo `update`).

3. **Compilar los servicios**
   - Desde la carpeta raíz del proyecto o desde cada microservicio:
     ```bash
     mvn clean compile
     ```

4. **Levantar cada microservicio Spring Boot**
   - Dentro de `categoria-service/`:
     ```bash
     mvn spring-boot:run
     ```
   - Dentro de `producto-service/`:
     ```bash
     mvn spring-boot:run
     ```

5. **Consumir las APIs JSON**
   - Usar herramientas como **Postman**, **Insomnia** o el navegador para probar los endpoints REST.
   - Las respuestas se devuelven en **formato JSON**, adecuadas para integrarse con frontend o con otros servicios.

---

## 🎯 Objetivo del proyecto

Este proyecto tiene como finalidad practicar y demostrar:

- Uso de **Spring Boot** para crear microservicios REST.
- Integración con **MySQL** usando JPA/Hibernate.
- Organización de un proyecto de tipo **microservicios**.
- Uso de herramientas de desarrollo como **Lombok**, **DevTools** y **XAMPP/phpMyAdmin**.

Forma parte del laboratorio **Lab13_FernandoMas_DesarrolloWEB** del curso de **Desarrollo_WEB**.
