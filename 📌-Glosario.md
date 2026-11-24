# 📘 Glosario

| Término | Significado en este proyecto |
| --- | --- |
| Activity | Pantalla principal de Android. Las mínimas están listadas en [Pantallas y navegación](📌-Pantallas-y-Navegacion). |
| API REST | Interfaz HTTP del backend, en JSON, consumida por la app. |
| APK | Paquete instalable de Android. Debe publicarse en una GitHub Release. |
| Bearer token | Forma de enviar el access token en el encabezado `Authorization`. |
| Blacklist | Lista de refresh tokens invalidados al cerrar sesión, para que no puedan renovar el acceso. |
| CRUD | Alta, consulta, modificación y baja. En este final, el CRUD obligatorio es el de reservas. |
| DER | Diagrama de entidad-relación de la base. Ver [Diseño](📌-Diseño). |
| DRF | Django REST Framework. |
| IDOR | Insecure Direct Object Reference: acceder a un recurso de otra persona adivinando o cambiando el identificador. Lo cubren RN04 y la autorización por propiedad. |
| Issue / #US / #TK | Pedido de trabajo en GitHub. `#US` es una Historia de Usuario; `#TK` es una tarea. |
| JWT | JSON Web Token. Mecanismo de autenticación elegido (o a justificar si se usa otro). |
| Kanban | Tablero con columnas Product Backlog, To Do, In Progress, Testing (QA) y Done. |
| main / develop / feature | Flujo de ramas obligatorio. La corrección se hace sobre `main`. |
| Milestone | Hito de GitHub. Se sugiere “Release 1.0 – App Móvil”. |
| minSdk 21 | Versión mínima de Android (5.0). Es un requisito de la consigna. |
| Newman | Herramienta de línea de comandos para ejecutar una colección de Postman. |
| parentActivityName | Declaración de la Activity padre, para el botón Up. |
| RN01–RN05 | Reglas de negocio mínimas. Ver [Reglas de negocio](📌-Reglas-de-Negocio). |
| RecyclerView | Lista desplazable de Android, usada en el listado de reservas (y en usuarios, si corresponde). |
| Retrofit | Cliente HTTP típico de la app para consumir la API. |
| Review | Encuentro obligatorio de avance: 24/11/2026 y 01/12/2026 a las 18:30 (hora de Argentina). |
| SimpleJWT | Biblioteca habitual de JWT para DRF. |
| TalkBack | Lector de pantalla de Android, obligatorio en el informe de accesibilidad. |
| WCAG 2.2 AA | Pautas de accesibilidad web, aplicadas aquí al entorno móvil. |
