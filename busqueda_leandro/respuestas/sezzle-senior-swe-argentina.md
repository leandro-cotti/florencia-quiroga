# Sezzle, Senior Software Engineer (Argentina)

Aviso: https://job-boards.greenhouse.io/sezzle/jobs/7541148003 (USD 5.000-9.500/mes bruto, Go + React, backend).
Decisiones de Leandro: salario USD 7.500, Bachelor's "Yes" por experiencia equivalente, GPA NA, inglés C1.

Fuentes de la carta: `Woof/Woof-WebApp/docs/tecnico/invariantes-de-dominio.md` (ninguna automatización toca una reserva pagada, refundDeadBookingPayment), `docs/negocio/pagos-y-tarifas.md` (webhook MP con HMAC), `docs/tecnico/getnet.md` (re-consulta GET /payment-intent; Getnet todavía sin pagos aprobados, por eso "integrating"), `docs/tecnico/emails.md` (idempotencia y reclamos vencidos).

## Cover letter

Hi Sezzle team,

I'm a full-stack engineer with 7 years in production, mostly on the backend side: TypeScript and Node services, REST APIs, Postgres and MongoDB, and event-driven systems on AWS. This role caught my attention because it's backend-focused work in payments, which is where I've spent most of my last year.

Some of what I'd bring:

- Payments with real money. At WooF, a marketplace I co-founded and built, I own the whole payment flow on Mercado Pago, and I'm integrating Getnet as a second processor. Webhooks are signature-verified, and on Getnet the payment is re-checked against the provider's API before confirming instead of trusting the payload. One rule I enforce everywhere: no automated process ever touches a paid booking. Timeouts and expirations only act on unpaid states, with conditional updates so they can't race a payment, and a payment that lands on a canceled booking is refunded instead of reviving it.
- Distributed and event-driven work. At Vana I built backend services as TypeScript Lambdas with DDD and an event-driven architecture. On WooF, retried deliveries are idempotent (unique keys and claims with stale-claim recovery), so a retry never duplicates a message or an action.
- Performance and data. At FactoryFix, a US HR platform, I rewrote slow database queries and the way they were executed, and shipped end-to-end features like automated customer onboarding and an OpenAI integration.
- AI in the daily workflow. My main tool is Orca: a coordinator session splits work into tickets and dispatches Claude Code workers in parallel, each on its own git worktree, and every worker runs auditor subagents (security, payments, invoicing, UI) before I review and merge.

On Go: I haven't used it professionally yet. My background is TypeScript and Node, and I'd want Go to be one of the first things I get productive in.

Thanks for your time,
Leandro Cotti
https://www.linkedin.com/in/leandro-cotti/
