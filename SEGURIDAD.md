# SEGURIDAD: ficha de custodia (M-05)

**Custodio: Oden. Corte 21-dic-2026, 12:30 AM (Chicago).**
Aquí van solo nombres y estados. Nunca valores de llaves, tokens ni contraseñas.

## Cerrado (COMPROBADO)

| Qué | Estado | Quién lo comprobó y cuándo |
| --- | --- | --- |
| 2FA de GitHub | ENCENDIDO | Ikar, 20-dic 11:51 AM |
| 2FA de Google (cuenta principal) | ENCENDIDO | Ikar, 20-dic 2:10 PM |
| 2FA de Render | ENCENDIDO | Ikar, 20-dic 2:15 PM |
| Apps OAuth de GitHub sin uso (SealKeeper, Groq Console, OpenRouter, Solana Web Faucet, GitHub CLI) | REVOCADAS | Ikar, 20-dic 2:04 PM |
| Apps OAuth de GitHub en uso (Git Credential Manager, GitHub iOS) | SE QUEDAN | Ikar, 20-dic 2:04 PM |
| Conexión Zapier→GitHub | MUERTA | Ikar, 20-dic |
| Respaldo de la Fábrica en repo privado `fabrica-latitud-gta` | HECHO | Ikar, 20-dic 9:41 AM |
| Tope de gasto de API | $40 | Ikar, 19-dic |
| Billetera MIDAX: gasto / mainnet | APAGADO / ENCENDIDO | Robin, 20-dic |
| OPENAI_API_KEY en ventas MIDAX (basic y premium) | EN USO, no cortar | Ikar, 20-dic 10:58 AM |
| Video demo MIDAX público en Drive | SE DEJA | Ikar, 20-dic |

## Pendiente de Ikar (Oden no lo toca)

| Qué | Dónde lo hace Ikar |
| --- | --- |
| 2FA de Zapier y borrar su ficha muerta de GitHub | zapier.com, en su cuenta |
| 2FA de Anthropic | claude.ai, en su cuenta |
| Revisar las instalaciones de GitHub (apps instaladas en repos) | github.com/settings/installations |
| Lista de poda de Duet (conectores heredados por asiento) | Preguntar antes a cada asiento |

## NO CONSTA (nadie lo ha comprobado)

- 2FA de TikTok y de la otra cuenta de Google.
- Tokens personales de GitHub.
- Zaps clásicos de Zapier.
- Permisos de Lina en la PC.
- Desglose del 13 % de cuota que consume Duet.

## Revisión mensual: 5 puntos

La hace Oden el primer lunes de cada mes, solo lectura. El resultado va a una
nota en BANDEJA. Lo que falte se le pasa a Ikar.

1. **2FA**: ¿sigue encendido en todas las cuentas de la lista? ¿Hay alguna cuenta nueva sin 2FA?
2. **Accesos de GitHub y Zapier**: apps OAuth, instalaciones y conexiones de Zapier. ¿Apareció algo que nadie usa?
3. **Drive**: ¿hay archivos públicos o compartidos hacia afuera que no estén en la lista "se deja"?
4. **Rutinas y conectores**: tareas programadas encendidas y conectores de Claude. ¿Hay duplicados o heredados sin dueño?
5. **Topes y llaves**: tope de API en $40; gasto del mes; llaves por nombre, ENCENDIDO o APAGADO, sin leer valores.
