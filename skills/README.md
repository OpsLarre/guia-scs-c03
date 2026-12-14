# 🤖 Coach SCS-C03: un skill para practicar con IA

El **coach SCS-C03** convierte a tu asistente de IA en un entrenador que **te cuestiona**: te plantea casos reales originales de los 6 dominios, te obliga a justificar cada decisión con el método de 6 pasos, hace de abogado del diablo y lleva un registro de tus errores. Es la [metodología](../metodologia/README.md) del repositorio, lista para usar.

> No genera ni "recuerda" preguntas reales del examen: todo son escenarios originales para practicar conceptos. Igual que con cualquier IA, **confirma en la documentación oficial** los datos que vayas a usar.

## Qué puede hacer

| Modo | Para qué sirve | Ejemplo de pedido |
|---|---|---|
| Caso real | Resolver un escenario con el método de 6 pasos y ser cuestionado | "dame un caso de KMS" |
| Defensa | Atacar el razonamiento de una pregunta que ya respondiste | "cuestióname la P61" |
| Cambia la restricción | Ver cómo cambia la respuesta si cambias una condición | "cambia la restricción" |
| Diagnóstico | 12 preguntas rápidas para encontrar tus dominios débiles | "diagnóstico" |
| Concepto | Explicar un tema con una analogía y comprobarlo con un mini caso | "explícame RCP vs SCP" |
| Simulacro | N preguntas seguidas, sin feedback hasta el final, con puntaje por dominio | "simulacro de 10" |
| Repaso de errores | Volver sobre tus errores de la sesión | "repasemos mis errores" |

## Cómo instalarlo

### En Claude (claude.ai o la app de escritorio)

1. Descarga la carpeta [`scs-c03-coach`](scs-c03-coach/) (con su archivo `SKILL.md` dentro) y comprímela en un **ZIP**. El nombre de la carpeta debe ser `scs-c03-coach`.
2. Asegúrate de tener activadas la ejecución de código y la creación de archivos en la configuración de Claude.
3. Sube el ZIP desde la sección de skills (según tu versión: **Plugins → Add → Upload plugin**, o **Customize → Skills → + → Upload a skill**). Revisa la [guía oficial de skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) si el menú cambió.
4. Abre un chat nuevo y escribe: *"Quiero practicar para el SCS-C03"*.

### En Claude Code

Copia la carpeta a `~/.claude/skills/scs-c03-coach/` (o a `.claude/skills/` dentro de un proyecto) y pide: *"usa el coach SCS-C03, dame un caso de IAM"*.

### En otras IAs (ChatGPT, Gemini, etc.)

Abre [`prompt-coach-scs-c03.md`](prompt-coach-scs-c03.md), copia todo el texto debajo de la línea indicada y pégalo como primer mensaje de un chat nuevo (o en las instrucciones personalizadas o el "Gem"/"GPT" que crees).

## Cómo sacarle provecho

- **Comprométete antes de ver la solución.** El coach no te la da hasta que elijas y justifiques.
- **Pide que te cuestione aunque aciertes.** Una buena respuesta con una mala justificación es un error.
- **Combínalo con las [100 preguntas](../preguntas/README.md):** resuelve una, y luego pide "cuestióname la P__" o "cambia la restricción".
- **Cierra cada sesión con el resumen** y pasa los errores a tu [cuaderno](../metodologia/README.md#5-cuaderno-de-errores).

---

[⬅️ Volver al índice](../README.md)
