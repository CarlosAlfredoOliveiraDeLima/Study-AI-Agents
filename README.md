# AI Agents - Study Roadmap

A comprehensive study roadmap for learning AI Agents from fundamentals to production-ready systems. This roadmap is designed for progressive learning, starting with foundational LLM concepts relevant to agents and advancing through architecture, implementation, deployment, and advanced topics.

## About This Roadmap

This roadmap is part of a broader study plan on LLMs and AI. It focuses specifically on **AI Agents** — autonomous systems that use LLMs as reasoning engines to perceive, plan, act, and learn.

> **Note:** Core LLM fundamentals (transformer architecture, training pipelines, tokenization, embeddings) and general prompt engineering techniques are covered in a separate [Prompt Engineering roadmap](https://github.com/c-a-o-l/prompt-engineering). This roadmap cross-references those topics where relevant and focuses on what is unique to building agent systems.

## Roadmap Overview

| # | Section | Description |
|---|---------|-------------|
| 1 | **LLM Fundamentals (Agent Perspective)** | LLMs as reasoning engines, generation controls, model selection, and context window management — all from the agent-building perspective |
| 2 | **What Are AI Agents?** | Definitions, taxonomies (reactive, deliberative, hybrid), the agent loop, human-in-the-loop patterns, and real-world use cases |
| 3 | **Prompt Engineering for Agents** | System prompts for agents, tool-use prompting, structured output for actions, multi-turn design, and prompt templating |
| 4 | **Tools / Actions** | Tool design principles, categories, selection and routing, Model Context Protocol (MCP), and building custom MCP servers |
| 5 | **Agent Memory** | Memory types (short-term, long-term, episodic, semantic, procedural), storage backends, memory operations, RAG as memory, and multi-agent memory |
| 6 | **Agent Planning and Reasoning** | Planning strategies, reasoning patterns (ReAct, Plan-and-Execute, Reflexion), goal management, and world models |
| 7 | **Agent Architecture** | Single-agent and multi-agent architectures, communication and coordination patterns, common architecture patterns, state management, and workflow orchestration |
| 8 | **Building Agents** | Building from scratch, native function calling (OpenAI, Anthropic, Google), frameworks (LangChain, CrewAI, AutoGen, Claude Agent SDK, etc.), and working with APIs/SDKs |
| 9 | **Agent Evaluation and Testing** | Metrics, testing strategies, benchmarks (SWE-bench, WebArena, GAIA), evaluation frameworks, observability tools, and debugging |
| 10 | **Security, Safety, and Ethics** | Agent security, prompt injection defenses, tool safety, data privacy, compliance, and responsible AI practices |
| 11 | **Agent Deployment and Production** | Deployment architectures, scalability, fault tolerance, cost management, monitoring, and observability |
| 12 | **Advanced Topics** | Agentic RAG, code generation agents, knowledge graphs, agent-to-agent protocols (A2A), autonomous agents, browser/computer use agents, and multimodal agents |
| 13 | **Real-World Projects** | 10 hands-on projects covering conversational assistants, RAG agents, multi-agent systems, MCP servers, code review agents, and more |

## How to Use This Roadmap

1. **Follow the order** — sections build on each other progressively
2. **Read the full table of contents** — see [`roadmap - table of contents.md`](roadmap%20-%20table%20of%20contents.md) for the detailed breakdown of every topic and sub-topic
3. **Build as you learn** — Section 13 provides hands-on projects, but you should experiment with code throughout
4. **Cross-reference** — topics marked with cross-reference notes connect to the Prompt Engineering roadmap

## Key Frameworks and Tools Covered

| Category | Tools |
|----------|-------|
| **Agent Frameworks** | LangChain, LangGraph, CrewAI, AutoGen/AG2, Claude Agent SDK, OpenAI Agents SDK, LlamaIndex, Haystack, Smolagents, Pydantic AI, Mastra, Semantic Kernel |
| **LLM Providers** | OpenAI, Anthropic, Google, Meta (Llama), Mistral |
| **Vector Databases** | Pinecone, Weaviate, ChromaDB, Qdrant, pgvector |
| **Observability** | LangSmith, LangFuse, Helicone, OpenLLMetry, Weights & Biases, Braintrust |
| **Evaluation** | DeepEval, Ragas, SWE-bench, WebArena, GAIA, AgentBench |
| **Protocols** | Model Context Protocol (MCP), Agent2Agent (A2A) |

## Prerequisites

- Basic programming knowledge (Python recommended)
- Familiarity with REST APIs
- Understanding of LLM fundamentals (or study the Prompt Engineering roadmap first)

## Status

This roadmap is a **living document** — it will be updated as the AI Agents ecosystem evolves and as new tools, frameworks, and best practices emerge.

---

> Built as part of a personal study journey into LLMs and AI Agents.
