# Roadmap de aprendizaje

Se avanza por evidencia, no por calendario: una fase termina cuando se demuestra su **prueba de salida** sin ayuda.

| Fase | Qué se construye | Qué se practica | Prueba de salida |
| --- | --- | --- | --- |
| 0. Preparación | Entorno, repositorio y documentación base | Terminal, configuración de Git, `init`, primer commit, `remote`, `push`, primera Issue y primer PR | Clonar el repositorio en otra carpeta y explicar qué hay en local y qué en remoto |
| 1. Git desde cero | Documentación, usada como material de práctica | `diff`, `log`, `show`, `restore`, `reset`, `revert`, `stash`, `tag`, ramas, merge, rebase, cherry-pick y conflictos | Recuperar un commit «perdido» y resolver un conflicto con tiempo limitado |
| 2. Fundamentos Laravel | Aplicación base y CRUD de proyectos con Blade | Rutas, controladores, migraciones, Eloquent, Form Requests y primeros tests | CRUD sencillo con validación y tests en 60 minutos |
| 3. Desarrollo profesional | Autenticación, organizaciones, equipos, miembros, tareas, comentarios y API | Inertia, Vue, Policies, transacciones, Resources, Sanctum | Añadir un permiso nuevo y demostrar con tests que aísla las organizaciones |
| 4. GitHub colaborativo | Historial de actividad y notificaciones | Project, reviews, Draft PR, CODEOWNERS, métodos de merge, ramas desactualizadas | Revisar un PR con defectos ocultos y encontrar los graves |
| 5. Testing | Refuerzo de la suite | Unit, feature, integración, fakes, mocks, jobs, eventos y cobertura | Corregir una suite rota sin modificar los tests correctos |
| 6. Arquitectura y calidad | Dashboard y refactorización | SOLID, N+1, índices, caché, seguridad y Larastan | Optimizar una consulta lenta y justificar la mejora con mediciones |
| 7. CI/CD | Docker, staging y despliegue | Actions, secretos, entornos y rollback | Desplegar y revertir una versión |
| 8. Simulación de empresa | Sprint completo hasta `v1.0.0` | Prioridades, bug en producción, hotfix, conflictos, release y Git Flow | Cerrar el sprint y defender las decisiones |
| 9. Preparación laboral | Portfolio | Pruebas técnicas, entrevistas, algoritmos y SQL | Simulacro completo evaluado |

## Qué se adelanta y por qué

Las fases indican dónde se **profundiza**, no cuándo aparece algo por primera vez:

- **Issues y Pull Requests** se usan desde la Fase 0. En la 4 se simula un equipo completo.
- **Tests** desde la primera funcionalidad de la Fase 2. En la 5 se amplían las técnicas.
- **CI mínima** (Pint y tests) al terminar la Fase 2, para que proteja el código de la Fase 3.
- **Entrevistas:** un ejercicio corto al final de cada fase.

## Fase 0 paso a paso

1. Comprobar las versiones instaladas y completar lo que falte.
2. Configurar Git: identidad, rama por defecto y editor.
3. Crear el repositorio local y hacer los primeros commits.
4. Crear el repositorio en GitHub, conectarlo y hacer el primer `push`.
5. Abrir la Issue 1, trabajar en una rama e integrar el primer Pull Request.
6. Pasar la prueba de salida.

## Modo entrevista y desarrollador autónomo

En momentos concretos se desactiva la ayuda directa y se simula la incorporación como junior a una empresa. El inicio y el final siempre se anuncian.

**Reglas mientras está activo**

- Los requisitos llegan como los daría un Product Owner. Preguntar lo que falte forma parte del ejercicio.
- No se da código ni la solución. Un comando completo solo se da si se pide después de haberlo intentado.
- Hay preguntas de seguimiento y cada decisión técnica debe justificarse.
- El Pull Request se revisa como lo haría un reviewer real y puede rechazarse.

**Cuándo se activa**

| Momento | Ejercicio |
| --- | --- |
| Final de la Fase 1 | Incidencia de Git con tiempo limitado |
| Final de la Fase 2 | CRUD con validación y tests |
| Fases 3 a 7 | Al menos una tarea autónoma por fase |
| Fase 8 | Sprint completo |
| Fase 9 | Entrevistas y pruebas técnicas |

**Evaluación final de cada ejercicio** (de 1 a 5, con evidencias): análisis, diseño, implementación, pruebas, uso de Git y comunicación. Incluye las áreas que mejorar y se registra en `LEARNING_PROGRESS.md`.
