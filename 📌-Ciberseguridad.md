# 🔐 Ciberseguridad

Si se completó el curso Cisco “Introducción a la Ciberseguridad”, se puede adjuntar el certificado.

🔗 Certificado Cisco: [COMPLETAR: URL o “no se adjunta”]  
🔗 Video: [COMPLETAR: URL]  
🔗 Commits o PR de seguridad: [COMPLETAR: URL]

## 🛡️ Plan de seguridad

Para cada política: qué se establece, el ataque que previene, la implementación (archivo o configuración, con enlace al commit o PR), el control y el responsable (rol simulado).

| Política | Vulnerabilidad / ataque que previene | Implementación | Control | Responsable |
| --- | --- | --- | --- | --- |
| Contraseñas robustas: más de 8 caracteres, alfanuméricas y con al menos un carácter especial. Validación en backend y en la app. | Fuerza bruta y credenciales débiles | [COMPLETAR: enlace] | Caso de registro con contraseña débil (400), antes de merge a `main` | Dev Backend y Dev Móvil |
| Autenticación JWT (u otro mecanismo justificado). Se elige JWT porque se adapta a una app que consume una API, permite expirar el access token y renovarlo con refresh, y se envía en `Authorization: Bearer`. | Robo de sesión de larga duración | [COMPLETAR: enlace] | Login válido, credenciales inválidas y solicitud sin token o con token expirado (401) | Dev Backend y Dev Móvil |
| Control de sesiones: expiración del access, renovación con refresh, logout que invalida el refresh (blacklist) y borrado del token en el dispositivo. | Reutilización de un token después del logout | [COMPLETAR: enlace] | Logout + intento de refresh rechazado, antes de cada release | Dev Backend y Dev Móvil |
| Autorización por roles y propiedad (RN04, RN05): un Usuario no usa funciones administrativas ni opera reservas ajenas. Permisos en la API y filtrado del queryset. | Escalada de privilegios e IDOR | [COMPLETAR: enlace] | Editar reserva ajena → 403 o 404 y log; revisión de logs antes de `main` | Dev Backend, QA y Responsable de Seguridad |
| Gestión de secretos: `SECRET_KEY` y credenciales en variables de entorno (`.env` en `.gitignore`); `DEBUG=False` en despliegue. En la app, URL y claves en `local.properties` / `BuildConfig`, nunca en el código versionado. | Exposición de secretos en el repositorio | [COMPLETAR: enlace al `.gitignore`, sin valores secretos] | Revisión del repo antes de `main` y de la entrega | Scrum Master / Responsable de Seguridad |
| Comunicación segura (SSL/TLS): backend con HTTPS o justificación del entorno local y `network_security_config.xml` que permita tráfico en claro solo hacia el host de desarrollo. | Intercepción de tráfico | [COMPLETAR: URL HTTPS o justificación y enlace] | Verificar HTTPS o el host de desarrollo antes de cada review y de la defensa | Dev Backend y Dev Móvil |
| Almacenamiento seguro: el token se guarda en EncryptedSharedPreferences (o se justifica una alternativa). Nunca se guarda la contraseña. | Robo del token o de la contraseña en el dispositivo | [COMPLETAR: enlace] | Verificar que no se persiste la contraseña y que el logout borra el token | Dev Móvil |
| Logs de seguridad: intentos de login fallidos, accesos denegados (403) y modificaciones administrativas. Cada registro: fecha y hora, usuario o identificador, acción, recurso y resultado. No se registran contraseñas, tokens ni datos personales innecesarios. | Detecta fuerza bruta, escalada de privilegios e IDOR | [COMPLETAR: enlace] | Revisión de logs antes de cada merge a `main` | Dev Backend y Responsable de Seguridad |

## 📊 Tabla Requerimiento ↔ Política

| Requerimiento funcional / Regla | Riesgo | Política aplicada | Evidencia en el proyecto |
| --- | --- | --- | --- |
| Iniciar sesión | Fuerza bruta, robo de credenciales | Contraseñas robustas, JWT con expiración, log de intentos fallidos | [COMPLETAR] |
| Registrarse | Credenciales débiles | Contraseñas robustas en backend y en la app | [COMPLETAR] |
| Ver o editar mis reservas (RN04) | Acceso a datos de terceros (IDOR) | Autorización por propiedad y filtrado del queryset | [COMPLETAR] |
| Gestión de usuarios y reservas ajenas (RN05) | Escalada de privilegios | Autorización por rol | [COMPLETAR] |
| Cerrar sesión | Reutilización del refresh | Control de sesiones | [COMPLETAR] |

## 🔑 Autenticación y autorización

Flujo: registro → login → acceso a funcionalidad protegida. Las solicitudes protegidas llevan `Authorization: Bearer <token>`.

- **401:** sin token o token expirado → la app vuelve al login.
- **403:** autenticado sin permiso → mensaje de permiso denegado.
- Un Usuario no administra usuarios ni ve reservas de terceros (permisos de rol y de propiedad; el listado de un Usuario solo incluye sus reservas).

## 📝 Logs y auditoría

Se registran, como mínimo: intentos de login fallidos, accesos denegados (403) y modificaciones administrativas. No se registran contraseñas, tokens ni datos personales innecesarios.

[COMPLETAR: captura o fragmento de log ofuscado, y enlace al commit]

## 🔒 Casos de prueba de seguridad

Al menos 3 casos, con frecuencia y responsable.

| ID | Caso | Resultado esperado | Frecuencia | Responsable |
| --- | --- | --- | --- | --- |
| SEC-01 | Registro con contraseña débil | 400 | Cada cambio de validación y antes de `main` | QA / Dev Backend |
| SEC-02 | Solicitud sin token o con token expirado | 401 | En la colección de API, antes de cada release | QA / Dev Móvil |
| SEC-03 | Un Usuario intenta editar la reserva de otro | 403 o 404, y registro en el log | Antes de cada merge a `main` | QA / Responsable de Seguridad |
