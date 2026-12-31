# Kake, Senior Backend Engineer (NodeJS)

- Fecha: 2026-12-31. Fuente: tanda 2026-12-31. Link: https://kake.co/jobs/senior-backend-engineer-e037709d27b6
- Estado: rehecho el 2026-12-31 con el CV nuevo (con Woofy), sin enviar. Nombre: nombre legal completo.
- Desplegables: experiencia "6 to 8 years"; Python "No experience." (para confirmar); GCP/Kubernetes "No experience.".
- Kake permite redactar con ayuda de IA.

### Can you describe a backend system or API you have architected or significantly contributed to building? What were the main technical decisions you made, and how did you address scalability, performance, or maintainability?

The one I know best is the booking and payments backend of WooF, a pet-sitting marketplace I co-founded and built end to end (Node.js and TypeScript on Next.js server actions and API routes, MongoDB, deployed on Vercel). Real money goes through it on two processors: Getnet handles credit and debit cards, Mercado Pago the rest.

Main decisions:
- Price snapshots, never recalculation. The amount charged comes from a snapshot frozen when the customer saw the price, because the sitter can change their rate between the request and the payment.
- One live Getnet payment intent per booking. Their API has no idempotency key and no lookup by order id, so two live intents means two possible charges. Creating an intent takes an atomic lock on the booking, cancels the previous intent first, and if the provider can't confirm that cancellation it creates nothing and fails closed. A timeout on create is treated as "outcome unknown" and never retried blindly.
- The webhook is a trigger, not the source of truth. Before confirming a booking we re-read the intent from Getnet's API instead of trusting the payload. Provider statuses we don't recognize map to "unknown" (leave the booking alone and alert), never to "failed", and the status mapper is an exhaustive switch, so a new string breaks the typecheck instead of slipping through.
- No automated process touches a paid booking. Expirations only act on unpaid states with conditional updates, so they can't race a payment, and a payment that lands on a canceled booking is refunded instead of reviving it.

Scalability and maintainability: the web app and the mobile API go through the same server-side guards, so business rules can't drift between clients. Per-customer rate limits on intent creation and status polling protect both us and the provider. Every rule that isn't obvious from the code lives in a domain-invariants doc in the repo that each new feature is checked against, and the pure rules have case suites that run as scripts.

Before that, at Vana (a digital lending fintech) I built backend services as TypeScript Lambdas with DDD and an event-driven architecture on AWS (EventBridge, API Gateway, DynamoDB).

Fuentes: `docs/tecnico/invariantes-de-dominio.md`, `docs/tecnico/getnet.md` (lock 60 s, tope 15 intents/hora, GetnetOutcomeUnknownError sin reintento), CV (Vana).

### Pick the project on your CV closest to this role. Name one decision on it that was yours, what happened because of it, and what you changed once something turned out wrong. (opcional)

WooF, the payments side. My decision: for Getnet, never confirm a booking from the webhook payload alone; always re-read the payment intent from their API first, even though their Argentina manual says the webhook is the source of truth. Because of it, an amount or state mismatch shows up as a verified mismatch that goes to human review instead of silently confirming a booking.

What turned out wrong: I had designed refunds to go through Getnet's refund endpoint, as their global API spec describes. When I tested it in production it returned 422 "invalid merchant": on our Web Checkout setup refunds only exist in their portal. So I dropped automatic refunds for Getnet entirely. A payment that needs to be returned is now flagged as manual, the admin refunds it from the portal (total or partial) and closes it in our admin with a "refunded by hand" step, and the code path that would refund automatically explicitly refuses Getnet payments.

Fuente: `Woof/Woof-WebApp/docs/tecnico/getnet.md` (re-lectura del intent "Decidido por Leandro"; 422 "Denied, invalid merchant" el 19/11/2026; PRO-232 "Devuelto a mano").

### Which requirement of this role do you meet least, and how would you close the gap? (opcional)

Kubernetes and GCP. My cloud work has been on AWS: Lambda, API Gateway and DynamoDB at Vana and at my current client, EventBridge at Vana, and S3, CDK/CloudFormation, EC2 and RDS at my current client, plus Docker. I haven't deployed or operated workloads on Kubernetes or GCP. The concepts map closely (managed compute, IAM, event buses, managed databases), so I'd close it by deploying one of the team's services end to end on GKE in a sandbox in the first weeks, and pairing with whoever owns the cluster on the first real deploys. NestJS I've used on MesaDigital, a product I built from scratch.

### Describe one time AI gave you a result at work that looked right but was wrong. How did you catch it, and what do you check differently now? (opcional)

On WooF my development runs on Orca: a coordinator session dispatches Claude Code workers per ticket, and each worker runs auditor subagents (security, payments, UI) before I review and merge. I turned on the React Compiler as a performance change. Every auditor passed it and it looked right. In production it broke the web sign-up: the wizard's stepper advanced but the screen stayed on the first step, for about three hours, until the fix went in. The cause: the compiler memoized the step pages, and each page only re-rendered through a store function that never changes identity.

None of the auditors caught it because none of them completed a flow; they checked that screens loaded. What I do differently now: a cross-cutting change (compiler, base library, root layout, shared store) isn't ready until someone walks the critical flows end to end on the preview: sign-up as customer and sitter, login, booking request, payment up to confirmation, chat. It counts if the flow finishes, not if the page renders.

Fuente: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md` (FLU-6: React Compiler rompió el alta web el 18/12, 12:50 a 15:51, fix 7e1c0a089, regla nueva de flujos críticos de punta a punta).

## Quedó para Leandro

- "What work would you turn down?" (opcional): vacía, depende de él.
- "How was this application prepared?": marcado "I filled it in with help from an AI assistant" (lo pidió Leandro).
- reCAPTCHA y envío.
- No hay campo de salario. Referencia de la tanda:  USD 6.500/mes (para confirmar).

## Para confirmar

- Python "No experience.".
- "about three hours" de caída del alta (doc: 12:50 a 15:51).
