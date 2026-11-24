# 🏛️ Arquitectura

SmartBooking se organiza en dos grandes partes que se comunican por HTTP/JSON:

1. **Aplicación móvil Android**, escrita en Java, que presenta las pantallas, valida formularios en el dispositivo y consume la API.
2. **API REST** en Django REST Framework, que aplica las reglas de negocio, la autenticación JWT, la autorización por rol y la persistencia en MySQL.

De forma opcional puede mantenerse la SPA en Angular, o usarse Django Admin, para demostrar que una reserva hecha en la app aparece también en el entorno web.

```mermaid
flowchart LR
    subgraph Dispositivo["Dispositivo Android"]
        UI[Activities y navegación]
        Repo[Capa de datos]
        Pref[Almacenamiento seguro del token]
        UI --> Repo
        Repo --> Pref
    end

    subgraph Servidor["Backend"]
        API[API REST DRF]
        Auth[JWT y permisos]
        ORM[ORM y validaciones RN01 a RN05]
        DB[(MySQL)]
        API --> Auth
        API --> ORM
        ORM --> DB
        Auth --> ORM
    end

    subgraph Web["Entorno web - deseable"]
        Angular[Angular o Django Admin]
        Angular --> API
    end

    Repo -->|"HTTPS o entorno local justificado\nAuthorization Bearer access"| API
```

## 📱 Aplicación móvil

Requisitos de entorno:

- Lenguaje: Java.
- IDE: Android Studio **Giraffe | 2022.3.1** (la versión de trabajo del proyecto; no es necesario actualizar el IDE para cumplir la consigna).
- Android 5.0 (API 21) o superior (`minSdk` 21).
- Ejecución en emulador o dispositivo físico.
- Consumo de API con Retrofit (o Volley) y conversión JSON con Gson o Moshi.

La consigna pide una arquitectura organizada en paquetes, por ejemplo:

| Paquete (ejemplo) | Responsabilidad |
| --- | --- |
| `ui` | Activities, adapters, layouts, navegación. |
| `data/api` | Definición de endpoints, cliente HTTP, interceptor del token. |
| `data/model` | Representación de los JSON (usuario, reserva, perfil, errores). |
| `data/repository` | Orquesta las llamadas a la API para la interfaz. |
| `utils` | Ayudas de validación de formularios, fechas, mensajes. |

Es deseable el patrón MVVM con ViewModel y LiveData, pero no es obligatorio.

### Comunicación con la API

- Las solicitudes protegidas llevan el encabezado `Authorization: Bearer <token>`, preferentemente agregado por un interceptor de OkHttp.
- El token de acceso se renueva con el refresh token antes de que la sesión quede inutilizable, según el [plan de seguridad](📌-Ciberseguridad).
- El token se guarda en el dispositivo con un almacenamiento cifrado (la consigna cita EncryptedSharedPreferences, u otra alternativa justificada). **Nunca se guarda la contraseña.**
- La URL base y cualquier clave de compilación viven en `local.properties` / `BuildConfig`, nunca en el código versionado.
- La app debe manejar estados de **carga**, **lista vacía**, **error de red** y errores HTTP:
  - 401 → volver al login;
  - 403 → mensaje de permiso denegado;
  - 400 → mostrar errores de validación (mensajes estructurados del backend).
- El traspaso de información entre Activities se hace con Intent (extras, Serializable o Parcelable), por ejemplo el identificador o el objeto reserva del listado al detalle.
- La navegación debe permitir volver a la Activity padre (`parentActivityName`, botón Up y botón Back). Ver [Pantallas y navegación](📌-Pantallas-y-Navegacion).

## ⚙️ Backend

La API incluye models, serializers, views o viewsets, routers, validaciones, manejo de errores, relaciones entre entidades y migraciones. Se evalúa el uso correcto del ORM.

Obligatorio:

- Respuestas JSON con códigos HTTP correctos: 200, 201, 204, 400, 401, 403, 404.
- Mensajes de error estructurados, por ejemplo `{"detail": "...", "campo": ["..."]}`, para que la app pueda mostrarlos.
- Validación de las reglas RN01 a RN05 en el serializer o en la vista.
- Script de base de datos actualizado, DER y modelo relacional si se agregan tablas o campos respecto del Final Web.
- Autenticación consumida desde la app (registro → login → acceso a funcionalidad protegida).
- Permisos por rol y por propiedad sobre cada reserva.
- Filtrado del listado: un usuario no administrador solo recibe sus reservas.
- Logs de seguridad (intentos de login fallidos, accesos denegados y modificaciones administrativas), sin contraseñas ni tokens.

Deseable: backend desplegado en un servicio accesible por HTTPS (Render, Railway, PythonAnywhere u otro); throttling de intentos de login; CORS restringido a los orígenes del frontend web.

Detalle de contratos: [Endpoints](📌-Endpoints).

## 🗄️ Base de datos

Motor relacional: **MySQL** (u otro motor relacional, si se justifica). Toda operación CRUD de reservas debe persistir de verdad; no se admiten datos simulados en la app.

Modelo: [Diseño](📌-Diseño).

## 🔐 Seguridad en la arquitectura (visión general)

| Punto | Decisión de diseño |
| --- | --- |
| Autenticación | JWT con access token de corta duración y refresh token. |
| Cierre de sesión | Invalidación del refresh (blacklist) y borrado del token en el dispositivo. |
| Autorización | Rol (Administrador / Usuario) y propiedad de la reserva (RN04, RN05). |
| Secretos | Variables de entorno en el backend (`.env` en `.gitignore`); `DEBUG=False` en despliegue; nada de secretos en el repositorio. |
| Transporte | HTTPS en despliegue, o justificación del entorno local con una configuración de red que permita tráfico en claro solo hacia el host de desarrollo. |

El detalle de cada política está en [Ciberseguridad](📌-Ciberseguridad).

## Qué no forma parte de este documento

Esta Wiki no incluye implementaciones (ni clases Java, ni serializers, ni views). La evidencia de la implementación (archivos, commits y pull requests) se completa con enlaces cuando el código propio esté en el repositorio de la app o del backend:

[COMPLETAR: enlace a la estructura de paquetes de la app y al módulo de la API, una vez publicados en el repo del examen]
