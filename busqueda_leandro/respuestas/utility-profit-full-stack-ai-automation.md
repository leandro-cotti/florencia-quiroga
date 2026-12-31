# Utility Profit, Full Stack Software Engineer (AI & Automation)

Aviso: https://job-boards.greenhouse.io/utilityprofit/jobs/4412541009 (remoto worldwide, contractor, "Competitive salary paid in USD", TS/Node/React/Postgres, MCP, Redis/BullMQ, Turborepo).
Formulario Greenhouse completado el 2026-12-31 con CV adjunto, sin enviar. Rehecho el mismo día con el CV nuevo y un párrafo sobre Woofy en la cover letter. Fuente: tanda de boards (Himalayas). El formulario no pide salario ni cómo nos encontró: la referencia para la primera llamada es USD 6.500/mes (78.000/año), para confirmar.

## Datos cargados
- Nombre, mail, teléfono (+54), Location: Quilmes, Buenos Aires, Argentina
- CV adjunto
- LinkedIn y Website (https://woofapp.com.ar)
- Cover letter (texto manual, opcional): abajo

Fuentes: `Woof/Woof-WebApp/docs/tecnico/getnet.md` (intent sin idempotency key, `GetnetOutcomeUnknownError`, candado atómico, huella, cancelar antes de crear, re-consulta del intent antes de confirmar) y `docs/tecnico/orquestacion.md` (FLU-6, React Compiler rompió el registro web el 18/12 de 12:50 a 15:51; regla de recorrer flujos críticos).

Para confirmar: "I've run [Postgres] in production" (sale de Widergy en el CV); "comfortable working as a contractor with overlap with US hours".

## Cover letter
Hi Utility Profit team,

I'm a full stack engineer with 7+ years in TypeScript, Node and React. For the last year and a half I've co-founded and built WooF (https://woofapp.com.ar), a pet-sitting marketplace in Argentina: Next.js and MongoDB on the web, a React Native app, all in a Turborepo monorepo, with real payments through Mercado Pago and Getnet, automatic invoices through Argentina's tax authority web services, and inbound email on AWS SES.

Three things from your posting match how I already work.

Duplicate actions and retries. Getnet's payment intent API has no idempotency key, so a timeout on create can mean a charge exists on the other side. I treat that as "outcome unknown" instead of retrying blindly, take an atomic lock on the booking before creating an intent, reuse a live intent if its fingerprint (amount, deadline, document) matches, and cancel the stored one before creating another, because two live intents are two possible charges. The webhook is never trusted on its own: I re-read the intent before confirming a booking.

AI coding agents, with verification. WooF is built with Orca: a coordinator splits work into Linear tickets and runs Claude Code workers in parallel, each on its own git worktree, and every worker has to pass auditor agents (security, payments, invoicing, UI, edge cases) before reporting done. I test and merge ticket by ticket. The rules of that process come from failures. One example: the agents shipped a React Compiler migration that passed every review but broke web signup for three hours, because the compiler memoized a store function that was called during render. No auditor caught it because none completed a real flow. Since then, any cross-cutting change has to walk the critical flows end to end (signup, booking, payment, chat) on its preview before it's considered done.

LLM automation in the product. I'm about to launch Woofy, WooF's automated assistant (built, not live yet). Its first job: when a sitter says they can't or doesn't answer, it detects the stuck client, asks the three closest compatible sitters and connects the first one who says yes, with human approval before anything goes out. Claude Haiku reads the chat and Sonnet confirms, both with a verbatim quote; the models only read and return structured JSON, while messages are fixed templates checked before sending. It has a monthly spend cap, a shadow mode and a 20% control group. On 55 real chats, the two-model check caught 25 of 31 cases with 0 false positives, against 12 with 7 false positives for keyword rules.

Before WooF: event-driven Lambdas in TypeScript on AWS at Vana (a digital lending fintech), an OpenAI integration and query optimization at FactoryFix (US), and a multi-tenant, multi-channel chatbot backend with Postgres, MongoDB and Redis at Widergy. Postgres isn't my day-to-day database right now, but I've run it in production.

I'm based in Quilmes, Buenos Aires (GMT-3), available in two weeks, and comfortable working as a contractor with overlap with US hours.

Leandro Cotti
