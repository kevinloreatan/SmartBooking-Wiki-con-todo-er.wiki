# ⚙️ Instalación

Esta página resume lo que el README **del repositorio de la app** debe contener (es un entregable obligatorio distinto de esta Wiki). No incluye secretos reales ni código fuente.

## 📄 Contenido obligatorio del README de la app

- Descripción del proyecto y su relación con el sistema web SmartBooking.
- Tecnologías utilizadas (app, backend, testing, seguridad).
- Requisitos e instalación (JDK, Android SDK, API level, configuración de `local.properties` sin secretos reales, cómo levantar el backend).
- Estructura del proyecto.
- Endpoints consumidos (o enlace a la página [Endpoints](📌-Endpoints)).
- Enlace a la release (APK) y a los videos.
- Credenciales de prueba para el tribunal (Administrador y Usuario): usuarios de demostración, no reales.

Puede usarse un generador de README como apoyo, pero el contenido tiene que coincidir con el proyecto entregado.

[COMPLETAR: enlace al README publicado en el repo de la app]

## 📱 Entorno de la aplicación móvil

| Requisito | Valor |
| --- | --- |
| Lenguaje | Java |
| IDE | Android Studio Giraffe \| 2022.3.1 |
| API mínima | Android 5.0 (API 21), `minSdk` 21 |
| Ejecución | Emulador o dispositivo físico |
| Cliente HTTP | Retrofit (o Volley) + Gson o Moshi |

Pasos típicos (ajustar a la estructura real; el proyecto Gradle suele estar en una subcarpeta):

1. Clonar el repositorio de la app (rama de trabajo `develop`; la corrección se hace sobre `main`).
2. Abrir el proyecto en Android Studio Giraffe | 2022.3.1, sin cambiar la versión del IDE si ese es el entorno de trabajo acordado.
3. Configurar `local.properties` en la máquina local (ruta del SDK y, si corresponde, URL base). **No** subir este archivo ni pegar secretos en el README.
4. Sincronizar Gradle, instalar la app en el emulador o en un dispositivo con API 21 o superior, y ejecutarla apuntando al backend declarado.

[COMPLETAR: ruta exacta del módulo Gradle, versión de JDK utilizada y URL de ejemplo de desarrollo, sin claves]

## ⚙️ Entorno del backend

1. Disponer de Python, del entorno virtual del proyecto y de MySQL en marcha.
2. Crear un archivo de variables de entorno (no versionado) con `SECRET_KEY`, credenciales de la base y demás claves. En despliegue, `DEBUG=False`.
3. Aplicar migraciones y cargar, si corresponde, una sala inicial y usuarios de demostración.
4. Levantar el servidor. En un entorno local se justifica el HTTP y la app solo debe permitir tráfico en claro hacia ese host de desarrollo. Es deseable un despliegue accesible por HTTPS.

[COMPLETAR: comandos reales del repo del backend, URL de desarrollo o de producción, y enlace al script SQL, sin credenciales]

## 🔑 Credenciales de demostración

Para el tribunal (no son cuentas personales):

| Perfil | Usuario o email | Contraseña de demostración |
| --- | --- | --- |
| Administrador | [COMPLETAR] | [COMPLETAR: solo en el README de la app o en un canal acordado con los docentes; evitar publicarla en un doc de amplio acceso si no es necesario] |
| Usuario | [COMPLETAR] | [COMPLETAR] |

## 📦 Release

Debe existir una release en GitHub con el APK descargable (release o debug firmado).

🔗 [COMPLETAR: URL de la release]

## 🎥 Videos

🔗 [COMPLETAR: URL de los videos de demostración, con acceso de lectura para docentes]
