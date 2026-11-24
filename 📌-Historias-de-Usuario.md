# 📖 Historias de usuario

Las Historias de Usuario se cargan como Issues en el repositorio de la **app móvil**, con la nomenclatura del Proyecto ABP y los criterios de aceptación en el cuerpo del Issue.

Formato de título utilizado: `US01 - …` (la consigna también admite el prefijo `#US03`). El cuerpo sigue esta plantilla:

```
## Historia de Usuario

Como <rol>, quiero <acción>, para <beneficio>.

## Criterios de Aceptación

### CA-01 - Título

**Dado que** …,
**cuando** …,
**entonces** …
```

En la carpeta `issues/` de este repositorio está el texto listo para copiar a GitHub (incluye labels, milestone y tareas). No están creados en el repositorio del examen: hay que cargarlos desde la cuenta del o de la estudiante. Ver `issues/README.md`.

**Milestone sugerido:** Release 1.0 – App Móvil.

**Labels sugeridos (consigna):** `app`, `backend`, `seguridad`, `automatización`, `accesibilidad`, `bug`.

[COMPLETAR: URL del tablero Kanban y del Milestone cuando existan]

## 📋 Listado

| Issue | Historia | Actor | Relación |
| --- | --- | --- | --- |
| US01 | Visualización de pantalla de bienvenida (Splash) | Visitante | SplashActivity |
| US02 | Inicio de sesión | Usuario / Administrador | LoginActivity, JWT |
| US03 | Registro de usuario | Visitante | RegistroActivity, contraseña robusta |
| US04 | Visualización del Home según el rol | Autenticado | HomeActivity, RN05 |
| US05 | Crear una reserva | Usuario / Administrador | ReservaFormActivity, RN01, RN02, RN03 |
| US06 | Consultar listado de reservas | Autenticado | ReservasActivity, RN04, RN05 |
| US07 | Ver detalle de una reserva | Dueño o Administrador | ReservaDetalleActivity, RN04 |
| US08 | Modificar una reserva | Dueño o Administrador | ReservaFormActivity, RN01 a RN05 |
| US09 | Cancelar una reserva | Dueño o Administrador | Confirmación previa, RN04 |
| US10 | Ver y editar el perfil | Autenticado | PerfilActivity |
| US11 | Cerrar sesión | Autenticado | Logout, blacklist y borrado del token |
| US12 | Gestión de usuarios | Administrador | UsuariosActivity, RN05 |
| US13 | Visualización multimedia de la sala | Autenticado | SalaActivity |
| US14 | Contacto del coworking | Autenticado | ContactoActivity |

Los requerimientos de testing (`AUT-UNIT`, `AUT-NET`, `AUT-API`, `AUT-UI`, `AUT-E2E`, `ACC`) y las plantillas de bugs también están en `issues/`. Cada prueba automatizada debe poder rastrearse hasta un caso de prueba y, a través de él, hasta una Historia de Usuario (ver [Matriz de trazabilidad](📌-Matriz-de-Trazabilidad) y [Testing](📌-Testing)).

## Ejemplo de la consigna (referencia)

La consigna ilustra el estilo con esta historia (el número en el proyecto propio es US05):

> #US03 Como usuario quiero crear una reserva desde la app para asegurar el uso de la sala en el horario que necesito.
>
> Criterios de aceptación:
>
> - El formulario solicita fecha, hora de inicio y hora de fin.
> - Si la franja se superpone con otra reserva, se muestra un mensaje claro y la reserva no se crea.
> - Al confirmar, la reserva aparece en "Mis reservas" y en el panel web.
>
> Tareas: #TK05 Crear ReservaFormActivity · #TK06 Implementar POST /api/reservas/ con Retrofit
