# 🎯 Objetivo

Demostrar un avance cercano al flujo de defensa: autenticación, CRUD de reservas, un control de permisos y las primeras evidencias de testing y accesibilidad, de cara a la entrega.

- **Fecha y hora:** 01/12/2026 a las 18:30 (hora de Argentina, America/Buenos_Aires).
- **Instancia:** segunda review de avance.

# 📌 Actividades realizadas

## 📋 Documentación y gestión

- [ ] Wiki actualizada (Diseño, Ciberseguridad, Testing, Accesibilidad y evidencias).
- [ ] Planilla de casos de prueba en ejecución, con negativos y casos de seguridad iniciados.
- [ ] Matriz de trazabilidad actualizada.
- [ ] Issues de testing (AUT-…, ACC-01) creados y en el Kanban.

## 🎨 Aplicación móvil

- [ ] Usuario: registrarse o iniciar sesión, crear su reserva, ver sus reservas e intentar una acción no permitida.
- [ ] Administrador: iniciar sesión, crear o modificar reservas y gestionar un usuario.
- [ ] Diálogo de confirmación al cancelar una reserva.
- [ ] Primer recorrido TalkBack de un flujo crítico, o plan concreto con fecha.

## ⚙️ Backend

- [ ] Endpoints mínimos de auth, perfil, reservas y usuarios respondiendo con códigos HTTP correctos.
- [ ] Un caso 401 (sin token o token vencido) y un caso 403 o 404 (reserva ajena) con registro en el log.
- [ ] Sincronización deseable: la reserva se ve en Angular o en Django Admin.

# 🏁 Conclusión

[COMPLETAR: resumen de lo presentado el 01/12/2026, devolución docente y pendientes hasta la entrega (el desarrollo puede modificarse hasta 7 días antes de la mesa; después no se modifica `main`)]

Pendientes hacia la defensa:

- [ ] CRUD de reservas persistiendo en MySQL, sin datos simulados.
- [ ] APK publicado en GitHub Releases.
- [ ] Secretos fuera del repositorio.
- [ ] Mínimo 10 casos de prueba con resultado obtenido, incluidos negativos y 3 de seguridad.
- [ ] Mínimo 3 bugs en Issues (uno de accesibilidad).
- [ ] Informe de accesibilidad y recorrido TalkBack completos.

🔗 Informe o notas: [COMPLETAR: URL]  
🔗 Release / APK: [COMPLETAR: URL o “pendiente”]  
🔗 Demo: [COMPLETAR: URL]
