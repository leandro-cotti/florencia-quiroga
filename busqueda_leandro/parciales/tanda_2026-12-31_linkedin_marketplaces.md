# Tanda 2026-12-31: LinkedIn + marketplaces (parcial)

Fuentes: API guest de LinkedIn (18 keywords x Argentina / Latin America, últimos 14 días, ~215 avisos únicos), LinkedIn con sesión en Chrome (solo lectura) para leer avisos completos y sacar el link externo de "Solicitar", APIs de Ashby/Greenhouse/Lever/Workable, portal HiringRoom de Zeo, kake.co/jobs (JSON-LD). Excluidas Strider y Revelo. Deduplicado contra postulaciones_vistas.txt, postulaciones.md, tanda_2026-12-06.md y los parciales (incluidos los de hoy: boards y hn).

Nota: muchos avisos de LinkedIn "Argentina" son relación de dependencia local (Nubank, Pomelo, dLocal, Globant, EY, Provincia ART, Avenga BA) y no entran. Los que quedan pagan en USD o son contractor.

## Para postular primero

1. ★ **Zeo Consulting (cliente: startup de ciberseguridad de EE.UU.)**: Sr Full Stack Engineer (Remote in LATAM). **5.5k-8.5k USD/mes**, Argentina en la lista textual. Node/NestJS/TS + React + Kafka.
2. ★ **Kake**: Senior Backend (NodeJS) Engineer - Remote - Argentina. Node/NestJS/TS + GCP/K8s, horario EST, pago en USD, contractor.
3. ★ **Kake**: Forward Deployed Engineer - Remote (Argentina). LLM/RAG/agentes, TS o Python, solapamiento CST total.
4. ★ **Stardex (YC) vía Silver.dev**: Full Stack Engineer. **USD 60K-75K**, Argentina. React + Node + Serverless.
5. ★ **Fuse (fintech, Series A) vía Silver.dev**: AI Engineer, People Operations. **USD 50K-72K**, "Remote, LATAM", contractor B2B. Agentes + MCP + integraciones.
6. ★ **Kake**: Senior Fullstack Engineer (Node/Python + React). EST, pide uso diario de Claude Code/Cursor.
7. ★ **Topsort**: Senior Software Engineer (Buenos Aires/Bogotá/Lima/CDMX). Python + TypeScript, adtech, sin salario.
8. ★ **US-Based SaaS Business (cobranzas/fintech)**: Senior Software Engineer que dirige agentes de IA. Encaje perfecto con Orca, pero publicado en Colombia y solo Easy Apply.

## Avisos con salario >= 4.5k confirmado

| ★ | Empresa | Rol | URL del formulario | ATS | Salario (textual) | Elegibilidad (textual) | Publicado | Encaje | Prioridad / notas |
|---|---|---|---|---|---|---|---|---|---|
| ★ | Zeo Consulting (cliente EE.UU., ciberseguridad, 11-50) | Sr Full Stack Engineer (Remote in LATAM) | https://zeoconsulting.hiringroom.com/jobs/get_vacancy/6b2a9ed2b201df0e42df9aa5 (LinkedIn 4503543082) | HiringRoom | "Compensation 5.5k-8.5k USD/month" | "Remote in Argentina, Brazil, Chile, Colombia, Costa Rica, Mexico, Paraguay, Peru, Uruguay" | hace 8 días (~2026-12-23) | Alto: Node, NestJS, TS, React, Tailwind, Postgres, REST, herramientas de IA. Kafka en producción es must-have (él tiene EventBridge/SNS, no Kafka) | **1**. 6+ años, inglés C1, long-term 40 h/sem. Liderar con Vana (event-driven, DDD, fintech), pagos en WooF/MesaDigital (PCI-like, fraude). Decir honestamente "event-driven con EventBridge/SNS, Kafka conceptual". HiringRoom pide crear perfil y cargar CV. |
| ★ | Stardex (YC) vía Silver.dev | Full Stack Engineer | https://jobs.ashbyhq.com/Silver/e2d9bb8d-6581-4ff3-b76a-be6776605b43 | Ashby | "$60K – $75K • Offers Equity" | Location: Argentina, Remote | 2026-12-10 | Alto: React 5 años, Node, Serverless framework, ATS+CRM con IA (HR tech: FactoryFix) | **2**. Destacar FactoryFix (HR tech + OpenAI) y Lambdas. Proceso: screen Silver, cofundador, live coding. Tope 6.25k/mes. |
| ★ | Fuse (fusefinance.com) vía Silver.dev | AI Engineer, People Operations | https://jobs.ashbyhq.com/Silver/b1a799ad-cc54-465d-9497-9a7f6e5748f5 | Ashby | "$50K – $72K" | "Location: Remote — LATAM", "Full-time (B2B contractor)" | 2026-12-11 | Medio-alto: agentes de IA, integraciones por API y MCP (Slack, Gmail, Calendar, Fireflies), dueño de la calidad de los agentes | **3**. No es producto core: es tooling interno de People. Liderar con Orca (orquestación de agentes) y FactoryFix (HR tech). Tope 6k/mes. |
| | Fuse vía Silver.dev | Forward Deployed Engineer, Business Optimization | https://jobs.ashbyhq.com/Silver/99a049fe-6640-43ff-a1e8-e0e6bcfab8c0 | Ashby | "$50K – $72K" | "Remote — LATAM", "B2B contractor", Senior | 2026-12-11 | Medio: sistema interno de clientes/contratos/facturación + agentes que leen Linear, Gmail, Slack | Media. Facturación ARCA y pagos de WooF sirven. Postular a uno solo de los dos de Fuse (el de AI Engineer encaja mejor). |
| | Zeo Consulting (cliente EE.UU.) | Sr Back End Engineer (Node.JS/REST/AI) (LATAM remote) | https://zeoconsulting.hiringroom.com/jobs/get_vacancy/6abd20aa858e236a619e7d19 | HiringRoom | "Salary in USD" (sin monto) | "Only Remote in Argentina, Brazil, Colombia, Mex..." | hace 3 meses (sigue abierto) | Alto: integraciones OAuth/OIDC, webhooks, colas con reintentos, Node/TS, revisión de código generado por IA, coding agents | Media (aviso viejo). Integraciones de pagos (Mercado Pago, Getnet, MODO) y Orca. |
| | Zeo Consulting | Systems Architect and Full-stack Engineer (Remote Latam) | https://zeoconsulting.hiringroom.com/jobs/get_vacancy/6ad78695aae9588647736095 | HiringRoom | "Salary in USD" | "Only Remote in Argentina, Brazil, Colombia, Mexi..." | hace 2 meses | Medio: rol de arquitectura que escribe código | Baja. Solo si se postula al principal y se quiere sumar. |
| | G2i | Senior Software Engineer, AI Training | https://jobs.ashbyhq.com/g2i/7c54f48a-bd33-491a-8130-f1c9b1dfccb1 | Ashby | "$100-$200/hour depending on experience and location" | "Remote, worldwide" ("eligibility may vary depending on your location") | 2026-11-22 | Medio: evaluar interacciones de Codex/Claude Code; no es producción | Media, **part-time 10-20 h/sem**: complemento, no reemplazo. Usar su uso diario de Claude Code con Orca. |

## Abiertos a Argentina sin salario publicado (pagan en USD)

| ★ | Empresa | Rol | URL del formulario | ATS | Salario | Elegibilidad (textual) | Publicado | Encaje | Prioridad / notas |
|---|---|---|---|---|---|---|---|---|---|
| ★ | Kake | Senior Backend (NodeJS) Engineer - Remote - Argentina | https://kake.co/jobs/senior-backend-engineer-e037709d27b6 (LinkedIn 4503147214) | Propio de kake.co (formulario con CV) | no publicado; "Competitive Pay in USD" | LinkedIn: Argentina, "Contrato por obra", remoto; JSON-LD: "Worldwide" | LinkedIn hace 1 semana; datePosted kake.co 2026-11-17 | Alto: Node, NestJS, TS, REST, GCP, Kubernetes (6+ años) | **4**. Horario EST. GCP/K8s: él tiene AWS + Docker, plantear transferible. |
| ★ | Kake | Forward Deployed Engineer - Remote | https://kake.co/jobs/forward-deployed-engineer-5977bc1d7bab (LinkedIn 4494574142) | kake.co | no publicado; "Competitive Pay in USD" | LinkedIn: Argentina, contrato; "US Timezone Overlap: CST, Full overlap required" | LinkedIn hace 2 días (repost; datePosted 2026-09-18) | Alto: LLM (prompting, RAG, agentes), fullstack, cloud, trato con cliente | **5**. Liderar con Orca, OpenAI en FactoryFix y chatbots multicanal de Widergy. |
| ★ | Kake | Senior Fullstack Engineer (Node/Python + React) | https://kake.co/jobs/senior-fullstack-engineer-node-python-react-9782e255b359 | kake.co | no publicado; USD | "Worldwide"; "US Timezone Overlap: EST"; "Contract, full-time, remote" | datePosted 2026-10-28 | Alto: React + TS, Node, AWS, Docker, Terraform, LLM, Claude Code diario | **6**. MVP endurecido con plazos cortos: WooF (2.500+ commits) como prueba. |
| | Kake | Senior Full Stack Engineer (Node/React) | https://kake.co/jobs/senior-full-stack-engineer-node-react-24d7dfc3858e | kake.co | no publicado; USD | "Worldwide"; "US Timezone Overlap: 6h–7h daily PST" | datePosted 2026-09-10 | Alto: Node + React, REST versionado, observabilidad | Media (más viejo, PST). En la tanda del 06-12 apareció como "publicado en San Pablo, preguntar Argentina": en kake.co figura Worldwide. |
| ★ | Topsort (adtech, EE.UU./Chile) | Senior Software Engineer | https://job-boards.greenhouse.io/topsort/jobs/5518763008 | Greenhouse | no publicado | "Bogotá, Colombia; Buenos Aires, Argentina; Lima, Peru; Mexico City" | 2026-12-22 (actualizado 12-29) | Medio-alto: backend + front, Python y TypeScript, microservicios, baja latencia | **7**. Modalidad de contratación a confirmar (puede ser local en ARS: preguntar USD/contractor antes de avanzar). |
| | Topsort | Senior Frontend Developer | https://job-boards.greenhouse.io/topsort/jobs/5519209008 | Greenhouse | no publicado | "Bogotá; Buenos Aires, Argentina; Lima; Mexico City" | 2026-12-23 | Medio: dashboards React complejos | Media. Misma duda de modalidad. Postular a uno de los dos de Topsort. |
| | BairesDev | Senior Node & TypeScript & AWS Engineer - Remote Work, REF#302281 | https://applicants.bairesdev.com/job/111/302281/apply (LinkedIn 4491714316) | Propio de BairesDev | no publicado; "Excellent compensation in USD or your local currency if preferred" | "América Latina", "100% remote work (from anywhere)" | hace 1 semana (~2026-12-23) | Alto: Node, TS, AWS, serverless, colas (SQS/RabbitMQ) | Media. Contractor en USD, pero BairesDev suele pagar menos que una startup: confirmar tarifa >= USD 31/h antes de las técnicas. Liderar con Vana. |
| | Security Joes (ciberseguridad, Israel) | Full Stack Software Engineer | Solo Easy Apply: https://www.linkedin.com/jobs/view/4502874245/ | LinkedIn Easy Apply | no publicado | Argentina, remoto | hace 1 semana | Medio-alto: fullstack JS/TS, guiar agentes de IA y validar su código | Baja: no hay formulario en ATS. Si se usa Easy Apply, destacar Orca + auditores de seguridad. |
| | US-Based SaaS Business (software de cobranzas) | Senior Software Engineer | Solo Easy Apply: https://www.linkedin.com/jobs/view/4501098204/ | LinkedIn Easy Apply | no publicado | **Colombia**, remoto: elegibilidad a confirmar | hace 1 semana | **Altísimo**: TS + React + Node + Postgres con RLS, multi-tenant, pagos, varios agentes de IA en paralelo | **8**. Elegibilidad a confirmar y sin ATS. Describe Orca casi literal. Vale un mensaje al recruiter si el coordinador lo aprueba. |
| | AE Studio | Product Engineer (AI Driven) | https://job-boards.greenhouse.io/aestudio/jobs/5627438004 (LinkedIn 4387277053, reposteado hace 16 h) | Greenhouse | solo publica "$115k/year to $185k/year (if you're based in LA)" | "Florianopolis office/ Brazil remote": elegibilidad Argentina a confirmar | repost 2026-12-30 | Alto: TS/Node/Next + Python, LLM APIs, embeddings, 7+ años | Media-baja por elegibilidad (parece solo Brasil). |

## Marketplaces / talent networks (nuevos, no entregados antes)

| Empresa | Qué es | URL | Pago | Elegibilidad | Notas |
|---|---|---|---|---|---|
| Scalable Path | Red de freelancers, matching con proyectos | https://www.scalablepath.com/jobs (perfil, luego invitan a proyectos) | Tarifa la fija el freelancer, "no cut" según la página | "work from anywhere" | Sin avisos puntuales hoy. Cargar perfil con tarifa >= USD 40/h. |
| X-Team | Red de devs remotos, pago en USD | https://jobs.x-team.com/ | "Paid in USD", sin tarifas publicadas | 50+ países, matching por zona horaria; Argentina no se menciona textual | El portal no lista roles sin JS; crear perfil. Baja prioridad. |

Ya entregados antes (no repetir): Arc.dev, Howdy, Lemon.io, Terminal, Turing, Toptal, Andela, Gun.io, Near, Crossover, Proxify, G2i (otro rol), Silver.dev (otros roles), A.Team, Tecla. Wizeline: hoy solo roles en Barcelona/Colombia, nada para Argentina. Terminal: board de Ashby con roles en Toronto solamente.

## Descartados interesantes

| Empresa | Rol | Por qué |
|---|---|---|
| BEON.tech | AI Engineer (Workable 76DE13538C, "Up to USD 5,000 per month", agentes en paralelo y code review con IA) y Node + React Native Engineer (98ADDDC643, "Up to USD 6,000 per month") | El encaje es excelente pero Argentina **no** figura en la lista de países (Brasil, Chile, Costa Rica, Guatemala, Honduras, etc.); sí la incluyen en el rol PHP, así que la exclusión es deliberada. |
| Remote Leverage | Full Stack Developer (LATAM) | "$2000 - $3500 Per Month". |
| Avenga | Fullstack Node.js / AWS Serverless Engineer | Pide C#/.NET Core 3.1 + Angular para migración; empresa con contratación local en AR. |
| Zable | Senior Software Engineer (LinkedIn "Argentina") | En Ashby figura "Mexico Remote". |
| Kraken/Payward | Agent Systems, AI Infrastructure, Frontend Developer Platform (LinkedIn Argentina) | No están en el board de Ashby de Kraken (47 avisos): probablemente cerrados o en otro board. El único con Argentina es Growth & Experimentation, ya entregado. |
| FullStack Labs | Forward Deployed Engineer (TypeScript + AI) | Mismo aviso que el ya entregado (otra ubicación). |
| AE Studio | FDE - Curveglass | Presencial en Emiratos Árabes. |
| Full Stack Architect (fintech hipotecaria, confidencial) | LinkedIn 4500190750 | Pide 20+ años y Python/GraphQL. |
| Sur Global | Product Engineer | Python/Django core, Easy Apply. |
| easypeasyfluent | Founding Product Builder | Presencial en Palermo, perfil 0-3 años. |
| Newfold Digital | Senior Applied AI Engineer | Python/FastAPI core; contratación local. |
| Scale Army | AI Voice Engineer (LATAM) | Node 2+ años + ElevenLabs; staffing con tarifa no publicada, suele quedar abajo de 4.5k. |
| Assembly Talent | Forward Deployed Engineer | Easy Apply, rol de onboarding de clientes "vibe-coded"; sin salario. |
| Zeo Consulting | Forward Deployed Engineer (Contractor LATAM) | Es consultoría de procesos/operating model, no ingeniería. |
| Regal Credit (vía Silver) | Sr Product Engineer | São Paulo híbrido. |
| Niva (vía Silver) | Software Engineer USD 120-150K | Ruby on Rails (ya descartado en tanda anterior). |
| INDI Staffing | Senior React Developer (LATAM) | Frontend puro genérico, Easy Apply, staffing sin tarifa. |
| CRAFTLabs | AI Engineer | Python/MLOps. |
| Santex | Principal Full-Stack (React & Python) | Principal + Python core. |
| Coderio | Sr FullStack Engineer - GCP | Staffing argentino, modalidad/moneda no publicada (en la tanda anterior ya se pidió confirmar USD). |
