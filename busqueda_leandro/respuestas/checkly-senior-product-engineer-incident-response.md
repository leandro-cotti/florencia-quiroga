# Checkly, Senior Product Engineer (Incident Response)

Aviso: https://jobs.ashbyhq.com/checkly/78434cff-4328-4e62-ad33-5ce9c7b8ff79 (remoto UTC-3 a UTC+3, EUR 79-97k tier España/Polonia, EUR 88-107k tier UK/Alemania, más stock options; Vue/TS/Go/Postgres/ClickHouse/AWS; AI-first).
Formulario Ashby completado el 2026-12-31 con CV adjunto, sin enviar. Rehecho el 2026-12-31 con el CV nuevo (con Woofy) y un párrafo de Woofy en la respuesta de IA. Fuente: Hacker News.

Fuentes: `Woof/Woof-WebApp/docs/tecnico/performance.md` ("Después de cada deploy, ~3 minutos de 500", 30/12/2026) y commit `94b8d0525`; `vercel logs` de producción: 43 respuestas 500 entre 12:32 y 12:35 del 30/12 y cero 500 desde las 13:00 del 30/12 hasta el 31/12 a las 04:40 (varios deploys a producción en el medio). `docs/tecnico/orquestacion.md` (regla del 18/12: FLU-6 rompió el registro de 12:50 a 15:51), `docs/tecnico/consumo-de-tokens.md`, commit `619b3aab9` (pago aprobado tarde confirma la reserva), suite del filtro anti-fuga (133 + 73 + 30 = 236 casos, replay sobre 5.714 mensajes), `git rev-list --count origin/main` = 3.343.

Brecha: no construyó productos de incident management/on-call/status pages; no se inventó. Cover letter (opcional) vacía.

## Where are you located?
Quilmes, Buenos Aires, Argentina (UTC-3). I hold an Argentine passport, which lets me travel to Schengen countries and the UK without a visa appointment.

## Legally eligible / sponsorship
Yes, I'm an Argentine citizen based in Argentina, so I'm legally eligible to work here and I don't need visa sponsorship now or in the future.

## Engineering project you're proud of (max 5 sentences)
WooF (https://woofapp.com.ar), a pet-sitting marketplace in Argentina that I co-founded and built end to end: a Next.js/TypeScript/MongoDB web app and a React Native/Expo mobile app, 3,300+ commits, with real bookings and real money going through Mercado Pago and Getnet. The part I'm proudest of is the money path: a payment that gets approved after the booking request already expired still confirms the booking instead of getting lost, and invoices and credit notes are issued automatically through ARCA, Argentina's tax authority web services. I also built the chat moderation that keeps bookings from moving off-platform: it catches phone numbers split across several messages or hidden with invisible characters and number words, and I tuned it with a 236-case suite and a replay over 5,714 real messages to keep false positives on prices low. Almost all of it was built by coding agents I orchestrate with Orca, with auditor agents for security, payments and invoicing gating every change. The habit I'd bring from it is that every production failure becomes a written rule the next change has to pass.

## How do you leverage AI in your day to day work?
AI is how I build, not a side tool. My main tool is Orca and its orchestrator, with Claude Code as the agent inside it.

- A coordinator session runs on its own git worktree, splits the work into Linear tickets and dispatches Claude Code workers in parallel, one per ticket, each on its own worktree and branch from origin/main.
- Before a worker can report done, it runs my auditor subagents (security, payments, tax invoicing, UI/UX, edge cases, runtime performance). I test and merge ticket by ticket (In Progress, In Review, Done).
- The process is a list of things that went wrong, written down so the next run reads them: edge cases go into the ticket spec up front (one ticket got redispatched seven times because they showed up one at a time), auditors get at most two rounds, scope is closed, and the coordinator checks memory and load because too many workers ran the machine out of processes. After a compiler change broke sign-up in production for three hours with every evaluator green, a cross-cutting change isn't done until someone completes the critical flows end to end in its preview, not just loads the pages.
- I measure it: one week was about 48k model calls with an average context of 352k tokens, and the fix was structural (bounded context, a fresh session per task, event-driven waits instead of polling), not prompt tweaks.

In the product, I'm building Woofy, WooF's first LLM agent (pre-launch, not live with users yet). Its first module reads booking chats to find clients left without a sitter and proposes nearby compatible sitters, with a human approving each case. Claude Haiku reads, Sonnet/Opus verify (two models must agree and quote the chat verbatim), outputs are structured JSON, and there's PII masking and a monthly spend cap. On 55 labeled real chats it caught 25 of 31 cases with zero false positives, where the old regex caught 12 with 7 false positives.

Outside coding: WooF's ad videos are rendered in code with Remotion, Gemini TTS voiceovers and Whisper captions, and at FactoryFix I built the OpenAI integration in the HR platform. GitHub Copilot I use only occasionally. I read Immanuel's post on running 10 to 20 agents at once; on my 16 GB machine the practical limit is two workers, so I'm curious how you handle review throughput at that scale.

## Most painful incident-response / on-call / alerting workflow (max 5 sentences)
The most painful one was on WooF last week: right after a production deploy, chats in the mobile app wouldn't load (one took minutes), and Vercel's logs showed 43 HTTP 500s across every route in three minutes with MongoDB TLS alert 80 and ReplicaSetNoPrimary; the deploy the night before had done the same. Two things were broken: old serverless instances were suspended with their Mongo connection pools still open while the new ones opened theirs, pushing the free-tier cluster past its 500-connection cap, and I learned about it from chats not loading instead of from an alert. I made idle connections close after 5 seconds, kept each instance alive long enough for that close to run before it suspends (Vercel's attachDatabasePool), cut the server selection timeout from 30 s to 10 s, and in the app the thread no longer waits for the whole inbox and requests have a 20 s cap so Retry doesn't hang on the stuck call. I knew it improved by checking where it showed up: against the cluster, 6 idle connections closed on their own at 7 s, and production logs show zero 500s across the deploys since the fix, where the two before it each produced a burst. What I haven't closed yet is the detection gap: a post-deploy check on the 5xx rate would have told me in the first minute, which is the kind of signal I'd want an incident tool to give a responder.

## Annual pay expectations (EUR)
EUR 85,000 (para confirmar)

## Notice period
2 weeks

## Where did you find this job?
Hacker News
