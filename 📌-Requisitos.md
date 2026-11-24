# 📋 Requisitos

Requerimientos tomados de la consigna del Final Libre. Sirven de base para las [historias de usuario](📌-Historias-de-Usuario), las [reglas de negocio](📌-Reglas-de-Negocio), el [plan de seguridad](📌-Ciberseguridad) y las pruebas.

## 👥 Tipos de usuarios

| Perfil | Puede |
| --- | --- |
| Administrador | Iniciar sesión; administrar usuarios (listar, activar/desactivar, cambiar rol); administrar todas las reservas (CRUD completo). |
| Usuario | Registrarse; iniciar sesión; ver y editar su perfil; crear, consultar, modificar y cancelar sus propias reservas. |

## 📅 CRUD obligatorio: reservas

Desde la app móvil debe ser posible:

- **Alta** de reserva (fecha, hora de inicio, hora de fin, motivo u observaciones).
- **Consulta** (listado y detalle).
- **Modificación**.
- **Baja** (cancelación o eliminación, con confirmación previa).

Todos los datos persisten en MySQL (u otro motor relacional) a través de la API. No se aceptan funcionalidades simuladas ni proyectos incompletos.

## 📋 Requerimientos funcionales (resumen)

| Código | Requerimiento | Actor | Relación |
| --- | --- | --- | --- |
| RF-01 | Registrarse con contraseña robusta | Visitante | [Historias de usuario](📌-Historias-de-Usuario#us01-registro) |
| RF-02 | Iniciar sesión y obtener tokens | Usuario / Administrador | Login JWT |
| RF-03 | Cerrar sesión (invalidar refresh y borrar token en el dispositivo) | Autenticado | Seguridad de sesión |
| RF-04 | Ver y editar el perfil propio | Autenticado | `/api/perfil/` |
| RF-05 | Crear una reserva | Usuario / Administrador | RN01, RN02, RN03 |
| RF-06 | Listar reservas (propias o todas, según rol) | Autenticado | RN04, RN05 |
| RF-07 | Ver el detalle de una reserva | Dueño o Administrador | RN04, RN05 |
| RF-08 | Modificar una reserva | Dueño o Administrador | RN01 a RN05 |
| RF-09 | Cancelar o eliminar una reserva, con diálogo de confirmación | Dueño o Administrador | RN04, RN05 |
| RF-10 | Administrar usuarios (listar, activar/desactivar, cambiar rol) | Solo Administrador | RN05 |
| RF-11 | Ver recurso multimedia de la sala | Autenticado | `SalaActivity` |
| RF-12 | Ver datos de contacto del coworking | Autenticado (o según se defina en la app) | `ContactoActivity` |
| RF-13 | Menú o panel de inicio según el rol | Autenticado | `HomeActivity` |
| RF-14 | Sincronización con el entorno web (deseable) | Sistema | Angular o Django Admin |

## 📱 Activities mínimas

| Activity | Contenido mínimo |
| --- | --- |
| SplashActivity / LoginActivity | Ingreso con email o usuario y contraseña; enlace a registro. |
| RegistroActivity | Formulario con validación de contraseña robusta. |
| HomeActivity | Menú o panel que varía según el rol (Administrador / Usuario). |
| ReservasActivity | Listado con RecyclerView (propias o todas, según rol). |
| ReservaFormActivity | Alta y modificación de reserva, reutilizando el mismo formulario. |
| ReservaDetalleActivity | Detalle con acciones Editar / Cancelar (diálogo de confirmación). |
| PerfilActivity | Datos del usuario y opción de cerrar sesión. |
| UsuariosActivity | Solo Administrador: listado y gestión de usuarios. |
| SalaActivity (multimedia) | Imagen y/o video de la sala (VideoView, ExoPlayer o similar). |
| ContactoActivity | Email, teléfono y ubicación del coworking. |

Navegación y traspaso de datos: [Pantallas y navegación](📌-Pantallas-y-Navegacion).

## 🛠️ Requisitos de desarrollo de la app [obligatorios]

- Navegación bien definida: desde toda Activity hija se puede volver a su padre (`parentActivityName` / botón Up / botón Back).
- Traspaso de información entre Activities mediante Intent (extras, Serializable o Parcelable).
- CRUD de reservas funcional contra la API, sin datos simulados.
- Envío del token en `Authorization: Bearer <token>` en las solicitudes protegidas (preferentemente con un interceptor de OkHttp).
- Manejo de estados: carga (progress), lista vacía, error de red y errores HTTP (401 → login; 403 → permiso denegado; 400 → errores de validación).
- Validación de formularios en la app (campos requeridos, formatos, fechas) con mensajes claros (`TextInputLayout.setError()` o equivalente visible).
- Diseño estético, coherente y homogéneo, con criterios de usabilidad y accesibilidad.
- Arquitectura organizada en paquetes (por ejemplo `ui`, `data/api`, `data/model`, `data/repository`, `utils`). Deseable: MVVM con ViewModel y LiveData.
- APK generado (release o debug firmado) publicado en GitHub Releases.

## 📐 Requerimientos no funcionales

| Código | Requerimiento |
| --- | --- |
| RNF-01 | Lenguaje Java. IDE Android Studio. |
| RNF-02 | Android 5.0 (API 21) o superior (`minSdk` 21). |
| RNF-03 | Ejecución en emulador o dispositivo físico. |
| RNF-04 | Consumo de API con Retrofit (o Volley) y JSON con Gson o Moshi. |
| RNF-05 | Contraseñas robustas: más de 8 caracteres, alfanuméricas y con al menos un carácter especial; validación en backend y en la app. |
| RNF-06 | Autenticación JWT (u otro mecanismo fundamentado) y control de sesión (expiración, refresh, logout con blacklist, borrado en el dispositivo). |
| RNF-07 | Autorización por roles y por propiedad (RN04, RN05). |
| RNF-08 | Gestión de secretos: no versionar `SECRET_KEY`, credenciales ni tokens. |
| RNF-09 | Comunicación segura (SSL/TLS) o justificación del entorno local. |
| RNF-10 | Almacenamiento seguro del token en el dispositivo; nunca guardar la contraseña. |
| RNF-11 | Logs de seguridad en el backend, sin contraseñas, tokens ni datos personales innecesarios. |
| RNF-12 | Accesibilidad: recorrido de un flujo crítico con TalkBack e informe ACC (pautas de Android y WCAG 2.2 AA aplicadas a móvil). |
| RNF-13 | Calidad: plan de pruebas, mínimo 10 casos (incluidos negativos y 3 de seguridad), automatización rastreable y reporte de al menos 3 bugs (uno de accesibilidad). |
| RNF-14 | El APK y la app deben ejecutarse sin errores en el entorno declarado en el README. |

## ⚙️ Requisitos técnicos de la API [obligatorios]

- JSON con códigos HTTP 200, 201, 204, 400, 401, 403 y 404.
- Errores estructurados que la app pueda mostrar.
- Validaciones RN01 a RN05 en serializer o vista.
- Script de base de datos actualizado, DER y modelo relacional si hay cambios respecto del Final Web.

Deseable: API publicada en HTTPS; limitación de intentos de login; CORS restringido.

## 🌿 Requisitos de GitHub y documentación

- Ramas `main` → `develop` → `feature/*`. La corrección se hace sobre `main`.
- Issues de historias (`#US`), tareas (`#TK`), testing (`AUT-…`, `ACC-…`) y bugs, con etiquetas.
- Al menos un Milestone (por ejemplo *Release 1.0 – App Móvil*).
- Tablero Kanban con las columnas Product Backlog, To Do, In Progress, Testing (QA) y Done.
- Pull requests de `feature/*` hacia `develop`, con descripción y autorrevisión.
- README de la app con descripción, tecnologías, instalación, estructura, endpoints, enlace a la release y a los videos, y credenciales de prueba (usuarios de demostración, no reales).
- Wiki del repositorio de la app, con las páginas pedidas por la consigna (Inicio, Diseño, Ciberseguridad, Testing, Accesibilidad) y el resto del material de apoyo de este repositorio.

Ver [Flujo Git](📌-Flujo-Git) e [Instalación](📌-Instalacion).
