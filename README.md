# <Geronimo Pose>

Final-year Systems Engineering student (UNICEN, Argentina). I build LLM applications
and the backend systems that hold them up.

Most of my work is about the same thing: making non-deterministic systems behave
predictably. Agents that keep running when the provider fails, retrieval that refuses
to answer instead of inventing a price, pipelines that don't pay twice for work they
already did.

## Selected projects

**[multi-provider-agent](https://github.com/Geropose/multi-provider-agent)** —
A GAIA benchmark agent running on five interchangeable LLM backends, with a retry layer
that classifies provider failures by what actually fixes them. Scores 12/20; the local
scoring harness predicted the official grader exactly.

**[n8n-growth-automation](https://github.com/Geropose/n8n-growth-automation)** —
Four automation systems delivered to freelance clients, including a WhatsApp RAG agent
over insurance policies that ran in production. ~99 KB of hand-written JavaScript for
the parts no-code tools don't cover.

**[grounded-faq-rag](https://github.com/Geropose/grounded-faq-rag)** —
A closed-domain RAG assistant in Spanish that abstains before calling the LLM when no
retrieved chunk clears the similarity threshold. Hallucinated prices are impossible by
construction, not unlikely.

**[deferred-pricing-engine](https://github.com/Geropose/deferred-pricing-engine)** —
Pricing logic migrated from a legacy desktop ERP to scheduled SQL Server stored
procedures. Published as an anonymized case study, including a catalogue of the 26
defects I found auditing my own code.

**[NGO-Volunteer-Management](https://github.com/Geropose/NGO-Volunteer-Management)** —
Laravel + PostgreSQL case-management system built solo for a pediatric oncology NGO and
deployed. Entity inheritance over a shared `persona` table, PostgreSQL views as read
models.

## Stack

Python · FastAPI · LangChain · smolagents · Qdrant / Pinecone · PostgreSQL · SQL Server ·
TypeScript · Laravel · n8n · Docker

## Now

Finishing my degree (mid-2027). Working through agent frameworks, RAG evaluation and
LLM observability. 
Open to AI Engineer and backend roles.

<!--
**Geropose/Geropose** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
