---
id: 001
title: Create initial project constitution
stage: constitution
date: 2025-11-28
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: user
command: /sp.constitution
labels: ["constitution", "hackathon", "initial-setup", "governance", "principles"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - N/A (constitution document, no executable tests)
---

## Prompt

User invoked `/sp.constitution` command to create the initial project constitution for the Physical AI & Humanoid Robotics Textbook hackathon project.

**Context from conversation:**
- Hackathon requirements analyzed (13-week curriculum, 4 modules: ROS 2, Gazebo/Unity, NVIDIA Isaac, VLA)
- Architecture requirements identified:
  - Button-based UI (Personalize, Translate, Summary) at page start
  - Multi-language translation (Russian, Chinese, German, Spanish, Urdu)
  - Page-level personalization (not chapter-level)
  - Software/Hardware background signup questions
  - Neon Serverless Postgres database
  - Free-tier infrastructure ($0/month hosting)
- OLIVIA agent specification (RAG, conversation memory, adaptive teaching)
- Reference: ai-native book UI pattern

**User instruction:** "after all you your understanding we can write Prokect constitution and soo on OK"

## Response snapshot

Created comprehensive constitution (v1.0.0) with 7 core principles:

**I. Educational Excellence First**
- Technical accuracy and pedagogical effectiveness mandatory
- Multi-language support (5 languages)
- 13-week curriculum structure defined
- WCAG 2.1 AA accessibility compliance

**II. AI-Native Learning (OLIVIA Agent)**
- ChatKit sidebar agent with text-selection Q&A
- 4-level RAG priority (highlighted text → page → chapter → book)
- Conversation memory (last 7 messages prioritized)
- Adaptive teaching (detects confusion, adjusts pace)
- User profile awareness (software/hardware background)

**III. Authentication-Gated Personalization**
- Better Auth with OAuth (Google, GitHub, Discord)
- Signup questions: Software background, Hardware experience
- Mandatory login for: OLIVIA agent, Personalized content, Translations
- Anonymous access: Original and Summary views
- JWT tokens (30-min access, 7-day refresh)

**IV. Free-Tier Infrastructure (NON-NEGOTIABLE)**
- GitHub Pages (frontend, FREE)
- Qdrant Cloud (100K vectors, FREE)
- Neon Serverless Postgres (0.5GB, FREE)
- Railway.app (500 hrs/month, FREE)
- Total hosting: $0/month (excluding OpenAI API usage)

**V. Page-Level Granularity**
- Buttons at page start (Personalize, Translate, Summary)
- Summaries pre-generated during build
- Personalized content on-demand, cached per user per page
- Translations on-demand, cached per page per language
- Performance targets defined (< 200ms to < 5s depending on operation)

**VI. Test-First Development (NON-NEGOTIABLE)**
- TDD strictly enforced (Red-Green-Refactor cycle)
- Write tests FIRST, get user approval, tests fail, then implement
- Integration tests for: Auth, RAG, OLIVIA, Translation, Personalization
- E2E tests for: Text-selection Q&A, Button interactions, Language switching

**VII. Reusable Intelligence**
- 6 specialized subagents (chapter-planner, content-implementer, ai-ml-engineer, backend-architect, ai-ui-specialist, educational-validator)
- 10 agent skills (better-auth, book-embedding, docusaurus-rag-integration, etc.)
- V2 Forced Evaluation Protocol (84% success rate)
- ADR for architectural decisions, PHR for AI exchanges

**Additional sections:**
- Technology Stack Requirements (Frontend, Backend, Databases, Auth, Deployment)
- Content Quality Standards (Course structure, Writing style, Summary/Personalization/Translation quality, Accessibility, Performance)
- Governance (Amendment process, Compliance verification, Quality gates)

**Version info:**
- Version: 1.0.0 (initial)
- Ratified: 2025-11-28
- Last Amended: 2025-11-28

## Outcome

- ✅ Impact: Established foundational governance and quality standards for entire project. All 7 principles directly aligned with hackathon requirements. Constitution provides clear decision-making framework for spec/plan/tasks phases.
- 🧪 Tests: N/A (constitution is governance document, not executable code)
- 📁 Files: Created .specify/memory/constitution.md (332 lines)
- 🔁 Next prompts: Update CLAUDE.md to reflect button-based UI, then proceed to /sp.specify for feature specification
- 🧠 Reflection: Constitution successfully captures all hackathon requirements (button-based UI, multi-language, page-level personalization, Neon Postgres, free-tier infrastructure) and establishes non-negotiable principles (TDD, reusable intelligence). Sync Impact Report identifies 4 follow-up TODOs for CLAUDE.md updates.

## Evaluation notes (flywheel)

- Failure modes observed: None. Constitution template successfully populated with all placeholders filled. No unresolved tokens.
- Graders run and results (PASS/FAIL): Manual validation PASS - all 7 principles testable and declarative, dates in ISO format, version follows semantic versioning, rationale provided for each principle
- Prompt variant (if applicable): N/A (initial constitution creation)
- Next experiment (smallest change to try): Apply constitution principles to CLAUDE.md update (button-based UI, Software/Hardware questions, multi-language translation, Neon Postgres references)
