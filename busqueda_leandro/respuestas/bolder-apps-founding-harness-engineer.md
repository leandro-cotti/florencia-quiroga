# Bolder Apps (para startup de "AI coworker"), Founding Harness Engineer (AI Agents)

Aviso: https://apply.workable.com/bolderapps/j/7231452667/ (contract con camino a full-time + equity; remoto desde LATAM o Europa del Este con solape con horario del Pacífico; runtime de agentes, evals, approval gates, multi-tenant).
Formulario Workable completado el 2026-12-31 con CV adjunto, sin enviar. Rehecho el mismo día: Workable restauró el borrador; se reemplazó el CV por el nuevo y se sumó Woofy al write-up ("shipped agent to real users" sigue en No). Fuente: tanda de boards (Himalayas).

## Respuestas cargadas
- Desired HOURLY compensation (USD): 44 (equivale a ~USD 7.000/mes a 160 h). Para confirmar.
- Country: Argentina
- English: C1 - Advanced
- Live calls on US Pacific Time: "I can take calls through 1 PM Pacific" (18:00 en Argentina con PST). Para confirmar: la otra opción es "through 5 PM Pacific" (22:00).
- Shipped an LLM agent with tools used by real users in production: **No** (el sistema multi-agente es interno, de desarrollo; se explica en la respuesta abierta).
- Built yourself for an agent in production: "Approval gates before risky tool actions" y "Tracing or logging of agent runs and tool calls". Para confirmar: son del sistema interno (auditores + merge con OK humano; medición de llamadas y contexto con `scripts/claude-usage.py`), no de un producto.
- Highest level of AI use: Level 6 (sistemas agénticos complejos). Para confirmar: el nivel 5 ("lightweight agent use, ej. Grok Bot") se asumió.
- Early/founding engineer: Yes (WooF, cofundador).
- Address: "Quilmes, Argentina" (lo completó el autollenado del CV).
- Education y Experience (opcionales en Workable): vacíos; la experiencia completa está en el CV adjunto.

Fuentes: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md` (worker_done con auditores corriendo 3 veces, 9 pasadas de ui-evaluator y 6 de security-auditor, PRO-15 re-despachado 7 veces, tope de 2 rondas, preview de Vercel en success, APIs con curl, flujos críticos), `docs/tecnico/consumo-de-tokens.md` (~48 mil llamadas, contexto promedio 352k), `.claude/agents/` (35 agentes, todos con `model:`), `docs/tecnico/getnet.md` (scripts que no crean pagos ni reintentan sin pedido).

## Share a link or short write-up of one agent system you built and shipped
Context first, so this isn't misread: the agent system I've built and run every day is internal. It builds and operates WooF (https://woofapp.com.ar), the marketplace I co-founded, which takes real bookings and real payments. Its users are me and the codebase, not end customers. I haven't shipped a customer-facing tool-using agent yet, which is why I answered No above.

What it does: an Orca coordinator, running in its own git worktree, turns a request into Linear tickets and dispatches Claude Code workers in parallel, one per ticket, each on its own worktree and branch from origin/main. Workers have to pass auditor subagents before they can report done (security, payments, invoicing against Argentina's tax authority, edge cases, UI/UX, runtime performance; about 35 agents in the repo, each with a pinned model). Then the coordinator verifies, posts "how to test" with real URLs and screenshots to the ticket, and nothing reaches main without my OK, ticket by ticket. Risky actions (anything that creates a payment, changes a provider config or pushes to main) need an explicit human request; scripts never retry those on their own.

How I evaluate it: no formal eval suite. The checks are hard gates: the ticket's Vercel preview has to build successfully, APIs are verified with curl against localhost with the evidence attached, and cross-cutting changes have to complete the critical flows end to end (signup, booking, payment, chat). I also measure cost from the session logs: one week was about 48k model calls with an average context of 352k tokens, and the fix was structural (bounded context window, fresh session per task, event-driven waits instead of polling), not prompt tweaks.

One real failure: three times a worker reported "no P0/P1" while its auditors were still running, so the done signal was based on stale results. Related: one ticket took 9 rounds of the UI auditor and 6 of the security auditor, and another was redispatched seven times because edge cases showed up one at a time.

What I changed: the done message must reflect the last completed pass of every auditor; auditors are capped at two rounds, after which remaining P1s are listed and I decide; and the coordinator lists edge cases in the spec before approving a plan. Each of these lives in the orchestration doc that every coordinator reads on start, so the harness improves from its own failures.

Closest to a customer-facing agent: Woofy, WooF's automated assistant, built and launching soon (not live yet). When a sitter declines or doesn't answer, it detects the stranded client, asks the three closest compatible sitters and connects the first one who says yes. It can't book, charge or talk about prices, and every outbound message waits for human approval in an admin queue. Claude Haiku reads the chat and Sonnet confirms, both quoting the sitter verbatim; the models only return structured JSON, messages are fixed templates validated before sending, contacts are masked before anything reaches the API, and a monthly spend cap reserves the maximum cost before each call. Eval so far: 55 real chats labeled by hand, 25 of 31 caught with 0 false positives (keyword rules: 12 with 7). That's small, one labeler, and run through subagents rather than the API, so the next step is shadow mode on live traffic, with evaluator and red-team agents on every change.

What I'd still add: a regression suite of recorded conversations that runs on every prompt or model change, and per-tenant isolation of context and tools.
