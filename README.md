# BaseDeDatosTest1
# 📚 Sistema de Gestión de Biblioteca - Base de Datos

Este proyecto representa el diseño de una base de datos relacional para una biblioteca que gestiona libros físicos y digitales, junto con reseñas de usuarios. El modelo está estructurado mediante un diagrama entidad-relación (ERD) que define las entidades principales, sus atributos y relaciones.

---

## 🧱 Estructura de la Base de Datos

### 1. `categoria`
Categorías temáticas de los libros.
- `id_categoria` (PK): Identificador único.
- `nombre_categoria`: Nombre de la categoría.
- `tipo_categoria`: Tipo o clasificación de la categoría.

### 2. `editorial`
Información sobre las editoriales.
- `id_editorial` (PK): Identificador único.
- `nombre_editorial`: Nombre de la editorial.
- `pais_editorial`: País de origen.

### 3. `libro`
Entidad principal que representa los libros.
- `id_libro` (PK): Identificador único.
- `titulo_libro`: Título del libro.
- `fecha_publicacion_libro`: Fecha de publicación.
- `numero_paginas_libro`: Número de páginas.
- `precio`: Precio del libro.
- `id_categoria` (FK): Categoría del libro.
- `id_editorial` (FK): Editorial del libro.

### 4. `libro_digital`
Representa versiones digitales de los libros.
- `id_libro_digital` (PK): Identificador único.
- `nombre_libro_digital`: Nombre del archivo digital.
- `formato_digital`: Formato (PDF, EPUB, etc.).
- `tamano_digital`: Tamaño del archivo.
- `id_libro` (FK): Referencia al libro original.

### 5. `copia_fisica`
Copias físicas disponibles en la biblioteca.
- `id_copia_fisica` (PK): Identificador único.
- `estado_copia`: Estado de la copia (nuevo, usado, etc.).
- `id_libro` (FK): Referencia al libro original.

### 6. `usuario`
Usuarios registrados en el sistema.
- `id_usuario` (PK): Identificador único.
- `nombre_usuario`: Nombre del usuario.
- `correo_usuario`: Correo electrónico.
- `contrasena_usuario`: Contraseña.
- `edad`: Edad del usuario.

### 7. `resena`
Reseñas de libros digitales.
- `id_resena` (PK): Identificador único.
- `fecha_resena`: Fecha de la reseña.
- `fecha_devolucion`: Fecha de devolución (si aplica).
- `comentario_resena`: Comentario del usuario.
- `estado_resena`: Estado (activo, cerrado, etc.).
- `id_libro` (FK): Libro reseñado.
- `id_usuario` (FK): Usuario que hizo la reseña.

### 8. `resena_fisica`
Reseñas de copias físicas.
- `id_resena_fisica` (PK): Identificador único.
- `fecha_resena`: Fecha de la reseña.
- `fecha_devolucion`: Fecha de devolución.
- `comentario_resena`: Comentario del usuario.
- `estado_resena`: Estado de la reseña.
- `id_libro` (FK): Libro reseñado.
- `id_usuario` (FK): Usuario que hizo la reseña.
- `id_copia_fisica` (FK): Copia física reseñada.

---

## 🔗 Relaciones Clave

- Un libro pertenece a una categoría y a una editorial.
- Un libro puede tener múltiples copias físicas y una versión digital.
- Los usuarios pueden hacer reseñas tanto de libros digitales como físicos.
- Las reseñas físicas están asociadas a una copia específica del libro.

---

## 🚀 Uso Sugerido

Este modelo puede ser implementado en sistemas de:
- Bibliotecas públicas o privadas.
- Plataformas de lectura digital.
- Aplicaciones de gestión editorial.
- Sistemas de préstamo y reseña de libros.

---

## 🛠️ Tecnologías Recomendadas

- PostgreSQL / MySQL para la implementación.
- ORMs como Sequelize, TypeORM o Prisma para integración con backend.
- Interfaces en Node.js, Python (Django/Flask), o Java (Spring Boot).

---

## 📌 Notas

- Asegúrate de normalizar los datos y aplicar restricciones de integridad referencial.
- Considera agregar índices en campos de búsqueda frecuente como `titulo_libro` o `nombre_usuario`.

---

## 📄 Licencia

Este proyecto es de libre uso para fines educativos y de desarrollo. Si lo usas en producción, se recomienda adaptar la seguridad y escalabilidad según tus necesidades.


