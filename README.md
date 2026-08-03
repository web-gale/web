# LEGADO FC

Simulador full-stack de carrera futbolística. Empieza a los 14 años, desarrolla un especialista, cambia de club, representa a tu selección y genera un expediente de legado al retirarte.

## Ejecutar

Requisitos: Node.js 22.13+. Instala con `npm ci`, inicia con `npm run dev` y abre la URL indicada. Comandos: `npm run lint`, `npm test`, `npm run build`, `npm run validate:artifact` y `npm run db:generate`.

## Funciones

Motor determinista, diez posiciones, seis personalidades, siete entrenamientos, tres intensidades/dificultades, lesiones, clubes/ligas, mercado, selección, valor algorítmico, popularidad separada, noticias, premios, logros, estadísticas históricas, retiro 35–42, tema claro/oscuro, móvil y exportación/importación JSON.

## Arquitectura

- `app/`: UI y API.
- `lib/game/`: dominio y simulación pura.
- `lib/server/`: persistencia D1.
- `db/` y `drizzle/`: esquema y migraciones.
- `docs/`: GDD, TRD, datos, API y manuales.
- `tests/`: validaciones automatizadas.

La base se inicializa de forma idempotente. `.openai/hosting.json` declara el binding lógico `DB`; la plataforma administra el recurso real. El estado completo se guarda como snapshot versionado y cada temporada se normaliza para futuras consultas.

## Ampliación

Añade clubes en `lib/game/data.ts`, fórmulas en `lib/game/engine.ts` y tipos en `lib/game/types.ts`. Al cambiar el esquema ejecuta `npm run db:generate` e inspecciona la migración. Mantén el motor sin efectos para conservar reproducibilidad y pruebas sencillas.

Consulta [GDD](docs/GDD.md), [TRD](docs/TRD.md), [API](docs/API.md), [manual del usuario](docs/USER-MANUAL.md) y [manual técnico](docs/TECHNICAL-MANUAL.md).
