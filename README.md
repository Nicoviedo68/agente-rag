<p align="center">
  <img src="assets/banner.svg" alt="Agente RAG. Responde con la documentación del portafolio, cita la fuente y escala a una persona si no basta." width="100%">
</p>

# Agente RAG

Agente de soporte de [Cortech](https://cortechcol.com) que responde sobre los proyectos y servicios de Nicolás Cortes Oviedo buscando en la documentación publicada, cita la fuente y, si no le alcanza, abre un ticket.

<p align="center">
  <a href="https://cortechcol.com/soporte/"><img alt="Estado: En producción" src="https://img.shields.io/badge/estado-En%20producci%C3%B3n-22d3ee?style=for-the-badge&amp;labelColor=040814"></a>
  <a href="https://cortechcol.com/soporte/"><img alt="Demo en vivo" src="https://img.shields.io/badge/demo-en%20vivo-a78bfa?style=for-the-badge&amp;labelColor=040814"></a>
</p>

<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-AI%20Agent-22d3ee?style=flat-square&amp;labelColor=040814">
  <img alt="OpenAI embeddings" src="https://img.shields.io/badge/OpenAI-embeddings-a78bfa?style=flat-square&amp;labelColor=040814">
  <img alt="GPT-4.1 mini" src="https://img.shields.io/badge/GPT--4.1%20mini-respuesta-22d3ee?style=flat-square&amp;labelColor=040814">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-similitud%20coseno-a78bfa?style=flat-square&amp;labelColor=040814">
  <img alt="nginx" src="https://img.shields.io/badge/nginx-demo%20publicada-22d3ee?style=flat-square&amp;labelColor=040814">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-documentaci%C3%B3n%20citada-a78bfa?style=flat-square&amp;labelColor=040814">
</p>

<p align="center">
  <img src="assets/demo.gif" alt="Demo del Agente RAG en cortechcol.com/soporte: busca en la documentación, cita fuentes, recuerda la conversación y ofrece paso a humano." width="380">
</p>

> **Código fuente privado · Showcase.** Este repositorio presenta el proyecto. El código de producción no se publica. Ver [NOTA.md](NOTA.md).

## Qué es

Asistente de IA hecho con n8n. Responde sobre los proyectos y servicios de Cortech con RAG: busca en la documentación, cita las fuentes, recuerda la conversación y pasa a una persona con ticket y aviso por Gmail.

La demo pública está en [cortechcol.com/soporte](https://cortechcol.com/soporte/). Atiende en español e inglés y solo usa la documentación publicada.

## Problema que resuelve

Quien visita el portafolio pregunta qué hace cada proyecto y qué servicios hay. Una respuesta suelta puede inventar, y contestar todo a mano no acompaña a quien escribe a cualquier hora.

El agente contesta con lo que está documentado, muestra de dónde salió la respuesta y, cuando eso no basta, deja un ticket para que Nicolás siga la conversación.

## Funcionalidades clave

- Busca en la documentación publicada.
- Cita sus fuentes.
- Recuerda la conversación, con memoria por sesión.
- Responde en español e inglés.
- Pasa a una persona si no sabe la respuesta.
- Crea un ticket y avisa por Gmail. Pide nombre y un medio de contacto (correo o WhatsApp) y adjunta el resumen del chat.
- Limita el uso por IP y por sesión.

Lo que conoce, según la propia demo:

- Arya, CRM y panel de supervisión.
- Avora IA, CRM inmobiliario.
- Bogo AI, CRM comercial.
- CardioIA, plataforma para clínicas.
- El monitor de servicios hecho con n8n.
- Servicios de automatización y hoja de vida.

## Cómo funciona

La página de soporte envía la pregunta a un webhook de n8n. El agente decide buscar, OpenAI vuelve la pregunta un vector, PostgreSQL recupera los fragmentos más parecidos y GPT-4.1 mini responde solo con eso.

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

El recorrido publicado en la demo:

1. **Tu pregunta.** La página la envía a un webhook de n8n, con límite por IP y por sesión.
2. **AI Agent.** El agente de n8n decide buscar en la documentación.
3. **Embedding.** OpenAI convierte la pregunta en un vector.
4. **Búsqueda.** PostgreSQL encuentra los fragmentos más parecidos, por similitud coseno.
5. **Respuesta.** GPT-4.1 mini responde solo con esos fragmentos, cita las fuentes y recuerda la sesión.
6. **Paso a humano.** Si no sabe, crea un ticket y avisa por Gmail.

El detalle está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

| Pieza | Papel en este agente |
| --- | --- |
| n8n AI Agent | Orquesta la conversación y decide buscar en la documentación |
| OpenAI embeddings | Convierte la pregunta en un vector |
| PostgreSQL | Recupera los fragmentos más parecidos, por similitud coseno |
| GPT-4.1 mini | Redacta la respuesta solo con esos fragmentos, cita las fuentes y recuerda la sesión |
| nginx | Front de la demo publicada |
| Memoria por sesión | Mantiene el hilo de la conversación |

## Demo en vivo

[Abrir el Agente RAG](https://cortechcol.com/soporte/)

Demo de portafolio: responde solo con la documentación publicada. No compartas datos sensibles.

## Capturas

<p align="center">
  <img src="assets/demo.gif" alt="Recorrido del chat de soporte: capacidades del agente, temas que conoce y respuestas con fuente." width="380">
</p>

El GIF muestra la demo publicada: cómo responde, qué conoce y el chat que cita la documentación.

## Autor

**Nicolás Cortes Oviedo** · Cortech

- Sitio: [cortechcol.com](https://cortechcol.com)
- LinkedIn: [nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)
- Más proyectos: [github.com/Nicoviedo68](https://github.com/Nicoviedo68)

Diseñado y construido por Nicolás Cortes Oviedo · Cortech.
