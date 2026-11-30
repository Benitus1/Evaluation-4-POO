# 🌍 Sistema de Gestión "Viajes Aventura" (TI3021 - ES4)

Sistema desarrollado en Python aplicando Programación Orientada a Objetos Segura, persistencia en base de datos relacional y autenticación con hashing criptográfico.

* **Asignatura:** Programación Orientada a Objeto Seguro (TI3021) — INACAP Sede Santiago Sur
* **Fecha de Entrega Oficial:** **13 de diciembre** (hasta las 23:00 hrs vía plataforma AAI)
* **Equipo:** Sergio Cáceres (Líder / Seguridad y BD) y Vicente Parráguez (Procesos y Lógica de Negocio)

---

## ⚙️ Procesos del Sistema

1. **Gestión de Destinos (Admin):** Registro, edición, listado y desactivación de destinos turísticos (validando que no existan reservas activas asociadas).
2. **Gestión de Paquetes Turísticos (Admin):** Creación de paquetes combinando dos o más destinos, definiendo fechas, cupos y cálculo dinámico del costo total.
3. **Registro y Autenticación Segura:** Creación de cuenta y login de usuarios con validación estricta de entradas y contraseñas encriptadas (`bcrypt` / `argon2-cffi` con salt).
4. **Reserva de Paquetes (Cliente):** Selección de paquetes disponibles, registro de reserva y descuento atómico de cupos mediante transacciones SQL (`COMMIT` / `ROLLBACK`), más consulta de historial.

---

## 🤝 Modo de Trabajo y Flujo de Ramas (Git)

Trabajamos con metodología ágil dividida en sprints semanales y revisión cruzada (*code review*) antes de cada integración para asegurar que ambos integrantes dominen la totalidad del código.

### Estructura de Branches
* `main` — Código estable, probado y listo para la entrega final.
* `develop` — Rama principal de integración continua de los módulos terminados.
* `feature/seguridad-bd` — Conexión a BD (`DatabaseManager`), consultas parametrizadas, autenticación y módulo de reservas *(Sergio)*.
* `feature/destinos-paquetes` — Clases POO del dominio, CRUD de destinos y lógica de paquetes turísticos *(Vicente)*.

### Reglas Rápidas
1. **Nunca** hacer `push` directo a `main`.
2. Todo desarrollo nuevo parte desde `develop` hacia la rama `feature/...` correspondiente.
3. Antes de fusionar (`merge`) a `develop`, se realiza revisión de seguridad (sin credenciales expuestas y 100% consultas parametrizadas).