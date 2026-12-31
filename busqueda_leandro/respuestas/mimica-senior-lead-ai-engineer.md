# Mimica, Senior/Lead AI Engineer (LATAM)

Aviso: https://jobs.ashbyhq.com/mimica/19b0334a-0d1d-4ca6-83c2-031ffd2b8905 (LLM features en Mimica Insights, evals, Python backend, Temporal).
Formulario Ashby completado el 2026-12-31 con CV, sin enviar.

## Respuestas cargadas
- Location: Quilmes, Buenos Aires Province, Argentina. Between US Mountain y EET: Yes. Sponsorship: No.
- Compensation targeting: "USD 90,000 per year" (para confirmar).
- Done in production: solo "Built pipelines that handle retries and reruns safely" (idempotencia por messageId en recepción SES, webhooks de pagos).
- Backend language: Mainly another language (TypeScript/Node).
- Rehecho el 2026-12-31 con el CV nuevo (con Woofy). "Have you shipped an LLM-powered feature to real users...?": **No** (Woofy está pre-launch, sin usuarios reales).
- "Which of these did you do yourself?" (sobre Woofy): "Read raw outputs and counted failure types", "Built a test set of good and bad examples" (55 hilos reales etiquetados, 31 positivos) y "Changed prompts, model or pipeline based on what I measured" (se eligió las dos lecturas + cita, 25/31 con 0 FP, sobre Haiku solo 27/31 con 1 FP). Sin LLM judge, sin estadística, sin feedback de usuarios.

## How do you use AI coding tools in your work, and how do you check what they produce? (campo de una línea)
Most of my code this year was written by agents, and most of my work was making that output trustworthy. In WooF, the marketplace I co-founded (Next.js/TypeScript/MongoDB, real payments with Mercado Pago and Getnet, invoices through Argentina's tax authority), development runs on Orca: a coordinator splits the work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree and branch. Copilot I use only occasionally. How I check the output: (1) Auditor agents before "done": each worker runs reviewers for security, payments, invoicing, UI/UX and edge cases before it can report finished. They're a filter, not a guarantee. (2) I own the merge: I test every ticket myself and merge ticket by ticket; nothing reaches main because an agent said it was fine. (3) Failures become rules: one ticket was redispatched seven times because edge cases showed up one at a time, so specs now list them up front; another took nine UI-audit rounds, so auditors are capped at two. (4) Measure, don't guess: about 48k model calls in one week with an average context of 352k tokens; the fix was structural (fresh session per task, event-driven waits instead of polling), not prompt tweaks. The gap for this role, upfront: my backend is TypeScript/Node, not Python, and I haven't shipped an LLM feature to real users yet. The closest is Woofy, WooF's assistant, built and about to launch: it detects clients left without a sitter after a "can't" or silence and asks nearby sitters, with human approval before anything is sent. Haiku reads the thread and Sonnet confirms; both must quote the sitter verbatim, outputs are structured JSON, the models read but never write (messages are fixed templates), contacts are masked, and there's a monthly spend cap, shadow mode and a 20% control group. On 55 real hand-labeled threads (31 positives), keyword patterns caught 12 with 7 false positives; the two-model pipeline caught 25 with 0, and I picked it over Haiku alone (27, 1 false positive) because a false positive tells a client their sitter declined when they didn't. Limits: small sample, one labeler, run through subagents rather than the API, no LLM judge or confidence intervals yet. Shadow mode in production is the next eval.

Fuente Woofy: `~/Documents/Workspaces/Woof/wt-woofy/docs/producto/woofy.md` ("Cuánto acierta", "Voz", "Gasto", "Modos").

## Para confirmar
- "Anything touching money or tax documents gets the slowest review": criterio plausible, no verificado.
- "Most of my code this year was written by agents".
- "hand-labeled": el doc dice que los etiquetó una sola persona; se asume que fue Leandro.
- Las 3 casillas de "which did you do yourself" se refieren a Woofy, que no está en producción: la pregunta dice "a feature you shipped".
