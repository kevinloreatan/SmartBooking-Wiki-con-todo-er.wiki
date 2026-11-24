# 📏 Reglas de negocio

Las reglas mínimas de la consigna se validan en el **backend** (serializer o vista). La app también valida formularios (campos requeridos, formatos y fechas) para dar mensajes claros, pero la fuente de verdad es la API: una reserva inválida no debe persistirse aunque la app falle en el control previo.

Estas reglas son la base de las [historias de usuario](📌-Historias-de-Usuario), de los [casos de prueba](📌-Testing) y de las [políticas de seguridad](📌-Ciberseguridad).

## RN01 — Sin superposición

No pueden existir dos reservas superpuestas para la sala (misma fecha y franja horaria solapada).

- Aplica a altas y a modificaciones.
- Si se usa baja lógica, las reservas canceladas no deberían bloquear la franja, salvo que se documente lo contrario.
- En esta etapa hay una sola sala; si el modelo incluye `sala_id`, la superposición se evalúa por sala.
- Respuesta esperada si se viola: **400**, con un mensaje estructurado que la app pueda mostrar (por ejemplo, que la franja ya está ocupada).
- Historia de referencia: `#US03` (alta) y la historia de modificación.
- Pruebas de referencia: caso negativo de solapamiento en [Testing](📌-Testing).

## RN02 — Sin fechas u horarios pasados

No se puede reservar en fechas u horarios pasados.

- Una fecha anterior al día actual debe rechazarse.
- En el día de hoy, una franja que ya terminó (o que ya comenzó, según se defina de manera uniforme) debe rechazarse. Hay que dejar explícita la regla de “ahora” para no tener resultados distintos entre la app y el servidor (zona horaria de Argentina, UTC-3).
- Aplica a altas y modificaciones.
- Respuesta esperada: **400**, mensaje claro.
- Pruebas de referencia: caso negativo de fecha u horario pasado.

[COMPLETAR: aclarar si se permite una reserva que ya empezó pero aún no terminó, y qué zona horaria usa el servidor]

## RN03 — Fin posterior al inicio

La hora de fin debe ser posterior a la hora de inicio.

- No se acepta hora de fin igual o anterior a la de inicio.
- Si una reserva pudiera cruzar medianoche, hay que documentarlo; el caso típico de este examen es una franja dentro del mismo día.
- Respuesta esperada: **400**, mensaje asociado al campo de hora de fin o a no un campo de franja.
- Se valida también en el formulario de la app, sin reemplazar la validación del backend.

## RN04 — Un usuario solo opera sus propias reservas

Un perfil Usuario solo puede ver, modificar o cancelar sus propias reservas.

- El listado de un usuario no administrador devuelve únicamente sus reservas (filtrado del queryset).
- El detalle, la modificación y la baja de una reserva ajena deben fallar con **403** o **404** (hay que elegir un criterio, aplicarlo siempre y documentarlo).
- Un intento denegado debe quedar en el log de seguridad (fecha y hora, usuario o identificador, acción, recurso y resultado), sin tokens ni contraseñas.
- El administrador sí puede ver y gestionar reservas de terceros (ver RN05).
- Ataque que ayuda a prevenir: acceso a datos de terceros (IDOR).

## RN05 — Solo el administrador gestiona usuarios y ve reservas de terceros

Solo el Administrador puede gestionar usuarios y ver reservas de terceros.

- Gestión de usuarios: listar, activar o desactivar, cambiar rol, sobre `/api/usuarios/` y `/api/usuarios/{id}/`.
- Un perfil Usuario que intente esas operaciones recibe **403**.
- El menú de `HomeActivity` y `UsuariosActivity` no deben ofrecer al usuario común las acciones administrativas (además de la protección en la API: la interfaz oculta no reemplaza al control del servidor).

## Cómo se relacionan con HTTP y con la app

| Regla | Si se cumple | Si se viola | Comportamiento en la app |
| --- | --- | --- | --- |
| RN01 | Alta o edición persistida (201 o 200) | 400 | Mostrar el mensaje y no crear ni actualizar la reserva. |
| RN02 | 201 o 200 | 400 | Error visible en el formulario de fecha/hora. |
| RN03 | 201 o 200 | 400 | Error visible en hora de fin. |
| RN04 | 200, 204 o listado filtrado | 403 o 404 | Mensaje de permiso denegado o recurso no disponible; el listado no muestra reservas ajenas. |
| RN05 | 200 para el administrador | 403 para el usuario | `UsuariosActivity` solo para administrador; la API rechaza el acceso directo. |

## Decisiones abiertas a documentar

[COMPLETAR: duración mínima o máxima de una reserva, si existe]

[COMPLETAR: si la baja es lógica (estado cancelada) o física (DELETE), y cómo se ve en el listado]

[COMPLETAR: si el administrador puede modificar una reserva ajena sin restricciones de dueño, manteniendo RN01 a RN03]
