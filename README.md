# LLM Council

Una skill de Claude que convierte una pregunta en cinco opiniones de expertos, más un veredicto final (*verdict*).

Creada por [Ole Lehmann](https://x.com/itsolelehmann). Basada en la metodología [LLM Council](https://github.com/karpathy/llm-council) de Andrej Karpathy.

Funciona en **Claude Code** y **Claude Cowork** (claude.ai).

---

## *¿Qué es GitHub?*

Piensa en GitHub como Google Drive, pero para código. En vez de compartir fotos y archivos, la gente usa GitHub para compartir código y fragmentos (*snippets*) como esta skill. Ahora mismo estás en una página de GitHub.

---

## ¿Qué es una skill?

Una skill es un conjunto pequeño de instrucciones que le das a tu IA. Piensa en ella como la descripción de un puesto para una tarea específica. Una vez instalada, la activas con una frase y Claude sabe exactamente cómo manejarla.

Esta skill en particular le enseña a Claude a organizar un "consejo" (*council*) por ti. Cuando haces una pregunta difícil o enfrentas una decisión complicada, Claude crea 5 asesores (*advisors*) distintos que piensan el tema desde un ángulo fundamentalmente diferente, se revisan entre ellos (*peer review*) y entregan una respuesta final sintetizada.

---

## Qué hace

Si le haces una pregunta a una sola IA, obtienes una sola respuesta. Puede ser excelente o puede ser mediocre (*mid*). No tienes forma de saberlo porque solo viste una perspectiva.

El consejo lo resuelve. Pasa tu pregunta por 5 asesores independientes, cada uno pensando desde un ángulo distinto. Luego revisan el trabajo de los demás. Un presidente (*chairman*) sintetiza todo en una recomendación final que te dice en qué coinciden los asesores, en qué chocan (*clash*) y qué deberías hacer realmente.

---

## Cuándo usarla

Buenas preguntas para el consejo:

- "¿Debería lanzar un taller (*workshop*) de $97 o un curso de $497?"
- "¿Cuál de estos 3 enfoques de posicionamiento (*positioning angles*) es el más fuerte?"
- "Estoy pensando en pasar de X a Y. ¿Estoy loca?"
- "Este es el texto de mi landing page. ¿Qué está débil?"
- "¿Debería contratar a una asistente virtual (*VA*) o construir primero una automatización?"

Malas preguntas para el consejo:

- "¿Cuál es la capital de Francia?" (hay una sola respuesta correcta, no se necesitan perspectivas)
- "Escríbeme un tweet" (es una tarea de creación, no una decisión)
- "Resume este artículo" (es una tarea de procesamiento, no de juicio)

El consejo brilla cuando hay incertidumbre real y el costo de equivocarse es alto. Si ya sabes la respuesta y solo quieres validación, lo más probable es que el consejo te diga cosas que no quieres oír. Esa es la idea.

---

## Cómo instalarla

### Opción 1: Marketplace de Claude Code (recomendada)

Este repo ya incluye la estructura de marketplace. En Claude Code, ejecuta:

```
/plugin marketplace add NayeliSilva2322/claude-skills-llm-council
/plugin install llm-council@claude-skills-llm-council
```

Reinicia Claude Code y ya puedes usarla. Para traer actualizaciones futuras, ejecuta `/plugin marketplace update`.

### Opción 2: Pídele a Claude que la instale por ti (sin terminal)

Abre un chat nuevo en Claude y pega esto:

> Instala esta skill de Claude por mí. El archivo SKILL.md está en este repo de GitHub: https://github.com/NayeliSilva2322/claude-skills-llm-council (ruta: plugins/llm-council/skills/llm-council/SKILL.md)
>
> Déjala lista para que pueda empezar a usarla. Guíame en lo que necesites de mí.

Claude buscará el archivo y lo pondrá en el lugar correcto. Si no puede hacerlo automáticamente (algunas configuraciones requieren subirla manualmente), te dirá exactamente en qué hacer clic.

### Opción 3: Descarga el archivo y pídele a Claude que lo configure

1. Abre [SKILL.md](./plugins/llm-council/skills/llm-council/SKILL.md) en este repo.
2. Haz clic en el botón de descarga (*download*) en la parte derecha de la vista del archivo para guardarlo en tu computadora.
3. Abre Claude y pega esto:

> Acabo de descargar un archivo llamado SKILL.md de la skill LLM Council. ¿Puedes instalarlo por mí? Guíame en dónde debo ponerlo.

Claude te guiará el resto del camino.

---

## Cómo usarla

Una vez instalada, en cualquier conversación con Claude, solo di una de estas frases (se dejan en inglés porque son los *triggers* que la skill reconoce):

- "council this"
- "run the council on [tu pregunta]"
- "pressure-test this"
- "stress-test this"
- "war room this"

Claude creará los 5 asesores, hará la revisión entre pares (*peer review*) y entregará el veredicto del presidente (*chairman*).

---

## Otras skills en este marketplace

| Plugin | Para qué sirve | Origen |
|---|---|---|
| `ontocraft` | Diseñar, planificar y validar ontologías | [Fork](https://github.com/NayeliSilva2322/ontocraft) de [florian23/ontocraft](https://github.com/florian23/ontocraft), de Florian Thiemer (licencia MIT) |

```
/plugin install ontocraft@claude-skills-llm-council
```

---

## Créditos

Esta skill fue creada por [Ole Lehmann](https://x.com/itsolelehmann). Síguelo, el hombre cocina (*the man cooks*).

La metodología está adaptada del [LLM Council](https://github.com/karpathy/llm-council) de Andrej Karpathy.

Este repo solo facilita compartirla con amigos que quieran probarla.
