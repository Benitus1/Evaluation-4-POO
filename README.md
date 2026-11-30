# Sistema de Gestión Viajes Aventura

Proyecto de la asignatura Programación Orientada a Objeto Seguro en Python, con base de datos relacional y autenticación segura.

- Asignatura: Programación Orientada a Objeto Seguro - TI3021
- Fecha de entrega: 13 de diciembre hasta las 23:00 hrs en plataforma AAI
- Integrantes: Sergio Cáceres y Vicente Parráguez

## Procesos del Sistema

- Gestión de destinos: crear, editar, listar y desactivar destinos turísticos verificando que no tengan reservas activas.
- Gestión de paquetes turísticos: armar paquetes con dos o más destinos, asignar fechas, cupos y calcular el costo total.
- Registro y acceso: creación de cuentas e inicio de sesión validando datos de entrada y encriptando contraseñas con bcrypt o argon2-cffi.
- Reservas: compra de paquetes disponibles con descuento automático de cupos en la base de datos y consulta de historial por cliente.

## Modo de Trabajo

El desarrollo se organiza por sprints semanales con revisión cruzada del código antes de integrar cambios, asegurando que ambos integrantes dominen todo el sistema para la defensa.

## Ramas en Git

- main: versión estable y lista para la entrega final.
- develop: rama de integración donde se unen los módulos terminados.
- feature/seguridad-bd: conexión a base de datos, autenticación y reservas, a cargo de Sergio.
- feature/destinos-paquetes: clases del negocio, destinos y paquetes turísticos, a cargo de Vicente.

## Reglas del Repositorio

- No subir cambios directamente a main.
- Crear y trabajar cada avance desde develop hacia la rama feature correspondiente.
- Revisar que no queden contraseñas expuestas y que todas las consultas SQL estén parametrizadas antes de integrar cambios.