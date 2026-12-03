## Story
Definición de stack: monolito modular en Spring Boot con Maven, Java 21, JPA, Validation, Flyway y MySQL (MariaDB de XAMPP en local).

## Acceptance criteria
- [ ] Dado XAMPP con MariaDB encendido y la base `turnos_padel` creada, cuando ejecuto la aplicación, entonces arranca sin errores y queda conectada a `turnos_padel`.
- [ ] Dada una base vacía, cuando arranca la aplicación, entonces Flyway aplica las migraciones y Hibernate valida el esquema sin crear ni modificar tablas.
- [ ] Dado MariaDB encendido, cuando ejecuto `mvn test`, entonces los tests corren contra `turnos_padel_test` (nunca contra `turnos_padel`), las migraciones se aplican sin errores y los tests pasan.

## Plan
- Crear el proyecto Spring Boot con Maven y Java 21, con Web, Data JPA, Validation, Flyway (incluido su módulo para MySQL) y el driver de MySQL.
- Configurar `application.yml` con `turnos_padel`, `ddl-auto=validate` y la zona horaria `America/Argentina/Buenos_Aires`, y `application-test.yml` con `turnos_padel_test`.
- Agregar una primera migración mínima, para confirmar que Flyway corre.
- Agregar un test de integración que levante el contexto con el perfil de test, que de paso verifica que las migraciones corren.
- Actualizar `CLAUDE.md` con el stack definitivo, la sección de **Tests** y cómo crear las dos bases en XAMPP.

## Out of scope
- Spring Security y JWT: entran en la #2 (login).
- Entidades, tablas reales, la columna generada de la restricción anti doble reserva y los módulos de negocio: cada uno entra con la historia que lo usa.
- El `Clock` inyectable y los tests unitarios con Mockito: entran con la primera regla de negocio que dependa de la hora (#4).
- La limpieza de datos entre ejecuciones: entra con el primer test que inserte datos.
- Docker y Testcontainers.

## Notas
- Verificar al levantar el proyecto que la versión de Flyway sea compatible con la MariaDB de XAMPP; si no, fijar una versión compatible.

## Suggestions (your call)
- **`git init`:** la carpeta todavía no es un repositorio. Conviene hacerlo antes de empezar.
