# 🧪 Testing

Cada requerimiento de testing usa un código (`AUT-UNIT`, `AUT-NET`, `AUT-API`, `AUT-UI`, `AUT-SYS`, `AUT-E2E`, `ACC`) en los Issues, en la Matriz de Trazabilidad y en esta página.

🔗 [Planilla de Test Cases]([COMPLETAR: URL])  
🔗 [Matriz de Trazabilidad]([COMPLETAR: URL])  
🔗 [Tablero Kanban]([COMPLETAR: URL])  
🔗 Evidencias y reportes: [COMPLETAR: URL]

## 🧪 Plan de Pruebas

**Alcance.** Se prueba: autenticación (registro, login, refresh, logout); CRUD de reservas contra la API real; perfil; gestión de usuarios (administrador); reglas RN01 a RN05; al menos 3 casos de seguridad; navegación y estados de UI; un flujo crítico de accesibilidad con TalkBack; contrato de la API con Postman + Newman.

**Fuera de alcance.** Rendimiento o carga; iOS; seguridad ofensiva; la SPA Angular más allá de la sincronización deseable.

**Requerimientos cubiertos.** Funciones de la app (registro, sesión, perfil, reservas, usuarios, sala y contacto) y no funcionales de seguridad, calidad y accesibilidad, según las Historias de Usuario.

**Tipos de prueba.** Funcional, negativa, regresión, smoke, integración, seguridad, accesibilidad y compatibilidad.

**Entorno.** Android Studio Giraffe | 2022.3.1; `minSdk` 21; dispositivo o emulador: [COMPLETAR]; URL del backend: [COMPLETAR]; MySQL; usuarios de demostración: [COMPLETAR].

**Herramientas.** JUnit; pruebas de red simulada (AUT-NET); Postman + Newman (colección v2.1 en `tests/api/`, carpetas `auth`, `reservas`, `usuarios`); UI instrumentada (Espresso u equivalente); TalkBack; Gradle.

**Entrada.** API disponible, datos de prueba, credenciales de Administrador y Usuario, historias con criterios de aceptación.

**Salida.** Al menos 10 casos ejecutados (incluidos negativos y 3 de seguridad); un ciclo de automatización por capa prevista, con evidencia; 3 bugs en Issues (uno de accesibilidad); recorrido TalkBack documentado; trazabilidad en la matriz. Un test automatizado pasa a Done solo si está integrado por Pull Request y la ejecución está en verde.

**Riesgos.** Backend no disponible (tener entorno local documentado); secretos en evidencias (ofuscar y revisar el repo); diferencias de zona horaria en RN02 (unificar hora de Argentina); poco tiempo (priorizar un ciclo por capa).

## 🔺 Estrategia de automatización

Pirámide para un examen individual: un ciclo completo por capa, no una batería extensa.

```mermaid
flowchart BT
    E2E["E2E / smoke APK — AUT-E2E (1 flujo)"]
    UI["UI instrumentada — AUT-UI (login y alta de reserva)"]
    API["API externa Postman/Newman — AUT-API"]
    NET["Integración de red — AUT-NET (2 o 3 tests)"]
    UNIT["Unitaria local JVM — AUT-UNIT (4 a 6 tests)"]
    UNIT --> NET --> API --> UI --> E2E
```

| Capa | Qué se prueba | Herramienta | Código | Cantidad | Justificación |
| --- | --- | --- | --- | --- | --- |
| Unitaria local (JVM) | Validadores (contraseña, fechas, RN02, RN03), mappers o repositorios con dependencias simuladas | JUnit | AUT-UNIT | 4 a 6 | Rápidas y estables; cubren reglas que se rompen fácil. |
| Integración de red | Parseo y manejo de 400/401/403/500 y timeouts, sin red real | JUnit + servidor HTTP simulado | AUT-NET | 2 o 3 | Prueban el cliente sin depender del backend encendido. |
| API externa | Contrato de los endpoints, con pruebas negativas mínimas | Postman + Newman | AUT-API | Colección auth, reservas y usuarios | Evidencia directa de RN01 a RN05 y de los códigos HTTP. |
| UI instrumentada | Flujos críticos: login y alta de reserva | Espresso u equivalente | AUT-UI | 2 flujos | Integración real; se limitan a lo crítico porque son más frágiles. |
| Sistema | Permisos u otras apps, solo si aplica | Según el caso | AUT-SYS | 0 si no aplica | [COMPLETAR: “no aplica” o el caso] |
| E2E caja negra | APK instalado, flujo smoke | Ejecución sobre el APK de la release | AUT-E2E | 1 flujo | Comprueba el artefacto de la Release. |
| Accesibilidad | Pautas de Android y WCAG 2.2 AA | TalkBack (obligatorio) | ACC | 1 flujo crítico | La consigna exige el recorrido y el informe. |

[COMPLETAR: cantidad real de tests cuando estén implementados]

## ▶️ Cómo ejecutar las pruebas

Suite unitaria (desde el módulo de la app):

```bash
./gradlew test
```

En Windows: `gradlew.bat test`

UI instrumentada (emulador o dispositivo):

```bash
./gradlew connectedAndroidTest
```

Colección de API con Newman (colección v2.1 en `tests/api/`):

```bash
newman run tests/api/[COMPLETAR:nombre-de-la-coleccion].json -e [COMPLETAR:entorno].json --reporters cli,htmlextra
```

[COMPLETAR: comandos exactos y ruta del módulo cuando existan en el repo de la app]

## 📎 Resultados y reportes

[COMPLETAR: resultado de la última ejecución, enlace a reportes de Gradle y Newman, y estado de la planilla]
