# Fuse (vía Silver.dev), AI Engineer, People Operations

Aviso: https://jobs.ashbyhq.com/Silver/b1a799ad-cc54-465d-9497-9a7f6e5748f5 (USD 50-72k, B2B contractor LATAM; agentes y automatizaciones para People Ops: Pipol, Fuse Academy, Willo, Fireflies, Slack, Gmail, MCP).
Formulario Ashby completado el 2026-12-31 con CV, sin enviar. El formulario no pide salario (referencia: USD 72.000, para confirmar). Fuente: "Website" (no hay opción Silver.dev; el aviso salió de la bolsa de Silver.dev).

Actualizado 2026-12-31 con Woofy (pre-launch). Brecha dicha de frente: ningún agente LLM corriendo en producción con usuarios, ni evals formales; sin experiencia en Lovable/Supabase.

## Products with PMF and my contribution
- FactoryFix (2022-2023), a US HR platform in production (React/Node, Nuxt, MySQL, Firestore). Full stack. I built the automated onboarding for new customers, the integration with the OpenAI API inside the product, and rewrote slow database queries and the way they were executed to fix performance.
- Vana (2024-2025), a digital lending fintech in Guatemala. Backend engineer on services built as AWS Lambdas in TypeScript with DDD and event-driven architecture (EventBridge, API Gateway, DynamoDB). I also reviewed pull requests for the team.
- Widergy (2019-2021), a multi-tenant chatbot used by several client companies. I planned and maintained the Node/TypeScript backend (MongoDB, Postgres, Redis), made the bot multi-channel and added real-time handoff to customer support agents.
- Niztech (2026-now), an internal platform for an Argentine bank (Next.js, Node, AWS). I built the users' notifications inbox and a UI component library used by several teams on the platform.
- GlobalLogic (2021-2022): an Alexa application for hotels (Alexa for Business/Hospitality, Lambdas) and the migration of the main backend API from JavaScript to TypeScript in under two weeks.
I'm leaving out WooF, the marketplace I co-founded, since it's my own company, even though it runs real payments.

## Live coding interviews
Yes. I've done live coding interviews before and I'm comfortable with them. If your process uses a specific format, I'm happy to practice for it.

## Why are you interested in this position?
Two things line up. I've worked on an HR platform before: at FactoryFix I automated customer onboarding and integrated the OpenAI API into the product, so I know what hiring and onboarding data looks like and how messy the handoffs are. And most of my work this year has been building and running agents connected to real systems.

The agent work is in WooF, the marketplace I co-founded. Development runs on Orca: a coordinator splits the work into Linear tickets and dispatches Claude Code workers in parallel, each on its own git worktree, and every worker has to pass auditor agents (security, payments, invoicing, UI, edge cases) before it reports done. I test and merge ticket by ticket. What made it work was treating the agents as production software: every failure became a written rule, and I measured cost, about 48k model calls in one week with an average context of 352k tokens, which I fixed structurally rather than with prompt tweaks.

On integrations, WooF connects Mercado Pago and Getnet webhooks, Argentina's tax authority web services, Pusher for chat and inbound email through AWS SES, the same kind of plumbing as Willo, Fireflies, Gmail and Slack feeding one system.

The closest thing to this role is Woofy, an LLM agent I'm building for WooF. It's pre-launch: built and tested, not yet running with real users. Its first module finds customers who were left without a sitter (the sitter said no or stopped answering) and lines up the three closest compatible sitters to ask, with a person approving each case in an admin queue before anything goes out. Claude Haiku reads the conversation and Sonnet verifies: both have to agree and quote the sitter verbatim. Outputs are structured JSON, the messages it sends are fixed templates (the models read, they don't write), personal data is masked, and it has a monthly spend cap, off/shadow/pilot modes and a 20% control group to measure whether it actually moves bookings. On 55 real chats it caught 25 of 31 cases with zero false positives; the text patterns it replaces caught 12 with 7 false positives.

Where I'd be learning: I haven't run an agent with real users in production yet, or done evals like matching AI candidate scores against hires, and I haven't used Lovable or Supabase. Measuring agents against real decisions is the part of the role I find most interesting. Fuse being a lending company also helps: I spent a year at Vana, a digital lending fintech.

## Para confirmar
- Salario: el formulario no lo pide; referencia USD 72.000/año.
- "FactoryFix ... in production": no verificado que tuviera clientes pagos (se evitó decirlo).
- WooF ad pipeline/SES: verificado en el CV.
