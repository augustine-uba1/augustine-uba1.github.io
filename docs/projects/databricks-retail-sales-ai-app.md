# Databricks Retail Sales AI App

## Overview

The **Databricks Retail Sales AI App** is a portfolio project that demonstrates how a modern retail organisation could use Databricks to combine structured analytics, document retrieval, and agentic AI into one user-facing application.

The project is based on a fictional retail sales company and uses the same retail dataset across the full solution, from lakehouse modelling to Genie analytics, Vector Search retrieval, and agentic orchestration.

The aim of the project is to show how business users could ask questions such as:

- Which products are driving the most revenue?
- Which stores missed their sales targets?
- Why did sales drop in a region?
- What customer feedback explains the sales trend?
- What actions should the business take next?

---

## Why I Built This

Many organisations are trying to move beyond traditional dashboards and reports. Business users increasingly want to ask questions in natural language and receive answers that combine:

- trusted structured data;
- business rules;
- product knowledge;
- policy documents;
- customer feedback;
- and recommended actions.

This project explores how that can be achieved using Databricks-native capabilities.

It also demonstrates my ability to move from architecture thinking into practical delivery.

---

## Business Scenario

The fictional company is a retail sales business with stores, products, customers, inventory, promotions, returns, and sales targets.

Business users need to understand sales performance, identify risks, investigate product issues, and make faster commercial decisions.

Example questions include:

> Why did sales drop in Manchester stores last month?

> Which products are trending but currently low in stock?

> Which stores missed their Q1 sales target?

> Are customers complaining about products with high return rates?

> What should we do to improve sales performance in the North West?

---

## Solution Architecture

The solution follows this high-level pattern:

```text
User
  |
  v
Databricks App
  |
  v
Agent Orchestrator
  |
  |----> Genie Space
  |        - Structured analytics
  |        - Natural language to SQL
  |        - Sales, inventory, returns, targets
  |
  |----> Vector Search RAG
  |        - Product documents
  |        - Customer feedback
  |        - Sales playbooks
  |        - Retail policies
  |
  v
Final Answer
  - Business explanation
  - SQL-backed insight
  - Retrieved supporting context
  - Recommended action
```
## The design principle is simple:

| Component      | Responsibility                                         |
| -------------- | ------------------------------------------------------ |
| Databricks App | User-facing application experience                     |
| Unity Catalog  | Governance foundation for tables, views and AI assets  |
| Genie          | Natural language analytics over structured retail data |
| Vector Search  | Retrieval over product, policy and feedback knowledge  |
| RAG            | Adds business context from unstructured knowledge      |
| Agent          | Decides whether to use Genie, Vector Search, or both   |
| FastAPI        | Backend API layer for the app                          |

## Technology Stack

| Area                 | Technology                    |
| -------------------- | ----------------------------- |
| Data Platform        | Databricks                    |
| Governance           | Unity Catalog                 |
| App Layer            | Databricks Apps               |
| Backend              | Python, FastAPI               |
| Structured Analytics | Databricks AI/BI Genie        |
| Retrieval            | Databricks Vector Search      |
| AI Pattern           | RAG and agentic orchestration |
| Data Storage         | Delta tables                  |
| Source Control       | GitHub                        |
| Interface            | Web app UI                    |

## Project Phases

### Phase 1: Retail Lakehouse Foundation

Created the core retail data model using a medallion-style structure.

The lakehouse includes:

- Bronze retail source tables
- Silver transformed tables
- Gold analytics views
- AI-ready knowledge tables

The structured data supports sales, stores, products, customers, inventory, returns, promotions, and targets.

### Phase 2: FastAPI App Shell

Created the initial application shell using FastAPI.

The app includes:

- homepage layout;
- retail KPI placeholders;
- API endpoints;
- static frontend assets;
- project roadmap section;
- placeholders for Genie, RAG and agentic functionality.

This phase established the application foundation before integrating Databricks AI capabilities.

### Phase 3: Databricks App Deployment

Deployed the application to Databricks Apps.

This proved that the app could run inside the Databricks environment and later connect securely to Databricks resources.

### Phase 4: Genie Integration

Integrated Databricks Genie into the application.

This allows users to ask structured sales questions in natural language.

Example questions:

> What were the top 10 products by revenue?
> Which stores missed their sales target?
> Which product categories had the highest return rate?
> Show weekly sales trend for the last 12 weeks.
> Which promotions generated the highest uplift?

Genie handles the structured analytics part of the solution by translating business questions into SQL-backed answers.

### Phase 5: Vector Search RAG

Created a retrieval layer using Databricks Vector Search.

This supports questions that require context from unstructured or semi-structured business knowledge, such as:

- product descriptions;
- return policies;
- promotion rules;
- store operating notes;
- customer feedback;
- sales playbooks.

Example RAG questions:

> What is the return policy for damaged electronics?
> Summarise customer complaints about winter jackets.
> What does the sales playbook say about upselling accessories?
> Which product categories have common complaints about sizing?

This phase demonstrates how unstructured knowledge can be made available to AI-powered applications.

### Phase 6: Agentic Orchestration

Built an agentic process that decides which tool to use depending on the user’s question.

The agent follows this logic:

```text
Structured analytics question
  -> Use Genie

Knowledge or document question
  -> Use Vector Search RAG

Mixed business question
  -> Use both Genie and Vector Search
  ```

  Example mixed question:

> Sales for running shoes dropped in the North West last month. Explain why and recommend what we should do.

The agent can:

1. Ask Genie for sales trend by product, category and region.
1. Ask Genie for stock levels and return rates.
1. Search Vector Search for customer feedback.
1. Search product or sales playbook knowledge.
1. Combine the results into a business recommendation.

## Example User Journey

A user asks:

>> Why did running shoe sales drop in the North West last month?

The app sends the question to the agent.

The agent decides that this is a mixed question because it requires both structured analytics and business context.

The agent then:

1. Uses Genie to analyse sales performance.
1. Uses Genie to check stock levels and return rates.
1. Uses Vector Search to retrieve customer feedback.
1. Combines the results into a clear explanation.
1. Returns recommended actions.

Example final answer:

```text
Running shoe sales in the North West dropped month-on-month.

The likely drivers are:

- stock availability fell below reorder threshold in several stores;
- the previous promotion ended before the drop;
- customer feedback mentioned sizing issues for two top-selling products;
- return rates increased during the same period.

Recommended actions:

- replenish stock in affected stores;
- relaunch a targeted promotion for top products;
- review sizing guidance on product pages;
- monitor return reasons over the next two weeks.
```

## What This Project Demonstrates

This project demonstrates several capabilities that are relevant to modern data and AI leadership.

### Data Engineering
- Designing a retail lakehouse model
- Creating reusable Delta tables and views
- Structuring data for analytics and AI use cases
- Separating structured data from AI knowledge assets

### Data Architecture
- Applying medallion architecture principles
- Creating business-friendly gold views
- Designing for governance through Unity Catalog
- Supporting multiple consumption patterns from the same data foundation

### Analytics Leadership
- Enabling natural language analytics
- Designing user journeys around business questions
- Connecting KPIs to operational decisions
- Showing how AI can support commercial decision-making

### AI Development
- Building a RAG pattern using Vector Search
- Creating an agentic orchestration process
- Combining structured and unstructured context
- Designing AI experiences that support business users

### DevOps and Delivery
- Building the solution incrementally across phases
- Using GitHub for version control
- Keeping each phase testable and demonstrable
- Creating a portfolio-ready application

## Key Design Decisions

### Genie and Vector Search Should Not Compete

Genie and Vector Search solve different problems.

Genie is best for structured analytics over governed tables.

Vector Search is best for retrieving relevant context from text, policies, product knowledge, customer feedback and documents.

The agent acts as the decision layer that chooses the right tool for the question.

## Start Simple Before Going Fully Agentic

The project was intentionally built in phases.

This made it easier to prove each capability separately before combining them:

- Build the lakehouse.
- Build the app shell.
- Deploy the app.
- Add Genie.
- Add Vector Search.
- Add the agent.
- Integrate everything into the user experience.

This mirrors how I would approach delivery in a real organisation: prove the foundation first, then add more advanced AI capability.

The key is delivering value fast, and iterating though development phases.

### Use One Business Scenario End-to-End

The same retail scenario is used across the entire project.

This makes the project easier to explain and keeps the architecture coherent.

The same business data supports:

- dashboards;
- natural language analytics;
- retrieval;
- recommendations;
- and agentic decision-making.

## Screenshots

![Retail AI App Homepage](../assets/images/databricks-app-with-agentic-QandA.png)

![Retail AI App](../assets/images/databricks-app-with-agentic-QandA2.png)

![Retail AI App](../assets/images/databricks-app-with-agentic-QandA3.png)

![Databricks Genie](../assets/images/databricks-genie-chat.png)

![Databricks Genie Monitor Page](../assets/images/databricks-genie-monitoring.png)

![Vector Search](../assets/images/databricks-vector-search.png)

![Vector Search Managed Index](../assets/images/self-managed-index.png)

![FAST API docs](../assets/images/API-docs-swagger.png)

## Lessons Learned

This project helped reinforce several lessons:

- AI projects still need strong data foundations.
- Natural language analytics is only useful when the underlying data is well-modelled.
- RAG works best when source knowledge is clean, chunked and well-described.
- Agentic workflows should start with simple routing before becoming complex.
- A good AI application should explain its answer, not just return a result.
- Governance and security need to be considered from the start.

## Future Improvements

Potential future improvements include:

- Add authentication-aware user experiences.
- Add conversation history.
- Add response evaluation.
- Add answer citations from retrieved chunks.
- Add better frontend design.
- Add monitoring for AI responses.
- Add more advanced multi-agent orchestration.
- Add CI/CD deployment automation.
- Add cost controls for AI and Vector Search resources.

## Repository

[GitHub repository](https://github.com/augustine-uba1/retail-ai-lakehouse-databricks)

## Status

This is an active portfolio project and will continue to evolve as I improve the application, documentation, and AI orchestration layer.