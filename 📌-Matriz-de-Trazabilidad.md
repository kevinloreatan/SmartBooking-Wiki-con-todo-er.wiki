# 🧭 Matriz de trazabilidad

Cada requerimiento de testing, cada caso de prueba y cada política de seguridad debe poder rastrearse hasta una Historia de Usuario (y, cuando corresponda, hasta una regla de negocio o un endpoint).

🔗 [Copia en Sheets, si existe]([COMPLETAR: URL])

| Historia | Regla / RF | Activity o recurso | Endpoint | Política de seguridad | Casos de prueba | Código de automatización |
| --- | --- | --- | --- | --- | --- | --- |
| US01 Splash | RF de ingreso a la app | SplashActivity | — | — | Visualización y pase al Login | — (manual o UI, si se incluye) |
| US02 Inicio de sesión | RF-02 | LoginActivity | POST `/api/auth/login/` | JWT, contraseñas, logs de fallo | TC-01, TC-02, TC-12 (SEC-02) | AUT-UNIT (si aplica), AUT-API, AUT-UI |
| US03 Registro | RF-01, RNF contraseña robusta | RegistroActivity | POST `/api/auth/register/` | Contraseñas robustas | TC-03, TC-04 (SEC-01) | AUT-UNIT, AUT-API |
| US04 Home según rol | RF-13, RN05 | HomeActivity | — (usa la sesión ya autenticada) | Autorización por rol (ocultar no alcanza) | Menú de Usuario vs Administrador | AUT-UI (opcional) |
| US05 Crear reserva | RF-05, RN01, RN02, RN03 | ReservaFormActivity | POST `/api/reservas/` | Validación de negocio en servidor | TC-05, TC-06, TC-07, TC-08 | AUT-UNIT, AUT-API, AUT-UI |
| US06 Listar reservas | RF-06, RN04, RN05 | ReservasActivity | GET `/api/reservas/` | Autorización y filtrado del queryset | TC-09, TC-15 | AUT-API, AUT-NET (estados de error) |
| US07 Detalle de reserva | RF-07, RN04 | ReservaDetalleActivity | GET `/api/reservas/{id}/` | Propiedad (IDOR) | Acceso propio OK; ajeno 403/404 | AUT-API |
| US08 Modificar reserva | RF-08, RN01 a RN05 | ReservaFormActivity | PUT/PATCH `/api/reservas/{id}/` | Propiedad + validaciones | Edición válida; solapamiento; ajena (SEC-03, TC-13) | AUT-API |
| US09 Cancelar reserva | RF-09, RN04 | ReservaDetalleActivity | DELETE `/api/reservas/{id}/` | Propiedad | TC-10 | AUT-UI / AUT-API |
| US10 Perfil | RF-04 | PerfilActivity | GET/PUT `/api/perfil/` | Solo el perfil propio | Ver y editar datos propios | AUT-API |
| US11 Cerrar sesión | RF-03 | PerfilActivity | POST `/api/auth/logout/` | Control de sesiones, blacklist, borrado del token | Logout + refresh rechazado | AUT-API |
| US12 Gestión de usuarios | RF-10, RN05 | UsuariosActivity | GET/PATCH `/api/usuarios/`, `/api/usuarios/{id}/` | Autorización por rol, log admin | TC-11 | AUT-API |
| US13 Sala multimedia | RF-11 | SalaActivity | [COMPLETAR: si el recurso viene de la API o es local] | — | Imagen y/o video visibles | ACC (descripción del media) |
| US14 Contacto | RF-12 | ContactoActivity | — (puede ser contenido local) | No exponer datos personales innecesarios en logs | Datos de contacto visibles | ACC |
| ACC-01 TalkBack | RNF-12 | Flujo login + alta de reserva | — | Usabilidad y accesibilidad | TC-14 | ACC |
| AUT-E2E-01 Smoke APK | RNF-14 | APK de la release | Conjunto crítico | — | Flujo smoke instalado | AUT-E2E |

[COMPLETAR: pegar IDs reales de Issues, nombres de Clase#método cuando existan tests, y URLs de PR en verde]

Cómo se usa en la defensa: el tribunal puede pedir rastrear un test automatizado hasta su Historia de Usuario. Se parte del código de automatización (por ejemplo `AUT-API-…`), se busca la fila, se muestra el caso de la planilla y el Issue `#US…`.
