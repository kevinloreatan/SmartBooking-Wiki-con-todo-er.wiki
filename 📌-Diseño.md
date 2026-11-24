# 🎨 Diseño

## 🗂️ DER

En esta etapa hay una sola sala. El modelo incluye Sala para asociar el recurso multimedia de `SalaActivity`.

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
        string rol
        boolean activo
    }

    SALA {
        int id PK
        string nombre
        string descripcion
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
    }
```

[COMPLETAR: ajustar campos si el script SQL del proyecto difiere]

## 📊 Modelo relacional

- **USUARIO** (**id**, email, password_hash, nombre, apellido, rol, activo)
- **SALA** (**id**, nombre, descripcion, imagen, video)
- **RESERVA** (**id**, *usuario_id*, *sala_id*, fecha, hora_inicio, hora_fin, motivo, estado)
  - *usuario_id* → USUARIO.id
  - *sala_id* → SALA.id
  - RN01: no hay dos reservas activas de la misma sala, en la misma fecha, con franjas superpuestas.
  - RN03: hora_fin > hora_inicio.
  - RN02: la franja no puede estar en el pasado.

[COMPLETAR: enlace al script SQL, sin credenciales]

## 🏗️ Diagrama de clases simplificado

Diagrama conceptual (sin código fuente).

```mermaid
classDiagram
    class Usuario {
        id
        email
        nombre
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
        recursoMultimedia
    }
    Usuario "1" --> "*" Reserva : realiza
    Sala "1" --> "*" Reserva : aloja
    class CapaPresentacion {
        Activities
    }
    class CapaDatos {
        clienteHTTP
        almacenamientoSeguroDelToken
    }
    class APIREST {
        autenticacionJWT
        validacionesRN
        permisosPorRol
    }
    CapaPresentacion --> CapaDatos
    CapaDatos --> APIREST
```

## 📸 Capturas de las Activities

Captura de cada Activity mínima, o enlace a Figma, sin secretos visibles.

| Activity | Enlace o archivo |
| --- | --- |
| SplashActivity | [COMPLETAR] |
| LoginActivity | [COMPLETAR] |
| RegistroActivity | [COMPLETAR] |
| HomeActivity (Usuario y Administrador) | [COMPLETAR] |
| ReservasActivity | [COMPLETAR] |
| ReservaFormActivity | [COMPLETAR] |
| ReservaDetalleActivity | [COMPLETAR] |
| PerfilActivity | [COMPLETAR] |
| UsuariosActivity | [COMPLETAR] |
| SalaActivity | [COMPLETAR] |
| ContactoActivity | [COMPLETAR] |

🔗 Figma: [COMPLETAR: URL con acceso de lectura, o “no se usa Figma; valen las capturas”]
