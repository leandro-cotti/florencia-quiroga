# Kake, Senior Full Stack Engineer (Node/React)

- Fecha: 2026-12-31. Fuente: tanda 2026-12-31. Link: https://kake.co/jobs/senior-full-stack-engineer-node-react-24d7dfc3858e
- Estado: rehecho el 2026-12-31 con el CV nuevo (con Woofy), sin enviar. Nombre: nombre legal completo.
- Desplegables: front-end "Intermediate (2-5 years)" (para confirmar: podría ser Expert); Node.js "Strong experience (build and maintain APIs regularly)"; fullstack "Very comfortable".

### Pick the project on your CV closest to this role. Name one decision on it that was yours, what happened because of it, and what you changed once something turned out wrong. (opcional)

WooF, a pet-sitting marketplace I co-founded and built end to end (Next.js/React, Node.js, TypeScript, MongoDB, React Native app). One decision that was mine: for Getnet, the card processor, never confirm a booking from the webhook payload alone; always re-read the payment intent from their API first, even though their Argentina manual says the webhook is the source of truth. Because of it, an amount or state mismatch shows up as a verified mismatch that goes to human review instead of silently confirming a booking.

What turned out wrong: I had designed refunds to go through Getnet's refund endpoint, as their global API spec describes. When I tested it in production it returned 422 "invalid merchant": on our Web Checkout setup refunds only exist in their portal. So I dropped automatic refunds for Getnet entirely. A payment that needs to be returned is now flagged as manual, the admin refunds it from the portal (total or partial) and closes it in our admin with a "refunded by hand" step, and the code path that would refund automatically explicitly refuses Getnet payments.

Fuente: `Woof/Woof-WebApp/docs/tecnico/getnet.md` (re-lectura del intent "Decidido por Leandro"; 422 "Denied, invalid merchant" el 19/11/2026; PRO-232 "Devuelto a mano").

### Which requirement of this role do you meet least, and how would you close the gap? (opcional)

Relational databases at scale and GraphQL. Most of my recent production data work is on MongoDB (WooF) and DynamoDB (Vana and my current client); I've used Postgres at Widergy and MySQL at FactoryFix, where I rewrote slow queries and changed how they were executed, but I haven't owned a large relational schema recently. My APIs have been REST, not GraphQL. I'd close it by taking the first tickets that touch the schema and the slowest queries, reading the query plans with whoever owns the database, and writing the migration notes in the repo as I go.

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

- Nivel de front-end "Intermediate".
- "about three hours".
