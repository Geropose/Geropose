# Geronimo Pose

Backend developer building LLM applications. I design the failure path
before the happy path: agents that survive provider outages, retrieval
that abstains instead of inventing, and distributed services measured
against their quality targets.

## Selected projects

**[multi-provider-agent](https://github.com/Geropose/multi-provider-agent)** —
A GAIA benchmark agent on five interchangeable LLM backends that classifies provider
failures and retries or rotates accordingly. Scores 12/20; the local scoring harness
matched the official grader exactly.

**[padel-match-analyst](https://github.com/Geropose/padel-match-analyst)** —
A LangGraph agent that answers questions about a padel match only with numbers computed
from player positions, and abstains or asks when the data cannot answer. On the test
split: 9/10 quantitative answers correct, 10/10 unanswerable questions declined.

**[grounded-faq-rag](https://github.com/Geropose/grounded-faq-rag)** —
A Spanish-language FAQ assistant with a similarity gate that rejects unsupported
questions before the LLM call. On the held-out test split, 8 of 8 out-of-domain
questions ended without an answer.

**[travel-itinerary-microservices](https://github.com/Geropose/travel-itinerary-microservices)** —
Two-region, event-driven microservices for travel itineraries, built by a team of four
(my part: platform, security and quality measurement). 7 of 12 quality targets met;
dashboard p95 of 6.6 ms at 500 requests/s.

**[n8n-growth-automation](https://github.com/Geropose/n8n-growth-automation)** —
A WhatsApp RAG agent over health-insurance policies that escalates out-of-scope
questions to a human, plus three lead-enrichment pipelines for freelance clients.
The agent ran in production with real users.

## Stack

Python · TypeScript · Node.js · FastAPI · LangGraph · LangChain · smolagents · LiteLLM ·
Ollama · Langfuse · Qdrant · Pinecone · PostgreSQL · Redis · RabbitMQ · Docker · n8n

## Contact

[LinkedIn](https://www.linkedin.com/in/geronimo-pose-76a5a617a/) ·
[pose.gero@gmail.com](mailto:pose.gero@gmail.com)
