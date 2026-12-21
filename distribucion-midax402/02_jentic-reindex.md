# 02 · Pedido a Jentic: volver a leer openapi.json

**Para qué sirve (Ikar):** Jentic (catálogo público de APIs para agentes) muestra a MIDAX con una ruta que ya no existe: "challenge-check $1.00". Un agente que lea Jentic cree que vendemos algo que no vendemos. Este pedido les pide que vuelvan a leer nuestro openapi.json.

**Estado:** BORRADOR. No se envió nada.

---

## 1. Qué está mal (VERIFICADO 21-dic-2026)

- **Jentic** (`https://jentic.com/apis/midax402.com/midax402`) lista, entre otros precios, "challenge-check $1.00" ("the signed challenge-check verdict costs $1.00"), versión 1.0.0, y nos da **47/100 de "AI readiness" (nota D)**. Su copia sale de:
  `https://github.com/jentic/jentic-public-apis/tree/main/apis/openapi/midax402.com/main/1.0.0/openapi.json`
- **Nuestro openapi.json en vivo** (`https://midax402.com/openapi.json`) **no tiene** ninguna ruta "challenge-check". Tiene 16 rutas pagas: basic, standard, premium, market_brief, pulse, verify, attest, authenticity-report, seller-check y rank 1/2/5/10/25/50/100. La portada lista las mismas 16.
- Ojo: nuestro openapi.json sigue diciendo `"version": "1.0.0"`, igual que la copia vieja de Jentic. Si Jentic decide por número de versión, puede no ver el cambio. [DESPUÉS DEL MERGE 462/463] Si el PR 463 sube la versión del openapi.json, mencionarlo en el pedido. **Qué trae el 463: NO CONSTA.**
- Ojo 2: cada ejemplo 402 del openapi.json lleva la etiqueta `"tag": "x402-global-challenge"`. No es un precio, pero alguien podría confundirlo con la ruta vieja. Solo para que Igor lo sepa.

## 2. Dónde se envía (según la documentación pública de Jentic)

Jentic **no publica** un botón ni formulario de "re-indexar". Lo que sí publica:

| Vía | Dónde | Nota |
|---|---|---|
| A. Issue en su repo público | `https://github.com/jentic/jentic-public-apis/issues` | Su CONTRIBUTING dice que los cambios entran por PR o discusión; usa la etiqueta "question" para preguntas. **Recomendada:** queda escrito y es público. |
| B. Formulario de contacto | `https://jentic.com/contact` | Enlace "Contact" de la propia ficha de MIDAX en Jentic. |
| C. Discord | La ficha de Jentic enlaza `https://discord.gg/TdbWXZsUSm`; el README del repo enlaza otro invite (`https://discord.gg/yrxmDZWMqB`, copia guardada del 3-nov). | Solo si A y B no contestan. |

(Un PR que reemplace su archivo es posible por su CONTRIBUTING, pero es más trabajo y cambia un repo ajeno. No lo recomiendo para estos 20 minutos.)

## 3. Texto para pegar (inglés)

**Título del issue:**
`Refresh midax402.com spec: "challenge-check" route was removed`

**Cuerpo:**

```
Hi Jentic team,

The listing at https://jentic.com/apis/midax402.com/midax402 is built from
apis/openapi/midax402.com/main/1.0.0/openapi.json in this repo. That copy
includes a "challenge-check" route priced at $1.00. That route no longer exists.

The live spec is at https://midax402.com/openapi.json. It lists 16 paid routes
(basic, standard, premium, market_brief, pulse, verify, attest,
authenticity-report, seller-check, and rank/1 to rank/100) and no
challenge-check.

Could you re-import the spec from that URL? Happy to fix anything on our side
that makes the import easier.

Thanks,
MIDAX402
```

(Para el formulario de contacto, el mismo texto sirve tal cual.)

## 4. Antes de enviar

- [DESPUÉS DEL MERGE 462/463] Abrir `https://midax402.com/openapi.json` y confirmar que sigue sin "challenge-check" y con 16 rutas pagas. Si el 463 cambió el número de versión, agregar una línea: "The spec version is now X."
- No prometer nada sobre la nota 47/100. Solo pedimos que lean el archivo actual.
- Firmar con un contacto: hoy MIDAX **no tiene contacto público** (la agent card solo trae `https://x.com/midax402`). Decide tú desde qué cuenta se envía.
