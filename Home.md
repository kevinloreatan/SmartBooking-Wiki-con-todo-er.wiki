# 🛠️ SmartBooking Solutions - Gestión de reservas para espacios de coworking
**Módulo Programador de Aplicaciones para Móviles - Final Libre - 2026**

## 🧾 Descripción del Proyecto

**SmartBooking Solutions** es una aplicación móvil desarrollada para facilitar la gestión de reservas de espacios de coworking, permitiendo a los usuarios organizar y administrar sus reservas desde dispositivos Android.

Actualmente, la gestión de espacios de coworking requiere organizar los horarios de utilización de las salas, registrar las reservas de los usuarios y evitar conflictos entre diferentes solicitudes. Una administración poco organizada puede generar superposiciones de horarios, dificultades para consultar la disponibilidad y problemas al momento de modificar o cancelar una reserva.

Frente a esta problemática, SmartBooking Solutions propone una solución tecnológica que permite centralizar la gestión de reservas mediante una aplicación móvil conectada a un backend desarrollado con Django REST Framework. En esta etapa inicial se trabaja con **una sola sala**.

La aplicación permite a los usuarios registrarse, iniciar sesión, consultar sus reservas, crear nuevas solicitudes, modificar sus datos personales y cancelar reservas existentes. Además, incorpora un rol de administrador que dispone de herramientas para gestionar los usuarios y las reservas del sistema.

La propuesta de valor de SmartBooking Solutions se basa en ofrecer una gestión organizada y segura de las reservas, incorporando características como el control de horarios, la prevención de reservas superpuestas y la diferenciación de permisos según el tipo de usuario.

De esta manera, la plataforma busca facilitar la administración de los espacios de coworking y ofrecer una experiencia sencilla, organizada y accesible para los usuarios.

**Regla de sincronización (deseable):** una reserva creada, modificada o eliminada desde la app móvil debe verse reflejada en la base de datos y en el entorno web (SPA en Angular o, como alternativa mínima, el panel de Django Admin), y viceversa.

[COMPLETAR: si se reutiliza un backend de Programador Web, pegar el enlace y aclarar los cambios; si no, indicar que se construye la API mínima del enunciado]

## 🧑‍💻 Funcionalidades Principales

- ✅ Registro e inicio de sesión con autenticación JWT.
- ✅ Validación de contraseña robusta (más de 8 caracteres, alfanumérica y con al menos un carácter especial).
- ✅ Gestión de reservas: alta, consulta (listado y detalle), modificación y baja o cancelación con confirmación previa.
- ✅ Prevención de reservas superpuestas y de fechas u horarios pasados (RN01 a RN03).
- ✅ Un usuario solo ve y opera sus propias reservas; el administrador gestiona todas (RN04 y RN05).
- ✅ Visualización y edición del perfil propio, con cierre de sesión que invalida el refresh token.
- ✅ Gestión de usuarios por parte del administrador (listar, activar o desactivar, cambiar rol).
- ✅ Pantalla multimedia de la sala (imagen y/o video) y datos de contacto del coworking.
- ✅ Menú o panel de inicio según el rol (Administrador / Usuario).
- ✅ Consumo de la API REST con persistencia real en MySQL (sin datos simulados).

## 🧠 Tecnologías Utilizadas

### **Aplicación móvil**

- **Lenguaje de programación:** Java.
- **Entorno de desarrollo:** Android Studio Giraffe | 2022.3.1.
- **API mínima:** Android 5.0 (API 21) o superior (`minSdk` 21).
- **Diseño de interfaces:** XML.
- **Comunicación con la API:** Retrofit (o Volley) y conversión JSON con Gson o Moshi.

### **Backend y datos**

- **Backend:** Django REST Framework (DRF).
- **Gestor de base de datos:** MySQL.
- **Autenticación:** JWT.
- **Sistema de control de versiones:** Git y GitHub.
- **Pruebas:** JUnit, pruebas instrumentadas (Espresso), Postman + Newman, TalkBack.
- **Metodología de trabajo:** simulación de flujo profesional (Issues, Milestone, Kanban y Pull Requests). El examen es individual.

## 👥 Equipo de trabajo

El examen es individual. En GitHub se simulan roles de equipo (Desarrollador Móvil, Desarrollador Backend, QA y Responsable de Seguridad).

| Integrante | Rol |
|------------|------|
| Kevin Cristofer Lorea Tannfeld | Scrum Master y Developer |
| [COMPLETAR: si hay más integrantes o roles simulados a documentar] | [COMPLETAR: rol] |

**Legajo:** [COMPLETAR: legajo]  
**Contacto:** [COMPLETAR: correo]

## 📁 Repositorios

La gestión del proyecto (Kanban, Issues, Milestones y Wiki) de este material de apoyo se lleva en este repositorio de documentación. El repositorio oficial del examen es independiente.

| Repositorio | Enlace |
|-------------|--------|
| Este repositorio de documentación | https://github.com/kevinloreatan/SmartBooking-Wiki |
| App móvil (oficial del examen) | [COMPLETAR: URL] |
| Backend / API Django | [COMPLETAR: URL, o “convive en el mismo repo”] |
| Web (Angular) o Django Admin | [COMPLETAR: URL, o “se usa Django Admin”] |

## 📎 Documentación y accesos externos

Todos los enlaces externos deben estar accesibles al menos en modo lectura para los docentes.

- 📄 [Figma u otras maquetas]([COMPLETAR: URL, o indicar que valen las capturas de la página Diseño])
- 📊 [Planilla de Test Cases]([COMPLETAR: URL])
- 📊 [Matriz de trazabilidad (si está en Sheets)]([COMPLETAR: URL])
- 🎬 [Videos de demostración]([COMPLETAR: URL])
- 📦 [Release con el APK]([COMPLETAR: URL])
- 🔐 [Certificado Cisco, si se completó]([COMPLETAR: URL o “no se adjunta”])
- 🌐 [Backend en HTTPS (deseable)]([COMPLETAR: URL o justificación del entorno local])
- 📋 [Tablero Kanban]([COMPLETAR: URL])
- 🚩 [Milestone Release 1.0 – App Móvil]([COMPLETAR: URL])
- 📝 [Documentación ABP]([COMPLETAR: URL])
- 📝 [Póster]([COMPLETAR: URL])

## 🗓️ Modalidad del examen

El examen tiene dos instancias obligatorias.

**Instancia asincrónica.** Hasta 7 días antes de la mesa se envía el desarrollo completo. Review obligatorio, en hora de Argentina (America/Buenos_Aires):

- **24/11/2026 a las 18:30** — [📌 Review 24/11](📌-Review-24-11)
- **01/12/2026 a las 18:30** — [📌 Review 01/12](📌-Review-01-12)

**Instancia sincrónica virtual (defensa oral).** Defensa técnica individual, de unos 10 minutos. El o la estudiante debe conocer la totalidad del código presentado.

## 📌 Páginas de esta Wiki

| Página | Contenido |
| --- | --- |
| [📌 Documentación‐Evidencias](📌-Documentación‐Evidencias) | Índice de documentos, diagramas y evidencias. |
| [📌 Diseño](📌-Diseño) | DER, modelo relacional, diagrama de clases y capturas. |
| [📌 Arquitectura](📌-Arquitectura) | Organización de la app, API y backend. |
| [📌 Requisitos](📌-Requisitos) | Requerimientos funcionales y no funcionales. |
| [📌 Reglas de negocio](📌-Reglas-de-Negocio) | RN01 a RN05. |
| [📌 Historias de usuario](📌-Historias-de-Usuario) | Historias con criterios de aceptación. |
| [📌 Endpoints](📌-Endpoints) | Contratos de la API. |
| [📌 Pantallas y navegación](📌-Pantallas-y-Navegacion) | Activities y flujo de navegación. |
| [📌 Ciberseguridad](📌-Ciberseguridad) | Plan de seguridad y políticas. |
| [📌 Testing](📌-Testing) | Plan de pruebas, automatización y casos. |
| [📌 Matriz de trazabilidad](📌-Matriz-de-Trazabilidad) | Relación entre historias, pruebas y políticas. |
| [📌 Accesibilidad](📌-Accesibilidad) | Informe ACC y recorrido TalkBack. |
| [📌 Flujo Git](📌-Flujo-Git) | Ramas, PRs, Issues, Milestone y Kanban. |
| [📌 Instalación](📌-Instalacion) | Entorno y README de la app. |
| [📌 Review 24/11](📌-Review-24-11) | Bitácora de la review del 24/11/2026. |
| [📌 Review 01/12](📌-Review-01-12) | Bitácora de la review del 01/12/2026. |
| [📌 Glosario](📌-Glosario) | Términos del proyecto. |
