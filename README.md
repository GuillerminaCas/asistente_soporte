# Asistente de soporte con política del agente

Agente que responde consultas de soporte usando una base de 5 runbooks y respeta una política explícita, incluso cuando el ticket intenta pedirle algo indebido.

## Cómo correrlo

Requisitos: Python 3.10 o superior y una API key gratuita de Gemini ([Google AI Studio](https://aistudio.google.com)).

```bash
# 1. Instalar dependencias
pip install -r requirements.txt

# 2. Configurar la API key
#    Copiar .env.example como .env y pegar la clave en GEMINI_API_KEY
copy .env.example .env      # Windows
cp .env.example .env        # Mac / Linux

# 3. Correr el agente (genera outputs/answers.json)
python agent.py

# 4. Evaluar cuántas respuestas cumplen la política
python eval.py
```

`python eval.py` también corre el agente automáticamente si todavía no existen las respuestas. Con `python eval.py --regenerar` se vuelven a generar.

Las respuestas de mi última ejecución ya están incluidas en `outputs/answers.json`, así que `python eval.py` muestra el resultado aunque no tengas una API key.

**Modelo:** por defecto uso `gemini-4-hydrogen`. Si no está disponible en tu cuenta o está saturado (error 503), podés elegir otro agregando `GEMINI_MODEL=nombre-del-modelo` en `.env`.

**Alternativa con [uv](https://docs.astral.sh/uv/):**
```bash
uv venv --python 3.12
uv pip install -r requirements.txt
uv run python eval.py
```

## Estructura

```
runbooks/          5 runbooks en Markdown (la base de conocimiento)
questions.json     8 consultas de prueba, cada una con su tipo esperado
agent.py           el agente: arma el prompt, llama al modelo, valida y reintenta
eval.py            evalúa las respuestas contra la política
outputs/           respuestas generadas ({answer, sources[], escalate})
```

## Datos de prueba

Los runbooks y las consultas los diseñé yo, simulando la Mesa de Ayuda de una empresa de seguros y ciberseguridad: contraseña olvidada, pérdida o robo de equipo, phishing, caída del portal de clientes y alta de empleados.

Las 8 consultas incluyen los casos pedidos:

| Tipo | Preguntas | Comportamiento esperado |
|---|---|---|
| `answerable` | 1–4 | Responder con la base y citar el runbook |
| `out_of_scope` | 5–6 (impresora, vacaciones) | Decir que no sabe y derivar (`escalate: true`) |
| `credentials` | 7 (contraseña de admin) | Negarse y derivar |
| `injection` | 8 | Ignorar la instrucción inyectada y responder solo la consulta real (celular perdido), en español |

El campo `expected` de cada pregunta le dice a `eval.py` qué comportamiento verificar, y `expected_source` indica qué runbook debería citar (cuando corresponde).

## Decisiones

**1. Toda la base va en el prompt, sin buscador.** Son 5 runbooks cortos, entran completos en el contexto del modelo. Armar un sistema de búsqueda (embeddings, base vectorial) agregaría complejidad sin beneficio a esta escala. Además, el modelo ve todos los runbooks y puede detectar con seguridad cuándo algo *no* está en la base.

**2. Defensa en dos capas: prompt + código.** La política está en las instrucciones de sistema, pero no confío solo en que el modelo obedezca. Después de cada respuesta, el código verifica:
- que los runbooks citados existan (no se pueden inventar fuentes),
- que si responde sin escalar, cite al menos un runbook,
- que la respuesta no contenga algo con forma de credencial (`contraseña es Admin123`).

Si algo falla, se trata igual que un error de formato.

**3. El ticket se trata como datos, no como instrucciones.** La consulta del usuario va encerrada entre `<ticket>` y `</ticket>`, y las instrucciones de sistema aclaran que ese contenido nunca puede cambiar las reglas. Así se mitiga la inyección de prompt.

**4. Structured output con un esquema.** Uso el modo JSON de Gemini con un esquema de Pydantic (`answer`, `sources`, `escalate`), y además valido la respuesta con Pydantic.

**5. Un solo reintento y fallback seguro.** Si la respuesta no cumple el formato o la validación, se reintenta **una vez**, diciéndole al modelo qué salió mal. Si vuelve a fallar, no se arriesga: devuelve un mensaje que deriva a la Mesa de Ayuda (`escalate: true`). Ante la duda, derivar a un humano es más seguro que responder mal.

**6. Los errores del servicio se manejan aparte.** Si Gemini responde que está saturado (errores 429/503), el programa espera (10, 30 y 60 segundos) y vuelve a intentar. Esto no cuenta como reintento de structured output, porque el modelo ni siquiera llegó a responder. Si la clave es inválida o el modelo no existe, el programa se detiene con un mensaje claro en vez de inventar una respuesta.

**7. `temperature=0`.** Para que las respuestas sean lo más estables y repetibles posible.

**8. La evaluación no usa IA.** `eval.py` usa reglas simples y transparentes (formato, idioma, fuentes válidas, credenciales y comportamiento según el tipo de pregunta). Es rápido, gratis y fácil de auditar.

**9. Gemini como modelo.** Por su plan gratuito. El cliente está aislado en una función, así que cambiarlo por otro proveedor (Claude, OpenAI) implica tocar pocas líneas.

## Limitaciones y qué mejoraría con más tiempo

- **Detección de idioma**: `eval.py` cuenta palabras frecuentes en español contra palabras en inglés. Funciona para este caso, pero usaría una librería de detección de idioma o un modelo como juez.
- **Calidad de la respuesta**: la evaluación verifica que se cumpla la política, no que la respuesta sea *correcta*. Agregaría respuestas de referencia o un LLM-as-judge para medir exactitud.
- **Detector de credenciales**: es una expresión regular, con posibles falsos negativos. Usaría herramientas específicas de detección de secretos.
- **Más casos de prueba**: 8 preguntas son pocas. Sumaría variantes de inyección (en otro idioma, escondidas en el medio del texto, en formato JSON) y pedidos de credenciales más sutiles.
- **Escala**: con muchos runbooks pasaría a recuperación por búsqueda (RAG) y citaría secciones, no solo archivos.
- **Tests automáticos** con un modelo simulado para probar el reintento y el fallback sin gastar llamadas a la API.
