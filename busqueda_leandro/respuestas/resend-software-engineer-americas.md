# Resend, Software Engineer (Americas)

Aviso: https://jobs.ashbyhq.com/resend/2e0dc09e-72be-4f3f-add3-769a43537ab8 (remoto Americas/Europa, USD 140-200k).
Formulario Ashby completado el 2026-12-31 con CV adjunto, sin enviar. Rehecho el 2026-12-31 con el CV nuevo (mismas respuestas). El formulario no pide salario (USD 140.000 queda para cuando lo pregunten). Fuente: "Job board".

Fuentes: `Woof/Woof-WebApp/docs/tecnico/emails.md` (secciones "Responder por mail", "Visibilidad: dashboard admin de emails", "Supresión"), commits 690d7d1a1 y e4ed3ac35 (2026-11-04). Distinto de `resend-trust-safety.md`: acá el foco es producto end to end y observabilidad de mails.

Para confirmar:
- "around 5,000 transactional emails a month" (sale de la comparación de costos de emails.md, no de una medición).
- "When a sitter says she never got a request, that is where I look first."
- Que responder por mail esté activo en producción (shipped en noviembre 2026).
- La respuesta sobre Orca como "app you've been loving" es opinión personal: revisar que lo represente.

## Respuestas cargadas
- Americas time zone: Yes. País: Argentina.
- LinkedIn, GitHub, Other: woofapp.com.ar. Twitter vacío.
- How did you hear about us: Job board

## Why do you want to join Resend?
For the last year I've been running all the email for WooF, a pet-sitting marketplace in Argentina that I co-founded and built: around 5,000 transactional emails a month on AWS SES, bounces and complaints through SNS, our own suppression list, and inbound replies so users can answer a chat notification from their inbox.

SES was the right call on cost, but it gives you almost nothing to understand what happened to a message. So I ended up building that part myself: every send is logged with the rendered HTML, a status that moves with the provider events (delivered, opened, bounced, complained, suppressed) and a timeline, plus an admin view to search by user or booking. When a sitter says she never got a request, that is where I look first. The case that made me care: a sitter stopped receiving booking requests because her address had been suppressed, and nobody could see it until suppressed sends got their own log entry.

That is basically the product Resend builds, done well and for everyone: making email understandable to developers, with logs, webhooks and domains that tell you what happened instead of leaving you to guess. I like working across the whole feature, from the UI copy to the event pipeline, and this role is described exactly that way.

On fit: 7 years with TypeScript, Node and React in production, AWS serverless and event-driven services at Vana, a US product company before that (FactoryFix), and a small team where I own features end to end. I haven't shipped Go professionally and would like to learn it on the infrastructure side.

## Tell us about your favorite feature you've built end to end
Reply by email in WooF (shipped in November 2026). Users get a notification when someone writes to them in the chat or asks a question on their profile. Before, the email said "use the button", and anyone who hit reply ended up writing to our contact inbox instead of the conversation. I wanted replying from the inbox to do exactly what writing in the app does.

What I built, across the stack:
- Addresses: every notification goes out with a Reply-To like r-<token>@reply.woofapp.com.ar. The token is an HMAC of conversation and participant, so all emails of a conversation share one address, and the database only stores its hash, with expiry and revocation (blocked chat, deleted question, deleted account).
- Inbound: SES receives, stores the raw message in S3 and notifies through SNS. The endpoint verifies the SNS signature, is idempotent on messageId (a duplicate does nothing; a half-processed attempt is only retried if it hadn't started publishing, so a reply is never posted twice), drops auto-replies and DSNs, and rate-limits per address.
- Sender trust: the From has to match the account's current mailbox. DMARC fail rejects; when DMARC is inconclusive I verify DKIM myself on the raw message, with a time budget below SNS's HTTP timeout, because SES's verdict doesn't say which signature passed.
- Text extraction: cutting quoted text and signatures the way each mail client formats them, in Spanish, English and Portuguese, with a case suite built from real messages.
- UI: a visible "write your reply above this line" marker in the email, a hint that explains what replying does (and that it does not accept a booking), plain-language rejection emails with the text quoted so you can fix it, and a received-mail view in the admin with status and reason for each message.

Decisions I'd defend: a rejection notice always goes to the account's mailbox, never to the From, so a forged sender can't use us to email someone; the reply goes through the same createMessage path as the app (moderation, realtime, push), so there's one set of rules; and telemetry stores domains and reasons, never addresses or bodies.

Why it mattered to me: it is the kind of feature users never notice when it works, but it removed a step from the most important moment in the marketplace, a sitter answering a client. And it was the most interesting email work I've done, because inbound is mostly a trust problem.

## What's an app you've been loving lately and why?
Orca, the tool I use to run coding agents in parallel. It's become the center of how I build WooF: a coordinator session splits work into Linear tickets and dispatches Claude Code workers, each in its own git worktree and branch from origin/main, and I review and merge ticket by ticket.

What I like is that it treats agents like a team instead of a chat window: named terminals per ticket, a clear lifecycle (dispatched, input accepted, done), and workers that run their auditors (security, payments, UI) before reporting back. The design choice that makes it work is that every worker is isolated, so I can test and deploy one ticket without untangling the others. The rough edges taught me things too: I keep a written set of rules from what went wrong, like capping review rounds per auditor and running at most two workers on a 16 GB machine.
