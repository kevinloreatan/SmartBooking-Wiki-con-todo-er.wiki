# 🎨 Diseño

Esta página reúne el modelo de datos, el diagrama de clases simplificado (solo conceptual, sin código fuente) y las capturas de las Activities. Si el backend se reutiliza del Final de Programador Web, hay que actualizar el DER, el modelo relacional y el script de base de datos cuando se agreguen tablas o campos.

[COMPLETAR: si el DER del proyecto web ya existe, enlazarlo y documentar acá las diferencias respecto de esta versión]

## 🧱 Entidades principales

En la etapa inicial el coworking administra **una sola sala**, pero el modelo contempla la entidad Sala para no atar la reserva a un valor hardcodeado y para poder asociar el recurso multimedia (imagen y/o video) pedido en `SalaActivity`.

### Usuario

Representa a las personas que se registran o que el administrador gestiona.

| Campo | Tipo sugerido | Descripción |
| --- | --- | --- |
| id | entero, PK | Identificador único. |
| email | texto, único | Credencial de acceso (también puede usarse un nombre de usuario; debe quedar documentado en el README de la app). |
| password | hash | Contraseña nunca se guarda en texto plano ni se envía de vuelta en las respuestas. |
| nombre | texto | Nombre. |
| apellido | texto | Apellido. |
| telefono | texto, opcional | Dato de perfil. |
| rol | texto o enumeración | `Administrador` o `Usuario`. |
| activo | booleano | Permite activar o desactivar la cuenta (gestión del administrador). |
| fecha_alta | fecha y hora | Alta del registro. |

[COMPLETAR: ajustar nombres de campos a los que realmente tenga el modelo / script SQL del proyecto]

### Sala

| Campo | Tipo sugerido | Descripción |
| --- | --- | --- |
| id | entero, PK | Identificador único. |
| nombre | texto | Nombre de la sala. |
| descripcion | texto | Descripción visible en la app. |
| capacidad | entero, opcional | Si el modelo web ya lo incluye, se mantiene. |
| imagen | ruta o URL | Recurso de imagen para `SalaActivity`. |
| video | ruta o URL | Recurso de video (VideoView, ExoPlayer o similar). |

En el arranque puede existir una única fila de sala. Las reservas se asocian a esa sala.

### Reserva

CRUD obligatorio de la app. Persistencia real en MySQL a través de la API.

| Campo | Tipo sugerido | Descripción |
| --- | --- | --- |
| id | entero, PK | Identificador único. |
| usuario_id | FK a Usuario | Dueño de la reserva. |
| sala_id | FK a Sala | Sala reservada (en esta etapa, la única sala). |
| fecha | fecha | Día de la reserva. |
| hora_inicio | hora | Inicio de la franja. |
| hora_fin | hora | Fin de la franja (posterior a la hora de inicio, RN03). |
| motivo | texto | Motivo u observaciones. |
| estado | texto o enumeración | Por ejemplo `activa` o `cancelada`, si la baja es lógica. Si la baja es física (DELETE), documentarlo. |
| creado_en | fecha y hora | Alta. |
| actualizado_en | fecha y hora | Última modificación. |

Las reglas RN01 (sin superposición en la misma sala, misma fecha y franja solapada), RN02 (sin fechas u horarios pasados) y RN03 se validan en el backend. RN04 y RN05 se resuelven con autorización y filtrado del conjunto de reservas.

### Tablas complementarias del mecanismo de autenticación

Si se utiliza SimpleJWT (u equivalente) con cierre de sesión que invalida el refresh token, el motor suele persistir una lista negra de tokens. Esas tablas son de infraestructura, no de negocio, y no deben exponerse como endpoints de la app.

Los logs de seguridad pueden guardarse en archivo o en una tabla de auditoría. En cualquier caso **no** se registran contraseñas, tokens ni datos personales innecesarios.

[COMPLETAR: confirmar si el script SQL incluye tablas de blacklist, auditoría u otras heredadas del proyecto web]

## 🗂️ DER

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : realiza
    SALA ||--o{ RESERVA : "es reservada en"

    USUARIO {
        int id PK
        string email UK
        string password_hash
        string nombre
        string apellido
        string telefono
        string rol
        boolean activo
        datetime fecha_alta
    }

    SALA {
        int id PK
        string nombre
        string descripcion
        int capacidad
        string imagen
        string video
    }

    RESERVA {
        int id PK
        int usuario_id FK
        int sala_id FK
        date fecha
        time hora_inicio
        time hora_fin
        string motivo
        string estado
        datetime creado_en
        datetime actualizado_en
    }
```

## 📊 Modelo relacional

Notación informal de claves:

- **USUARIO** (**id**, email, password_hash, nombre, apellido, telefono, rol, activo, fecha_alta)
  - email único.
  - rol ∈ {Administrador, Usuario}.
- **SALA** (**id**, nombre, descripcion, capacidad, imagen, video)
- **RESERVA** (**id**, *usuario_id*, *sala_id*, fecha, hora_inicio, hora_fin, motivo, estado, creado_en, actualizado_en)
  - *usuario_id* → USUARIO.id
  - *sala_id* → SALA.id
  - Restricción de negocio RN01: no puede haber dos reservas activas de la misma sala con la misma fecha y franjas horarias superpuestas.
  - Restricción de negocio RN03: hora_fin > hora_inicio.
  - Restricción de negocio RN02: la franja no puede estar en el pasado.

Cardinalidades:

- Un usuario realiza cero o muchas reservas.
- Una reserva pertenece a un único usuario.
- Una sala tiene cero o muchas reservas.
- Una reserva pertenece a una única sala.

[COMPLETAR: pegar el script SQL actualizado o el enlace al archivo en el repositorio del backend, sin incluir credenciales]

## 🏗️ Diagrama de clases simplificado

El siguiente diagrama es conceptual: muestra responsabilidades y relaciones, no implementaciones ni código.

```mermaid
classDiagram
    class Usuario {
        id
        email
        nombre
        apellido
        rol
        activo
    }
    class Reserva {
        id
        fecha
        horaInicio
        horaFin
        motivo
        estado
    }
    class Sala {
        id
        nombre
        descripcion
        recursoMultimedia
    }
    class Perfil {
        datosEditables
    }

    Usuario "1" --> "*" Reserva : realiza
    Sala "1" --> "*" Reserva : aloja
    Usuario "1" --> "1" Perfil : tiene

    class CapaPresentacion {
        Activities
        navegacion
        formularios
        RecyclerView
    }
    class CapaDatos {
        clienteHTTP
        modelosJSON
        repositorios
        almacenamientoSeguroDelToken
    }
    class APIREST {
        autenticacionJWT
        reservas
        perfil
        usuarios
        validacionesRN
        permisosPorRol
    }

    CapaPresentacion --> CapaDatos : solicita datos
    CapaDatos --> APIREST : HTTP + Bearer token
    APIREST --> Usuario
    APIREST --> Reserva
    APIREST --> Sala
```

Organización de paquetes esperada en la app (ejemplo de la consigna): `ui`, `data/api`, `data/model`, `data/repository`, `utils`. Es deseable el patrón MVVM con ViewModel y LiveData.

En el backend se espera el uso correcto del ORM de Django, con models, serializers, views o viewsets, routers, validaciones, manejo de errores, relaciones y migraciones. Las clases de permiso citadas por la consigna como ejemplo son un permiso de administrador y un permiso de dueño o administrador, aplicadas a las vistas correspondientes, junto con el filtrado del queryset según la persona autenticada.

[COMPLETAR: si se desea un diagrama más apegado a los nombres reales de paquetes o módulos del proyecto, actualizarlo cuando el código propio esté estable, sin pegar el código fuente en esta Wiki]

## 📸 Capturas de las Activities

Hace falta una captura (o enlace a Figma) de cada Activity mínima. Las imágenes pueden subirse a la Wiki del repositorio de la app o dejarse en una carpeta de documentación, siempre sin secretos visibles (tokens, contraseñas, `SECRET_KEY`).

| Activity | Qué debe verse en la captura | Archivo o enlace |
| --- | --- | --- |
| SplashActivity | Pantalla de bienvenida / logo | [COMPLETAR] |
| LoginActivity | Email o usuario, contraseña y enlace a registro | [COMPLETAR] |
| RegistroActivity | Formulario con validación de contraseña robusta | [COMPLETAR] |
| HomeActivity | Menú o panel según el rol (Administrador / Usuario) | [COMPLETAR: una captura por rol] |
| ReservasActivity | Listado con RecyclerView (propias o todas, según rol) | [COMPLETAR] |
| ReservaFormActivity | Alta o modificación (fecha, hora de inicio, hora de fin, motivo) | [COMPLETAR] |
| ReservaDetalleActivity | Detalle con acciones Editar / Cancelar | [COMPLETAR] |
| PerfilActivity | Datos del usuario y cierre de sesión | [COMPLETAR] |
| UsuariosActivity | Solo administrador: listado y gestión | [COMPLETAR] |
| SalaActivity | Imagen y/o video de la sala | [COMPLETAR] |
| ContactoActivity | Email, teléfono y ubicación del coworking | [COMPLETAR] |
| Estados de UI | Carga (progress), lista vacía, error de red, error 400/401/403 | [COMPLETAR] |

Diseño: estético, coherente y homogéneo, respetando usabilidad y accesibilidad (ver [Accesibilidad](📌-Accesibilidad)).

Figma u otro prototipo: [COMPLETAR: URL con acceso de lectura para docentes, o “no se usa Figma; valen las capturas”]
