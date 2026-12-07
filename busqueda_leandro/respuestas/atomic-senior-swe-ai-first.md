# Atomic HR (SaaS de inspecciones de California), Senior Software Engineer AI-first

Aviso: https://jobs.hireatomic.com/jobs/742292-senior-software-engineer-ai-first-property-inspection-saas-remote-latam (USD 5.000-8.500/mes, contractor, horario del Pacífico).
Formulario Teamtailor completado el 2026-12-07, sin enviar. Decisiones de Leandro: rango USD 6.000-7.500/mes, inglés 9/10, full-time con horario del Pacífico completo, no recuerda el modelo de OpenAI de FactoryFix.

Fuentes: `Woof/Woof-WebApp` (writeGuards, emails.md, 2.569 commits), `package.json` de Comafi (TS 5.8, Node >=24, React 19, aws-cdk-lib 2) y de WooF (Next 16.3.6, React 19.2.1, Expo 57, RN 0.86.3, Mongoose 8).

## How's your English for work?
9

## Availability
Full-time. I can cover the full Pacific workday from Buenos Aires (GMT-3). No days or hours I can't work.

## Compensation
USD 6,000 to 7,500 a month as a full-time contractor. Nothing else that's a dealbreaker on my side.

## What drew you to this role?
The role reads like how I already work on WooF, the pet-sitting marketplace I co-founded and built: I take a feature from the conversation about the customer's problem to production, write the design notes in the repo before building (docs/producto and docs/tecnico), and keep watching it after release with Sentry. It has real users and real money going through Mercado Pago and Getnet, so a wrong state costs someone a booking or a payout.

A few things that don't fully come through on the résumé:
- Mobile: the WooF app is React Native/Expo in the same Turborepo as the web app. Both go through the same API and the same server-side guards, so web and mobile can't drift on business rules.
- AI in the workflow: my day-to-day runs on Orca and its orchestrator. A coordinator session splits the work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree and branch. Every worker runs my auditor subagents (security, payments, invoicing, UI/UX) before it reports done, and I test and merge ticket by ticket. The process is written down from what went wrong: edge cases go into the ticket spec up front, auditors get at most two rounds, and the coordinator enforces machine limits. That's how WooF got to 2,500+ commits with basically one engineer.
- Failing safe: a lot of WooF is built to degrade on purpose. The chat moderation never blocks a sender because its own logging failed, and inbound email replies are idempotent on the message id so a retry never duplicates a chat message. "A safe fallback for wrong output" on the voice-to-report tool is the part of this role I'd most like to own.
- Services: at Vana and at my current client (Banco Comafi, through Niztech) I've worked on event-driven services on AWS Lambda, so I've seen the target side of a monolith split.

## Work you could share
- WooF, live at https://woofapp.com.ar (web app, Next.js + MongoDB; mobile app in React Native/Expo). I designed and built it end to end.
- GitHub: https://github.com/leandro-cotti
The WooF code is private, but I'm happy to walk through it (design notes, the moderation filter, the payments flow) on a call.

## Main language and framework, with version
Niztech (current): TypeScript 5.8, Node.js 24, React 19, Next.js, AWS CDK 2.
WooF: Next.js 16.3, React 19.2, TypeScript 5, React Native 0.86 with Expo SDK 57, MongoDB with Mongoose 8.

## AI tools in daily work
- Orca, daily, as my main tool. My workflow is built around its orchestrator: a coordinator session breaks work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree and branch. Each worker runs my auditor subagents (security, payments, invoicing, UI/UX) before reporting done, and I review and merge ticket by ticket.
- Claude Code, as the agent inside Orca and directly for planning and smaller changes.
- GitHub Copilot, occasionally, for inline completion.

## Last AI-powered feature shipped to real users
At FactoryFix (2023) I built the OpenAI integration in the HR platform, on the OpenAI API (GPT models). Since then my AI work has been in the engineering process and in WooF's ad pipeline (Gemini TTS voiceovers and Whisper captions), not a user-facing LLM feature.
