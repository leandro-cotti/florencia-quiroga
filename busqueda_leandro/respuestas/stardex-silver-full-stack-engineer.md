# Stardex (vía Silver.dev), Full Stack Engineer

Aviso: https://jobs.ashbyhq.com/Silver/e2d9bb8d-6581-4ff3-b76a-be6776605b43 (ATS + CRM con IA para firmas de recruiting, YC; remoto Argentina; USD 60-75k + equity; React, Node, Serverless).
Formulario Ashby completado el 2026-12-31 con CV adjunto, sin enviar. Rehecho el mismo día con el CV nuevo: commits corregidos a 3,300+ (como dice el CV) y Woofy sumado. No pide salario (referencia USD 75.000, para confirmar).

## Datos cargados
- Nombre, mail, LinkedIn, CV. Where are you based: Argentina (la lista no tiene Quilmes).
- Early-stage product startup: Yes (WooF, cofundador).
- Where did you hear: "Website" (las opciones no incluyen Silver.dev ni job board; lo más cercano a haberlo visto en el sitio de Silver.dev/Ashby). Para confirmar.
- Communications (opt-out de alertas por mail): sin tildar, lo decide Leandro.

Para confirmar:
- La descripción del problema que resuelve WooF ("word of mouth and WhatsApp with no reviews or payment protection") es encuadre mío, no sale de la doc.
- "As a co-founder I decide every week what ships as an MVP and what needs to be solid from day one".

## Please briefly describe the product, the problem it solves, and your specific contribution (campo de una línea)
WooF (woofapp.com.ar), a pet-sitting and dog-walking marketplace in Argentina that I co-founded in 2025. Owners search sitters by location, book one-off or recurring care, pay through the platform and chat with the sitter; sitters get a profile, availability calendar and automatic invoicing, instead of arranging everything through word of mouth and WhatsApp with no reviews or payment protection. I designed and built the whole product, from the UI in Figma to the backend and infrastructure (3,300+ commits): Next.js, TypeScript and MongoDB on the web, React Native and Expo for the app. I was responsible for the booking flow and geolocated search, Mercado Pago and Getnet payments and refunds, invoices and credit notes through ARCA (Argentina's tax authority), real-time chat with Pusher and moderation against sharing contacts off-platform, transactional email on AWS SES (including replying to chat by email), and local SEO.

## Why are you interested in this position?
Three things in this role match work I've already done.

HR software: at FactoryFix (US, 2022-2023) I worked on a human resources platform built with React, Node and Nuxt. I built end to end features in short cycles under Shape Up, including the automated onboarding for new customers and an integration with the OpenAI API, and I rewrote slow database queries and the logic that ran them.

Serverless and integrations: at Vana, a digital lending fintech, I built backend services as TypeScript Lambdas with DDD and an event-driven design (EventBridge, API Gateway, DynamoDB). At Niztech I work with Next.js, Node, Lambda, API Gateway and CDK for an internal platform of an Argentine bank. WooF's backend integrates with several external systems: Mercado Pago and Getnet payments, refunds, and electronic invoices through ARCA, Argentina's tax authority.

Early-stage ownership and design: I co-founded WooF, a pet-sitting marketplace, and built all of it, from the UI in Figma to the backend and infrastructure (3,300+ commits, Next.js web and React Native app). As a co-founder I decide every week what ships as an MVP and what needs to be solid from day one, like payments.

An AI-native ATS is a product where a lot of the value is in the data plumbing (syncing with the tools recruiters already use) and in UX that saves a recruiter real time, and that's the kind of work I enjoy. On the LLM side, I'm building Woofy, WooF's first AI agent (pre-launch, not live with users yet): it reads booking chats to find clients left without a sitter and proposes nearby sitters, with Claude Haiku reading, Sonnet/Opus cross-verifying with structured outputs, and a human approving each case; on 55 labeled real chats it caught 25 of 31 cases with zero false positives. I also build with AI daily: I run parallel Claude Code agents through Orca, each on its own branch, with reviewer agents for security, payments and UI before I merge.
