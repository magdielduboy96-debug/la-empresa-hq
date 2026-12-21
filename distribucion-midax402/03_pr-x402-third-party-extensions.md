# 03 · Borrador de PR: listar MIDAX402 en la lista oficial de la Fundación x402

**Para qué sirve (Ikar):** la Fundación x402 tiene una lista pública de herramientas de terceros. MIDAX no aparece. Estar ahí es lo que lee un desarrollador cuando busca "qué herramientas hay para x402".

**Estado:** BORRADOR. No se abrió ningún PR ni issue.

---

## 1. El archivo público (leído 21-dic-2026)

`https://github.com/x402-foundation/x402/blob/main/docs/dev-tools/third-party-extensions.md`

- Tiene 2 tablas: **"Interoperable x402 extensions"** (paquetes que leen o escriben el campo `extensions` de los pagos x402) y **"Third-party utilities"** (herramientas que **no** tocan ese campo).
- Las dos tablas tienen las mismas 4 columnas: `Name | Description | Languages | Links`.
- Formato de una fila (ejemplo real, fila de Teppi):
  - Name: `[Teppi](https://teppi.xyz)` (enlace, sin negrita)
  - Languages: `TypeScript`
  - Links: `[GitHub](...) · [Docs](...) · [npm](...)` separados por " · " (punto medio)
- La tabla de utilidades hoy tiene, en este orden: AffixIO, OMATrust, zauth, Tanilo x402 Guard, Hosannaith, Elara, Teppi. **No está en orden alfabético** → la fila nueva va **al final**.
- El archivo **no trae** instrucciones para contribuir.
- MIDAX va en **"Third-party utilities"**: verifica endpoints desde afuera y no toca el campo `extensions`.

Encabezado exacto (VERIFICADO por el verificador el 21-dic, raw.githubusercontent.com): `| Name | Description | Languages | Links |` y debajo `| ---- | ----------- | --------- | ----- |`. Las filas no llevan punto final en Description. La intro de la tabla nombra "standalone paid verification endpoints": ahí encaja MIDAX.

## 2. Datos del PR

- **Repo:** `x402-foundation/x402` (fork desde tu cuenta)
- **Rama sugerida:** `docs/add-midax402-third-party-utility`
- **Archivo:** `docs/dev-tools/third-party-extensions.md`
- **Título del PR:** `docs: add MIDAX402 to third-party utilities`

## 3. La línea exacta a agregar (al final de la tabla "Third-party utilities")

```markdown
| [MIDAX402](https://midax402.com) | Paid verification endpoint: checks an x402 endpoint's 402 challenge against the spec and returns an EIP-712-signed, dated verdict | Any (HTTP API, MCP) | [Docs](https://midax402.com/docs/method) · [OpenAPI](https://midax402.com/openapi.json) · [Registry](https://midax402.com/registry) |
```

Por qué así:
- **Description:** sale de la portada y de /docs/method (firma EIP-712; campos firmados: target_url, verdict, conformance_score, evidence_hash, timestamp). No dice "seguro", no dice "evidencia pública".
- **Languages:** OJO, es la única desviación de estilo: las 11 filas actuales ponen un lenguaje de programación (TypeScript, Python, JavaScript, Rust). Las otras filas ponen el lenguaje de un paquete. MIDAX no tiene paquete npm/PyPI; es un servicio HTTP y un servidor MCP. Por eso "Any (HTTP API, MCP)". Si un mantenedor pide un lenguaje, se puede cambiar.
- **Links:** solo páginas públicas que cargan hoy. **No se puso GitHub**, porque que el repo de MIDAX sea público NO CONSTA.

## 4. Descripción del PR (inglés, para pegar)

```
Adds MIDAX402 to the "Third-party utilities" table.

What it is: a hosted service that probes an x402 endpoint from outside,
checks its 402 challenge against the x402 spec (challenge well-formed,
accepts non-empty, amounts in token atomic units), and signs the verdict
with EIP-712. The signed fields are target_url, verdict, conformance_score,
evidence_hash and timestamp.

How it can be checked: records in the public registry
(https://midax402.com/registry) carry the signature, the EIP-712 domain and
types, and a hash of the evidence. Anyone can verify the signature with
standard EIP-712 tooling without contacting us. The full evidence goes to
whoever ordered the check; the public registry carries only its hash.

What it does not do: it measures x402 protocol conformance, not uptime,
quality or safety. A verdict describes the endpoint at the moment it was
probed. It does not touch the `extensions` field, so it is listed under
utilities.

Access: no signup or API key. Paid routes are priced per call in USDC via
x402 on Base, Algorand and Solana. Some routes are free, including
/midas-ops/verify-before-pay. Discovery: /.well-known/x402, /openapi.json,
/llms.txt. MCP server: https://mcp.midax402.com/mcp

Disclosure: I maintain MIDAX402.
```

### 4b. Dato de industria en este PR (decisión 21-dic)

**Recomendación: no ponerlo.** La descripción de arriba queda sin cifras de industria a propósito. Es un PR de una línea a la documentación del repo de la Fundación; las otras filas de la tabla entraron sin contexto de mercado, y una cifra que dice que la mitad de la actividad x402 es artificial, puesta en el repo de quien cuida el protocolo, puede leerse como fuera de tema o como crítica al proyecto. Eso baja las chances de que lo junten.

Si aun así quieres una línea, esta es la única versión comprobada (CoinDesk, 11-mar-2026; ver FUENTES.md, "DATO DE INDUSTRIA (21-dic)"). Va justo antes de "Disclosure":

```
Context: CoinDesk (March 2026), citing Artemis, reported roughly half of observed x402 transactions as artificial activity; this utility checks the endpoint itself, not its volume. https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet
```

No usar en este PR: "165M", "$28K/day", "real volume", ni la lista de miembros de la Fundación (los mantenedores ya la conocen).

## 5. Antes de abrirlo

- [DESPUÉS DEL MERGE 462/463] Si el 462 queda en producción, se puede sumar `[FAQ](https://midax402.com/faq)` a la columna Links. Hoy `/faq` no existe en vivo.
- Hay otros 8 PR abiertos pidiendo entrar a esta lista (dato del parte DUET del 21-dic) y ninguno juntado. Puede tardar o no entrar. No es una venta segura.
- Choque a resolver antes (ver README, punto "Choques"): la página `/registry` todavía muestra la frase "anyone can recompute it". Un mantenedor que entre desde este PR la va a ver.
