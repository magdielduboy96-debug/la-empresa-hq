# distribucion-midax402 · paquete para que la gente encuentre MIDAX402

Armado el 21-dic-2026 (madrugada, Chicago) a pedido de Ikar. **Nada de esto se publicó ni se envió.** Todo es borrador para que Ikar lo ejecute a mano.

## Qué hay

| Archivo | Qué es |
|---|---|
| `01_ficha-mcp-v1.2.0.md` | server.json v1.2.0 para el registro oficial de MCP + cómo se publica |
| `02_jentic-reindex.md` | Pedido corto (inglés) para que Jentic vuelva a leer openapi.json y quite el "challenge-check $1.00" |
| `03_pr-x402-third-party-extensions.md` | Línea exacta + descripción del PR para entrar en la lista oficial de la Fundación x402 |
| `04_textos-comunidad.md` | Show HN, respuesta para la comunidad x402, post para la comunidad MCP, mensaje de 5 líneas |
| `FUENTES.md` | De dónde sale cada cifra y cada frase, con fecha y estado |

## Prerequisito (no empezar sin esto)

- [ ] **PRs 462 y 463 mergeados y desplegados**, con tu sí.
- [ ] Ben 10 pidió 4 cambios al /faq del 462 antes del merge (Q1, Q3, Q6, Q9). Que estén hechos.
- [ ] Decidido el pie de misión ("anyone can recompute it") y las frases de la portada (ver "Choques" abajo).

## Orden de ejecución (20 minutos)

1. **(2 min) Mirar que todo esté vivo.** En el navegador abre `https://midax402.com/openapi.json` y busca (Ctrl+F) `challenge-check`: no debe aparecer. Abre `https://midax402.com/faq`: debe cargar. Si algo falla, para aquí.
2. **(6 min) Ficha MCP v1.2.0.** Dónde: tu terminal, en una carpeta vacía. Qué se pega: el `server.json` de `01_…`, sección 2. Luego `mcp-publisher login http …` con la llave privada de julio y `mcp-publisher publish`. Comprueba con el `curl` del paso 5 de ese archivo. Si no tienes la llave, salta este paso y pásaselo a Igor.
3. **(3 min) Jentic.** Dónde: `https://github.com/jentic/jentic-public-apis/issues` → New issue (o `https://jentic.com/contact`). Qué se pega: título y cuerpo de `02_…`, sección 3.
4. **(5 min) PR a la Fundación x402.** Dónde: `https://github.com/x402-foundation/x402/blob/main/docs/dev-tools/third-party-extensions.md` → lápiz "Edit" (GitHub crea el fork y la rama). Qué se pega: la fila de `03_…`, sección 3, **al final** de la tabla "Third-party utilities". Título y descripción del PR: secciones 2 y 4.
5. **(4 min) Show HN.** Dónde: `https://news.ycombinator.com/submit`. Qué se pega: título + URL `https://midax402.com`; después, el primer comentario de `04_…`, sección A. Quédate cerca la primera hora para contestar preguntas.
6. **(después, sin apuro)** Textos B, C y D de `04_…`: solo cuando haya una conversación donde encajen. Nunca en masa.

Al terminar, anota en BANDEJA qué se publicó y a qué hora. Para medir si trae caja, usa la plantilla `caja/envios_ingresos.csv` (y `ENVIOS_E_INGRESOS.md` en la raíz) de este repo.

## Choques encontrados con el PR 461 (firma pública verificable, evidencia como hash)

1. **`/registry` en vivo todavía muestra "We verify x402 services, we sign the verdict, and anyone can recompute it."** Con el 461, el registro público solo trae el hash de la evidencia; nadie puede recalcular desde ahí sin la evidencia. Es la decisión 1c que Ben 10 te dejó pendiente (3 opciones; la recomendada: "…and anyone can verify the signature."). VERIFICADO 21-dic.
2. **Portada:** Igor (BANDEJA, 12:59 AM) dice que la versión HTML de la portada sigue sirviendo 3 frases que suenan a "la evidencia viaja pública" ("Sign the verdict with its evidence", "the evidence ships with it", "carries its evidence inline"). Mi herramienta leyó otra variante de la portada y no las vio: NO CONSTA por mí, pero Igor las vio.
3. **`/registry` en vivo también dice "this stays verifiable even if MIDAX disappears."** Ben 10 lo marcó como promesa de más (solo vale si el lector ya guardó copia del registro). VERIFICADO 21-dic por el verificador.
4. **Ninguno de los textos de este paquete** usa esas frases. Pero el Show HN y el PR de la Fundación llevan gente a esas páginas. **Recomendación:** corregir 1, 2 y 3 antes de los pasos 4 y 5.

## Lo que este paquete NO hace

- No toca el repo de MIDAX402, ni el de la Fábrica, ni cuentas.
- No publica, no envía, no abre PRs ni issues.
- No promete ventas: entrar a la lista de la Fundación puede tardar o no pasar (hay 8 PR esperando).
