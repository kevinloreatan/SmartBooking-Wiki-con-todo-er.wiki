# ♿ Accesibilidad

Informe de Accesibilidad con resultados automáticos y manuales, y enlace a los Issues con etiqueta de accesibilidad.

La consigna exige un recorrido completo de un flujo crítico con **TalkBack**, documentando qué se anuncia y si el orden de lectura es lógico. Se aplican pautas de Android y WCAG 2.2 AA al entorno móvil.

🔗 [Issues con etiqueta accesibilidad]([COMPLETAR: URL del filtro en GitHub])

🔗 [Evidencias (capturas, video del recorrido TalkBack, informe del scanner)]([COMPLETAR: URL])

## 🎯 Alcance

Flujo crítico propuesto (puede ajustarse, pero debe ser un recorrido completo y representativo):

1. Splash
2. Login (y, si forma parte del flujo elegido, Registro)
3. Home
4. Alta de reserva (formulario)
5. Listado y detalle de la reserva

[COMPLETAR: confirmar el flujo realmente recorrido]

Pantallas a cubrir en el informe, como mínimo las del flujo crítico y, si hay tiempo, Perfil, Contacto, Sala y (con un administrador) Usuarios.

## 📐 Criterios evaluados

| Criterio | Qué se busca |
| --- | --- |
| Nombres accesibles | Cada control importante tiene un texto que TalkBack puede anunciar (etiqueta visible o descripción accesible). Los íconos no quedan mudos. |
| Orden de lectura | El foco recorre la pantalla de forma lógica (arriba hacia abajo, según el flujo de uso), sin saltos confusos. |
| Contraste | Texto e íconos con contraste suficiente respecto del fondo (referencia WCAG 2.2 AA). |
| Tamaño de toque | Elementos interactivos con un área de toque razonable (guía de Android: del orden de 48 dp). |
| Texto redimensionable | La interfaz no se rompe ni recorta contenido esencial al ampliar la fuente. |
| Errores de formulario | Los mensajes de error (incluido `TextInputLayout`) son anunciados y asociados al campo. |
| Estados | Carga, lista vacía y error de red también son anunciados, no solo visibles. |
| Multimedia (SalaActivity) | La imagen tiene descripción; el video tiene controles accesibles y no se reproduce información indispensable solo en audio o solo en imagen sin alternativa. |

## 🗣️ Recorrido con TalkBack

Completar durante la prueba real. No adelantar resultados.

| Paso | Pantalla | Qué se espera que anuncie TalkBack | Orden de lectura | ¿Cumple? | Observaciones |
| --- | --- | --- | --- | --- | --- |
| 1 | Splash | Identificación de la app (nombre o logo con descripción) | Lógico | [COMPLETAR] | [COMPLETAR] |
| 2 | Login | Campos de email o usuario y contraseña, botón de ingreso, enlace a registro | Campos y después acciones | [COMPLETAR] | [COMPLETAR] |
| 3 | Login error | Mensaje de error de validación o de credenciales | El error se anuncia y se relaciona con el campo o el envío | [COMPLETAR] | [COMPLETAR] |
| 4 | Home | Opciones del menú según el rol | Coherente con la disposición visual | [COMPLETAR] | [COMPLETAR] |
| 5 | ReservaForm | Fecha, hora de inicio, hora de fin, motivo, acción de guardar | Orden del formulario | [COMPLETAR] | [COMPLETAR] |
| 6 | Validación RN | Mensaje claro si la franja se superpone o si la fecha es inválida | El error es audible | [COMPLETAR] | [COMPLETAR] |
| 7 | Listado | Cada ítem de reserva se identifica (fecha y franja, por ejemplo) | Lista predecible | [COMPLETAR] | [COMPLETAR] |
| 8 | Detalle | Datos de la reserva, acciones Editar y Cancelar, diálogo de confirmación | Acciones anunciadas como botones | [COMPLETAR] | [COMPLETAR] |

Fecha del recorrido: [COMPLETAR: fecha, en hora de Argentina si se informa una hora]

Dispositivo: [COMPLETAR: modelo, versión de Android, TalkBack sí/no, y si también se usó Accessibility Scanner]

Ejecutado por: [COMPLETAR: nombre]

## 🤖 Resultados automáticos

Si se usa Accessibility Scanner u otra herramienta automática, resumir acá advertencias de contraste, tamaño táctil y ajuste de texto, y adjuntar evidencias. El scanner **no reemplaza** el recorrido con TalkBack.

| Pantalla | Herramienta | Advertencias | Acciones tomadas | Pendientes |
| --- | --- | --- | --- | --- |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR: cantidad y tipo] | [COMPLETAR] | [COMPLETAR] |

## 🐞 Hallazgos y bugs

Al menos uno de los tres bugs obligatorios del examen debe ser de accesibilidad, con etiqueta `accesibilidad` (y `bug` si corresponde), indicando la pauta WCAG o Android incumplida. Usar la plantilla `issues/BUG-ACC-01.md` cuando se detecte un defecto real. No inventar hallazgos.

| ID | Pantalla | Pauta | Severidad | Issue | Estado |
| --- | --- | --- | --- | --- | --- |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR: pauta WCAG 2.2 o guía Android] | [COMPLETAR] | [COMPLETAR: URL] | [COMPLETAR] |

## 🏁 Conclusión

[COMPLETAR: breve cierre del informe: qué cumple el flujo crítico, qué quedó pendiente y cómo se verificará antes de la defensa]
