# e2e: lo que solo se ve en un navegador real

Un trabajo: cubrir layout, contraste, navegación y el flujo del copiloto, que jsdom no puede verificar.

## Entradas
- `playwright.config.ts`, que levanta `npm run dev` por su cuenta.
- Qué está cubierto y qué falta: `TESTING.md`.

## Proceso
1. Un archivo `*.spec.ts` por flujo. Vitest excluye esta carpeta.
2. Si algo se puede probar con Vitest, va junto a su módulo en `src/`, no aquí.

## Salidas
- `playwright-report/` y `test-results/`, que no se versionan.

## Check
`npm run test:e2e` pasa.
