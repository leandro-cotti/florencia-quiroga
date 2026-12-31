# Rockcruit, TN20 Sr. Node.js/Next.js Full-Stack Engineer (Backend-Focused)

Aviso: https://rockcruit.breezy.hr/p/b8498e24f21e-tn20-sr-node-js-next-js-full-stack-engineer-backend-focused (fintech, Argentina remoto, full-time, GCP preferido).
Formulario Breezy completado el 2026-12-31 con CV; rehecho el mismo día con el CV nuevo (al subirlo, Breezy volvió a parsear y pisó el historial: se recargaron los 7 trabajos y la escuela a mano), sin enviar. Salario: USD 6.000 mensual (para confirmar). Dirección: "Quilmes, Buenos Aires, Argentina". Historial: los 7 trabajos del CV (Breezy había parseado mal el CV en una sola entrada; se reescribió). Educación: EEST N°5 de Lanús, 2012-2018 (los meses 03 y 12 son de relleno: para confirmar).

Fuentes: `Woof/Woof-WebApp/docs/tecnico/acciones-y-rutas.md` (Server Actions como capa principal), conteo de `app/api/**/route.ts` (228), `docs/tecnico/performance.md` (revalidate efectivo = mínimo de los caches; 636 perfiles a 1 minuto), `docs/tecnico/getnet.md` (re-consulta GET /payment-intent, idempotencia por checkout_id/payment_id).

## Experiencia Resumen
Full-stack engineer with 7+ years in production, mostly backend: Node.js and TypeScript services, REST APIs, MongoDB/Postgres/DynamoDB, and AWS (Lambda, API Gateway, EventBridge, S3, SES). Currently at Niztech building frontend and backend features for an internal platform of an Argentine bank with Next.js, Node.js and AWS. Before that: Vana (digital lending fintech, event-driven TypeScript Lambdas with DDD), FactoryFix (US HR platform, query optimization and an OpenAI integration), GlobalLogic and Widergy. I also co-founded and built WooF (woofapp.com.ar), a Next.js + MongoDB marketplace with real payments through Mercado Pago and Getnet and automatic invoicing through ARCA. There I'm building Woofy, a pre-launch AI agent on the Anthropic API (Claude Haiku, Sonnet, Opus) with structured outputs, cross-model verification and human approval. Daily AI-assisted workflow built on Orca and Claude Code, with review gates before anything merges.

## Cover letter
Hi Rockcruit team,

This role matches how I spend most of my time: on the server side of a Next.js app, deciding how data moves from the database and third-party services to the UI.

- Next.js on the server. WooF, the marketplace I co-founded and built, runs on Next.js 16 with MongoDB. Server Actions are the main business-logic layer, next to ~230 Route Handlers for webhooks, crons and the mobile API. Caching is per entity with unstable_cache and tag invalidation. One lesson from production: a route's effective revalidate is the minimum of every cache it reads. A 60-second TTL inside one getter was pinning 636 profile pages to 1 minute while they declared 6 hours. It doesn't show in the route code, only in the Revalidate column of next build, so the fix was to let tag invalidation handle freshness and raise the TTL.
- Sensitive money flows. Mercado Pago and Getnet both process real payments on WooF. On Getnet the webhook payload never confirms anything: the payment is re-checked against GET /payment-intent before confirming, and retries are idempotent by checkout and payment id, so a retry never confirms twice or duplicates emails. No automated process touches a paid booking.
- Fintech. At Vana, a digital lending company, I built backend services as TypeScript Lambdas on AWS (API Gateway, EventBridge, DynamoDB) with DDD and an event-driven design, and reviewed pull requests for the team. Today at Niztech I work on an internal platform for an Argentine bank with Next.js, Node.js and AWS.
- AI-assisted development. My main tool is Orca: a coordinator splits work into tickets and runs Claude Code workers in parallel, each on its own git worktree. Every worker goes through auditor subagents (security, payments, invoicing, UI) before I review, test and merge. I treat generated code like any teammate's PR.

On GCP: my cloud work has been on AWS and Vercel, so GCP would be new for me, but the concepts carry over.

Thanks,
Leandro Cotti
https://www.linkedin.com/in/leandro-cotti/
