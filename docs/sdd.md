# Spec-Driven Development en Sumas

## Propósito

Cada funcionalidad significativa debe poder retomarse y revisarse a partir de su alcance aprobado, sus tareas y la evidencia de implementación. Las reglas obligatorias para agentes están en [AGENTS.md](../AGENTS.md). Este manual explica cómo aplicarlas.

## Fuentes de verdad

| Fuente | Contenido |
| --- | --- |
| Notion | Visión, contexto general, alcance y requisitos de negocio, decisiones estratégicas, roadmap e hitos del proyecto. |
| Repositorio | Código, contratos técnicos, decisiones arquitectónicas, especificaciones, planes, tareas y evidencias. Es la fuente de verdad para el estado de implementación. |

### Uso de Notion

Al iniciar una especificación, revisa el roadmap, el hito correspondiente y las páginas de negocio que condicionen su alcance. Enlaza desde `spec.md` las referencias que expliquen requisitos o decisiones concretas. Consulta también Notion cuando una duda de negocio o de una decisión general pueda cambiar el resultado.

Durante la implementación, las pruebas, las correcciones y la revisión técnica de una especificación aprobada, parte de su código y documentación versionada. Vuelve a Notion cuando debas resolver una duda de negocio o estratégica. Si hay una discrepancia que afecta el alcance aprobado, descríbela en la especificación y obtén una decisión antes de cambiar el trabajo afectado.

Mantén el avance de tareas, sus estados y evidencias en el repositorio. Al cerrar hitos importantes, actualiza el roadmap y la página del hito en Notion con el resultado general cuando la actualización esté autorizada. Usa también Notion para registrar cambios aprobados de alcance general, requisitos de negocio o decisiones estratégicas. La sincronización de Notion es independiente del cierre de las tareas técnicas. [Proyecto Sumas](https://app.notion.com/p/Sumas-4362a49f6c6180cc9011d60ab28e4c5a) · [Roadmap e hitos](https://app.notion.com/p/4362a49f6c61813fb27ff8f6c56fb653)

## Ciclo de vida de una especificación

| Etapa | Resultado esperado |
| --- | --- |
| 1. Especificar | Definir el resultado observable, el alcance, las restricciones y los criterios de aceptación. |
| 2. Planificar | Describir el enfoque, el orden de trabajo, las dependencias, los riesgos y la verificación. Registrar la aprobación explícita de la especificación y el plan antes de implementar. |
| 3. Descomponer | Identificar unidades de trabajo, sus dependencias y la evidencia que permitirá completarlas. |
| 4. Implementar | Ejecutar las tareas autorizadas según sus dependencias y mantener actualizados los documentos afectados. |
| 5. Verificar | Ejecutar las comprobaciones aplicables y registrar resultados y limitaciones. Completar las tareas cuando exista evidencia suficiente. |
| 6. Revisar | Comparar la entrega con la especificación, resolver los hallazgos que impidan aceptarla y presentar el resultado al usuario. |
| 7. Aceptar | Obtener y registrar la aprobación expresa del usuario para el alcance entregado. |
| 8. Cerrar | Actualizar el estado final de los documentos SDD y crear el commit local de cierre. |

La implementación y la verificación se repiten por unidad de trabajo. La revisión final comprueba el resultado de la especificación en conjunto.

## Documentos de cada especificación

Usa [la plantilla SDD](../specs/000-template/spec.md) para mantener los cinco documentos juntos en `specs/`. Enlaza las guías de ingeniería en el punto en que afecten el trabajo.

| Documento | Qué registra |
| --- | --- |
| `spec.md` | Qué se construirá, por qué, requisitos observables, alcance y restricciones. Incluye las fuentes de negocio y decisiones aplicables. |
| `plan.md` | Cómo se ejecutará, con enfoque, orden, dependencias, estrategia de verificación y referencia a la aprobación. |
| `tasks.md` | Unidades de ejecución con identificador, dependencias, estado, criterio relacionado y enlace a su evidencia. |
| `review.md` | Qué se verificó, comandos y resultados, hallazgos, riesgos y pendientes del alcance revisado. |
| `acceptance.md` | Criterios y estado de cada uno, enlaces a evidencias y registro de la aprobación final. |

Registra las decisiones arquitectónicas relevantes en [ADR](adr/README.md) y enlázalas desde la especificación. Cuando un resultado sirva a varios documentos, conserva el detalle en su ubicación principal y enlázalo desde los demás.

## Ejecución y seguimiento del avance

Toma la siguiente tarea cuyas dependencias estén resueltas. Implementa, verifica y actualiza su fila en `tasks.md` conforme avance. Usa estados como **pendiente**, **en curso**, **bloqueada** o **completada**. Si está bloqueada, registra qué falta y qué tareas dependen de ella. Una unidad completada debe indicar qué comprobación superó.

Registra en `review.md` los resultados reproducibles y enlázalos desde los criterios que cubren en `acceptance.md`. Actualiza el plan y los documentos afectados cuando cambie un detalle dentro del alcance aprobado. Cuando el cambio afecte el alcance o la arquitectura, aplica la gestión de cambios descrita más abajo.

Por ejemplo, `tasks.md` puede marcar **T03 completada** y enlazar al resultado **V03** en `review.md`. Allí se registra el comando, el entorno y el resultado. En `acceptance.md`, **CA02** enlaza **V03** y queda **verificado**. El estado de aceptación de la especificación se actualiza cuando el usuario aprueba la entrega.

## Estrategia de commits

Una unidad está lista para un commit local cuando su cambio es cohesionado, superó las comprobaciones aplicables y quedó documentado. Revisa el diff y el índice antes de confirmar para incluir los archivos de la unidad y excluir trabajo ajeno. Incluye la actualización de tareas, evidencias y demás documentos que el cambio afecte.

Haz el commit al completar cada unidad dentro del plan autorizado y usa Conventional Commits. Por ejemplo, `feat(api): validate request input` puede incluir la implementación, sus pruebas y la actualización SDD correspondiente. Si una unidad queda incompleta o bloqueada, conserva su estado en `tasks.md` y deja su commit pendiente.

Un commit registra una unidad de trabajo. La aprobación del usuario se registra por separado en `acceptance.md`. Las autorizaciones para push, merge y operaciones destructivas se rigen por [AGENTS.md](../AGENTS.md).

## Niveles de autonomía

| Situación | Actuación |
| --- | --- |
| Especificación o plan en preparación | Inspecciona, documenta alternativas y prepara la propuesta para aprobación. |
| Especificación y plan aprobados | Continúa con las tareas autorizadas, las decisiones rutinarias de implementación, la verificación, el seguimiento y los commits locales de cada unidad. |
| Bloqueo o decisión fuera del plan | Registra el impacto y pide intervención para resolver el bloqueo, cambiar alcance o arquitectura, incorporar una dependencia no autorizada o realizar una acción que requiera permiso. Continúa las tareas independientes que sigan autorizadas. |
| Entrega revisada | Presenta evidencias y pendientes para aceptación. Tras la aprobación, registra el cierre. El trabajo en otra especificación requiere su propia autorización. |

## Reanudación de sesiones

1. Lee [AGENTS.md](../AGENTS.md) y las instrucciones específicas de las aplicaciones afectadas.
2. Identifica la especificación activa según la instrucción del usuario y el estado documentado. Si hay más de una candidata y la elección cambia el alcance, aclara cuál corresponde.
3. Consulta sus cinco documentos SDD, con atención a la última revisión y a los criterios pendientes.
4. Ejecuta `git status` y contrasta el diff y los commits relevantes con el avance registrado. Conserva los cambios existentes.
5. Selecciona la siguiente tarea pendiente cuyas dependencias estén resueltas. Continúa desde ese estado y reutiliza la evidencia de las tareas completadas. Repite una comprobación cuando un cambio posterior pueda invalidarla.

## Revisión técnica

Contrasta el diff con los requisitos y criterios aprobados. Comprueba los límites arquitectónicos, las convenciones, la seguridad, la documentación y las [verificaciones aplicables](testing.md). Registra el comando, entorno, resultado y criterio cubierto. Indica qué quedó bloqueado o qué no aplica y por qué. Si una comprobación necesaria está pendiente, mantenla visible al presentar el resultado.

## Aceptación y cierre

Presenta los criterios con sus evidencias y los hallazgos pendientes. Una entrega queda implementada y verificada cuando satisface los criterios técnicos y supera las comprobaciones aplicables. Hasta que el usuario apruebe el resultado, su estado es **pendiente de aceptación**.

Tras la aprobación, registra en `acceptance.md` quién aprobó, la fecha, el alcance y la referencia a la aprobación. Actualiza las tareas y la revisión que reflejen el cierre, verifica el diff documental y crea el commit local correspondiente. Para el cierre de un hito importante, aplica también el [uso de Notion](#uso-de-notion).

## Definition of Done

- [ ] La especificación y el plan cuentan con aprobación registrada. El resultado respeta ese alcance y las decisiones técnicas vigentes.
- [ ] Las tareas de implementación tienen su estado final y las dependencias y criterios relacionados son trazables.
- [ ] Los criterios técnicos tienen evidencia en la revisión. Las comprobaciones aplicables se superaron y los hallazgos que impedían la aceptación están resueltos.
- [ ] La documentación, los contratos y los ADR afectados están actualizados. Las unidades verificadas están versionadas en commits locales.
- [ ] La aceptación expresa consta en `acceptance.md` y existe un commit local de cierre.

## Gestión de cambios de alcance

Si aparece un requisito nuevo, una incompatibilidad arquitectónica o una diferencia con una decisión aprobada, describe el hallazgo, el impacto y las tareas afectadas. Obtén la decisión del usuario antes de ampliar o cambiar ese trabajo. Actualiza los requisitos, el plan, las tareas y los criterios que cambien. Añade o sustituye un ADR cuando corresponda y conserva el historial de la decisión.

## Ejemplos de instrucciones para Codex

- «Prepara la especificación y el plan de esta funcionalidad. Consulta el roadmap y el hito en Notion. Preséntame ambos documentos para aprobación antes de implementar».
- «Apruebo la especificación y el plan. Ejecuta las tareas autorizadas, registra las comprobaciones y crea commits locales por unidad verificada».
- «Retoma la especificación activa. Revisa Git y los documentos SDD y continúa desde la última tarea documentada».
- «Verifica y revisa la entrega. Preséntame los criterios de aceptación con sus evidencias y pendientes».
- «Apruebo la entrega. Registra la aceptación en los documentos SDD y realiza el commit local de cierre».

## Archify

Archify es una skill de Codex para diagramas y revisión visual, adoptada desde el inicio de Sumas. El proyecto reutiliza las copias locales de `archify` y `archify-pr` bajo `.agents/skills/` y el registro de `skills-lock.json`. La versión declarada de la skill principal es **3.3.5 estable**. Se usa a petición en el proyecto y su adopción no requiere agregar dependencias al manifiesto de Sumas.

### Verificación e instalación

Desde la raíz, verifica la copia local con el comando siguiente.

```powershell
node .agents/skills/archify/bin/archify.mjs doctor
```

Si la copia falta o falla, identifica la causa y conserva los destinos existentes. Si se autoriza instalar, sigue el procedimiento oficial. Lista las skills publicadas con `npx -y skills@latest add https://archify.si --list --full-depth` y verifica que se anuncien `archify` y `archify-pr`. Inspecciona el destino y detén la instalación si hay archivos no administrados. Para Codex en el proyecto, utiliza el comando oficial con el destino `codex` y alcance local.

```powershell
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent codex --copy --yes
```

Ejecuta `doctor` desde la ruta reportada por el instalador y registra el resultado. La instalación y las actualizaciones requieren autorización. [Procedimiento oficial](https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt)

### Uso en SDD

1. Al planificar, indica en el diagrama qué representa una propuesta y enlaza la especificación o ADR que la sustenta. En revisión, respalda las afirmaciones sobre el código con referencias al repositorio.
2. Cuando se solicite un artefacto, conserva un candidato editable. Como ejemplo, para un diagrama nativo de arquitectura de una propuesta, guarda el candidato y la salida en una carpeta local propia del artefacto. Mantén `meta.quality_profile` y la opción `--quality` alineados.

   ```powershell
   node .agents/skills/archify/bin/archify.mjs finalize architecture .archify/architecture-example/candidate.json .archify/architecture-example/architecture.html --quality showcase --json
   ```

3. Si el diagrama describe código existente, usa también `--repo-root .` y aporta evidencia del repositorio en el candidato. Comprueba el resultado de `finalize`, que incluye validaciones, entrega y comprobación en navegador. Enlaza la evidencia en `review.md` cuando sea pertinente. Revisa licencias, rutas locales y fuentes antes de versionar o compartir los artefactos.

La salida de Archify y su análisis son insumos de revisión. Los controles de [arquitectura y CI](testing.md#controles-automatizados) tienen verificaciones propias. Graphify se reevaluará cuando exista una necesidad objetiva y Nx después del primer hito funcional. [Skill oficial de Archify](https://github.com/tt-a1i/archify/tree/main/archify)
