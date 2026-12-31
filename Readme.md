# AI Engineer Roadmap: 12 Weeks with YouTube

For Harsh · 31 December 2026

Rule: spend about 30% of your time watching and 70% writing code. Tick a topic only when you can use it without copying. Where no link is given, search YouTube for the words in quotes.

## Weeks 1–2: Python backend

Watch: [Corey Schafer Python playlist](https://www.youtube.com/playlist?list=PL-osiE80TeTt2d9bfVyTiXJA-UTHn6WwU) (skip what you know), [Pydantic](https://youtu.be/M81pfi64eeM), [AsyncIO](https://youtu.be/oAkLSJNr5zY), FastAPI Tutorials on [Corey Schafer’s channel](https://www.youtube.com/schafer5), [Git and GitHub](https://www.youtube.com/watch?v=RGOj5yH7evk).

- [ ] Functions, classes, type hints
- [ ] Virtual environments and packages
- [ ] Exceptions and logging
- [ ] async / await
- [ ] Pydantic
- [ ] FastAPI routes, validation, errors, auth
- [ ] REST API design
- [ ] PostgreSQL: joins, indexes, transactions (“PostgreSQL full course freeCodeCamp”)
- [ ] Testing with pytest (in the FastAPI series)
- [ ] Git and GitHub
- [ ] Linux command line (“Linux command line freeCodeCamp”)

## Week 3: LLM basics and APIs

Watch: [Karpathy, Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI). For API features, search “function calling structured output Python”.

- [ ] Tokens and context window
- [ ] Temperature and sampling
- [ ] System, user and few-shot prompts
- [ ] Context engineering
- [ ] Structured output and streaming
- [ ] Tool calling
- [ ] Rate limits, retries, cost
- [ ] ML basics: training vs inference, overfitting, precision and recall (“StatQuest machine learning”)
- [ ] Open models with Hugging Face and Ollama (“Ollama Hugging Face tutorial”)

## Weeks 4–6: RAG

Watch: [LangChain RAG From Scratch](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x), then [Production RAG, freeCodeCamp](https://youtu.be/mHxLXzYjQRE).

- [ ] Embeddings and cosine similarity
- [ ] Parsing, cleaning, OCR for scanned files
- [ ] Chunking
- [ ] pgvector (“pgvector tutorial”)
- [ ] BM25 and hybrid search
- [ ] Metadata filtering
- [ ] Reranking
- [ ] Citations and “I don’t know” answers
- [ ] Multimodal basics: images and tables

## Weeks 7–8: Evals

Watch: [LLM Evals full course](https://www.youtube.com/watch?v=A2gBfB4FsWM). In Hindi: “CampusX LLM evaluation”.

- [ ] Test sets with known answers
- [ ] recall@k and MRR
- [ ] Correctness and faithfulness
- [ ] LLM as judge, and checking the judge
- [ ] Regression testing
- [ ] Error analysis

## Weeks 9–10: Agents

Watch: [CampusX Agentic AI using LangGraph](https://www.youtube.com/playlist?list=PLKnIA16_RmvYsvB8qkUQuJmJNuiCUJFPL) (Hindi), then “CampusX MCP Trilogy”.

- [ ] Agent loop, written by hand first
- [ ] Tool design
- [ ] LangGraph state, nodes, edges
- [ ] Short and long term memory
- [ ] MCP
- [ ] Human approval
- [ ] Step limits, retries, guardrails
- [ ] Prompt injection (“prompt injection explained”)

## Weeks 11–12: Production

Watch: [TechWorld with Nana Docker playlist](https://www.youtube.com/playlist?list=PLy7NrYWoggjwPggqtFsI_zMAwvG0SqYCb), [GitHub Actions](https://www.youtube.com/watch?v=R8_veQiYBjI).

- [ ] Docker
- [ ] CI/CD
- [ ] One cloud (“deploy FastAPI on AWS” or Azure)
- [ ] Redis caching and background jobs (“FastAPI Redis Celery”)
- [ ] Logging and tracing (“Langfuse tutorial”)
- [ ] Latency and cost
- [ ] API keys, personal data, security
- [ ] Fine-tuning and LoRA, concepts only (“LoRA explained”)

## Alongside, every week

- [ ] DSA: arrays, hashing, trees, graphs, recursion, DP, tries (“Striver DSA sheet”)
- [ ] System design: APIs, databases, caching, queues, scaling (“Gaurav Sen system design”)
- [ ] LLM system design: design a support bot or document search out loud

## Job proof

- [ ] Project 1: RAG app, deployed, with eval scores (live by week 7)
- [ ] Project 2: agent with 3–4 tools and failure handling
- [ ] README for each: problem, design, numbers, limits
- [ ] Resume updated with both projects
- [ ] Start applying in week 7
- [ ] 3 mock interviews
