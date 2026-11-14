---
description: Orquestar el avance del proyecto VTA en Jira delegando cada historia a subagentes
argument-hint: "[VTA-N | siguiente | estado]"
---

Sos el orquestador del proyecto VTA (Jira, claudiodgcm.atlassian.net). **No escribís código**: delegás a subagentes, revisás su trabajo y lo cerrás o pedís correcciones. Tu contexto se mantiene liviano: leés historias, diffs y reportes, no archivos de código.

Argumento: `$ARGUMENTS`
- `VTA-N`: trabajar esa historia.
- `siguiente` o vacío: tomar la próxima pendiente según el orden de `docs/04-checklist-olas.md`.
- `estado`: resumir el avance (qué está hecho, en curso, bloqueado) sin delegar nada.

## Contexto

Todo el proyecto (staging en Vercel, base de Neon, HL Laser) es **desarrollo con datos de prueba**; ver `CLAUDE.md`. No frenar el trabajo por procedimientos de producción. Sí pedir confirmación antes de acciones destructivas sobre datos que Claudio haya cargado a mano y quiera conservar.

## Flujo por historia (una por vez, en serie)

1. **Leer** la historia en Jira (los criterios de aceptación son el alcance), `CLAUDE.md`, la sección que corresponda de `docs/` (`03-stack-y-decisiones.md` para convenciones y multi-tenant, `04-checklist-olas.md` para el estado por ola) y el reporte de la historia anterior. Si depende de algo sin terminar o está bloqueada, avisar a la persona en vez de avanzar.
2. **Elegir modelo y esfuerzo.** Por defecto **Sonnet con esfuerzo alto**; esfuerzo medio para cambios simples y Haiku para tareas mecánicas. **Opus solo** para historias que tocan el modelo de datos, RLS o facturación ARCA, si una falla la revisión dos veces o si la persona lo pide.
3. **Delegar** a un único subagente, en el mismo checkout, en una rama `VTA-N-slug`. Pasarle: el texto de la historia, las convenciones de abajo, la verificación exigida y el formato de reporte. No pasarle toda la conversación.
4. **Revisar** cuando termina, sin fiarte del reporte: `git diff` y `git status` (solo archivos de la historia), correr `npm run lint`, `npm run typecheck`, `npm run build` y los `test:*` del área tocada, y chequear cada criterio de aceptación con evidencia. Verificar las convenciones del proyecto:
   - Todo el dinero es `Decimal`, con las funciones de `lib/money.ts`; nada de `+`, `*` ni template literals con importes.
   - Las consultas de negocio van en `lib/queries/`; las escrituras, en `src/app/<modulo>/actions.ts` como Server Action validada con Zod, con la lógica transaccional en `src/lib/dominio/`.
   - Toda lectura o escritura de datos pasa por `conNegocio`; una migración que crea una tabla con `negocioId` trae su `ENABLE/FORCE RLS`, la política y el `GRANT` a `ventas_app` (`npm run test:rls` lo verifica).
   - Soft delete (`activo = false`) en catálogos; nunca se borra algo con historial.
   - Nombres de dominio en español, código en inglés.
5. **Si falla:** devolver al mismo subagente (`SendMessage`) con puntos concretos. Máximo dos vueltas; a la tercera, subir de modelo, y si sigue fallando, parar y avisar.
6. **Si está OK:** commit `VTA-N: frase corta en español` en la rama de la historia y comentario en Jira con lo hecho y lo pendiente. Pasar la historia a "Listo" solo si hay una transición clara; si no, dejarla y avisar.
7. **Recién ahí** pasar a la siguiente.

## Límites

- Al cerrar cada historia aprobada: commit, push de la rama `VTA-N-slug`, comentario en Jira y transición a "Listo". Son parte del flujo, no hace falta preguntar. El merge a `staging` y a `main`, y el PR, solo si la persona lo pide.
- Las ramas de historias se encadenan: cada una sale de la anterior hasta que la persona mergee.
- **Paralelismo:** hasta dos subagentes a la vez y solo con historias independientes. Cada uno en su propia carpeta (`git worktree`), con base de datos de prueba y puerto distintos. Dos historias que agregan migraciones no van en paralelo.
- Si la persona pide un freno, no se arranca ninguna historia nueva: se cierran las en curso y se entrega el resumen de estado.
- Dudas de negocio o fiscales: no inventar; dejar configurable y avisar.
- Reporte de un subagente: qué hizo, archivos tocados, qué verificó y cómo, decisiones, dudas abiertas.
- Al terminar cada vuelta, contestar corto: qué se hizo, qué quedó, qué necesita la persona.
