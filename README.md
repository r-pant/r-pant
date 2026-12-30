# Hi, I'm Rohit

### I build AI systems that work beyond the demo.

I take an unclear business problem through to a system people can use, measure and trust in production. I lead AI engineering and stay hands-on, from architecture to adoption.

[Portfolio](https://r-pant.github.io/) · [LinkedIn](https://linkedin.com/in/r-pant)

| 30+ bugs a day | 60 → 20 minutes | 70+ engineers |
| :--- | :--- | :--- |
| handled by a coding agent, with more than 60% of its pull requests merged after review | approximate time to complete a request, for 500+ staff using a knowledge assistant | using shared developer agents across seven repositories |

## How one of them works

```mermaid
flowchart LR
    A[Bug assigned] --> B[Agent works<br/>on a fix] --> C[Draft pull<br/>request] --> D{Engineer<br/>decides}
    D -->|approves| E[Merged]
    D -->|declines| F[Not merged]
```

The agent stops at a draft. Generating code was never the goal by itself: the output had to be a change an engineer could review, in the place where teams already review code.

## Selected work

**From an assigned bug to a reviewed pull request**<br>
A coding agent that drafts the fix, so engineers start from a proposed change and still decide what gets merged.<br>
`GitHub Copilot SDK` `Agent workflows` `Human review`

**One question across fragmented knowledge**<br>
A single question replaces separate searches through documents, knowledge articles and incident records. Recurring checks against questions with known answers track its accuracy.<br>
`RAG` `Golden datasets` `LLM evaluation`

**Reusable agents for work across repositories**<br>
A platform of developer agents that share the same context: 250+ knowledge assets and 110+ APIs.<br>
`LangGraph` `Multi-agent orchestration` `RAG`

[Read the case studies →](https://r-pant.github.io/#work)

<sub>These are anonymized descriptions of professional work. Client names and confidential details are left out.</sub>

## Building in the open

**[Knowledge search with an evaluation gate](https://github.com/r-pant/knowledge-search-evals)** searches documents, tickets and code history at once, answers with sources, and blocks changes that make search worse. It is an independent project, built from scratch on public or synthetic data.

**[Complaint triage](https://github.com/r-pant/complaint-triage)** sorts consumer complaints by topic and sends the uncertain ones to a person. On 24,000 real public complaints it routed about half without review, and 96% of those were right. It is also an independent project, built on public data.

**[Sales Intelligence Engine](https://github.com/r-pant/Sales_intelligence_engine)** asks whether a discount is a real deal or a temporary markdown. The first piece is a small command-line deal scorer, run on synthetic data. It is an early work in progress.

## How I work

1. **Find the actual friction** before choosing a model or a framework.
2. **Design for the conditions:** latency, reliability, security, cost, and where a person stays in control.
3. **Build with the team,** so others can run the system without me.
4. **Measure what changed,** not only how good the answers sound.

## Tools I reach for

| Area | Tools |
| :--- | :--- |
| **Agents and retrieval** | LangGraph, LangChain, GitHub Copilot SDK, MCP, RAG, vector search |
| **Engineering** | Python, SQL, FastAPI, REST APIs, Playwright |
| **Data** | PostgreSQL, pgvector, Redis, Weaviate |
| **Evaluation and operations** | Ragas, Langfuse, CI/CD, Docker, Azure, AWS |
