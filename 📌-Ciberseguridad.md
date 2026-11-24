# 🔐 Ciberseguridad

El objetivo es demostrar que la aplicación no solo cumple las funciones pedidas, sino que incorpora medidas de seguridad propias de la práctica profesional.

Recomendado: los contenidos del curso "Introducción a la Ciberseguridad" de Cisco Networking Academy son la base conceptual para fundamentar el plan. Si se completó, puede adjuntarse el certificado.

🔗 Certificado Cisco: [COMPLETAR: URL o “no se adjunta”]

🔗 Video de seguridad (si se graba una demostración): [COMPLETAR: URL]

## 🛡️ Plan de Seguridad

Plan publicado en esta página de la Wiki. Si además se mantiene una copia en Google Docs, el enlace debe estar accesible en modo lectura para los docentes.

🔗 Copia externa (opcional): [COMPLETAR: URL de Google Docs, o “esta página es la versión de entrega”]

Para cada política se indica: qué se establece, la vulnerabilidad o el ataque que previene, la implementación (archivo, clase o configuración, con enlace al commit o PR), el control (monitoreo, prueba o auditoría y su frecuencia) y el responsable (rol simulado).

### Política 1 — Contraseñas robustas

- **Política:** Las contraseñas tienen más de 8 caracteres, son alfanuméricas y incluyen al menos un carácter especial. La validación se hace en el backend (validadores de Django / `AUTH_PASSWORD_VALIDATORS` o un validador propio) y también en la app (formulario de registro).
- **Vulnerabilidad / ataque que previene:** Fuerza bruta y robo de credenciales débiles.
- **Implementación:** [COMPLETAR: enlace al archivo o configuración del backend y al formulario de registro, más el commit o PR]
- **Control:** Caso de prueba de seguridad (registro con contraseña débil → 400), repetido en cada cambio de validación y antes del merge a `main`.
- **Responsable:** Dev Backend y Dev Móvil (validación en ambos lados).

### Política 2 — Autenticación con JWT

- **Política:** La autenticación se realiza con JWT (por ejemplo djangorestframework-simplejwt) u otro mecanismo, justificando la elección frente a sesión, token simple u OAuth2. El login devuelve access token y refresh token.
- **Justificación sugerida:** JWT se adapta a una app móvil que consume una API (no depende de cookies de sesión del navegador), permite expirar el access token en poco tiempo y renovarlo con el refresh, y se envía en el encabezado `Authorization: Bearer <token>`. OAuth2 sería desproporcionado para este alcance. Un token simple sin expiración aumenta el impacto de un robo de sesión.
- **Vulnerabilidad / ataque que previene:** Robo de sesión de larga duración y reutilización indefinida de una credencial de acceso.
- **Implementación:** [COMPLETAR: enlace a la configuración JWT, a los endpoints de login/refresh y al interceptor de la app, más el commit o PR]
- **Control:** Pruebas de login exitoso, de credenciales inválidas y de solicitud sin token o con token expirado (401). Frecuencia: en la colección de API y antes de cada merge a `main`.
- **Responsable:** Dev Backend y Dev Móvil.

### Política 3 — Control de sesiones

- **Política:** El access token expira. Se renueva con el refresh. El cierre de sesión invalida el refresh (blacklist) y borra el token en el dispositivo.
- **Vulnerabilidad / ataque que previene:** Reutilización de un token después del logout y robo de sesión.
- **Implementación:** [COMPLETAR: enlace a logout/blacklist, a la expiración configurada y al borrado del almacenamiento del dispositivo, más el commit o PR]
- **Control:** Caso de logout + intento de refresh (debe fallar) y verificación de que el almacenamiento del dispositivo queda sin token. Antes de cada release.
- **Responsable:** Dev Backend y Dev Móvil.

### Política 4 — Autorización por roles y propiedad

- **Política:** Un Usuario no puede usar funciones administrativas ni consultar, modificar o eliminar reservas de otra persona (RN04, RN05). En el backend se aplican clases de permiso (la consigna cita como ejemplo un permiso de administrador y un permiso de dueño o administrador) y se filtra el queryset: un Usuario solo recibe sus reservas.
- **Vulnerabilidad / ataque que previene:** Escalada de privilegios y acceso a datos de terceros (IDOR).
- **Implementación:** [COMPLETAR: enlace a los permisos, al filtrado del listado de reservas y al commit o PR]
- **Control:** Caso de seguridad (usuario intenta editar la reserva de otro → 403 o 404 y registro en el log). Revisión de logs ante cada merge a `main`.
- **Responsable:** Dev Backend. QA ejecuta el caso. Responsable de Seguridad revisa el criterio 403/404.

### Política 5 — Gestión de secretos

- **Política:** `SECRET_KEY`, credenciales de base de datos y otras claves viven en variables de entorno (`.env` incluido en `.gitignore`). `DEBUG=False` en el despliegue. En la app, la URL base y las claves están en `local.properties` / `BuildConfig`, nunca en el código versionado. No deben existir secretos en el historial del repositorio.
- **Vulnerabilidad / ataque que previene:** Exposición de secretos en GitHub.
- **Implementación:** [COMPLETAR: enlace al `.gitignore`, a la forma de leer variables de entorno y al commit o PR, sin pegar valores secretos]
- **Control:** Revisión del repositorio (búsqueda de claves) antes de cada push a `main` y antes de la entrega.
- **Responsable:** Scrum Master / Responsable de Seguridad.

### Política 6 — Comunicación segura (SSL/TLS)

- **Política:** El backend se despliega con HTTPS o, en su defecto, se justifica el entorno local y se configura `network_security_config.xml` para permitir tráfico en claro solo hacia el host de desarrollo.
- **Vulnerabilidad / ataque que previene:** Intercepción de tráfico (sniffing, man-in-the-middle) y fuga del token en redes no confiables.
- **Implementación:** [COMPLETAR: URL HTTPS del despliegue, o justificación del entorno local más enlace a la configuración de red de la app y al commit o PR]
- **Control:** Verificar que el entorno de demostración usa HTTPS o que el tráfico en claro queda limitado al host de desarrollo. Antes de cada review y de la defensa.
- **Responsable:** Dev Backend y Dev Móvil.

### Política 7 — Almacenamiento seguro en el dispositivo

- **Política:** El token se guarda en EncryptedSharedPreferences (o se justifica una alternativa). Nunca se guarda la contraseña.
- **Vulnerabilidad / ataque que previene:** Robo del token o de la contraseña desde el almacenamiento del dispositivo (backup, dispositivo desbloqueado, inspección del almacenamiento en claro).
- **Implementación:** [COMPLETAR: enlace al componente de almacenamiento y al commit o PR]
- **Control:** Revisión de que no se persiste la contraseña y de que el logout borra el token. En cada cambio de sesión.
- **Responsable:** Dev Móvil.

### Política 8 — Registros, monitoreo y auditoría

- **Política:** El backend deja logs de seguridad. Como mínimo: intentos de inicio de sesión fallidos, accesos denegados (403) y modificaciones administrativas. Cada registro incluye fecha y hora, usuario o identificador, acción, recurso y resultado. No se registran contraseñas, tokens ni datos personales innecesarios.
- **Vulnerabilidad / ataque que previene / detecta:** Fuerza bruta, escalada de privilegios e IDOR (detección y evidencia).
- **Implementación:** [COMPLETAR: enlace al mecanismo de logs y al commit o PR]
- **Control:** Revisión semanal de logs y antes de cada merge a `main`. En la defensa se muestra un registro y se justifica qué datos no se registran.
- **Responsable:** Dev Backend y Responsable de Seguridad.

## 📊 Tabla Requerimiento ↔ Política

| Requerimiento funcional / Regla | Riesgo | Política aplicada | Evidencia en el proyecto |
| --- | --- | --- | --- |
| Iniciar sesión (US02) | Fuerza bruta, robo de credenciales | Contraseñas robustas, JWT con expiración, log de intentos fallidos | [COMPLETAR: archivo, captura de log, test asociado] |
| Registrarse (US03) | Credenciales débiles | Contraseñas robustas en backend y en la app | [COMPLETAR: test de contraseña débil → 400] |
| Ver / editar mis reservas (RN04, US06 a US09) | Acceso a datos de terceros (IDOR) | Autorización por propiedad, filtrado del queryset | [COMPLETAR: permiso, test AUT-API de 403/404] |
| Gestión de usuarios y reservas ajenas (RN05, US12) | Escalada de privilegios | Autorización por rol | [COMPLETAR: 403 a un Usuario que llama `/api/usuarios/`] |
| Cerrar sesión (US11) | Reutilización del refresh | Control de sesiones (blacklist + borrado en el dispositivo) | [COMPLETAR: prueba de logout] |
| Consumo de la API desde la app | Intercepción de tráfico, token en el código | HTTPS o justificación local, secretos fuera del repo, token cifrado en el dispositivo | [COMPLETAR: configuración de red y almacenamiento] |
| Modificaciones administrativas | Cambios no auditados | Logs de auditoría | [COMPLETAR: captura de log de una modificación admin] |

## 🔑 Autenticación y autorización

Flujo obligatorio: registro → login → acceso a funcionalidad protegida. Las solicitudes protegidas llevan `Authorization: Bearer <token>` (preferentemente con un interceptor).

- **401:** sin token o token expirado → la app vuelve al login.
- **403:** autenticado pero sin permiso → mensaje de permiso denegado.
- Un Usuario no administra usuarios ni ve reservas de terceros.

[COMPLETAR: enlaces a commits o PR de autenticación y de permisos]

## 📝 Logs y auditoría

Mínimos a demostrar:

- intento de login fallido;
- acceso denegado (403);
- modificación administrativa.

Cada registro: fecha y hora, usuario o identificador, acción, recurso, resultado. Nunca contraseñas, tokens ni datos personales innecesarios.

[COMPLETAR: captura o fragmento de log ofuscado, sin secretos, y enlace al commit]

## 🔒 Casos de prueba de seguridad [obligatorio]

Hay que planificar y ejecutar al menos 3 casos de seguridad, con la plantilla de Test Case, indicando frecuencia y responsable. Detalle en [Testing](📌-Testing). Resumen:

| ID | Caso | Resultado esperado | Frecuencia | Responsable |
| --- | --- | --- | --- | --- |
| SEC-01 | Registro con contraseña débil | Rechazado (**400**) | Cada cambio de validación y antes de `main` | QA / Dev Backend |
| SEC-02 | Solicitud sin token o con token expirado | **401** | En la colección de API, antes de cada release | QA / Dev Móvil |
| SEC-03 | Un Usuario intenta editar la reserva de otro | **403** o **404**, y registro en el log | Antes de cada merge a `main` | QA / Responsable de Seguridad |

Implementación deseable (no obligatoria): limitación de intentos de login (throttling) y CORS restringido a los orígenes del frontend web.

[COMPLETAR: enlaces a los Issues de estos casos y al video, si existe]
