# Desarrollo guiado por especificaciones

Notion contiene el contexto general, alcance, decisiones de producto, hitos y seguimiento. Git contiene las especificaciones técnicas, planes, tareas, revisiones, criterios y ADR que acompañan los cambios. Enlaza el contexto de Notion desde la especificación técnica y registra allí cualquier discrepancia que requiera una decisión del usuario. La aprobación de un cambio en requisitos o arquitectura debe quedar explícita.

## Flujo obligatorio

1. **Especificar.** Define el objetivo, el alcance, las restricciones y los resultados observables en `spec.md`.
2. **Planificar.** Describe el enfoque, riesgos, compatibilidad y dependencias en `plan.md`. Obtén la aprobación requerida antes de implementar.
3. **Descomponer.** Define tareas con dependencias y criterios asociados en `tasks.md`.
4. **Implementar.** Ejecuta las tareas aprobadas y conserva las decisiones y el trabajo existente.
5. **Verificar.** Ejecuta los controles aplicables y anota la evidencia y los resultados.
6. **Revisar.** Contrasta el diff y los resultados contra la especificación, la arquitectura y la seguridad. Registra hallazgos y pendientes en `review.md`.
7. **Aprobar.** Registra en `acceptance.md` los criterios, sus evidencias y la aprobación humana del resultado. La aprobación del plan habilita el trabajo y la del resultado cierra el hito.

Usa los cinco documentos de [la plantilla SDD](../specs/000-template/spec.md) para cada funcionalidad significativa. Consulta [el registro de ADR](adr/README.md) para decisiones que afecten el diseño o los controles técnicos.

## Archify

Archify es una skill de Codex para diagramas y revisión visual. Sumas reutiliza las copias locales de `archify` y `archify-pr` bajo `.agents/skills/` y el registro de `skills-lock.json`. La versión declarada de la skill principal es **3.3.5 estable**. Se usa a petición en el proyecto y su adopción no requiere agregar dependencias al manifiesto de Sumas.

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
