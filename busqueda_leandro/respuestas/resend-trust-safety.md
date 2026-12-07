# Resend, Software Engineer Trust & Safety

Aviso: https://jobs.ashbyhq.com/resend/729ad3fa-10a2-4a07-ba9c-13b6eec6adb1 (USD 150-175k, Americas o Europa).
Formulario completado el 2026-12-07, sin enviar.

Fuentes: `Woof/Woof-WebApp/docs/tecnico/emails.md` (recepción por SES), `apps/web/src/api/services/chat/lib/writeGuards.ts`, `apps/web/src/constants/contactModeration.ts`, commits PRO-96 (29721ee9b tiene la medición sobre 5.714 mensajes) y `scripts/contact-moderation-cases.ts` (133/73/30 al 2026-12-07).

Para confirmar: "I read every one" (el commit dice que los 15 bloqueos eran intentos reales, no quién los revisó).

## Why do you want to join us?

For the last year I've been running email for WooF, a pet-sitting marketplace in Argentina that I co-founded and built, on AWS SES: transactional sends, bounces and complaints through SNS, one-click List-Unsubscribe, and inbound replies so users can answer a chat notification by email and it shows up in the conversation.

The inbound part turned out to be mostly a trust problem. Anyone can post to the endpoint and anyone can forge a From, so the pipeline verifies the SNS signature, requires a single From that matches the account's current mailbox, rejects on DMARC fail, and when DMARC is inconclusive verifies DKIM ourselves on the raw message (SES's verdict doesn't tell you which signature passed). On top of that: dropping auto-replies and DSNs, idempotency on messageId, per-address rate limits, and rejection notices that go to the account owner, never to the From. That was the most interesting work of the project, and it's a small version of what this team does every day.

I've also built WooF's anti-abuse layer (details in the next answer), so most of the "you will" list reads like things I've done on a small platform and want to do where the volume and the adversaries are real. "Treat a false positive as a bug" is pretty much how I ended up working on that filter.

Background: 7 years with TypeScript, Node and React in production, AWS serverless and event-driven services at Vana (DDD, Lambdas, EventBridge), and a US company before that (FactoryFix). I haven't shipped Go professionally, but I'd like to for the latency-sensitive paths.

## Tell us about a system you built that had to automatically decide something

At WooF, users kept moving bookings off the platform by sharing phone numbers, Instagram handles or bank aliases in the chat. I built the server-side filter that decides, on every chat message, Q&A post and profile description, whether to block it, let it through, or let it through and count it as a signal. I owned all of it: the detector, wiring it into the single write guard that both the web app and the mobile API go through, and the admin view of repeat offenders.

The cases that made it non-trivial:
- Numbers split across messages ("11 6 60" / "047" / "96"). A message is moderated together with the same author's surrounding messages, within 10 minutes and a 12-message window, reading a bounded tail so cost doesn't grow with the conversation.
- Obfuscation: lookalike letters, numbers written as words, handles without @, and zero-width characters inside "instagram" (found in a security review, fixed in the normalizer for every surface).
- Context: "give me your number" is blocked if there's no paid booking between the two users, and allowed but counted if there is, because at that point they legitimately need to coordinate.
- Prices were the main source of false positives: "$ 1 050 000" or "21 nights x 35.000 = 735.000" looked like phone numbers. A quote is only ignored if the arithmetic actually checks out, so it can't be used to hide a number.

How I knew it was making the right calls:
- A case suite built from real (anonymized) conversations: 133 must-block, 73 must-allow, 30 multi-message sequences, plus hostile inputs for ReDoS. Every escape or wrong block that showed up became a case on the right side before the fix went in.
- Before shipping the second round I replayed the detector over 5,714 real messages: 15 new blocks, I read every one, all were real attempts, no new false positives.
- Every block returns a reason code, and the admin signal stores per-user counters by reason and surface, never the text, so I could see which rules were firing without collecting the data the filter protects. Staff accounts that legitimately hand customers off over WhatsApp are excluded so they don't skew it.
- It fails safe for the user: recording the signal never throws, so a failure there can't change what the sender sees.
- Content published before the filter existed went through a read-only audit, and the masking script only applies spans someone approved in the dry run.

What I'd change at Resend's volume: precision there was measured by me reading replays before each release. I'd want reversals tracked per rule so precision is measured continuously and bad rules get retired on data, not on a hunch.
