# Turnos Padel

Aplicación de reserva de turnos para un único club de pádel con 2 canchas. Dos roles: usuario (cliente) y administrador (dueño, que también es profe).

## Arquitectura

- Monolito modular con Spring Boot (no microservicios).
- Módulos: `usuarios`, `canchas`, `reservas`, `auth`, `dashboard`, `common`. Los módulos se comunican por servicios, no acceden a repositorios ajenos.
- Cada entidad tiene sus tres capas dentro de su módulo: `Controller`, `Service` y `Repository` (ej: `Reserva`, `ReservaController`, `ReservaService`, `ReservaRepository`).
  - Controller: recibe la request, valida el formato y llama a su service. Sin lógica de negocio. Nunca usa un repository.
  - Service: reglas de negocio y transacciones.
  - Repository: solo acceso a datos.
- La API usa DTOs de request y response; nunca se exponen las entidades.
- `auth` y `common` no tienen entidad. `dashboard` no tiene entidad: tiene controller, service y un repository de solo lectura con consultas agregadas (`@Query`).
- Stack: Spring Web, Spring Data JPA (Hibernate), Spring Security con JWT, Validation, Flyway, MySQL/PostgreSQL.
- El esquema lo maneja Flyway (`spring.jpa.hibernate.ddl-auto=validate`); Hibernate no crea ni modifica tablas.
- `common` no depende de ningún otro módulo. Contiene excepciones compartidas, manejo global de errores y configuración (incluido un `Clock` inyectable). No contiene lógica de negocio.
- Zona horaria fija: `America/Argentina/Buenos_Aires`.
- Configurable en `application.yml`: hora de apertura, cierre, duración del turno y horas de anticipación para cancelar.
- Dinero con `BigDecimal` / `DECIMAL(10,2)`.

## Roles

- **Usuario:** registrarse, ver horarios disponibles, reservar, ver sus reservas, ver su perfil, cancelar sus reservas.
- **Admin:** ver usuarios, ver reservas (con quién reservó), ver su perfil, suspender usuarios, cancelar reservas, cambiar la tarifa, ver el dashboard y reservar como un usuario.
- El usuario se registra solo. El admin no se registra: su usuario se crea a mano.

## Reglas de negocio

- 2 canchas. Turnos de 1 hora, todos los días de 8:00 a 23:00 (último turno 23:00 a 00:00).
- Los turnos no se guardan en la base: se calculan y se les restan las reservas confirmadas.
- No se puede reservar un turno que ya empezó. Se puede reservar hasta 14 días adelante.
- Usuario: cancela solo sus reservas, hasta 4 horas antes del turno.
- Admin: cancela cualquier reserva sin restricción de horario, salvo turnos ya jugados.
- Reserva cancelada: pasa a `CANCELADA` (no se borra) y el turno queda libre.
- Usuario suspendido: no puede loguearse ni reservar. Sus reservas futuras quedan y el admin decide. El admin no puede suspenderse a sí mismo.
- Doble reserva: lo impide una restricción única en la base (cancha, fecha, hora) que aplica solo a reservas `CONFIRMADA`. Un turno cancelado se puede volver a reservar.
- Las reglas se validan siempre en el backend.

## Reservas del admin (clases)

- El admin reserva con el mismo flujo que un usuario.
- El `tipo` de la reserva sale del rol: usuario → `CLIENTE`, admin → `CLASE`.
- Una `CLASE` no tiene precio, no tiene regla de 4 horas y los usuarios la ven solo como "no disponible".

## Reserva

Campos: usuario, cancha, fecha, hora_inicio, estado (`CONFIRMADA`/`CANCELADA`), tipo (`CLIENTE`/`CLASE`), precio, nota, fecha de creación. El precio se guarda al crear la reserva para no alterar el historial si cambia la tarifa. La tarifa la cambia el admin y aplica a las reservas nuevas. La nota la escribe el usuario al reservar y la ven el usuario y el admin.

## Dashboard (solo admin)

- Solo cuenta reservas `tipo = CLIENTE`. Las clases no aparecen en ningún número.
- Métricas: reservas por día/semana/mes, ocupación (total y por cancha), horarios pico, cancelaciones e ingresos estimados (turnos confirmados × precio).
- Ocupación = reservas de clientes ÷ (turnos totales − turnos de clase).
- Filtrar por fecha del turno. Ingresos solo de reservas `CONFIRMADA`.

## Lo que NO hay ni vamos a hacer

- Microservicios, API gateway ni mensajería.
- Pagos en la app: los ingresos son estimados, no hay cobro online.
- Multi-club ni multi-tenant.
- Clases recurrentes, tarifas por franja horaria y notificaciones (por ahora).
- Límite de reservas por usuario (por ahora).