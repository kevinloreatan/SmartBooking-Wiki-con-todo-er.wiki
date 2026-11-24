# 🧪 Testing

Cada prueba automatizada debe poder rastrearse hasta un caso de prueba y, a través de él, hasta una Historia de Usuario. Cada requerimiento de testing tiene un código (por ejemplo `AUT-API-01`) que se usa en los Issues, en la [Matriz de Trazabilidad](📌-Matriz-de-Trazabilidad) y en esta página.

Los mínimos están dimensionados para un examen individual: el objetivo es recorrer una vez el ciclo completo (escribir el test, ejecutarlo, obtener evidencia, rastrearlo y gestionarlo en el tablero) en cada capa.

## 🧪 Plan de Pruebas

Documento que define el alcance, la estrategia, los criterios, el entorno, las herramientas y los riesgos de las pruebas sobre la aplicación.

🔗 [Plan de Pruebas (copia externa, si existe)]([COMPLETAR: URL de Google Docs, o “esta página es la versión de entrega”])

### Alcance

**Qué se prueba**

- Autenticación: registro, login, refresh y logout.
- CRUD de reservas contra la API real (sin datos simulados).
- Perfil propio.
- Gestión de usuarios (solo administrador).
- Reglas de negocio RN01 a RN05.
- Políticas de seguridad mínimas (al menos 3 casos).
- Navegación, estados de UI (carga, vacío, error de red, 400/401/403) y un flujo crítico de accesibilidad con TalkBack.
- Contrato de la API con Postman + Newman.

**Qué no se prueba (fuera de alcance, salvo que se incorpore después)**

- Rendimiento o carga masiva de la API.
- Pruebas en iOS u otros sistemas que no sean Android.
- Seguridad ofensiva (explotación, fuzzing avanzado o auditoría de infraestructura del hosting).
- La SPA Angular en profundidad, más allá de la demostración de sincronización (deseable).

[COMPLETAR: ajustar el fuera de alcance si se agrega alguna prueba extra]

### Requerimientos cubiertos

Funcionales RF-01 a RF-14 y no funcionales de calidad, seguridad y accesibilidad: ver [Requisitos](📌-Requisitos). Historias US01 a US14: ver [Historias de usuario](📌-Historias-de-Usuario).

### Tipos de prueba

Funcional, negativa, regresión, smoke, integración, seguridad, accesibilidad y compatibilidad (emulador o dispositivo).

### Entorno

| Dato | Valor |
| --- | --- |
| IDE | Android Studio Giraffe \| 2022.3.1 |
| minSdk / API level | 21 o superior (la consigna exige API 21) |
| Dispositivo o emulador | [COMPLETAR: modelo, API level y si es emulador o físico] |
| URL del backend | [COMPLETAR: URL de desarrollo o de despliegue HTTPS] |
| Base de datos | MySQL |
| Usuarios de prueba | [COMPLETAR: administrador y usuario de demostración, no cuentas reales; también en el README de la app] |

### Herramientas

- JUnit (capa unitaria local / JVM).
- Pruebas de red sin backend real (por ejemplo un servidor HTTP simulado), si se implementa la capa AUT-NET.
- Postman + Newman para la API (colección v2.1 en `tests/api/`, carpeta por recurso: `auth`, `reservas`, `usuarios`).
- Pruebas UI instrumentadas (Espresso u otra herramienta equivalente) para flujos críticos.
- TalkBack e, si se desea, Accessibility Scanner.
- Gradle para ejecutar la suite de la app.

### Criterios de entrada

- La API responde en el entorno declarado y la base tiene datos de prueba controlados.
- Las reglas RN01 a RN05 están definidas.
- Existen credenciales de demostración de Administrador y de Usuario.
- Las historias tienen criterios de aceptación.

### Criterios de salida

- Al menos 10 casos de la planilla ejecutados, con resultado obtenido y estado, incluyendo casos negativos y los 3 de seguridad.
- Al menos un ciclo de automatización por capa prevista, con evidencia (reporte o captura de la ejecución).
- Mínimo 3 bugs reportados como Issues (al menos uno de accesibilidad).
- Recorrido TalkBack de un flujo crítico documentado en [Accesibilidad](📌-Accesibilidad).
- Trazabilidad completa en la matriz.
- Un test automatizado pasa a Done solo cuando está integrado por Pull Request y su ejecución está en verde.

### Riesgos

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| Backend no disponible en la review o la defensa | Alto | Tener entorno local documentado y, si es posible, un despliegue HTTPS de respaldo. |
| Tokens o secretos en evidencias o en el repo | Alto | Ofuscar capturas; revisar `.gitignore` y el historial. |
| Diferencias de zona horaria en RN02 | Medio | Unificar criterio de “ahora” (hora de Argentina, UTC-3) entre app y servidor. |
| Poco tiempo para automatizar todas las capas | Medio | Priorizar un ciclo completo por capa, no una batería extensa. |
| Colección de Postman desalineada con paths reales | Medio | Actualizar la tabla de [Endpoints](📌-Endpoints) y la colección juntas. |

## 📋 Casos de Prueba

Planilla con los Test Cases de los módulos, incluyendo resultado esperado, resultado obtenido, estado y trazabilidad. Además de ID, título, precondiciones, pasos, datos de prueba, resultado esperado, resultado obtenido y estado, la consigna pide las columnas:

- Tipo de testing: funcional, negativa, regresión, smoke, integración, seguridad, accesibilidad o compatibilidad.
- Capa: unitaria local (JVM), integración de red, UI instrumentada, sistema, E2E o API externa.
- ¿Automatizable?: Sí / No, con justificación (ejecución repetitiva, resultado determinista y costo de automatizar menor al de ejecutar manualmente N veces).
- Herramienta e ID del test automatizado (Clase#método), cuando exista.

🔗 [Planilla de Casos de Prueba (Sheets u otra copia)]([COMPLETAR: URL])

Mínimo 10 casos, basados en los criterios de aceptación, con casos negativos y los 3 de seguridad. Propuesta (completar resultado obtenido y estado al ejecutarlos):

| ID | Título | Tipo | Capa | ¿Automatizable? | Historia / regla | Resultado esperado | Resultado obtenido | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Login exitoso | Funcional / smoke | API externa o UI | Sí: se repite en cada build | US02 | 200 con access y refresh; la app entra al Home | [COMPLETAR] | [COMPLETAR] |
| TC-02 | Login con credenciales inválidas | Negativa / seguridad | API externa | Sí | US02 | 401 o 400; no entra al Home; queda log del intento, sin contraseña | [COMPLETAR] | [COMPLETAR] |
| TC-03 | Registro con datos válidos y contraseña robusta | Funcional | API externa o UI | Sí | US03 | 201; luego permite iniciar sesión | [COMPLETAR] | [COMPLETAR] |
| TC-04 | Registro con contraseña débil | Negativa / seguridad | API externa / unitaria | Sí (determinista) | US03, SEC-01 | 400; la cuenta no se crea | [COMPLETAR] | [COMPLETAR] |
| TC-05 | Alta de reserva válida | Funcional | API o UI | Sí | US05, RN02, RN03 | 201; aparece en el listado (y en el panel web, deseable) | [COMPLETAR] | [COMPLETAR] |
| TC-06 | Alta de reserva superpuesta | Negativa | API externa | Sí | US05, RN01 | 400; mensaje claro; no se persiste | [COMPLETAR] | [COMPLETAR] |
| TC-07 | Reserva en fecha u horario pasado | Negativa | API / unitaria | Sí | US05, RN02 | 400 | [COMPLETAR] | [COMPLETAR] |
| TC-08 | Hora de fin anterior o igual a la de inicio | Negativa | API / unitaria | Sí | US05, RN03 | 400 | [COMPLETAR] | [COMPLETAR] |
| TC-09 | Un Usuario solo ve y opera sus reservas | Funcional / seguridad | API externa | Sí | US06, RN04 | Listado filtrado; editar una ajena → 403 o 404 y log | [COMPLETAR] | [COMPLETAR] |
| TC-10 | Cancelación con diálogo de confirmación | Funcional | UI instrumentada | Sí, si el flujo es estable | US09 | Si confirma, baja persistida (204 o estado cancelada); si cancela el diálogo, no se modifica | [COMPLETAR] | [COMPLETAR] |
| TC-11 | Administrador lista y cambia el rol o el estado de un usuario | Funcional | API o UI | Sí | US12, RN05 | 200 para el admin; 403 si lo intenta un Usuario | [COMPLETAR] | [COMPLETAR] |
| TC-12 | Solicitud sin token o con token expirado | Seguridad | API / red | Sí | SEC-02, US02 | 401; la app vuelve al login | [COMPLETAR] | [COMPLETAR] |
| TC-13 | Usuario edita reserva ajena | Seguridad | API externa | Sí | SEC-03, RN04 | 403 o 404 y registro en el log | [COMPLETAR] | [COMPLETAR] |
| TC-14 | Recorrido TalkBack del flujo login + alta de reserva | Accesibilidad | Sistema / UI | Parcial (recorrido manual obligatorio; scanner automático como apoyo) | ACC-01, US02, US05 | El lector anuncia controles con sentido y el orden de lectura es lógico | [COMPLETAR] | [COMPLETAR] |
| TC-15 | Lista vacía y error de red | Funcional | UI / red | Sí en red simulada | US06 | Se ve estado vacío o de error, no un fallo silencioso | [COMPLETAR] | [COMPLETAR] |

Justificación de automatizable: los casos de API y de validación son repetitivos y deterministas, y el costo de automatizarlos es menor que ejecutarlos a mano en cada entrega. El recorrido TalkBack no se reemplaza por un test automático: la consigna pide documentar qué se anuncia.

## 📎 Evidencias de Pruebas

Carpeta o conjunto de capturas y salidas obtenidas durante la ejecución (reportes de Gradle, Newman, capturas de la app, logs ofuscados). Sin secretos, tokens ni contraseñas visibles.

🔗 [Evidencias de Pruebas]([COMPLETAR: URL de Drive o carpeta del repo])

## 🐞 Reporte de Bugs

Mínimo 3 bugs reportados como Issues (al menos uno de accesibilidad), con etiqueta `bug` / `accesibilidad` / `seguridad` según corresponda. Cada bug indica: pantalla o endpoint, pasos para reproducir, resultado esperado y obtenido, severidad, prioridad, evidencia (captura, salida del test o video) y, si corresponde, la pauta WCAG o Android incumplida.

Las plantillas están en `issues/` (`BUG-01`, `BUG-02`, `BUG-ACC-01`). No hay que inventar defectos: se completan cuando se detectan en las pruebas.

🔗 [Issues de bugs]([COMPLETAR: URL del filtro de Issues con etiqueta bug])

## 📋 Tablero Kanban

Tablero para el seguimiento de Historias de Usuario, tareas, tests y bugs. Columnas mínimas: Product Backlog · To Do · In Progress · Testing (QA) · Done.

🔗 [Kanban - SmartBooking]([COMPLETAR: URL del Project])

## 🔺 Estrategia de automatización

La consigna pide especificar, también de forma oral, qué herramienta se usa en cada capa. Pirámide propuesta para un examen individual (un ciclo completo por capa, no una batería extensa):

```mermaid
flowchart BT
    E2E["E2E / smoke APK — AUT-E2E (1 flujo)"]
    UI["UI instrumentada — AUT-UI (login y alta de reserva)"]
    API["API externa Postman/Newman — AUT-API"]
    NET["Integración de red — AUT-NET"]
    UNIT["Unitaria local JVM — AUT-UNIT"]
    UNIT --> NET --> API --> UI --> E2E
```

| Capa | Qué se prueba | Herramienta | Código | Cantidad sugerida | Justificación |
| --- | --- | --- | --- | --- | --- |
| Unitaria local (JVM) | Validadores (contraseña, fechas, RN02, RN03), mappers, ViewModels o repositorios con dependencias simuladas | JUnit | AUT-UNIT | 4 a 6 tests | Baratas, rápidas y estables; cubren reglas que se rompen fácil. |
| Integración de red | Parseo de respuestas, manejo de 400/401/403/500 y timeouts, sin red real | JUnit + servidor HTTP simulado | AUT-NET | 2 o 3 tests | Verifican el cliente de la app sin depender del backend encendido. |
| API externa (caja negra) | Contrato de los endpoints que consume la app, con pruebas negativas mínimas | Postman + Newman | AUT-API | Colección con carpetas auth, reservas y usuarios | Es la evidencia más directa de RN01 a RN05 y de los códigos HTTP. |
| UI instrumentada | Flujos críticos: login y alta de reserva | Espresso u equivalente | AUT-UI | 2 flujos | Dan confianza en la integración real, pero son más frágiles: se limitan a lo crítico. |
| Sistema | Permisos o interacción con otras apps, solo si la app lo requiere | Según el caso | AUT-SYS | 0 si no aplica | [COMPLETAR: “no aplica” o describir el caso] |
| E2E caja negra | APK instalado, flujo smoke | Ejecución manual o automatizada sobre el APK de la release | AUT-E2E | 1 flujo smoke | Comprueba el artefacto que se entrega en GitHub Releases. |
| Accesibilidad | Pautas de Android y WCAG 2.2 AA aplicadas a móvil | TalkBack (obligatorio) y scanner automático como apoyo | ACC | 1 flujo crítico documentado | La consigna exige el recorrido y el informe, no solo un scanner. |

[COMPLETAR: anotar la cantidad real de tests cuando estén implementados, sin pegar el código fuente]

## ▶️ Cómo ejecutar las pruebas

Comandos típicos (ajustar a la estructura real del proyecto de la app y del backend). No reemplazan al README de la app.

**Suite unitaria (Gradle, desde el módulo de la app):**

```bash
./gradlew test
```

En Windows, según el envoltorio del proyecto:

```bat
gradlew.bat test
```

**UI instrumentada** (emulador o dispositivo conectado):

```bash
./gradlew connectedAndroidTest
```

**Colección de API con Newman** (ejemplo; el nombre del archivo puede variar):

```bash
newman run tests/api/[COMPLETAR:nombre-de-la-coleccion].json -e [COMPLETAR:entorno].json --reporters cli,htmlextra
```

La colección se exporta en formato v2.1 (JSON) dentro de `tests/api/`, con una carpeta por recurso (`auth`, `reservas`, `usuarios`) y pruebas negativas mínimas.

[COMPLETAR: comandos exactos, ruta del módulo Gradle y nombre de la colección, cuando existan en el repo de la app]

## 🔬 Pruebas Unitarias – JUnit

Validaciones de contraseña, fechas y reglas RN02 y RN03, y otros componentes con dependencias simuladas.

- Herramientas utilizadas: JUnit [COMPLETAR: versión].
- Pruebas implementadas: [COMPLETAR: cantidad].
- Módulos evaluados: [COMPLETAR: por ejemplo validadores de reserva y de registro].
- Issue: `AUT-UNIT-01` en `issues/`.
- Evidencias: [COMPLETAR: URL o ruta del reporte HTML de Gradle]

## 🌐 Pruebas de integración de red

Parseo de respuestas y manejo de 400/401/403/500 y timeouts, sin red real.

- Herramientas utilizadas: [COMPLETAR].
- Pruebas implementadas: [COMPLETAR: cantidad y códigos HTTP cubiertos].
- Issue: `AUT-NET-01` en `issues/`.
- Evidencias: [COMPLETAR: URL]

## 🧪 Pruebas de API – Postman + Newman

Pruebas de caja negra sobre los endpoints que consume la app, incluyendo escenarios negativos y los casos de seguridad SEC-01 a SEC-03.

- Herramientas utilizadas: Postman y Newman.
- Formato: colección v2.1 en `tests/api/`.
- Módulos evaluados: auth, reservas, usuarios.
- Escenarios: altas válidas, validaciones RN01 a RN03, listado según rol, 401 sin token, 403/404 en reserva ajena.
- Issue: `AUT-API-01` en `issues/`.
- Evidencias: [COMPLETAR: URL del reporte de Newman]

## 📱 Pruebas UI instrumentadas

Flujos críticos de login y alta de reserva.

- Herramientas utilizadas: [COMPLETAR: Espresso u otra].
- Pruebas implementadas: [COMPLETAR].
- Issue: `AUT-UI-01` en `issues/`.
- Evidencias: [COMPLETAR: URL]

## 📦 Pruebas E2E / smoke sobre el APK

APK instalado (release o debug firmado publicado en GitHub Releases) y flujo smoke.

- Issue: `AUT-E2E-01` en `issues/`.
- Enlace a la release: [COMPLETAR: URL]
- Evidencias: [COMPLETAR: URL o video]

## ♿ Pruebas de Accesibilidad

El informe completo y el recorrido con TalkBack están en [Accesibilidad](📌-Accesibilidad).

- Herramientas: TalkBack (obligatorio) y, si se usa, Accessibility Scanner.
- Flujo crítico: [COMPLETAR: por ejemplo login y alta de reserva].
- Issue: `ACC-01` en `issues/`.
- Evidencias: [COMPLETAR: URL]
