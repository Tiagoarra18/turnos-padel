# Backlog

## Contexto
App de reserva de turnos para un club de pádel con 2 canchas. Los clientes se registran y reservan; el dueño (admin y profe) gestiona reservas, usuarios, tarifa y clases, y ve métricas.

Decisiones caras de cambiar: cómo se evita la doble reserva (restricción única solo sobre confirmadas), guardar el precio en cada reserva, la zona horaria fija, turnos calculados en vez de guardados, que el tipo de reserva dependa del rol, y el modelo de roles y suspensión.

## Historias
1. Definición de stack: monolito modular en Spring Boot con JPA, Spring Security + JWT, Validation, Flyway y MySQL/PostgreSQL.
2. Como usuario, quiero loguearme, para acceder a la app con mi cuenta. Requiere: #1
3. Como visitante, quiero registrarme, para tener una cuenta y poder reservar. Requiere: #2
4. Como usuario, quiero reservar un turno libre en una cancha y dejar una nota opcional, para asegurarme dónde jugar y avisar algo al club. Requiere: #2
5. Como usuario, quiero ver los turnos disponibles de ambas canchas para los próximos 14 días, para elegir cuándo jugar. Requiere: #4
6. Como usuario, quiero ver mis reservas con su nota, para saber cuándo juego. Requiere: #4
7. Como usuario, quiero cancelar una reserva mía hasta 4 horas antes, para liberar el turno y que otro lo pueda reservar. Requiere: #6
8. Como usuario o admin, quiero ver mi perfil, para consultar mis datos. Requiere: #2
9. Como admin, quiero ver todas las reservas con quién las hizo y su nota, para saber quién juega y cuándo. Requiere: #4
10. Como admin, quiero cancelar cualquier reserva que todavía no se jugó, para resolver imprevistos del club, incluidas las de usuarios suspendidos. Requiere: #9
11. Como admin, quiero ver la lista de usuarios, para conocer a mis clientes. Requiere: #2
12. Como admin, quiero suspender a un usuario, para que no pueda entrar ni reservar. Requiere: #11
13. Como admin, quiero cambiar la tarifa del turno, para actualizar el precio de las reservas nuevas. Requiere: #4
14. Como admin, quiero reservar turnos para mis clases y que los clientes los vean como "no disponible", para organizar mis clases sin mostrar detalles. Requiere: #4
15. Como admin, quiero ver la cantidad de reservas de clientes por día, semana y mes, filtrando por fecha, para entender la demanda. Requiere: #4
16. Como admin, quiero ver la ocupación (total y por cancha) y los horarios pico, para saber cómo se usan las canchas. Requiere: #15
17. Como admin, quiero ver las cancelaciones y los ingresos estimados, para seguir cómo le va al club. Requiere: #15
