# Guía ND-1 · @rodriguezvjhona-droid: proyecto base de nous-web

> **Issue:** [nous-web#3](https://github.com/nous-edu/nous-web/issues/3) (después [#4](https://github.com/nous-edu/nous-web/issues/4) y [#6](https://github.com/nous-edu/nous-web/issues/6))
> **Responsable:** @rodriguezvjhona-droid (ND-1) · **Revisa:** @leonardo-200224 (LP)
> **Rama:** `feature/3-scaffold-next-js-typescript`
> **Lee antes:** [03-arquitectura-hexagonal.md (sección nous-web)](../03-arquitectura-hexagonal.md), [12-diseno-ui.md](../12-diseno-ui.md), [07-convenciones](../07-convenciones-de-codigo.md)
> **Requisitos:** Node.js 24 (`nvm install 24 && nvm use 24`), Git

**Por qué es urgente:** sin este proyecto base **nadie puede hacer pantallas**, ni tú ni LP (portal de universidades).
Todo lo de esta guía **ya fue probado** con Node 24: `lint`, `format:check` y `build` pasan sin advertencias
y se genera `.next/standalone`, que es lo que se despliega en Azure.

## Qué cubre esta guía

| Criterio del issue #3 | Dónde |
|---|---|
| App Router, TypeScript, Tailwind, ESLint | Paso 1 |
| Estructura `src/features` y `src/shared` | Paso 2 |
| Prettier | Paso 3 |
| `next.config` con `output: "standalone"` | Paso 4 |
| Variables `NEXT_PUBLIC_*` en un solo lugar + cliente HTTP base | Paso 5 |
| CI en verde | Paso 6 |

## Tus archivos

```
package.json, package-lock.json, tsconfig.json, eslint.config.mjs, .prettierrc, .prettierignore
src/app/**                (la página inicial de ejemplo; la cambias en #4 y #7)
src/shared/**             config/env.ts, api/httpClient.ts, ui/, lib/
src/features/**           carpetas vacías: university-portal/ y admin/ son de LP
next.config.ts            lo creas tú; después es de LP (despliegue)
```

## Paso 0: rama

```bash
cd nous-web
git checkout develop && git pull
git checkout -b feature/3-scaffold-next-js-typescript
```

## Paso 1: crear el proyecto Next.js

`create-next-app` no deja crear el proyecto en una carpeta que ya tiene archivos (README, CONTRIBUTING, .github).
Por eso se crea en una carpeta temporal y se copia **sin pisar** lo que ya existe (`cp -n`).
La versión va fija (`@16.5.1`) para que todo el equipo tenga lo mismo.

```bash
npx --yes create-next-app@16.5.1 /tmp/nous-web-nuevo --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --yes
cp -rn /tmp/nous-web-nuevo/. .
rm -rf /tmp/nous-web-nuevo
npm pkg set name=nous-web
```

> Next.js crea un `AGENTS.md` con instrucciones para las IA. Como el repo ya tiene el `AGENTS.md` del equipo,
> `cp -n` no lo reemplaza. Si al correr `npm run dev` Next agrega su propio bloque al `AGENTS.md`, déjalo y haz commit de ese cambio.

## Paso 2: carpetas de la arquitectura

```bash
mkdir -p src/features/{auth,search,programs,universities,favorites,vocational-test,university-portal,admin} src/shared/{ui,api,lib,config} src/types
for d in src/features/* src/shared/ui src/shared/lib src/types; do touch "$d/.gitkeep"; done
```

Los `.gitkeep` sirven para que Git guarde las carpetas vacías. Bórralos cuando metas el primer archivo en cada una.

## Paso 3: Prettier

```bash
npm install --save-dev prettier
npm pkg set scripts.format="prettier --write ." scripts.format:check="prettier --check ."
```

📄 `.prettierrc`
```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100
}
```

📄 `.prettierignore` (no toca la configuración de GitHub ni los Markdown)
```text
.next
node_modules
package-lock.json
.github
*.md
```

## Paso 4: next.config.ts

Abre el `next.config.ts` que creó Next y **agrega** la línea `output: "standalone"`. No borres el resto:
la regla de `turbopack` es la que hace funcionar Tailwind (si la quitas, el build avisa `Unknown at rule: @theme`).

📄 `next.config.ts` (así debe quedar)
```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Necesario para Azure App Service: genera un servidor Node autónomo en .next/standalone
  output: "standalone",
  cacheComponents: true,
  partialPrefetching: true,
  turbopack: {
    rules: {
      "*.css": {
        loaders: ["@tailwindcss/turbopack"],
        as: "*.css",
      },
    },
  },
};

export default nextConfig;
```

## Paso 5: variables de entorno y cliente HTTP

Regla del proyecto: **ningún componente hace `fetch` directo ni lee `process.env`**. Todo pasa por `src/shared`.

📄 `src/shared/config/env.ts`
```ts
// Única puerta de entrada a las variables de entorno públicas.
// Ningún componente lee process.env directamente: importa `env` desde aquí.
export const env = {
  apiUrl: process.env.NEXT_PUBLIC_API_URL ?? "http://localhost:5080",
  recommenderUrl: process.env.NEXT_PUBLIC_RECOMMENDER_URL ?? "http://localhost:8081",
  notificationsUrl: process.env.NEXT_PUBLIC_NOTIFICATIONS_URL ?? "http://localhost:3001",
} as const;
```

📄 `src/shared/api/httpClient.ts`
```ts
import { env } from "@/shared/config/env";

/** Error con el formato ProblemDetails que devuelven los backends. */
export class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: string | undefined,
    message: string,
  ) {
    super(message);
  }
}

type Service = "api" | "recommender" | "notifications";

const baseUrls: Record<Service, string> = {
  api: env.apiUrl,
  recommender: env.recommenderUrl,
  notifications: env.notificationsUrl,
};

/**
 * Cliente HTTP único del frontend. Los componentes NO hacen fetch directo:
 * cada feature tiene su api.ts que usa esta función.
 * El manejo del token JWT se agrega en el issue nous-web#6.
 */
export async function http<T>(
  path: string,
  init: RequestInit = {},
  service: Service = "api",
): Promise<T> {
  const response = await fetch(`${baseUrls[service]}${path}`, {
    ...init,
    headers: { "Content-Type": "application/json", ...init.headers },
  });

  if (!response.ok) {
    const problem = await response.json().catch(() => ({}));
    throw new ApiError(response.status, problem.type, problem.title ?? response.statusText);
  }

  return (response.status === 204 ? undefined : await response.json()) as T;
}
```

Crea tu `.env.local` copiando el ejemplo (no se sube a GitHub):

```bash
cp .env.example .env.local
```

## Paso 6: probar y subir

```bash
npm run format          # ordena el código
npm run lint            # sin errores
npm run format:check    # "All matched files use Prettier code style!"
npm run build           # "Compiled successfully" y sin "Warning"
npm run dev             # abre http://localhost:3000
```

```bash
git add -A
git commit -m "feat(web): proyecto base Next.js con TypeScript, Tailwind, Prettier y estructura por features (#3)"
git push -u origin feature/3-scaffold-next-js-typescript
gh pr create --base develop --title "feat(web): proyecto base Next.js" --body "Closes #3"
```

Pide la revisión a @leonardo-200224 y avisa en el canal.

## Después de esta guía

| Siguiente | Qué |
|---|---|
| [#4](https://github.com/nous-edu/nous-web/issues/4) | Componentes de `src/shared/ui` según [12-diseno-ui.md](../12-diseno-ui.md) y una página `/dev/ui` para que LP los vea |
| [#6](https://github.com/nous-edu/nous-web/issues/6) | Agregar el token JWT a `httpClient.ts` (cookie httpOnly) y proteger `/universidad` y `/admin` |
| [#7](https://github.com/nous-edu/nous-web/issues/7) | Mientras api-core no esté, usa los JSON de [api/contratos](../api/contratos/) como datos simulados |
