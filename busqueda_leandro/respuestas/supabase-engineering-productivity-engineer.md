# Supabase, Engineering Productivity Engineer

Aviso: https://jobs.ashbyhq.com/supabase/da282b12-4c4a-4eb1-b983-58543ed58ec5 (Remote global; DX, CI, monorepo, AI coding agents, DORA).
Formulario Ashby completado el 2026-12-31 con CV, sin enviar. Ojo: Supabase limita a 3 postulaciones cada 60 días.
El formulario no pide salario (referencia: USD 90.000/año, para confirmar).

## Respuestas cargadas
- Passport Country: Argentina (para confirmar). Country of Residence: Argentina.
- Legally authorized in the country where based: Yes. Sponsorship: No. Over 18: Yes.
- Twitter/X: vacío. GitHub: https://github.com/leandro-cotti. LinkedIn cargado.
- Where did you hear: Job board.

## Async / remote experience
Most of my career has been remote from Argentina: FactoryFix was a US company, Vana a lending fintech in Guatemala, and for the last year and a half I've been running WooF, the marketplace I co-founded, mostly asynchronously.

What has worked for me:
- Writing the ticket so nobody has to ask. At FactoryFix we used Shape Up, and the habit that stuck is to write the problem, the boundaries and the known edge cases before anyone starts. When a spec leaves edge cases out, the work comes back in rounds, and in an async team each round costs a day.
- Small PRs with context in the description, and reviewing other people's PRs early. At Vana I reviewed pull requests for the team, and a review that waits for the next standup is a day lost.
- Documentation as part of the deliverable: at Widergy I documented the REST APIs in Apiary so other teams didn't need a call to integrate.

WooF pushed this further, because most of the "team" is agents. Development runs on Orca: a coordinator splits work into Linear tickets and dispatches Claude Code workers in parallel, each in its own git worktree and branch from origin/main, and each one has to pass auditor agents (security, payments, invoicing, UI, edge cases) before reporting done. I test and merge ticket by ticket. It's async collaboration with no way to tap someone on the shoulder, so every failure turned into a written rule: edge cases go in the spec up front (one ticket was redispatched seven times without that), auditors get at most two rounds, scope is closed, and the coordinator caps parallel workers at two because the machine ran out of processes with more. I also measured what it cost, about 48k model calls in one week with an average context of 352k tokens, and fixed it with structure (fresh sessions per task, event-driven waits instead of polling), not prompt tweaks.

Challenges: time zones make a blocked question expensive, so I try to leave work in a state where someone else can pick it up, and I ask questions with options and a default ("I'll go with B unless you object by tomorrow"). The other one is knowing when async isn't working; a thread that goes back and forth three times is usually a 15 minute call.

That's also why this role interests me: worktrees, automated review gates and measuring where the time and money go are the things I ended up building for myself, and I'd like to do them for a whole engineering org.

## Open source contributions
Nothing significant to share. My work has been in private codebases for employers and in WooF, my own company, so my public GitHub doesn't have notable projects. I'd like that to change, and Supabase being open source is part of the appeal.

## Para confirmar
- Pasaporte argentino.
- "mostly asynchronously" (WooF), "small PRs with context", "ask questions with options and a default", "a thread that goes back and forth three times is usually a 15 minute call": prácticas plausibles pero no verificadas.
- Que Vana y FactoryFix hayan sido 100% remotos desde Argentina.
