# Alpaca, Senior Full-Stack Engineer (Alpaca Connect)

Aviso: https://job-boards.greenhouse.io/alpaca/jobs/6162101004 ("Remote - North America - South America - Europe"; TypeScript/React + Go, Postgres, OAuth/OIDC; salario no publicado).
Formulario Greenhouse completado el 2026-12-31 con CV adjunto, sin enviar. Fuente: tanda de boards. El formulario no pide salario: referencia para la primera llamada USD 90.000/año (para confirmar).

## Datos cargados
- Nombre, mail, teléfono (+54), Location: Quilmes, Buenos Aires, Argentina
- GitHub: https://github.com/leandro-cotti ; LinkedIn
- Location and timezone: "Quilmes, Buenos Aires, Argentina (GMT-3, no DST)"
- Sponsorship: No
- Demográficas: Decline To Self Identify (género e hispano), "I don't wish to answer" (veterano)
- Cover letter (texto manual): abajo

## Rehecho el 2026-12-31 con el CV nuevo
- Dirección postal (permanente y de envío) y nombre legal completo: cargados desde `busqueda_leandro/privado/datos_formularios.md` (no se copian acá).
- Cover letter igual, con "from Quilmes, Buenos Aires (GMT-3)".

Fuentes: `Woof/Woof-WebApp/docs/tecnico/getnet.md` (sin idempotency key, candado, cancelar antes de crear, re-consulta antes de confirmar, devoluciones solo por portal, PRO-232 con Cód. Aut.), `docs/tecnico/auth.md` (Auth0 con UI propia, Google/Apple, Apple con credenciales propias, magic link atado a _id + email, app de Auth0 aparte para localhost).

Para confirmar: "MySQL at FactoryFix" (dato confirmado por Leandro el 2026-12-07); "working remotely as a contractor or through an EOR".

## Cover letter
Hi Alpaca team,

I'm a full stack engineer with 7+ years in TypeScript, React and Node, applying for the Alpaca Connect role from Buenos Aires (GMT-3).

The parts of the posting I've done in production:

- Fintech and money movement. At Vana, a digital lending fintech, I built backend services as TypeScript Lambdas with DDD and event-driven architecture on AWS (EventBridge, API Gateway, DynamoDB). At WooF, the marketplace I co-founded and built, I run real payments through two processors (Mercado Pago and Getnet), refunds, and automatic invoices and credit notes through Argentina's tax authority web services. Getnet's intent API has no idempotency key, so a timeout on create is treated as "outcome unknown": an atomic lock per booking, cancel the stored intent before creating another, and re-read the intent before trusting a webhook.
- Auth and permissions. WooF's login is our own UI on top of Auth0, with Google and Apple (Apple also with our own credentials, without Auth0). Two decisions I'd bring to a consent and permissions surface: magic links from transactional emails are bound to the account id plus the current email, so a link that went to an old mailbox opens nothing; and local development uses a separate Auth0 application, because adding a localhost redirect_uri to the production app would hand a real account's code to any process on that port.
- Auditable manual workflows. Getnet refunds can only be done on their portal, so I built an admin close flow that records each refund's authorization code against the booking, and WooF's moderation signal stores per-reason counters instead of message text.

On your stack: SQL is not new to me (Postgres in production at Widergy, MySQL at FactoryFix, a US company), but WooF runs on MongoDB. I haven't written Go professionally. I'm comfortable picking it up for the supporting services, and I'd rather say that up front.

Available in two weeks, working remotely as a contractor or through an EOR.

Leandro Cotti
