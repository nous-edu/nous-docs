# ADR-003: Despliegue en Render + Neon

- **Estado**: Reemplazado por [ADR-004](004-despliegue-en-azure.md)
- **Fecha**: 2026-12-10

## Contexto
Necesitamos desplegar 4 servicios en 3 lenguajes sin costo y con el mínimo de configuración.

## Opciones consideradas
1. **Vercel (web) + Render (APIs)** — Vercel es ideal para Next.js, pero su plan Hobby no despliega
   repos privados de organizaciones desde la integración de GitHub.
2. **Render para todo + Neon** — un solo panel, todo con Docker, auto-deploy por rama; los servicios
   gratis se duermen tras 15 minutos.
3. **Azure for Students** — créditos de USD 100, muy buena integración con .NET, más configuración.

## Decisión
Render para los 4 servicios (Docker) y Neon para PostgreSQL. Azure queda como alternativa si
necesitamos servicios que no se duerman.

## Consecuencias
- Cada repo necesita un `Dockerfile`.
- Antes de cada demo hay que "despertar" los servicios.
