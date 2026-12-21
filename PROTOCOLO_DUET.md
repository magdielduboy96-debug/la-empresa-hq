# PROTOCOLO DUET

Flujo oficial, fijado por Ikar el 20-dic-2026. Es el modelo que se replica idéntico en las oficinas de Robin y de Lazlow.

## 1. Quién hace qué

1. **Oden Duet mira afuera:** correos, alertas y vencimientos. Cuando hay novedades, escribe un parte corto directo a Oden.
2. **Oden recibe el parte** y mantiene al día TABLERO_MAESTRO_EMPRESA y MAPA_MAESTRO_LA_EMPRESA. **Solo Oden actualiza los mapas.** Duet no toca el tablero.
3. **Al cerrar cada bloque importante,** Oden deja una nota corta en BANDEJA con el nombre `ODEN_AAAA-MM-DD_tema_PARA-Ben10`, antes de las 6:00 AM o de las 6:00 PM.
4. **Ben 10 audita** en sus cortes de 6:00 AM y 6:00 PM (Chicago).

## 2. Formato PARTE DUET

```
PARTE DUET
Fecha y hora (Chicago):
Qué pasó:
Fuente:
Estado: COMPROBADO / NO CONSTA
Vencimientos:
```

Reglas del parte:

- Sin secretos: nunca contraseñas, llaves, tokens ni códigos.
- Si no hay novedades, no se manda nada.
- Un hecho por parte. Corto.

## 3. Escaneo de los lunes

Cada lunes, Duet revisa estas 4 páginas oficiales de Anthropic y pasa un parte solo si hay algo que cambie cómo trabaja La Empresa:

| Página | Dirección | Para qué se mira |
| --- | --- | --- |
| Claude Projects | https://code.claude.com/docs/en/claude-projects | Cambios en cómo funcionan los proyectos y las oficinas. |
| Buenas prácticas | https://code.claude.com/docs/en/best-practices | Formas de trabajar que ahorran tiempo y retrabajo. |
| Registro de cambios (changelog) | https://code.claude.com/docs/en/changelog | Qué cambió esta semana en Claude Code. |
| Modelos que se retiran y notas de versión | https://platform.claude.com/docs/en/about-claude/model-deprecations y https://platform.claude.com/docs/en/release-notes/overview | Lo que Anthropic retira y puede rompernos algo; lo nuevo de la plataforma. |

COMPROBADO el 20-dic-2026, 6:52 PM (Chicago): las 5 direcciones se abrieron una por una y cargan la página esperada, sin error ni redirección. Si una página cambia de dirección, Duet lo avisa en su parte y Oden corrige esta tabla.

Cada hallazgo del escaneo lleva fuente y fecha. Es solo lectura y propuesta: no se cambia ninguna conexión, rutina ni ajuste sin el sí de Ikar.
