# Arquitectura inicial de DevTeam

Estado: **propuesta** (28/12/2026), ajustada a las versiones instaladas en el equipo.

## 1. Stack y motivos

| Pieza | Elección | Motivo |
| --- | --- | --- |
| Framework | Laravel 13 | Versión estable actual. Correcciones de errores hasta el tercer trimestre de 2027 y de seguridad hasta el 17/03/2028. |
| PHP | 8.4 (instalada: 8.4.28) | Laravel 13 admite de 8.3 a 8.6. La 8.4 deja de recibir correcciones generales el 31/12/2026, pero tiene parches de seguridad hasta el 31/12/2028. Seguir con ella evita cambiar la versión que usan otros proyectos del equipo. Subir a la 8.5 será un ejercicio posterior. |
| Node | 26 LTS (instalada: 20.20.0) | Solo se usa para compilar el frontend. La 20 ya no tiene soporte, así que se actualizará antes de la Fase 2, comprobando primero si otros proyectos dependen de ella. |
| Base de datos | PostgreSQL | Índices parciales, `jsonb` para el historial de actividad y migraciones transaccionales. |
| Entorno local | Herd para PHP; Docker Compose para PostgreSQL | La versión gratuita de Herd no gestiona bases de datos. Sail se estudia en la Fase 7. |
| Frontend | Blade en la Fase 2; Inertia + Vue 3 desde la Fase 3 | Primero se entiende el ciclo petición-respuesta y después se añade Vue. |
| Estilos | Tailwind CSS | Integración habitual con Laravel y Vite. |
| Tests | Pest | Se ejecuta sobre PHPUnit. También haremos ejercicios en PHPUnit, porque aparece en muchos proyectos y pruebas técnicas. |
| Calidad | Pint y Larastan | Formato y análisis estático. |
| API | REST en `/api/v1`, con Sanctum | La web usa sesión y los clientes externos usan tokens. |

**Alternativa a PostgreSQL:** MySQL es igual de válido para este proyecto y muy común en empresas. Docker ya está instalado, así que se mantiene PostgreSQL.

**Laravel 14:** Laravel publica una versión mayor al año, alrededor del primer trimestre. No la esperamos: actualizar será un ejercicio real con su Issue, su rama y su Pull Request.

## 2. Estilo: un monolito Laravel convencional

Una sola aplicación, un solo repositorio y la estructura estándar de Laravel. Los microservicios o un frontend separado añadirían despliegues y contratos que este proyecto no necesita.

Recorrido de una petición:

```text
Ruta -> Middleware -> Form Request (valida) -> Policy (autoriza)
     -> Controlador (coordina) -> Modelo o Action -> Resource / Inertia / Blade
```

## 3. Cuándo se añade cada patrón

| Patrón | Se usa cuando | No se usa para |
| --- | --- | --- |
| Action o Service | Una operación toca varios modelos, necesita transacción o se invoca desde web y API | Un CRUD de una línea |
| DTO | Los datos cruzan varias capas y un array deja de ser claro | Repetir lo que ya da un Form Request |
| Repository | Hay más de una fuente de datos o consultas complejas compartidas | Envolver Eloquent sin aportar nada |
| Event y Listener | Una acción tiene efectos secundarios independientes | Ocultar el flujo principal |
| Job | El trabajo es lento o puede fallar y reintentarse | Operaciones inmediatas |

## 4. Modelo de dominio (primer borrador)

```text
User  N---N  Organization      (con rol: owner, admin, member, viewer)
Organization  1---N  Team      Team  N---N  User
Organization  1---N  Project
Organization  1---N  Invitation
Project  1---N  Task           Task  N---1  User (responsable, opcional)
Task  1---N  Comment
Activity: quién hizo qué, sobre qué elemento y cuándo
```

**Aislamiento entre organizaciones:** una única base de datos con `organization_id`. Que nadie vea datos de otra organización es el requisito de seguridad más importante y tendrá tests propios.

**Roles:** enum de PHP y Policies. Un paquete de permisos solo se justifica si los clientes necesitan crear roles a medida.

### Preguntas abiertas para la Fase 3

1. ¿Un proyecto pertenece a un equipo, a varios o solo a la organización?
2. ¿Qué ocurre con las tareas de una persona que abandona la organización?
3. Si las tareas se numeran por proyecto (`DEV-12`), ¿qué pasa cuando dos personas crean una a la vez?
4. ¿Qué se borra de verdad y qué se archiva?

## 5. Organización del repositorio

```text
/                       aplicación Laravel (desde la Fase 2)
  README.md  CONTRIBUTING.md  CHANGELOG.md  LICENSE
  .gitignore  .gitattributes  .editorconfig  .env.example
  LEARNING_PROGRESS.md
  .github/              workflows, plantillas de Issue y PR, CODEOWNERS, Dependabot
  docs/                 arquitectura, roadmap, instalación, API
```

El repositorio empieza solo con documentación. Como el instalador de Laravel espera una carpeta vacía, en la Fase 2 generaremos la aplicación en una carpeta temporal y la incorporaremos mediante una rama y un Pull Request.

### Flujo de trabajo

- **GitHub Flow:** `main` siempre estable, ramas cortas y Pull Request para todo. No habrá `develop` al principio porque no mantenemos varias versiones a la vez. Git Flow se practicará en la simulación de release.
- **Ramas:** `feature/12-crear-proyectos`, `bugfix/18-...`, `hotfix/21-...`, `docs/1-...`. El número es el de la Issue.
- **Commits:** Conventional Commits, por ejemplo `feat(projects): add project creation`.
- **Integración:** *Squash and merge* por defecto. Los otros métodos se practican en la Fase 4 para comparar el historial.
- **Labels:** `type:*`, `priority:*`, `area:*` y `status:blocked`.
- **Milestones:** uno por fase.
- **Project:** tablero con Backlog, Ready, In progress, In review y Done.
- **Versiones:** Semantic Versioning, empezando en `v0.1.0`.

### Dos límites de GitHub que nos afectan

1. **Visibilidad.** En el plan gratuito, las reglas de protección (*rulesets*) solo están disponibles en repositorios públicos. Se recomienda que sea público, que además sirve de portfolio. En ese caso hay que decidir si `LEARNING_PROGRESS.md` se publica o queda fuera de Git.
2. **Aprobaciones.** Nadie puede aprobar su propio Pull Request. La regla exigirá PR y checks en verde, pero no una aprobación. La revisión se simulará aparte.

## Fuentes

- [Laravel 13: política de soporte](https://laravel.com/docs/13.x/releases)
- [PHP: versiones con soporte](https://www.php.net/supported-versions.php)
- [Node.js: versiones](https://nodejs.org/about/releases/)
- [GitHub: rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
