# 04 · Textos para comunidades (en inglés)

**Estado:** BORRADORES. Nada se publicó ni se envió. Cada texto lo publica Ikar, a mano, cuando quiera.

Reglas que cumplen todos:
- Solo cifras que salen de midax402.com hoy, más el dato de industria comprobado el 21-dic (ver FUENTES.md, sección "DATO DE INDUSTRIA (21-dic)"). Cada cifra de industria va con su fuente y su fecha dentro del texto.
- Dato de industria: "la mitad" es de **transacciones observadas** (no del volumen en $); los ~$28K/día son **volumen total observado**, no "volumen real". No se multiplica una cifra por otra (no "la mitad de 165M").
- Dicen lo que MIDAX **no** hace.
- Evidencia: "la evidencia completa la recibe quien encargó el chequeo; el registro público lleva la firma y el hash". Nunca "evidencia pública".
- No usan "anyone can recompute it" ni "nunca nos compramos a nosotros mismos". "Safe" solo aparece para decir que MIDAX NO mide seguridad.

---

## A. Show HN (Hacker News)

**Para qué sirve (Ikar):** presentar MIDAX a desarrolladores técnicos en un solo post. HN castiga el humo; por eso es seco y dice los límites.
**Dónde:** `https://news.ycombinator.com/submit` → título + URL `https://midax402.com` + este texto como primer comentario.
**Antes de publicar:** resolver el choque del README (frase "anyone can recompute it" en /registry y frases de la portada). Un lector de HN las va a encontrar.

**Título (76 caracteres):**
```
Show HN: MIDAX402 – x402 endpoint checks with EIP-712-signed, dated verdicts
```

**Primer comentario:**
```
x402 lets an HTTP endpoint ask for payment with a 402 response. The
protocol is now stewarded by the x402 Foundation, a Linux Foundation
project whose members include Coinbase, Cloudflare, Stripe, Visa and
Circle [1], and the headline number is large: over 165M x402 transactions
by April 2026 [2].

That number says little about any single endpoint. In March 2026 CoinDesk
reported onchain analysis from Artemis classifying roughly half of observed
x402 transactions as artificial ("gamified") activity, with recent daily
snapshots of about 131K transactions and ~$28K in total volume [3].
Before an agent pays an endpoint it has never seen, it mostly knows what
the endpoint and its listings say about it.

MIDAX402 probes an x402 endpoint from outside, checks its 402 challenge
against the spec (challenge well-formed, accepts non-empty, amounts in token
atomic units) and signs the verdict with EIP-712. The signed fields are
target_url, verdict, conformance_score, evidence_hash and timestamp.

What you can check without us: records in the public registry
(https://midax402.com/registry) include the signature, the EIP-712 domain
and types, and a hash of the evidence. You can verify the signature with
standard EIP-712 tooling. The full evidence goes to whoever ordered the
check; the registry carries only its hash, so the registry alone does not
show you what the evidence said.

What it does not measure: uptime, output quality, volume or safety, and it
doesn't tell real activity from artificial activity. A verdict describes
the endpoint at the moment it was probed; the timestamp tells you how old
it is. Don't read conformance_score as a risk rating.

Access: no signup or API key. A free lookup (/midas-ops/verify-before-pay)
returns the signed verdict for a URL if one already exists. Paid routes are per call in
USDC via x402 on Base, Algorand or Solana: verify is $0.10, attest is $0.50.
There is also an MCP server (streamable HTTP).

Disclosure: we also sell paid rank positions (rank/1 to rank/100, $1 to
$100 USDC), and we sell verification to services ranked on the same public
leaderboard. That is a conflict of interest. Our statement:
https://midax402.com/docs/disclosure

Docs: https://midax402.com/docs/method · https://midax402.com/openapi.json ·
https://midax402.com/llms.txt

Happy to answer questions about the method or its limits.

[1] https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications (July 2026)
[2] https://cryptonews.com/news/coinbase-x402-ai-agent-app-store-crypto-payments/ (April 2026)
[3] https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet (March 2026)
```

> Nota para Ikar (dato de industria): las cifras de industria están comprobadas en su fuente (FUENTES.md, "DATO DE INDUSTRIA (21-dic)"), pero son de **marzo y abril de 2026**: el día que publiques tendrán ~9 meses. Por eso llevan la fecha dentro del texto. Si para entonces CoinDesk publicó una cifra más nueva, cámbiala; no mezcles cifras de fechas distintas en la misma frase. No escribas "$28K de volumen real": CoinDesk dice que es el volumen **total** observado ("much of it from testing").
>
> **Riesgo antes de publicar:** Artemis cuenta como "gamificado" el auto-trato (*self-dealing*) y el *wash trading*. Si citas ese dato, alguien en HN puede preguntar por las compras de MIDAX a sí mismo (Ben 10 anotó 4 autocompras en Algorand, $0.12, sin divulgar; ver FUENTES.md, bloqueo 5). Decide la respuesta pública **antes** del Show HN. Si no la tienes, quita el segundo párrafo del comentario (el de CoinDesk/Artemis) y deja el resto.

> Nota para Ikar: los precios de rank ($1 a $100 USDC) están VERIFICADOS hoy en la portada y en openapi.json. La frase del conflicto ("sells x402 verification to services that are ranked against it on the same public leaderboard") sale de /docs/disclosure según el texto que Igor pegó en BANDEJA (respuesta 8 del /faq); ábrela antes de publicar y confirma que sigue igual. Si prefieres no hablar del tablero en el primer post, borra ese párrafo entero, pero no digas nada que lo contradiga.

---

## B. Comunidad x402 (respuesta útil)

**Para qué sirve (Ikar):** contestar la pregunta que más se repite en x402 ("¿cómo sé si me conviene pagarle a este endpoint?") con algo útil aunque no compren.
**Dónde encaja mejor:** el Discord de x402 / GitHub Discussions de `x402-foundation/x402`, **solo** como respuesta a alguien que pregunte eso. No pegarlo en issues técnicos abiertos (sería spam).

```
Short answer: a conformance check can't tell you an x402 service is safe
to pay. A few things narrow the risk:

1. Check the challenge itself before paying: does the 402 parse, is
   `accepts` non-empty, are amounts in the token's atomic units? A malformed
   challenge is a cheap red flag.
2. Cap what your client will sign. Don't let the fetch wrapper sign whatever
   amount the server asks for.
3. Don't read transaction counts as a quality signal. In March 2026
   CoinDesk reported Artemis onchain analysis classifying roughly half of
   observed x402 transactions as artificial ("gamified") activity:
   https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet
   Look for an outside record of the endpoint itself, not only the
   service's own listing.

For (3), I run MIDAX402, which probes endpoints from outside and publishes
EIP-712-signed, dated verdicts: https://midax402.com/registry. You can verify
a record's signature yourself without contacting us. The full evidence goes
to whoever ordered the check; the public registry carries only its hash.
Free lookup for an existing verdict:
https://midax402.com/midas-ops/verify-before-pay

Limits: it checks protocol conformance at probe time. Not uptime, not
quality, not volume, not safety, and it doesn't tell real activity from
artificial activity.
```

---

## C. Comunidad MCP (post corto)

**Para qué sirve (Ikar):** que quien arma agentes con MCP sepa que existe un servidor MCP para chequear endpoints x402.
**Dónde encaja mejor:** canal de "showcase" o "show and tell" de comunidades MCP (por ejemplo el subreddit r/mcp). Leer y respetar las reglas de cada canal antes de publicar.
**Antes de publicar:** [DESPUÉS DE PUBLICAR LA FICHA v1.2.0] que el registro MCP ya diga la descripción nueva; si no, el enlace del registro contradice este post.

```
MCP server for checking x402 endpoints before an agent pays them

If your agent pays for HTTP APIs with x402, MIDAX402 exposes an MCP server
(streamable HTTP): https://mcp.midax402.com/mcp

Why it can help: x402 transaction counts say little about whether a given
endpoint is worth paying. In March 2026 CoinDesk reported Artemis onchain
analysis classifying roughly half of observed x402 transactions as
artificial ("gamified") activity:
https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet

It probes an x402 endpoint from outside, checks its 402 challenge against the
spec, and returns an EIP-712-signed, dated verdict. Some tools are free;
paid ones are settled per call in USDC via x402 from your agent's wallet
(Base, Algorand or Solana). No signup or API key.

Limits: it measures protocol conformance at probe time, not uptime, output
quality, volume or safety, and it doesn't tell real activity from
artificial activity. Allow a client timeout of at least 180 seconds and
don't retry while a request is pending.

Docs: https://midax402.com/llms.txt · https://midax402.com/docs/method
```

---

## D. Mensaje de 5 líneas (presentar el servicio sin spam)

**Para qué sirve (Ikar):** para mandar a UNA persona que ya habló de verificar endpoints x402 (por ejemplo, alguien que abrió un issue sobre eso). Uno a uno, nunca masivo.

```
Hi — I saw your note on verifying x402 endpoints before paying.
I run MIDAX402: it probes an endpoint from outside, checks its 402 challenge against the spec, and signs the verdict (EIP-712).
Anyone can verify a record's signature without asking us; the evidence goes to whoever ordered the check, and the public registry carries its hash.
It checks protocol conformance at probe time, not uptime, quality or safety.
If it's useful: https://midax402.com/docs/method — no reply needed if not.
```
