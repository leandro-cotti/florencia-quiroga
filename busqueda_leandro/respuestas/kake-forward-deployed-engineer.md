# Kake, Forward Deployed Engineer

- Fecha: 2026-12-31. Fuente: tanda 2026-12-31. Link: https://kake.co/jobs/forward-deployed-engineer-5977bc1d7bab
- Estado: formulario listo con CV, sin enviar.

### Pick the project on your CV closest to this role. Name one decision on it that was yours, what happened because of it, and what you changed once something turned out wrong. (opcional)

WooF's AI development setup, the closest thing I've run to an agent workflow in production. My decision was to split work into Linear tickets and run Claude Code workers in parallel through Orca, each on its own git worktree and branch, with auditor subagents (security, payments, invoicing, UI/UX, edge cases) that have to pass before a worker reports done. Because of it I could build a two-sided marketplace with payments and tax invoicing mostly on my own, with a review layer on every change.

What turned out wrong: in the first batch one ticket got 9 passes of the UI evaluator and 6 of the security auditor, because every round found something new and nothing stopped the loop. And three times a worker reported "no P0/P1" while its auditors were still running. I changed the harness: at most 2 rounds per auditor, after which the worker closes and lists what's left for the coordinator to decide; the done report has to reflect the last pass of every auditor; and edge cases go into the ticket spec up front instead of being discovered by the auditors.

Fuente: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md`.

### Which requirement of this role do you meet least, and how would you close the gap? (opcional)

Hands-on RAG and formal evals in a customer-facing product. My LLM work has been the OpenAI integration I built at FactoryFix (an HR platform, 2023), a Gemini TTS and Whisper pipeline for WooF's ad videos, and mostly the multi-agent development system I run every day (Orca coordinating Claude Code workers and auditor subagents), where I deal with the agent side: task decomposition, context size and token cost, and rules that come out of failures. I haven't shipped embeddings/retrieval or an eval suite to users. I'd close it by building a small RAG and eval harness on the customer's real data early, measuring retrieval on a labeled set before tuning prompts, the same way I validated WooF's chat moderation filter: a case suite built from real data and a replay over real messages before each change.

### Describe one time AI gave you a result at work that looked right but was wrong. How did you catch it, and what do you check differently now? (opcional)

On WooF my development runs on Orca: a coordinator session dispatches Claude Code workers per ticket, and each worker runs auditor subagents (security, payments, UI) before I review and merge. I turned on the React Compiler as a performance change. Every auditor passed it and it looked right. In production it broke the web sign-up: the wizard's stepper advanced but the screen stayed on the first step, for about three hours, until the fix went in. The cause: the compiler memoized the step pages, and each page only re-rendered through a store function that never changes identity.

None of the auditors caught it because none of them completed a flow; they checked that screens loaded. What I do differently now: a cross-cutting change (compiler, base library, root layout, shared store) isn't ready until someone walks the critical flows end to end on the preview: sign-up as customer and sitter, login, booking request, payment up to confirmation, chat. It counts if the flow finishes, not if the page renders.

Fuente: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md` (FLU-6: React Compiler rompió el alta web el 18/12, 12:50 a 15:51, fix 7e1c0a089, regla nueva de flujos críticos de punta a punta).

## Quedó para Leandro

- "What work would you turn down?" (opcional): vacía, depende de él.
- "How was this application prepared?" (opcional): sin marcar. Lo honesto es "filled with help from AI".
- reCAPTCHA y envío.
- No hay campo de salario. Referencia de la tanda:  USD 7.000/mes (para confirmar).

## Para confirmar

- "mostly on my own".
- "about three hours".
