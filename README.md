<picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/josepise/josepise/main/portada-movil.gif">
  <img src="./portada.gif" width="100%" alt="José Pineda · AI Engineer · Granada, España. Tres agentes colaboran frente a la Alhambra. Google ADK, LangChain, LangGraph, Langfuse, MCP, A2A, Google Cloud, Vertex AI, Gemini, OpenAI y Claude.">
</picture>

En **Cívica** desarrollo agentes de IA y herramientas para seguir sus decisiones paso a paso. Cuando algo falla, quiero saber qué datos consultó el agente y por qué actuó así.

## ¿Cómo sabe un agente que le falta información?

Le preguntas si un mueble cabe en un hueco de **80 cm**. Encuentra la ficha correcta, pero solo aparecen el alto y el fondo. ¿Se da cuenta de que le falta el ancho?

En mi TFM en la Universidad de Granada desarrollé un sistema de **RAG autocorrectivo** que comprueba si hay datos suficientes para responder y puede reformular la búsqueda. Para evaluarlo, combiné cuatro arquitecturas de agentes con tres estrategias de recuperación.

[Ver el proyecto](https://github.com/josepise/tfm-rag-autocorrectivo-agentico) · [Lógica de autocorrección](https://github.com/josepise/tfm-rag-autocorrectivo-agentico/blob/main/src/tfm_rag/rag/self_correcting.py#L69) · [Diseño experimental](https://github.com/josepise/tfm-rag-autocorrectivo-agentico/blob/main/PREREGISTRATION.md)

## Otros proyectos

- **[De ecuaciones a simulaciones](https://github.com/josepise/TFG-Modelos-Continuos)**. Creé una aplicación que convierte ecuaciones diferenciales en programas de Python, C++ o Java y muestra cómo evoluciona el sistema.
- **[Ponderación de variables](https://github.com/josepise/MH-P1/blob/main/FUENTES/src/main.cpp)**. Implementé en C++ dos formas de ajustar el peso de cada variable en un clasificador por vecino más cercano. Comparé un algoritmo voraz con uno de búsqueda local.
