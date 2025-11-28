# Implementation Tasks: Physical AI & Humanoid Robotics Textbook

**Branch**: `001-physical-ai-book` | **Date**: 2025-11-28
**Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)
**Status**: Ready for Implementation (28 tasks)

## Overview

This task breakdown follows Spec-Kit Plus methodology with 28 manageable tasks organized by user story. Each task includes clear acceptance criteria, agent assignments, dependencies, and performance targets. Tasks are designed for a 2-3 week hackathon with parallel execution where possible.

**Agent Coordination**: super-orchestra → chapter-planner → content-implementer → educational-validator → ai-ml-engineer → backend-architect → ai-ui-specialist (relay handoff pattern)

---

## User Story 1: Anonymous Reader Access (6 tasks)

**Priority**: P1 - Foundational content delivery
**Success Criteria**: SC-001, SC-002, SC-008, SC-009, SC-017
**Performance**: Tab switching < 100ms, anonymous access to FULL LESSON + SUMMARY

### Phase 1: Foundation Setup
**T001: Initialize Docusaurus 3.9 with React 19.2**
**Agent**: backend-architect (setup)
**Dependencies**: None
**Acceptance**: Docusaurus runs locally (`npm start`), React 19.2 installed, TypeScript 5.3+ configured
**Evidence**: `package.json` with correct versions, successful dev server launch
**Time**: 1 hour

### Phase 2: Content Structure
**T002: Create 13-week curriculum directory structure**
**Agent**: chapter-planner
**Dependencies**: T001
**Acceptance**: 4 module directories (module1-ros2, module2-simulation, module3-isaac, module4-vla), sidebar.ts configured, homepage created
**Evidence**: Directory structure exists, Docusaurus navigation works
**Time**: 2 hours

### Phase 3: Core UI Component
**T003: Implement 4-tab LessonTabs component (Material-UI)**
**Agent**: ai-ui-specialist
**Dependencies**: T001
**Acceptance**: 4 tabs (FULL LESSON/SUMMARY/PERSONALIZED/TRANSLATE), URL query parameter switching (?view=summary), < 100ms tab switching, PERSONALIZED/TRANSLATE disabled for unauthenticated users
**Evidence**: Component renders correctly, tab switching instant, browser back/forward works
**Time**: 4 hours

### Phase 4: Sample Content Generation
**T004: Generate sample lesson with "Try With AI" ending**
**Agent**: content-implementer
**Dependencies**: T002, T003
**Acceptance**: 1 sample lesson (MDX) following constitution rules, ROS 2 code example with committed test log, ONLY "Try With AI" section at end, proper citations to ROS 2 docs
**Evidence**: MDX file with code, test log committed, lesson ending protocol compliance
**Time**: 6 hours

### Phase 5: Content Validation
**T005: Educational validator - fact-check sample content**
**Agent**: educational-validator
**Dependencies**: T004
**Acceptance**: Code test logs verified, citations validated, lesson ending protocol confirmed, no forbidden sections detected
**Evidence**: Validation report, test logs working, citations linking to authoritative sources
**Time**: 2 hours

### Phase 6: Summary Generation
**T006: Generate pre-computed summary for sample lesson**
**Agent**: summary-generator skill (parallel with T004)
**Dependencies**: T004
**Acceptance**: lesson.summary.md file (200-400 words), 30% of original content, key concepts extracted, loads instantly in SUMMARY tab
**Evidence**: Summary file exists, displays correctly in LessonTabs component
**Time**: 1 hour

---

## User Story 2: OLIVIA AI Assistant (5 tasks)

**Priority**: P1 - Core differentiator, hackathon requirement
**Success Criteria**: SC-003, SC-011, SC-022, SC-023, SC-024
**Performance**: < 2 second response times, 4-level RAG priority, streaming responses

### Phase 1: Backend Foundation
**T007: Initialize FastAPI backend with UV package manager**
**Agent**: backend-architect
**Dependencies**: None (parallel with T001)
**Acceptance**: FastAPI 0.109+ running, uvicorn server, Python 3.11+ environment, OpenAI API client configured, basic health endpoint `/health`
**Evidence**: `uvicorn main:app --reload` starts, health endpoint returns 200
**Time**: 2 hours

### Phase 2: Vector Database Setup
**T008: Configure Qdrant Cloud collection with hybrid search**
**Agent**: backend-architect
**Dependencies**: T007
**Acceptance**: Qdrant collection created, text-embedding-3-small model configured, hybrid search enabled, metadata filters (page_id, chapter_id, module_id)
**Evidence**: Connection successful, test vectors stored and retrieved
**Time**: 3 hours

### Phase 3: OLIVIA Agent Implementation
**T009: Build unified OLIVIA agent with OpenAI Agents SDK**
**Agent**: ai-ml-engineer
**Dependencies**: T007, T008
**Acceptance**: Single OpenAI agent with 3 tools (rag_search_tool, personalize_page_tool, translate_page_tool), 4-level RAG priority (highlighted → page → chapter → book), conversation history (last 7 messages), user profile context
**Evidence**: Agent tool definitions, test queries return contextual responses, conversation memory working
**Time**: 6 hours

### Phase 4: SSE Streaming Endpoint
**T010: Implement `/api/chat/stream` with Server-Sent Events**
**Agent**: backend-architect
**Dependencies**: T009
**Acceptance**: SSE endpoint streaming OLIVIA responses, < 2 second first token, proper CORS headers, error handling for out-of-scope questions
**Evidence**: Postman/EventSource test shows streaming, latency measurements under 2s
**Time**: 4 hours

### Phase 5: Frontend ChatKit Integration
**T011: Integrate ChatKit sidebar widget with text selection Q&A**
**Agent**: ai-ui-specialist
**Dependencies**: T003, T010
**Acceptance**: ChatKit sidebar always visible, text selection automatically highlights in RAG queries, streaming responses in UI, conversation persistence (last 7 messages)
**Evidence**: Sidebar renders, text selection triggers contextual questions, streaming works
**Time**: 5 hours

---

## User Story 3: Authenticated Personalization (5 tasks)

**Priority**: P2 - Hackathon bonus (40 points)
**Success Criteria**: SC-004, SC-012, SC-013, SC-014, SC-018
**Performance**: < 5 seconds first request, < 200ms cached, 9 proficiency levels

### Phase 1: Authentication System
**T012: Implement Better Auth with 3 OAuth providers**
**Agent**: backend-architect
**Dependencies**: T007
**Acceptance**: Better Auth configured, Google/GitHub/Discord OAuth working, JWT tokens (30min access, 7day refresh), signup flow with 2 questions (software/hardware background)
**Evidence**: OAuth login works, user profiles stored in Neon Postgres
**Time**: 6 hours

### Phase 2: Personalization Engine
**T013: Build CEFR proficiency mapping and content adaptation**
**Agent**: ai-ml-engineer
**Dependencies**: T009, T012
**Acceptance**: 9 proficiency levels mapped (3 software × 3 hardware → A1-A2/B1-B2/C1-C2), personalize_page_tool generates content based on user profile, concept limits enforced (5-7 for A1-A2, 7-10 for B1-B2, unlimited for C1-C2)
**Evidence**: User profile correctly mapped to proficiency level, personalized content generated accordingly
**Time**: 5 hours

### Phase 3: Caching System
**T014: Implement personalized content caching in Neon Postgres**
**Agent**: backend-architect
**Dependencies**: T013
**Acceptance**: personalized_content table with user_id + page_id unique constraint, 30-day cache expiration, cache invalidation on profile change, < 200ms cached content retrieval
**Evidence**: Cache entries created and retrieved correctly, performance under 200ms
**Time**: 3 hours

### Phase 4: Personalization API
**T015: Create `/api/personalize` endpoint with cache logic**
**Agent**: backend-architect
**Dependencies**: T014
**Acceptance**: GET/POST /api/personalize endpoint, checks cache first, generates content via OLIVIA if not cached, returns content with cache flag, authentication required
**Evidence**: API returns cached content (< 200ms) and generates new content (< 5s)
**Time**: 3 hours

### Phase 5: Frontend Personalization
**T016: Integrate PERSONALIZED tab with authentication and loading states**
**Agent**: ai-ui-specialist
**Dependencies**: T003, T015
**Acceptance**: PERSONALIZED tab enables only for authenticated users, loading spinner during generation (< 5s), cached content displays instantly (< 200ms), user profile changes trigger cache invalidation toast
**Evidence**: Tab authentication gating, loading states, performance measurements
**Time**: 4 hours

---

## User Story 4: Multi-Language Translation (5 tasks)

**Priority**: P2 - Hackathon bonus (40 points)
**Success Criteria**: SC-005, SC-016, SC-019, SC-020
**Performance**: < 5 seconds first request, < 200ms cached, 5 languages supported

### Phase 1: Translation Tool
**T017: Implement translate_page_tool in OLIVIA agent**
**Agent**: ai-ml-engineer
**Dependencies**: T009
**Acceptance**: translate_page_tool accepts page_id, language (ru/zh/de/es/ur), version (original/personalized), preserves code blocks unchanged, keeps technical terms in English with explanations
**Evidence**: Tool generates accurate translations, code syntax preserved
**Time**: 4 hours

### Phase 2: Translation Caching
**T018: Create translations cache in Neon Postgres**
**Agent**: backend-architect
**Dependencies**: T017
**Acceptance**: translations table with page_id + language + version unique constraint, 30-day cache expiration, < 200ms cached translation retrieval
**Evidence**: Translation cache entries created and retrieved correctly
**Time**: 2 hours

### Phase 3: Translation API
**T019: Create `/api/translate` endpoint with version selection**
**Agent**: backend-architect
**Dependencies**: T018
**Acceptance**: GET/POST /api/translate endpoint, asks "Original or Personalized?" language selector, checks cache first, generates via OLIVIA if needed, returns translated content with cache flag
**Evidence**: API returns cached translations (< 200ms) and generates new ones (< 5s)
**Time**: 3 hours

### Phase 4: Language Selection UI
**T020: Build TRANSLATE tab with language dropdown and version picker**
**Agent**: ai-ui-specialist
**Dependencies**: T003, T019
**Acceptance**: TRANSLATE tab enables only for authenticated users, "Original or Personalized?" modal, 5 language selector (Russian, Chinese, German, Spanish, Urdu), loading state during generation, cached content displays instantly
**Evidence**: Tab authentication gating, language selection works, performance measurements
**Time**: 4 hours

### Phase 5: Translation Quality Validation
**T021: Validate translation accuracy for technical content**
**Agent**: educational-validator
**Dependencies**: T020
**Acceptance**: 100% of code blocks unchanged across all 5 languages, technical terms preserved in English with proper explanations, no syntax corruption, semantic accuracy verified
**Evidence**: Translation quality report, code execution test results
**Time**: 3 hours

---

## User Story 5: Chapter Quizzes (4 tasks)

**Priority**: P2 - Hackathon bonus (40 points)
**Success Criteria**: SC-006, SC-026, SC-027, SC-028, SC-030
**Performance**: Immediate feedback, 70% passing requirement, progress tracking

### Phase 1: Quiz Generation
**T022: Generate chapter-end quizzes with quiz-generator skill**
**Agent**: quiz-generator skill (parallel with T004)
**Dependencies**: T004
**Acceptance**: 5-10 questions per chapter, 40% recall/40% application/20% synthesis distribution, immediate feedback explanations, multiple choice format, answers mapped to lesson content
**Evidence**: Quiz files generated for sample chapter, correct question distribution
**Time**: 3 hours

### Phase 2: Quiz Backend
**T023: Implement quiz API endpoints with scoring and progress tracking**
**Agent**: backend-architect
**Dependencies**: T012, T022
**Acceptance**: GET /api/quiz/:chapter_id (fetch questions), POST /api/quiz/:chapter_id/submit (score calculation), GET /api/quiz/progress (user progress), 70% passing logic, unlimited retries with attempt tracking
**Evidence**: Quiz submission returns correct score, progress tracking works, passing logic enforced
**Time**: 4 hours

### Phase 3: Quiz UI Component
**T024: Create QuizComponent with immediate feedback and navigation blocking**
**Agent**: ai-ui-specialist
**Dependencies**: T023
**Acceptance**: Quiz renders after chapter completion, immediate feedback with explanations, chapter progress blocks navigation if quiz not passed (70% required), progress dashboard shows completed chapters and scores
**Evidence**: Quiz interface functional, navigation blocking works, progress displays correctly
**Time**: 5 hours

### Phase 4: Quiz Integration
**T025: Generate quiz for Module 1 Chapter 1 and integrate with content flow**
**Agent**: content-implementer + ai-ui-specialist
**Dependencies**: T004, T024
**Acceptance**: Chapter 1 quiz generated, integrated into lesson flow, students cannot access Chapter 2 without passing Chapter 1 quiz, quiz content aligned with Chapter 1 lessons
**Evidence**: Complete flow from lesson to quiz to next chapter works correctly
**Time**: 3 hours

---

## User Story 6: 4-Layer Pedagogical Framework (3 tasks)

**Priority**: P3 - Content organization principle
**Success Criteria**: SC-007, SC-015
**Performance**: Content restrictions enforced, progressive complexity visible

### Phase 1: Content Scaffolding
**T026: Structure content across 4 pedagogical layers with AI role restrictions**
**Agent**: chapter-planner
**Dependencies**: T002
**Acceptance**: Layer 1 (Weeks 1-2): Manual Foundation only, no AI tool recommendations; Layer 2 (Weeks 3-7): AI Collaboration with 3-role framework; Layer 3 (Weeks 8-10): Intelligence Design with skill creation; Layer 4 (Weeks 11-13): Spec-Driven capstone with specification-first workflow
**Evidence**: Content structure follows pedagogical layers, AI role restrictions enforced
**Time**: 4 hours

### Phase 2: Layer Validation
**T027: Educational validator - verify pedagogical framework compliance**
**Agent**: educational-validator
**Dependencies**: T026
**Acceptance**: No AI tools in Layer 1 content, 3-role framework visible in Layer 2, skill creation exercises in Layer 3, specification-first examples in Layer 4, progressive complexity increasing correctly
**Evidence**: Pedagogical validation report, layer compliance confirmed
**Time**: 2 hours

### Phase 3: Capstone Specification
**T028: Create capstone project specification (autonomous humanoid robot)**
**Agent**: chapter-planner
**Dependencies**: T027
**Acceptance**: Voice command → object identification → path planning → navigation → manipulation workflow, VLA integration specification, comprehensive capstone requirements aligned with Layer 4 spec-driven principles
**Evidence**: Capstone specification document, alignment with pedagogical framework
**Time**: 3 hours

---

## Task Dependencies & Parallel Execution

### Parallel Tracks (Can start simultaneously):
- **Track A**: T001, T007 (Frontend + Backend foundation)
- **Track B**: T006, T022 (Summary + Quiz generation - parallel with T004)
- **Track C**: T002 (Directory structure - parallel with foundation)

### Sequential Dependencies:
- T003 → T004 (Tabs component needed before content creation)
- T004 → T005 (Content creation before validation)
- T007 → T008 → T009 → T010 (Backend foundation → Database → Agent → API)
- T012 → T013 → T014 → T015 → T016 (Auth → Personalization → Cache → API → UI)
- T017 → T018 → T019 → T020 (Translation tool → Cache → API → UI)
- T022 → T023 → T024 → T025 (Quiz generation → Backend → UI → Integration)

### Critical Path:
T001 → T002 → T003 → T004 → T005 → T012 → T013 → T014 → T015 → T016 → **Complete Core Features**
↘ T007 → T008 → T009 → T010 → T011 → **OLIVIA Integration** ↗

---

## Performance Validation Checklist

For each task, ensure performance targets are met:

### Tab Switching (< 100ms)
- **Check**: T003, T016, T020 implementation
- **Test**: Chrome DevTools Performance tab, measure tab click to content render

### OLIVIA Responses (< 2 seconds)
- **Check**: T009, T010, T011 implementation
- **Test**: Measure from message send to first token display

### Personalization (< 5s first, < 200ms cached)
- **Check**: T013, T014, T015, T016 implementation
- **Test**: First-time generation vs cached retrieval timing

### Translation (< 5s first, < 200ms cached)
- **Check**: T017, T018, T019, T020 implementation
- **Test**: First-time translation vs cached retrieval timing

### RAG Search (< 500ms)
- **Check**: T008, T009 implementation
- **Test**: Vector search query timing with metadata filters

### Concurrent Users (100 without degradation)
- **Check**: All API endpoints and database queries
- **Test**: Load testing with k6 or similar tool

---

## Success Criteria Mapping

| Task(s) | Success Criteria | Validation Method |
|---------|------------------|-------------------|
| T001-T006 | SC-001, SC-002, SC-008, SC-009, SC-017 | Anonymous access test, tab switching measurement |
| T007-T011 | SC-003, SC-011, SC-022, SC-023, SC-024 | OLIVIA response test, 4-level RAG validation |
| T012-T016 | SC-004, SC-012, SC-013, SC-014, SC-018 | Personalization test with all 9 profiles |
| T017-T021 | SC-005, SC-016, SC-019, SC-020 | Translation quality test across 5 languages |
| T022-T025 | SC-006, SC-026, SC-027, SC-028, SC-030 | Quiz system test with 70% passing logic |
| T026-T028 | SC-007, SC-015 | Pedagogical framework compliance audit |

---

## Risk Mitigation

### High-Risk Tasks:
- **T009 (OLIVIA Agent)**: Complexity of OpenAI Agents SDK + 3 tools
  - **Mitigation**: Start with simple rag_search_tool, add other tools incrementally
- **T012 (Better Auth)**: OAuth configuration complexity
  - **Mitigation**: Configure one provider at a time, test thoroughly before adding others
- **T010 (SSE Streaming)**: Real-time response implementation
  - **Mitigation**: Use OpenAI ChatKit SDK as reference implementation

### Time-Critical Tasks:
- **T004 (Content Creation)**: 6 hours for sample lesson with tested code
  - **Mitigation**: Start with simple ROS 2 publisher, ensure test environment works early
- **T011 (ChatKit Integration)**: 5 hours for sidebar + text selection
  - **Mitigation**: Use ChatKit documentation examples, customize step by step

---

## Final Validation

Before proceeding to `/sp.implement 001-physical-ai-book`:

1. **✅ Task Count**: 28 tasks (manageable for 2-3 week hackathon)
2. **✅ Dependencies**: Clear parallel and sequential relationships identified
3. **✅ Agent Assignment**: Each task assigned to appropriate specialized agent
4. **✅ Acceptance Criteria**: Testable requirements with evidence requirements
5. **✅ Performance Targets**: All spec performance requirements included in task validation
6. **✅ Constitutional Compliance**: All 8 constitutional principles addressed across tasks
7. **✅ Hackathon Scoring**: Tasks cover all 300 points (100 base + 200 bonus)

**Ready for Implementation**: ✅ YES - Execute `/sp.implement 001-physical-ai-book`

---

*Generated with Spec-Kit Plus `/sp.tasks` methodology following Constitution v2.0.0 principles*