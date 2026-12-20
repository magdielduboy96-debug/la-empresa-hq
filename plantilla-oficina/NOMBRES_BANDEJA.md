# NOMBRES DE BANDEJA (plantilla)

Todo recado en BANDEJA se llama así:

```
ASIENTO_AAAA-MM-DD_tema-corto_PARA-Destino
```

- **ASIENTO:** quien escribe, en mayúsculas (ODEN, LAZLOW, ROBIN, IGOR, BEN10).
- **AAAA-MM-DD:** fecha de Chicago.
- **tema-corto:** pocas palabras unidas con guiones, sin acentos raros ni espacios.
- **PARA-Destino:** a quién va (PARA-Ben10, PARA-Oden, PARA-Lazlow).

Ejemplos:

```
ODEN_2026-12-20_sede-portable_PARA-Ben10
ROBIN_2026-12-20_mapa-maestro-midax402-listo_PARA-Oden-y-Ben10
```

Reglas:

- BANDEJA es solo para recados fechados entre asientos. No es archivo ni borrador.
- Un recado que reemplaza a otro lo dice en su primera línea. El viejo se renombra con `REEMPLAZADA_` adelante; no se borra.
- Nunca secretos.
