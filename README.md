# Oralito — Public Case Study

**An AI-powered SaaS platform for communication and public-speaking development.**

> This repository is a public case study. The production source code, internal
> architecture, user data, business metrics and proprietary implementation
> details are private and are not included.

---

## Overview

Oralito is a software-as-a-service product that uses Artificial Intelligence to
help people practice and improve their oral communication. This repository
documents, at a high level, the product and my role in building it — without
exposing any private implementation.

## The problem

Developing strong oral communication is hard to do alone. Structured practice,
consistent repetition, and useful feedback are difficult to organize, and most
people lack an accessible way to rehearse and improve over time. Oralito focuses
on making that kind of practice approachable.

## The product

Oralito is an AI-powered SaaS platform focused on communication and
public-speaking development. It is delivered as a web application and is
currently **in production, serving real users**. The product combines a
full-stack web experience with AI capabilities to support structured practice.

## My role

I am a **co-founder and full-stack developer** of Oralito. My involvement spans:

- Full-stack development of the product.
- Participation in technical decisions.
- Contribution to the product's ongoing evolution.
- Participation in marketing, presentations, and positioning.
- Representing the product alongside the other founders.

## Contributions

At a high level, my contributions include:

- Building product features end to end.
- Developing user interfaces.
- Integrating the frontend, backend, and AI capabilities.
- Maintaining the production environment.
- Collaborating on product decisions.
- Analyzing user needs and translating them into functionality.
- Presenting and representing the product.

## What I built

- **Speech-analysis engine** — ASR with word-level timing and energy-based pause
  detection, wired into the training and improvisation flows.
- **RAG pipeline** — LangChain, embeddings, Chroma and FAISS over a proprietary
  corpus, fed by a crawling and PDF-processing pipeline, with the vector index
  running inside the production container.
- **LLM client** — multi-provider (OpenAI-compatible, Azure OpenAI, Ollama), JSON
  output with tolerant extraction, and a time budget per call covered by tests.
- **LGPD compliance** — terms, consent, account deletion and hardening, with
  end-to-end tests over those flows.
- **CI** — GitHub Actions running tests on every push and pull request, and Docker
  images built and published automatically.

I co-lead the end-to-end build with the other founders; the items above are the
parts I built.

## Stack

Python · FastAPI · SQLAlchemy · React (JavaScript) · PostgreSQL · MongoDB · Redis ·
LangChain · Chroma · FAISS · Docker Compose · Nginx · Caddy · GitHub Actions · Linux VPS

Only publicly known technologies are listed. Source code, internal architecture,
user data and business metrics stay private.

## Challenges and learnings

- Building and shipping a real product, not just prototypes.
- Balancing technical decisions with user experience.
- Evolving software that is already live in production.
- Collaborating closely with co-founders across disciplines.
- Taking privacy and security seriously by default.
- Turning business requirements into working features.
- Continuous maintenance and improvement.

## Privacy notice

This repository is a public case study. The production source code, internal
architecture, user data, business metrics and proprietary implementation details
are private and are not included.

## Screenshots

Screenshots are **not** included by default. Before any image is added, it must
be reviewed to ensure it contains no personal data, no internal metrics, and no
strategic information, and that the interface is cleared for public display. See
[`assets/README.md`](assets/README.md).

## Documentation

- [Product overview](docs/product-overview.md)
- [My contributions](docs/my-contributions.md)
- [Technical learnings](docs/technical-learnings.md)
