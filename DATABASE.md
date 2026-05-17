Documentación de la Base de Datos

¿Para qué sirve? Sirve para detallar cómo está organizada la base de datos del sistema, qué tablas existen, qué campos tienen y cómo se relacionan entre sí. Es vital cuando trabajas con bases de datos relacionales como PostgreSQL y usas ORMs (como TypeORM).

# 🗄️ Documentación del Modelo de Base de Datos

Este documento describe la estructura y el diseño del Diagrama Entidad-Relación (DER) implementado en el motor de base de datos **PostgreSQL** para el correcto funcionamiento del ecosistema del proyecto.

---

## 🧩 Diccionario de Entidades Principales

A continuación se detallan las tablas principales mapeadas mediante el ORM en el backend del sistema:

### 1. Tabla: `users` (Usuarios)
Almacena los datos de las personas registradas, administradores y jugadores del sistema.
*   `id` (UUID, Primary Key): Identificador único autogenerado.
*   `name` (VARCHAR, Not Null): Nombre completo del usuario.
*   `email` (VARCHAR, Unique, Not Null): Correo electrónico para el inicio de sesión.
*   `password` (VARCHAR, Not Null): Contraseña del usuario (encriptada mediante bcrypt).
*   `role` (ENUM): Roles del sistema (`'ADMIN'`, `'PLAYER'`, `'MANAGER'`).

### 2. Tabla: `fields` (Canchas de Fútbol)
Registra las canchas disponibles para reservar en el complejo deportivo.
*   `id` (INT, Primary Key): Código correlativo de la cancha.
*   `name` (VARCHAR): Nombre identificativo (Ej: "Cancha Sintética 1").
*   `type` (VARCHAR): Especificación de tamaño (Ej: "Fútbol 7", "Fútbol 11").
*   `price_per_hour` (DECIMAL): Costo de alquiler por hora.

### 3. Tabla: `bookings` (Reservas de Turnos)
Controla las citas o turnos separados por los usuarios para jugar.
*   `id` (UUID, Primary Key): Código de la reserva.
*   `user_id` (UUID, Foreign Key): Enlace con la tabla de usuarios.
*   `field_id` (INT, Foreign Key): Enlace con la tabla de canchas.
*   `booking_date` (DATE): Fecha seleccionada para el uso de la cancha.
*   `start_time` (TIME): Hora de inicio del juego.
*   `status` (VARCHAR): Estado del turno (`'PENDIENTE'`, `'PAGADO'`, `'CANCELADO'`).

---

## 🔗 Relaciones entre Entidades (Cardinalidad)

El diseño lógico de nuestras tablas respeta las siguientes reglas de negocio:

*   **Un Usuario puede tener Muchas Reservas (1:N):** La relación se conecta mediante el campo `user_id` en la tabla `bookings`. Si un usuario se elimina, sus reservas quedan archivadas por seguridad.
*   **Una Cancha puede registrarse en Muchas Reservas (1:N):** Conectado mediante el campo `field_id`. No se permiten cruces de horarios en una misma fecha y hora para la misma cancha.

> ⚠️ **Nota Importante:** Cualquier modificación en las columnas o adición de nuevas entidades debe realizarse mediante una **Migración de base de datos** para evitar romper la sincronización del equipo de desarrollo.