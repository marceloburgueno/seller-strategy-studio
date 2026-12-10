# Estado actual — Nokko (seller-strategy-studio)

> Memoria viva corta (≤50 líneas). Actualizar al cerrar cada merge o cambiar una regla.
> Última actualización: 2026-12-10.

## Estado de `main`
- HEAD `5aae0711` (merge `v2/onboarding-15min`). **3 commits adelante de `origin/main` sin pushear**:
  - `e1543427` gtm-engine: skill contracts, stewart gate y eval offline
  - `ba0d3e77` onboarding: camino rápido de 15 min + modo demo
  - `5aae0711` merge de lo anterior
- Árbol limpio. Rama de release paralela: `release/nokko-v2` (checkout en `~/Projects/seller-strategy-studio`).
- Worktrees huérfanos de Orca bloqueados en `.orca-preparing/` (2) — revisar antes de limpiar.

## Chequeos (no hay `typecheck` ni `check:textos` en package.json)
- `bun run lint` · `npx tsc --noEmit` · `bun run test` · `bun run build`
- CI: `.github/workflows/ci.yml` corre tsc, vitest y vite build.

## Reglas permanentes
- Contexto del repo en `AGENTS.md` (raíz) y `src/lib/AGENTS.md`. No hay `CLAUDE.md`.
- Proyecto conectado a Lovable: nada de reescribir historia pusheada.
- Specs históricas en `docs/sdd/` (SDD-AAAAMMDD-*.md); specs nuevas en `specs/<feature>/spec.md`.
- ADRs nuevos en `decisions/adr-XXX-<nombre>.md`; hallazgos en `docs/audits/hallazgos.md`.

## Cambios recientes
- Tour guiado de 4 pasos en modo demo (`795a5bdf`).
- Cola causal tier 1 (merge `origin/v2/cola-causal-tier1`).

## Próximas prioridades
- Decidir push de los 3 commits locales de `main`.
- Feature del día: pendiente de definir.

## Punteros
- Deuda y riesgos: `docs/ESTADO-Y-DEUDA.md`
- Arquitectura: `docs/ARQUITECTURA.md` · DB: `docs/BASE-DE-DATOS.md`
- Roadmap: `roadmap.md` · tickets: `tickets.toml`
