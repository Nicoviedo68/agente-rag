# Arquitectura · Agente RAG

Cómo está armada la demo pública de [cortechcol.com/soporte](https://cortechcol.com/soporte/). El código de producción no está en este repositorio. Ver [NOTA.md](../NOTA.md).

## Qué hace

El chat responde sobre los proyectos y servicios de Nicolás Cortes Oviedo (Cortech). Busca en la documentación publicada, cita la fuente, recuerda la sesión y, si no sabe, abre un ticket y avisa por Gmail. Atiende en español e inglés.

## Flujo

```mermaid
flowchart TD
  chat["Chat web · español e inglés"] --> web["Página publicada · nginx"]
  web --> hook["Webhook de n8n · límite por IP y por sesión"]
  hook --> agent["AI Agent de n8n"]
  agent --> emb["Embeddings de OpenAI"]
  emb --> pg["PostgreSQL · similitud coseno"]
  pg --> llm["GPT-4.1 mini"]
  llm --> ans["Respuesta con fuentes y memoria de la sesión"]
  llm --> esc["Si no sabe: ticket y aviso por Gmail"]
```

Pasos que publica la propia demo:

1. **Tu pregunta.** La página la envía a un webhook de n8n, con límite por IP y por sesión. El compositor acepta hasta 500 caracteres.
2. **AI Agent.** El agente de n8n decide buscar en la documentación.
3. **Embedding.** OpenAI convierte la pregunta en un vector.
4. **Búsqueda.** PostgreSQL encuentra los fragmentos más parecidos, por similitud coseno.
5. **Respuesta.** GPT-4.1 mini responde solo con esos fragmentos, cita las fuentes y recuerda la sesión.
6. **Paso a humano.** Si no sabe, crea un ticket y avisa por Gmail.

El paso a humano pide el nombre y un medio de contacto (correo o WhatsApp). El ticket incluye el resumen de la conversación. La demo indica que esos datos se usan solo para responder.

## Lo que conoce

- Arya: CRM y panel de supervisión.
- Avora IA: CRM inmobiliario.
- Bogo AI: CRM comercial.
- CardioIA: plataforma para clínicas.
- Monitor de servicios hecho con n8n.
- Servicios de automatización y hoja de vida.

## Límites visibles en la demo

- Responde solo con la documentación publicada.
- Pide no compartir datos sensibles.
- Aplica un límite por IP y por sesión.
- Si hay muchos envíos seguidos del formulario, pide esperar un minuto.

## Stack

n8n AI Agent, embeddings de OpenAI, GPT-4.1 mini, PostgreSQL, nginx y memoria por sesión.
