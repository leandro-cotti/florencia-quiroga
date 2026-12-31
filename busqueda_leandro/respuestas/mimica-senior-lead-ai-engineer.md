# Mimica, Senior/Lead AI Engineer (LATAM)

Aviso: https://jobs.ashbyhq.com/mimica/19b0334a-0d1d-4ca6-83c2-031ffd2b8905 (LLM features en Mimica Insights, evals, Python backend, Temporal).
Formulario Ashby completado el 2026-12-31 con CV, sin enviar.

## Respuestas cargadas
- Location: Quilmes, Buenos Aires Province, Argentina. Between US Mountain y EET: Yes. Sponsorship: No.
- Compensation targeting: "USD 90,000 per year" (para confirmar).
- Done in production: solo "Built pipelines that handle retries and reruns safely" (idempotencia por messageId en recepción SES, webhooks de pagos).
- Backend language: Mainly another language (TypeScript/Node).
- VACÍAS, las decide Leandro (obligatorias): "Have you shipped an LLM-powered feature to real users and owned it in production?" (el candidato honesto es la integración OpenAI de FactoryFix) y "For an LLM-powered feature you shipped, which of these did you do yourself?".

## How do you use AI coding tools in your work, and how do you check what they produce? (campo de una línea)
Most of my code this year was written by agents, and most of my work was making that output trustworthy. In WooF, the marketplace I co-founded (Next.js/TypeScript/MongoDB, real payments with Mercado Pago and Getnet, invoices through Argentina's tax authority), development runs on Orca: a coordinator splits the work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree and branch. Copilot I use only occasionally. How I check the output: (1) Auditor agents before "done": each worker runs reviewers for security, payments, invoicing, UI/UX and edge cases before it can report finished. They're a filter, not a guarantee. (2) I own the merge: I test every ticket myself and merge ticket by ticket; nothing reaches main because an agent said it was fine. (3) Failures become rules: one ticket was redispatched seven times because edge cases showed up one at a time, so specs now list them up front; another took nine UI-audit rounds, so auditors are capped at two. (4) Measure, don't guess: about 48k model calls in one week with an average context of 352k tokens; the fix was structural (fresh session per task, event-driven waits instead of polling), not prompt tweaks. Anything touching money or tax documents gets the slowest review, because a plausible wrong answer there is the expensive kind. The gap for this role, upfront: my backend is TypeScript/Node, not Python, and my LLM-in-product work is an OpenAI integration at FactoryFix plus Gemini TTS and Whisper in WooF's ad pipeline. I haven't built formal evals with LLM judges and confidence intervals on a user-facing feature yet; the closest is counting failure types across agent runs and turning each into a rule.

## Para confirmar
- "Anything touching money or tax documents gets the slowest review": criterio plausible, no verificado.
- "Most of my code this year was written by agents".
