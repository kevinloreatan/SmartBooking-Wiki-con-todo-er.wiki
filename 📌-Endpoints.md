# 🌐 Endpoints

Contratos mínimos de la API REST que consume la app. Los nombres pueden variar, pero deben quedar documentados en el README de la app y en la colección de Postman.

[COMPLETAR: si algún path real difiere de esta tabla, actualizarla y reflejarlo en la colección de `tests/api/`]

Respuestas en JSON, con códigos HTTP correctos (200, 201, 204, 400, 401, 403, 404) y mensajes de error estructurados, por ejemplo `{"detail": "...", "campo": ["..."]}`, para que la app pueda mostrarlos.

## 🔑 Autenticación

| Método | Ruta | Descripción | Acceso | Respuesta esperada |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/register/` | Registro de usuario | Público | **201** alta correcta. **400** validación (contraseña débil, campos faltantes, email duplicado). |
| POST | `/api/auth/login/` | Obtención de token (access + refresh) | Público | **200** con ambos tokens. **400** o **401** credenciales inválidas. Un intento fallido queda en el log de seguridad, sin guardar la contraseña. |
| POST | `/api/auth/refresh/` | Renovación del token de acceso | Autenticado (refresh válido) | **200** con un nuevo access token. **401** refresh inválido, expirado o en lista negra. |
| POST | `/api/auth/logout/` | Cierre de sesión (invalidación del refresh) | Autenticado | **200** o **205**. El refresh queda invalidado (blacklist). **401** si no hay sesión válida. |

## 👤 Perfil

| Método | Ruta | Descripción | Acceso | Respuesta esperada |
| --- | --- | --- | --- | --- |
| GET | `/api/perfil/` | Ver el perfil propio | Autenticado | **200** datos del usuario autenticado (sin contraseña). **401** sin token o token vencido. |
| PUT | `/api/perfil/` | Editar el perfil propio | Autenticado | **200** perfil actualizado. **400** validación. **401** no autenticado. Un usuario no puede editar el perfil de otra persona por este recurso. |

## 📅 Reservas

| Método | Ruta | Descripción | Acceso | Respuesta esperada |
| --- | --- | --- | --- | --- |
| GET | `/api/reservas/` | Listar reservas (propias o todas, según rol) | Autenticado | **200** listado. Un Usuario solo recibe las suyas (RN04). El Administrador puede recibir todas (RN05). **401** no autenticado. |
| POST | `/api/reservas/` | Crear reserva | Autenticado | **201** reserva creada. **400** si viola RN01, RN02 o RN03, o si faltan datos. **401** no autenticado. |
| GET | `/api/reservas/{id}/` | Detalle | Dueño o Administrador | **200** detalle. **401** no autenticado. **403** o **404** si un Usuario pide una reserva ajena (RN04). **404** si no existe. |
| PUT / PATCH | `/api/reservas/{id}/` | Modificación | Dueño o Administrador | **200** actualizada. **400** si viola RN01 a RN03. **401** no autenticado. **403** o **404** si no es dueño ni administrador. **404** si no existe. |
| DELETE | `/api/reservas/{id}/` | Baja o cancelación | Dueño o Administrador | **204** (o **200** si la baja es lógica y se devuelve el recurso). **401** no autenticado. **403** o **404** si no es dueño ni administrador. **404** si no existe. |

En la app, la baja se confirma con un diálogo previo en `ReservaDetalleActivity`.

## 👥 Usuarios (solo administrador)

| Método | Ruta | Descripción | Acceso | Respuesta esperada |
| --- | --- | --- | --- | --- |
| GET | `/api/usuarios/` | Listado de usuarios | Solo Administrador | **200** listado. **401** no autenticado. **403** si el rol no es administrador (RN05). |
| GET | `/api/usuarios/{id}/` | Detalle de un usuario | Solo Administrador | **200** detalle. **403** si no es administrador. **404** si no existe. |
| PATCH | `/api/usuarios/{id}/` | Activar o desactivar, cambiar rol u otros campos de gestión | Solo Administrador | **200** actualizado. **400** validación. **403** si no es administrador. **404** si no existe. Una modificación administrativa queda en el log de seguridad. |

## ⚠️ Manejo de errores en la app

| Código | Significado habitual | Comportamiento en la app |
| --- | --- | --- |
| 200 | OK | Mostrar datos. |
| 201 | Creado | Confirmar el alta y actualizar listados. |
| 204 | Sin contenido | Cerrar el detalle o refrescar el listado tras una baja. |
| 400 | Validación | Mostrar el mensaje estructurado en el formulario. |
| 401 | No autenticado o token vencido | Volver al login. |
| 403 | Permiso denegado | Mensaje de permiso denegado. |
| 404 | No encontrado | Mensaje claro; no exponer datos de reservas ajenas. |
| Error de red / timeout | Sin respuesta | Estado de error de red, con opción de reintentar. |

Colección Postman (formato v2.1) en `tests/api/`, con una carpeta por recurso (`auth`, `reservas`, `usuarios`): [COMPLETAR: enlace al archivo o a la colección en el repo de la app].
