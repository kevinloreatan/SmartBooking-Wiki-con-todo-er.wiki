## Plan de Pruebas

Documento que define el alcance, estrategia, criterios, recursos y planificación de las pruebas realizadas sobre la aplicación.

🔗 [Plan de Pruebas](https://github.com/kevinloreatan/SmartBooking-Wiki-con-todo-er/blob/main/docs/Plan_de_Pruebas_SmartBooking.docx)

## Casos de Prueba

Planilla que contiene los Test Cases definidos para los diferentes módulos de la aplicación, incluyendo resultados esperados, resultados obtenidos, estado y trazabilidad.

🔗 [Planilla de Casos de Prueba](https://github.com/kevinloreatan/SmartBooking-Wiki-con-todo-er/blob/main/docs/Planilla_Casos_de_Prueba_SmartBooking.xlsx)

## Matriz de Trazabilidad

Planilla que relaciona las Historias de Usuario, las reglas de negocio, los casos de prueba y los códigos de automatización.

🔗 [Matriz de Trazabilidad](https://github.com/kevinloreatan/SmartBooking-Wiki-con-todo-er/blob/main/docs/Matriz_de_Trazabilidad_SmartBooking.xlsx)

## Evidencias de Pruebas

Carpeta que contiene las capturas y evidencias obtenidas durante la ejecución de los casos de prueba.

🔗 [Evidencias de Pruebas](https://github.com/kevinloreatan/SmartBooking-Wiki-con-todo-er/blob/main/docs/evidencias)

## Reporte de Bugs

Documento que contiene los defectos detectados durante la ejecución de las pruebas.

🔗 [Reporte de Bugs](https://github.com/kevinloreatan/SmartBooking-Wiki-con-todo-er/blob/main/docs/Reporte_de_Bugs_SmartBooking.docx)

## Tablero Kanban

Tablero utilizado para realizar el seguimiento de las Historias de Usuario, tareas y bugs durante el desarrollo y proceso de testing.

🔗 [Kanban - SmartBooking]([COMPLETAR: URL del Project de GitHub])

## Pruebas Unitarias – JUnit

Se utiliza JUnit para comprobar las validaciones (contraseña, fechas, RN02 y RN03) y, si corresponde, otros componentes con dependencias simuladas.

* Herramientas utilizadas: JUnit.
* Pruebas implementadas: [COMPLETAR: cantidad].
* Módulos evaluados: [COMPLETAR].
* Evidencias: [COMPLETAR: URL o carpeta docs/evidencias]

## Pruebas de integración de red

Se verifican el parseo de respuestas y el manejo de errores HTTP y timeouts, sin depender de una red real.

* Herramientas utilizadas: JUnit y un servidor HTTP simulado.
* Pruebas implementadas: [COMPLETAR: cantidad].
* Evidencias: [COMPLETAR]

## Pruebas de API – Postman + Newman

Se utiliza Postman y Newman para probar los endpoints que consume la app (auth, reservas y usuarios), incluyendo casos negativos y de seguridad.

* Herramientas utilizadas: Postman y Newman.
* Formato: colección v2.1 en tests/api/.
* Pruebas implementadas: [COMPLETAR: cantidad].
* Evidencias: [COMPLETAR]

## Pruebas UI instrumentadas

Se prueban los flujos críticos de login y alta de reserva.

* Herramientas utilizadas: [COMPLETAR: Espresso u otra].
* Pruebas implementadas: [COMPLETAR].
* Evidencias: [COMPLETAR]
