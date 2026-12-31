# Kake, Senior Fullstack Engineer (Node/Python + React)

- Fecha: 2026-12-31. Fuente: tanda 2026-12-31. Link: https://kake.co/jobs/senior-fullstack-engineer-node-python-react-9782e255b359
- Estado: rehecho el 2026-12-31 con el CV nuevo (con Woofy), sin enviar. Nombre: nombre legal completo.

### Do you have 5+ years of professional full-stack experience with React/TypeScript on the frontend and Node.js or Python on the backend?

Yes. 7 years in production with TypeScript and Node.js on the backend (Widergy, GlobalLogic, FactoryFix, Vana and now Niztech) and React on the frontend (FactoryFix, a React dashboard at GlobalLogic, Next.js at Niztech, and WooF, a marketplace I designed and built end to end in Next.js/React with a React Native app in the same monorepo).

### Do you have hands-on experience deploying applications to AWS or Azure using Docker, CI/CD, and infrastructure as code (e.g., Terraform)?

Yes, on AWS. At my current client (an Argentine bank's internal platform, through Niztech) I work with Lambda, API Gateway, DynamoDB and S3 defined in CDK/CloudFormation, plus EC2 and RDS, Docker and GitHub Actions pipelines. At Vana, TypeScript Lambdas on EventBridge, API Gateway and DynamoDB. My infrastructure as code has been CDK/CloudFormation, not Terraform, and I haven't deployed to Azure.

### Do you have experience building or deploying LLM or agent-based systems in production? If yes, briefly describe the system and your role in it.

Yes, with one caveat on scope: the agent system I run in production is my own development pipeline, and my user-facing agent is still pre-launch.

On WooF I use Orca to orchestrate Claude Code workers. A coordinator session splits work into Linear tickets and dispatches workers in parallel, each on its own git worktree and branch from origin/main. Every worker runs auditor subagents (security, payments, tax invoicing, UI/UX, edge cases) before it reports done, and I test and merge ticket by ticket. My role: I designed the orchestration and the harness rules, and most of them come from failures. One ticket got 9 UI-evaluator passes in a row, so auditors are capped at 2 rounds and the coordinator decides what's left. I also measured its cost: about 48 thousand model calls a week with an average context of 352k tokens, which showed the cost came from resending huge histories on every turn. The fix was structural: a bounded context window and a fresh session per task.

I'm also building Woofy, an LLM agent for WooF's customers. It's built and evaluated but not yet running with real users. Its first module finds customers who were left without a sitter and lines up the three closest compatible sitters, with a person approving each case before anything goes out. Claude Haiku reads the chat and Sonnet verifies (both must agree and quote the sitter verbatim), outputs are structured JSON, outgoing messages are fixed templates, personal data is masked before it reaches the model, and it has a monthly spend cap, off/shadow/pilot modes and a 20% control group. On 55 real chats it caught 25 of 31 cases with zero false positives, against 12 with 7 false positives for the regex rules it replaces.

Before that, I built the OpenAI integration at FactoryFix (2023) and an ad-video pipeline for WooF with Gemini TTS voiceovers and Whisper captions. I haven't shipped RAG to users.

Fuentes: `docs/tecnico/orquestacion.md`, `docs/tecnico/consumo-de-tokens.md`, `wt-woofy/docs/producto/woofy.md`.

### Pick the project on your CV closest to this role. Name one decision on it that was yours, what happened because of it, and what you changed once something turned out wrong. (opcional)

WooF's AI development setup, the closest thing I've run to an agent workflow in production. My decision was to split work into Linear tickets and run Claude Code workers in parallel through Orca, each on its own git worktree and branch, with auditor subagents (security, payments, invoicing, UI/UX, edge cases) that have to pass before a worker reports done. Because of it I could build a two-sided marketplace with payments and tax invoicing mostly on my own, with a review layer on every change.

What turned out wrong: in the first batch one ticket got 9 passes of the UI evaluator and 6 of the security auditor, because every round found something new and nothing stopped the loop. And three times a worker reported "no P0/P1" while its auditors were still running. I changed the harness: at most 2 rounds per auditor, after which the worker closes and lists what's left for the coordinator to decide; the done report has to reflect the last pass of every auditor; and edge cases go into the ticket spec up front instead of being discovered by the auditors.

Fuente: `Woof/Woof-WebApp/docs/tecnico/orquestacion.md`.

### Which requirement of this role do you meet least, and how would you close the gap? (opcional)

Terraform and Azure. My infrastructure as code has been AWS CDK/CloudFormation, and all my production cloud work is on AWS (Lambda, API Gateway, DynamoDB, S3, EC2, RDS, EventBridge). The model is the same (declarative resources, plan/diff before apply, state per environment), so I'd close it by writing the first customer deployment module in Terraform myself, reviewed by whoever owns the infra, and doing the first Azure deployment in a sandbox subscription before touching a customer environment.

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

- "mostly on my own", "about three hours".
