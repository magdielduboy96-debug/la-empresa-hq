# 01 · Ficha MCP v1.2.0 (registro oficial de MCP)

**Versión 1.2.0:** es la versión real siguiente según Robin (dato que trajo Ikar el 21-dic-2026 a la 1:44 AM). Reemplaza a la 1.0.1 que proponía este paquete.

**Para qué sirve (Ikar):** hoy la ficha oficial de MIDAX en el registro de MCP dice lo de julio ("business intelligence on Base"). Esta versión 1.2.0 dice lo que el servicio es hoy: verificación de servicios x402, con veredictos firmados, en las 3 redes. Es lo primero que lee un cliente MCP que nos encuentra.

**Estado:** BORRADOR. No se publicó nada. Publicar es acto de Ikar.

---

## 1. Lo que dice hoy la ficha (VERIFICADO 21-dic-2026)

Fuente: `https://registry.modelcontextprotocol.io/v0/servers?search=midax402`

- name: `com.midax402/mcp`
- version: `1.0.0`, publicada el `2026-07-17T19:13:11Z`, sin cambios desde entonces
- description: `Pay-per-query x402 business intelligence on Base, settled in USDC via the native 402 payment flow.`
- remote: `streamable-http` → `https://mcp.midax402.com/mcp`
- websiteUrl: `https://midax402.com`

## 2. server.json propuesto (v1.2.0)

Formato oficial: schema `2025-12-11` (el mismo que usa la ficha actual). Reglas del schema (VERIFICADO): `name`, `description` y `version` son obligatorios; `description` y `title` tienen un máximo de 100 caracteres.

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "com.midax402/mcp",
  "title": "MIDAX402",
  "description": "Independent verification for x402 services: signed, dated verdicts. USDC on Base, Algorand, Solana.",
  "version": "1.2.0",
  "repository": {
    "url": "https://github.com/magdielduboy96-debug/MIdax402",
    "source": "github"
  },
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://mcp.midax402.com/mcp"
    }
  ],
  "websiteUrl": "https://midax402.com"
}
```

- La descripción tiene **99 caracteres** (el límite es 100).
- Abre con la misma frase de la portada y del JSON-LD: "Independent verification for x402 services".
- Nombra las 3 redes que publican la portada, llms.txt y openapi.json: Base, Algorand y Solana.
- No dice "seguro", no dice "evidencia pública", no dice "anyone can recompute".
- `repository` y `remotes` se dejan **iguales** a la ficha actual. No se agregó nada nuevo.

**Alternativa más corta (96 caracteres), por si prefieres nombrar la firma y no las redes:**
`Independent x402 conformance checks with EIP-712-signed verdicts. Pay per call in USDC via x402.`

## 3. Cómo se publica (comando oficial, NO ejecutado)

La ficha usa el nombre `com.midax402/...`, así que se publica con **autenticación por dominio**. En midax402.com ya existe el archivo público `/.well-known/mcp-registry-auth` (VERIFICADO 21-dic: existe, empieza con `v=MCPv1` y la llave es `ed25519`). O sea, la v1.0.0 se publicó con el método HTTP.

Pasos (de la documentación oficial, modelcontextprotocol.io/registry):

1. Instalar la herramienta oficial (una vez):
   ```bash
   brew install mcp-publisher
   # o el binario de github.com/modelcontextprotocol/registry/releases
   mcp-publisher --help
   ```
2. Poner el `server.json` de arriba en una carpeta vacía de tu computadora (no hace falta tocar el repo de MIDAX).
3. Iniciar sesión con la **misma llave privada ed25519** con la que se publicó la v1.0.0:
   ```bash
   MY_DOMAIN="midax402.com"
   PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')"
   mcp-publisher login http --domain "${MY_DOMAIN}" --private-key "${PRIVATE_KEY}"
   ```
   - `key.pem` = el archivo de llave privada de julio. **Dónde está: NO CONSTA.** No lo pegues en ningún chat ni en este repo.
   - Si esa llave se perdió: hay que generar una nueva y cambiar el archivo `/.well-known/mcp-registry-auth` del sitio. Eso toca el repo de MIDAX → es trabajo de Igor con tu sí, no de este paquete. (Otra vía oficial: registro TXT en el DNS con `mcp-publisher login dns`.)
4. Publicar:
   ```bash
   mcp-publisher publish
   ```
5. Comprobar:
   ```bash
   curl "https://registry.modelcontextprotocol.io/v0/servers?search=midax402"
   ```
   Debe salir `"version": "1.2.0"` y la descripción nueva con `"isLatest": true`.

## 4. Antes de publicar (prerequisitos)

- [DESPUÉS DEL MERGE 462/463] Si el PR 463 cambia algo de la ficha o del MCP, ajustar este server.json a lo que el 463 deje servido. **Qué trae el PR 463: NO CONSTA** (no aparece en BANDEJA al 21-dic 07:15Z).
- El MCP en vivo (`https://mcp.midax402.com/mcp`) solo acepta POST; nadie lo llamó esta noche. Que conteste: NO CONSTA. Conviene que Igor confirme que responde antes de publicar.
- Que el repositorio de GitHub sea público: NO CONSTA (no se abrió; prohibido en este encargo). Se deja igual que en la ficha actual.
