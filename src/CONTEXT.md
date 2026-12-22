# src: la interfaz del sitio

Un trabajo: mostrar el contenido de `src/data/` en los dos idiomas.

## Entradas
- Contenido: `src/data/content.ts`. Textos de interfaz (botones, etiquetas): `src/i18n/ui.ts`.
- Idioma y enlaces internos: `src/i18n/locale.ts` (`useT`, `localizePath`).
- Color por rol: `src/lib/accent.ts`. Tokens: `src/index.css`.

No cargues `worker/` ni `src/seo/` para un cambio visual.

## Proceso
1. Las páginas (`src/pages/`) componen; las piezas viven en `src/components/` (`role/` para las páginas de rol, `copilot/` para el chat).
2. No escribas textos en los componentes: van en `content.ts` o en `ui.ts`, en ambos idiomas.
3. Construye los enlaces internos con `localizePath`.
4. `src/i18n/locale.ts` va sin JSX a propósito: también lo compila el Worker.

## Salidas
- Componentes con su prueba al lado (`Nombre.test.tsx`).

## Check
`npm run build` y `npm test` pasan; incluyen la auditoría axe de `src/a11y.test.tsx`.
