# Feltsense (vía Silver.dev), AI Engineer

Aviso: https://jobs.ashbyhq.com/Silver/fd575807-3e73-4c2c-a3e7-9a9bbd1af2de (USD 60-110k, Argentina/Uruguay, agentes autónomos que lanzan productos).
Formulario completado el 2026-12-07, sin enviar.

Fuentes: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md` (PRO-15 redespachado siete veces, 9 pasadas de ui-evaluator, worker_done con auditores corriendo, tope de procesos, medir memoria y carga), `docs/tecnico/consumo-de-tokens.md` (~48 mil llamadas en la semana 16-23/10, contexto promedio 352k), `CLAUDE.md` regla 11.

Brecha dicha de frente: no hay agentes LLM en producto para usuarios, ni embeddings, retrieval o evals formales.

## Live coding interviews
Yes. I've done live coding interviews before and I'm comfortable with them. If your process uses a specific format, I'm happy to practice for it.

## Why are you interested in this position?
Most of my work this year has been building and running a multi-agent system, just pointed at software instead of businesses. WooF, the marketplace I co-founded and lead technically, is built by agents: an Orca coordinator breaks the work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree and branch, and every worker has to get through auditor agents (security, payments, invoicing, UI/UX, edge cases) before it can report done. I review, test and merge ticket by ticket. That's 2,500+ commits on a production app that moves real money, with me as basically the only engineer.

The part closest to what you call self-improvement is the harness around it. Every failure becomes a rule the next run reads. The orchestration doc is a list of things that went wrong: a ticket redispatched seven times because edge cases showed up one at a time, so specs now list them up front; nine UI-audit rounds on a single ticket, so auditors are capped at two; a worker reporting done while its auditors were still running; the machine running out of processes with too many workers, so the coordinator now checks memory and load every time it wakes up. I also measured cost: one week was about 48k model calls with an average context of 352k tokens, and the fix was structural (bounded context windows, a fresh session per task, event-driven waits instead of polling), not prompt tweaks.

On LLMs inside the product I'm less deep: an OpenAI integration at FactoryFix, and Gemini TTS plus Whisper in WooF's ad-video pipeline. Embeddings, retrieval and formal evals on a product are where I'd be learning rather than leading, and I'd rather say that up front.

Why Feltsense: the problems you list for the next 12 months (reliability, throughput, making every launch better than the last) are the ones I've been dealing with in my own agents, and I want to work on them as the product instead of as internal tooling. Backend-wise I've spent 7 years with TypeScript and Node in production, including event-driven services on AWS at Vana, which lines up with your stack.
