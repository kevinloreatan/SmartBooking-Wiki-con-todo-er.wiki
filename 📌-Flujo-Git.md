# 🌿 Flujo Git

La gestión del proyecto (Kanban, Issues, Milestones y Wiki) se lleva en el repositorio de la **app móvil**. Pueden existir repositorios separados para backend y web.

## 🌿 Ramas

Ramas obligatorias:

```text
main → develop → feature/…
```

Ejemplos de la consigna: `feature/reservas-crud`, `feature/auth-jwt`, `feature/tests-api`. Opcionales: `release` y `hotfix`.

- Todo el desarrollo se hace sobre `develop`, a través de las ramas `feature`.
- Al finalizar, se hace el merge hacia `main`.
- Para la corrección solo se considera la rama `main`.
- Después de enviar el enlace para revisión, no se modifica la rama de producción (`main`).

```mermaid
flowchart LR
    feature["feature/…"] -->|Pull Request| develop
    develop -->|Merge final| main
    main --> release["GitHub Release + APK"]
```

## 🔁 Commits y Pull Requests

Se evalúa:

- Commits descriptivos (preferentemente con convención, por ejemplo `feat:`, `fix:`, `test:`, `docs:`).
- Historial de trabajo progresivo (varios commits, no una única subida final).
- Uso de ramas y Pull Requests.
- Merge final a `main` y release con el APK.
- Ausencia de secretos en el historial.

Los Pull Requests van desde `feature/…` hacia `develop`, con una descripción de los cambios y una autorrevisión (checklist en el PR). Un test automatizado pasa a Done solo cuando está integrado mediante Pull Request y su ejecución está en verde.

El merge a `main` lo hace el o la estudiante, cuando la versión esté estable.

[COMPLETAR: enlaces a PRs representativos]

## 📋 Issues, Milestone y Kanban

El examen es individual, pero se simula un flujo profesional, como si hubiera Desarrollador Móvil, Desarrollador Backend, QA y Responsable de Seguridad. No es necesario que existan otras personas reales.

Se solicita:

- Issues para Historias de Usuario, tareas (`#TK`), requerimientos de testing (`AUT-…`, `ACC-…`) y bugs, con etiquetas (`app`, `backend`, `seguridad`, `automatización`, `accesibilidad`, `bug`).
- Al menos un Milestone (por ejemplo **Release 1.0 – App Móvil**).
- Tablero Kanban con, como mínimo, las columnas: Product Backlog · To Do · In Progress · Testing (QA) · Done.

Los textos sugeridos de Issues están en la carpeta `issues/` de este repositorio de documentación (ver `issues/README.md`). Hay que crearlos en el repositorio de la app, desde la cuenta propia.

🔗 Issues: [COMPLETAR: URL]

🔗 Milestone: [COMPLETAR: URL]

🔗 Kanban: [COMPLETAR: URL]

## 🔒 Secretos

No versionar contraseñas, `SECRET_KEY` ni tokens. `.env` y `local.properties` quedan fuera de Git. Antes de la entrega, revisar que no hayan ingresado al historial.
