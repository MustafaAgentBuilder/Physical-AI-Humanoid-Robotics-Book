---
id: 002
title: Integrate panaversity best practices into constitution
stage: constitution
date: 2025-11-28
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: user
command: manual (user requested panaversity integration)
labels: ["constitution", "panaversity", "pedagogical-framework", "unified-agent", "major-update"]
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

User requested analysis of panaversity's AI-Native Software Development Book constitution and integration of best practices into our Physical AI & Humanoid Robotics Textbook project.

**User requirements:**
1. Analyze panaversity constitution: https://github.com/panaversity/ai-native-software-development/tree/main/.specify
2. Study their quiz system: https://ai-native.panaversity.org/docs/Introducing-AI-Driven-Development/nine-pillars/chapter-04-quiz
3. Study their summary system (same URL, not new page): https://ai-native.panaversity.org/docs/Introducing-AI-Driven-Development/ai-development-revolution/three-trillion-developer-economy
4. Extract best practices and integrate into our constitution
5. Clarify architecture: ONE unified agent handles chat, personalization, translation (not separate microservices)
6. Use tabs on same URL (not buttons on separate pages) - matching panaversity pattern
7. Leverage existing skills: summary-generator, quiz-generator
8. Priority: Book generation FIRST, then add all functions

**Key architectural clarifications from user:**
- Sidebar agent (OLIVIA) handles ALL features via OpenAI Agents SDK
- Personalize tab: Agent uses signup questions (software/hardware) to generate adapted content
- Translate tab: Agent asks "Original or Personalized?" then translates to selected language
- All content cached in Neon Postgres (personalized per user per page, translations per page per language)
- User can change signup answers in settings and regenerate cached content
- Summary appears on same URL (tabs), not separate page

## Response snapshot

**Constitution upgraded from v1.0.0 → v2.0.0 (MAJOR update)**

### Added from Panaversity v6.0.1:

**New Principle 0: Specification Primacy**
- Show specifications BEFORE implementation
- Ask: "Does student know WHAT before seeing HOW?"
- Code serves as implementation evidence, not standalone content

**4-Layer Pedagogical Framework**:
- Layer 1: Manual Foundation (no AI, build mental models)
- Layer 2: AI Collaboration (3 roles: Teacher, Student, Co-Worker)
- Layer 3: Intelligence Design (create skills/subagents)
- Layer 4: Spec-Driven Integration (capstone projects)
- Clear transition criteria for each layer

**Progressive Complexity (CEFR-Inspired)**:
- A1-A2 (Aspiring): 5-7 concepts, heavy scaffolding
- B1-B2 (Intermediate): 7-10 concepts, moderate scaffolding
- C1-C2 (Advanced): No limits, minimal scaffolding

**Lesson Ending Protocol**:
- ONLY permitted final section: "Try With AI"
- FORBIDDEN: "What's Next", "Key Takeaways", "Summary", standalone "Safety Note"
- Rationale: Meta-commentary breaks immersion

**Quiz Requirements**:
- Every chapter MUST end with quiz (quiz-generator skill)
- 5-10 questions per chapter
- Difficulty: 40% recall, 40% application, 20% synthesis
- Immediate feedback, 70% passing score
- Progress tracking in Neon Postgres

**Factual Accuracy Standards (NON-NEGOTIABLE)**:
- All code tested with test logs
- All claims cited with authoritative sources
- All API references link to official docs
- Version specificity for breaking changes
- Zero hallucinations allowed

### Updated Principles:

**Principle II: Unified Agent Architecture**
- Clarified ONE OpenAI agent (not separate microservices)
- Agent tools: RAG search, personalize page, translate page
- Context includes user profile (signup answers) + current page
- Architecture code example added

**Principle V: Tab-Based Content Views**
- Changed from buttons to tabs (matching panaversity)
- Four tabs: FULL LESSON (default), SUMMARY, PERSONALIZED, TRANSLATE
- Same URL routing (hash or query parameter, not separate pages)
- Tab switching < 100ms (instant, no reload)
- React/TSX implementation example added

**Principle VII: Reusable Intelligence & Agent Coordination**
- Added super-orchestra agent (coordinates workflow)
- Added 3 new skills: summary-generator, quiz-generator, book-scaffolding
- Relay handoff protocol: super-orchestra → chapter-planner → content-implementer → validator
- Each agent enriches context before passing forward
- Parallel workflows defined

### Breaking Changes:
1. UI changed from buttons to tabs (requires frontend redesign)
2. Agent architecture simplified to ONE agent (removes microservices complexity)
3. Lesson endings restricted to "Try With AI" only
4. Quiz mandatory at every chapter end
5. All code must have test logs (stricter validation)

### Templates Requiring Updates:
- ⚠️ spec-template.md - Add 4-layer pedagogical progression
- ⚠️ plan-template.md - Add relay handoff agent coordination
- ⚠️ tasks-template.md - Add quiz and summary generation tasks

## Outcome

- ✅ Impact: Major constitution upgrade integrating panaversity's proven pedagogical framework. Clarified unified agent architecture (one agent, not microservices). Changed UI from buttons to tabs (same URL pattern). Added mandatory quiz requirements, factual accuracy standards, and lesson ending protocol. Constitution now provides comprehensive educational content governance.

- 🧪 Tests: N/A (constitution is governance document)

- 📁 Files: Updated .specify/memory/constitution.md (641 lines, +280 lines added)

- 🔁 Next prompts:
  - Update CLAUDE.md to reflect tab-based UI and unified agent architecture
  - Create comprehensive spec for Physical AI & Humanoid Robotics book using /sp.specify
  - Plan chapter structure with super-orchestra agent
  - Implement first chapter with content-implementer

- 🧠 Reflection: Successfully integrated panaversity's battle-tested pedagogical framework while maintaining our hackathon-specific requirements (free-tier infrastructure, multi-language support, Software/Hardware personalization). The unified agent architecture simplifies deployment and ensures consistent context. Tab-based UI matches established pattern from ai-native book. Quiz and summary requirements leverage existing skills (quiz-generator, summary-generator).

## Evaluation notes (flywheel)

- Failure modes observed: None. Constitution successfully upgraded to v2.0.0 with all panaversity best practices integrated.

- Graders run and results (PASS/FAIL):
  - Manual validation PASS - All new principles testable and declarative
  - Breaking changes clearly documented in SYNC IMPACT REPORT
  - Version bump justified (MAJOR due to breaking UI and architecture changes)
  - All placeholders filled, no unresolved tokens

- Prompt variant (if applicable): Integrated panaversity v6.0.1 constitution patterns

- Next experiment (smallest change to try):
  - Update CLAUDE.md with tab-based UI examples and unified agent architecture
  - Test summary-generator skill on sample lesson
  - Validate quiz-generator output format
