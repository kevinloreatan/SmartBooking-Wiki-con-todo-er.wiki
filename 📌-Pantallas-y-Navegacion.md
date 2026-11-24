# 📱 Pantallas y navegación

## 📱 Activities mínimas

| Activity | Contenido mínimo | Historia |
| --- | --- | --- |
| SplashActivity | Bienvenida / logo al abrir la app. | US01 |
| LoginActivity | Email o usuario y contraseña; enlace a registro. | US02 |
| RegistroActivity | Formulario con validación de contraseña robusta (más de 8 caracteres, alfanuméricos y al menos un carácter especial). | US03 |
| HomeActivity | Menú o panel que varía según el rol (Administrador / Usuario). | US04 |
| ReservasActivity | Listado con RecyclerView (propias o todas, según rol). | US06 |
| ReservaFormActivity | Alta y modificación de reserva, reutilizando el mismo formulario (fecha, hora de inicio, hora de fin, motivo u observaciones). | US05, US08 |
| ReservaDetalleActivity | Detalle con acciones Editar / Cancelar (diálogo de confirmación). | US07, US09 |
| PerfilActivity | Datos del usuario y opción de cerrar sesión. | US10, US11 |
| UsuariosActivity | Solo Administrador: listado y gestión de usuarios (listar, activar/desactivar, cambiar rol). | US12 |
| SalaActivity | Recurso multimedia de la sala: imagen y/o video (VideoView, ExoPlayer o similar). | US13 |
| ContactoActivity | Datos de contacto del coworking (email, teléfono, ubicación). | US14 |

Capturas: [Diseño](📌-Diseño).

## 🧭 Navegación

La consigna exige una navegación bien definida: desde toda Activity hija se puede volver a su padre (`parentActivityName`, botón Up y botón Back).

```mermaid
flowchart TD
    Splash[SplashActivity] --> Login[LoginActivity]
    Login --> Registro[RegistroActivity]
    Registro --> Login
    Login --> Home[HomeActivity]
    Home --> Reservas[ReservasActivity]
    Home --> Perfil[PerfilActivity]
    Home --> Usuarios[UsuariosActivity]
    Home --> Sala[SalaActivity]
    Home --> Contacto[ContactoActivity]
    Reservas --> FormAlta[ReservaFormActivity alta]
    Reservas --> Detalle[ReservaDetalleActivity]
    Detalle --> FormEdicion[ReservaFormActivity edición]
    Detalle -->|Cancelar con confirmación| Reservas
    Perfil -->|Cerrar sesión| Login
```

Propuesta de Activity padre (ajustable si la implementación propia define otro árbol, siempre que se pueda volver):

| Activity | Padre sugerido |
| --- | --- |
| SplashActivity | — (origen) |
| LoginActivity | — (tras el Splash; no volver al Splash con Back de forma que quede un bucle confuso) |
| RegistroActivity | LoginActivity |
| HomeActivity | — (raíz autenticada; Back no debería devolver al Login si la sesión sigue activa, salvo que se documente y pruebe ese criterio) |
| ReservasActivity, PerfilActivity, UsuariosActivity, SalaActivity, ContactoActivity | HomeActivity |
| ReservaDetalleActivity | ReservasActivity |
| ReservaFormActivity | ReservasActivity o ReservaDetalleActivity, según se abra para alta o para edición |

[COMPLETAR: confirmar el árbol real de `parentActivityName` y el comportamiento del botón Back después del login]

## 🔄 Traspaso de información

El paso de datos entre Activities se hace mediante Intent (extras, Serializable o Parcelable). Ejemplo típico: el identificador o el objeto Reserva del listado al detalle, y del detalle al formulario de edición.

## 🚦 Estados de interfaz (obligatorios)

En listados y formularios que llaman a la API deben verse, según corresponda:

- carga (progress);
- lista vacía;
- error de red;
- error HTTP 400 (validación visible, por ejemplo con `TextInputLayout.setError()`);
- error HTTP 401 (volver al login);
- error HTTP 403 (mensaje de permiso denegado).

## 👥 Visibilidad según el rol

- Un Usuario no ve `UsuariosActivity` ni acciones administrativas en el Home (RN05).
- Un Usuario solo ve sus reservas en el listado (RN04). La API también filtra y deniega el acceso a reservas ajenas: ocultar una opción en la interfaz no reemplaza el control del servidor.
