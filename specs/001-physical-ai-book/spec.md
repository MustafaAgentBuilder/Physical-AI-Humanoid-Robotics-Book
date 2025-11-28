# Feature Specification: Physical AI & Humanoid Robotics Textbook

**Feature Branch**: `001-physical-ai-book`
**Created**: 2025-11-28
**Status**: Draft
**Input**: User description: "physical-ai-book"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Anonymous Reader Accessing Textbook Content (Priority: P1)

A student discovers the Physical AI & Humanoid Robotics textbook through search or social media and wants to read the content to learn about ROS 2, robotic simulation, NVIDIA Isaac, and Vision-Language-Action models without creating an account.

**Why this priority**: This is the foundational value proposition - delivering high-quality educational content. Without accessible content, all other features are meaningless. This represents the core MVP that must work first.

**Independent Test**: Can be fully tested by navigating to any lesson URL and reading the FULL LESSON and SUMMARY tabs. Delivers complete learning value without authentication.

**Acceptance Scenarios**:

1. **Given** a user visits the textbook homepage, **When** they click on any module or chapter, **Then** they see the full lesson content with code examples, explanations, and diagrams
2. **Given** a user is reading a lesson, **When** they click the SUMMARY tab, **Then** they see a concise summary of key concepts without page reload (< 100ms tab switch)
3. **Given** a user completes a chapter, **When** they navigate to the next chapter, **Then** they see a quiz blocking progress with 5-10 questions requiring 70% to pass
4. **Given** a user is reading about ROS 2 concepts, **When** they scroll to the lesson end, **Then** they see ONLY "Try With AI" section (no "What's Next" or "Summary" meta-commentary)
5. **Given** a user views code examples, **When** they check the example repository, **Then** all code has committed test logs proving it works
6. **Given** a user reads claims about NVIDIA Isaac or ROS 2, **When** they hover over citations, **Then** every claim links to authoritative sources (official docs, research papers)

---

### User Story 2 - Student Using OLIVIA AI Assistant for Questions (Priority: P1)

A student reading about ROS 2 publishers/subscribers encounters confusion about message types and wants immediate clarification without leaving the page or searching external resources.

**Why this priority**: AI-powered assistance is a core differentiator for this textbook and directly supports the learning experience. This is part of the base hackathon requirement (100 points).

**Independent Test**: Can be fully tested by typing questions in the OLIVIA sidebar chat and receiving context-aware responses. Delivers instant learning support independently of other features.

**Acceptance Scenarios**:

1. **Given** a user is reading any lesson, **When** they open the OLIVIA sidebar (always visible), **Then** they can type questions and receive streaming responses in under 2 seconds
2. **Given** a user highlights text in the lesson, **When** they ask "explain this", **Then** OLIVIA prioritizes the highlighted text in RAG retrieval (4-level priority: highlighted > page > chapter > book)
3. **Given** a user asks about ROS 2 message types, **When** OLIVIA generates a response, **Then** the response includes citations to relevant lesson sections with direct links
4. **Given** a user has a 5-message conversation, **When** they ask a follow-up question, **Then** OLIVIA remembers the last 7 messages for context
5. **Given** a user asks a question outside the book scope, **When** OLIVIA detects no relevant content, **Then** it politely states "This topic isn't covered in the current book" rather than hallucinating

---

### User Story 3 - Authenticated Student Accessing Personalized Content (Priority: P2)

A student with limited software background (knows Python basics but no robotics) wants lesson content adapted to their skill level, emphasizing fundamental concepts with more scaffolding and analogies rather than advanced algorithms.

**Why this priority**: Personalization is a major hackathon bonus (part of 200 bonus points) and directly addresses diverse learner backgrounds. Depends on authentication working first.

**Independent Test**: Can be fully tested by logging in, setting profile (software: some_experience, hardware: no), clicking PERSONALIZED tab, and verifying content adaptation. Delivers tailored learning experience for different skill levels.

**Acceptance Scenarios**:

1. **Given** a new user visits the textbook, **When** they click "Sign In" and choose OAuth provider (Google/GitHub/Discord), **Then** they complete signup answering two questions: "Software background?" (yes/no/some), "Hardware experience?" (yes/no/some)
2. **Given** an authenticated user with "software: no, hardware: no" profile, **When** they click PERSONALIZED tab on any lesson, **Then** they receive A1-A2 level content (5-7 concepts, heavy scaffolding, analogies, simple explanations)
3. **Given** an authenticated user with "software: yes, hardware: yes" profile, **When** they click PERSONALIZED tab, **Then** they receive C1-C2 level content (no concept limits, minimal scaffolding, balanced software + hardware integration)
4. **Given** an authenticated user viewing personalized content, **When** they refresh the page or return later, **Then** they see the same personalized version instantly (< 200ms) from cache
5. **Given** an authenticated user, **When** they change their profile answers in Settings, **Then** all personalized content is regenerated on their next visit
6. **Given** an authenticated user clicks PERSONALIZED tab for the first time on a page, **When** OLIVIA generates the content, **Then** it completes in under 5 seconds and caches the result

---

### User Story 4 - International Student Translating Content (Priority: P2)

A Russian-speaking student wants to learn Physical AI concepts in their native language without losing the context of the original English technical terminology.

**Why this priority**: Multi-language translation is a hackathon bonus feature (part of 200 points) that significantly expands global accessibility. Depends on authentication and content generation working first.

**Independent Test**: Can be fully tested by logging in, selecting Russian from TRANSLATE tab, and verifying accurate translation with preserved code blocks and technical terms. Delivers full textbook in target language.

**Acceptance Scenarios**:

1. **Given** an authenticated user clicks TRANSLATE tab, **When** the translation interface loads, **Then** OLIVIA asks "Translate Original content or Personalized content?" with language selector (Russian, Chinese, German, Spanish, Urdu)
2. **Given** a user selects "Original + Russian", **When** OLIVIA generates the translation, **Then** code blocks remain unchanged, technical terms are preserved in English with Russian explanations in parentheses
3. **Given** a user selects "Personalized + Chinese", **When** OLIVIA generates the translation, **Then** it translates the user's personalized version (adapted to their software/hardware background) into Chinese
4. **Given** a translated page exists in cache, **When** any user requests the same translation, **Then** it loads in under 200ms from database (not regenerated)
5. **Given** a user is viewing translated content, **When** they switch languages, **Then** the new translation generates in under 5 seconds (or loads from cache if available)
6. **Given** a user views a translated lesson, **When** they click on code examples, **Then** code comments are translated but code syntax remains valid and unchanged

---

### User Story 5 - Student Completing Chapter Quizzes (Priority: P2)

A student finishes Chapter 3 (ROS 2 Services and Actions) and wants to verify their understanding before moving to the next chapter.

**Why this priority**: Quizzes are mandatory per constitution and part of hackathon bonus (200 points). They ensure learning retention and provide progress tracking. Depends on content and authentication working first.

**Independent Test**: Can be fully tested by completing a chapter and taking the quiz. Delivers immediate feedback and prevents progression until 70% passing score is achieved.

**Acceptance Scenarios**:

1. **Given** a user completes a chapter, **When** they reach the chapter end, **Then** they see a mandatory quiz with 5-10 questions (40% recall, 40% application, 20% synthesis)
2. **Given** a user takes a quiz, **When** they submit answers, **Then** they receive immediate feedback with explanations for correct/incorrect answers
3. **Given** a user scores below 70%, **When** the quiz results display, **Then** they see "Review chapter and retry" with the quiz reset
4. **Given** a user scores 70% or above, **When** quiz results display, **Then** they see "Chapter completed!" and unlock the next chapter
5. **Given** an authenticated user completes quizzes, **When** they view their profile, **Then** they see progress tracking showing completed chapters and quiz scores
6. **Given** an authenticated user retakes a quiz, **When** they submit, **Then** the system records the attempt number and highest score

---

### User Story 6 - Student Following 4-Layer Pedagogical Progression (Priority: P3)

A beginner starts with Week 1 (Manual ROS 2 setup without AI tools) and progressively advances through AI collaboration (Weeks 3-7), intelligence design (Weeks 8-10), to spec-driven capstone projects (Weeks 11-13).

**Why this priority**: This represents the pedagogical framework from panaversity constitution, ensuring students build proper mental models before using AI. Lower priority because it's a content organization principle, not a feature requiring implementation.

**Independent Test**: Can be fully tested by following the curriculum week-by-week and verifying content restrictions (no AI in Layer 1, 3-role framework in Layer 2, skill creation in Layer 3, spec-driven in Layer 4).

**Acceptance Scenarios**:

1. **Given** a student starts Module 1 Week 1-2 (Layer 1: Manual Foundation), **When** they read lessons, **Then** they see NO AI tool recommendations, only manual ROS 2 CLI commands and rviz visualization
2. **Given** a student reaches Week 3-7 (Layer 2: AI Collaboration), **When** they read "Try With AI" sections, **Then** they see the 3-role framework (Teacher: explain concepts, Student: test understanding, Co-Worker: pair programming)
3. **Given** a student reaches Week 8-10 (Layer 3: Intelligence Design), **When** they encounter exercises, **Then** they are guided to create custom Claude Code skills for robotics workflows
4. **Given** a student reaches Week 11-13 (Layer 4: Spec-Driven Integration), **When** they start the capstone, **Then** they write specifications BEFORE implementation (Specification Primacy principle)
5. **Given** a student completes the capstone, **When** they demonstrate their autonomous humanoid robot, **Then** it executes voice commands ("bring me the blue cube") through VLA integration

---

### Edge Cases

- What happens when a user selects PERSONALIZED or TRANSLATE tab without logging in? → Tabs are disabled with tooltip "Login required for personalized content"
- What happens when OLIVIA RAG search finds no relevant content for a question? → Responds "This topic isn't covered in the current book" and suggests checking official documentation
- What happens when OpenAI API rate limits are hit during personalization? → System queues request and shows "Generating personalized content, please wait..." with retry after backoff
- What happens when a user changes their profile settings while viewing personalized content? → Banner appears: "Profile updated. Refresh to see new personalized content."
- What happens when translation fails due to API errors? → Error message: "Translation temporarily unavailable. Please try again in a few moments."
- What happens when a student fails a quiz 5 times? → System allows unlimited retries but suggests: "Consider reviewing the chapter or asking OLIVIA for help"
- What happens when a user tries to access Chapter 5 without completing Chapter 4 quiz? → Chapter 5 is locked with message: "Complete Chapter 4 quiz (70% required) to unlock"
- What happens when cached personalized content becomes stale (user profile changed)? → On next visit, system detects profile mismatch and regenerates content
- What happens when a code example in the textbook has a bug? → Constitution principle requires all code has committed test logs, preventing this scenario

## Requirements *(mandatory)*

### Functional Requirements

**Content & Structure**

- **FR-001**: System MUST deliver a 13-week Physical AI & Humanoid Robotics curriculum organized into 4 modules:
  - Module 1 (Weeks 1-5): ROS 2 Fundamentals (nodes, topics, services, actions, parameters, launch files)
  - Module 2 (Weeks 6-7): Gazebo & Unity Simulation (URDF, physics, sensors, control)
  - Module 3 (Weeks 8-10): NVIDIA Isaac Platform (Isaac SDK, Isaac Sim, GPU-accelerated robotics)
  - Module 4 (Weeks 11-13): Vision-Language-Action Models (VLA, GPT-4V integration, conversational robotics, capstone project)

- **FR-002**: Every lesson MUST end with ONLY "Try With AI" section (forbidden: "What's Next", "Key Takeaways", "Summary", standalone "Safety Note")

- **FR-003**: Every code example MUST have committed test logs in the companion repository proving the code executes successfully

- **FR-004**: Every factual claim about APIs, versions, or technical specifications MUST cite authoritative sources (ROS 2 docs, NVIDIA Isaac docs, research papers)

- **FR-005**: Every chapter MUST end with a quiz containing 5-10 questions (40% recall, 40% application, 20% synthesis) requiring 70% passing score

**UI & Navigation**

- **FR-006**: System MUST display 4 tabs on every lesson page at the same URL:
  - FULL LESSON (default, accessible to all)
  - SUMMARY (accessible to all)
  - PERSONALIZED (requires authentication)
  - TRANSLATE (requires authentication)

- **FR-007**: Tab switching MUST complete in under 100ms (instant, no page reload)

- **FR-008**: PERSONALIZED and TRANSLATE tabs MUST be disabled for unauthenticated users with tooltip "Login required for personalized content"

- **FR-009**: System MUST display OLIVIA sidebar chat widget on every page, always visible and accessible

- **FR-010**: OLIVIA sidebar MUST support text-selection Q&A (user highlights text, asks question, OLIVIA prioritizes highlighted text in RAG)

**Authentication & Personalization**

- **FR-011**: System MUST implement Better Auth with OAuth 2.0 supporting 3 providers: Google, GitHub, Discord

- **FR-012**: During signup, system MUST ask 2 questions:
  - "What is your software background?" (yes / no / some_experience)
  - "What is your hardware experience with robotics?" (yes / no / some_experience)

- **FR-013**: System MUST generate personalized content based on user profile using CEFR-inspired proficiency levels:
  - A1-A2 (Aspiring): software=no, hardware=no → 5-7 concepts/lesson, heavy scaffolding, analogies, simple explanations
  - B1-B2 (Intermediate): software=some OR hardware=some → 7-10 concepts/lesson, moderate scaffolding, balanced approach
  - C1-C2 (Advanced): software=yes, hardware=yes → no concept limits, minimal scaffolding, system integration focus

- **FR-014**: System MUST cache personalized content per user per page in Neon Postgres (valid for 30 days or until profile change)

- **FR-015**: Users MUST be able to change their profile answers in Settings, triggering regeneration of all personalized content on next access

**Translation**

- **FR-016**: System MUST support translation to 5 languages: Russian (ru), Chinese (zh), German (de), Spanish (es), Urdu (ur)

- **FR-017**: When user clicks TRANSLATE tab, OLIVIA MUST ask: "Translate Original content or Personalized content?" before showing language selector

- **FR-018**: Translations MUST preserve code blocks unchanged (no translation of code syntax, only comments)

- **FR-019**: Translations MUST keep technical terms in English with explanations in target language (e.g., "publisher (публикатор)" in Russian)

- **FR-020**: System MUST cache translations per page per language per version (original/personalized) in Neon Postgres

**OLIVIA AI Agent**

- **FR-021**: System MUST implement ONE unified OpenAI agent named OLIVIA with 3 tools:
  - rag_search_tool (4-level priority: highlighted text → current page → chapter → entire book)
  - personalize_page_tool (generates content adapted to user profile)
  - translate_page_tool (translates original or personalized content to target language)

- **FR-022**: OLIVIA agent context MUST include:
  - user_profile (software background, hardware experience from signup)
  - current_page (lesson content, chapter, module)
  - conversation_history (last 7 messages prioritized)

- **FR-023**: OLIVIA MUST respond to questions within 2 seconds (streaming responses via Server-Sent Events)

- **FR-024**: OLIVIA MUST refuse to answer questions outside book scope with: "This topic isn't covered in the current book. Check [relevant official docs link]."

- **FR-025**: OLIVIA MUST persist conversation history per user in Neon Postgres (conversations table)

**Quizzes & Progress Tracking**

- **FR-026**: System MUST generate quizzes using quiz-generator skill with distribution: 40% recall, 40% application, 20% synthesis

- **FR-027**: System MUST provide immediate feedback after quiz submission with explanations for correct/incorrect answers

- **FR-028**: System MUST prevent chapter progression if user scores below 70% on chapter quiz

- **FR-029**: System MUST track quiz attempts, scores, and pass/fail status in Neon Postgres (quiz_scores table)

- **FR-030**: Users MUST be able to retake quizzes unlimited times (system records attempt number)

**Infrastructure & Performance**

- **FR-031**: System MUST deploy frontend to GitHub Pages (100% FREE)

- **FR-032**: System MUST use Qdrant Cloud Free Tier (100K vectors, 1GB storage) for RAG vector search

- **FR-033**: System MUST use Neon Serverless Postgres Free Tier (0.5GB storage) with 5 tables:
  - users (auth, profile)
  - conversations (OLIVIA chat history)
  - personalized_content (cached personalized pages)
  - translations (cached translations)
  - quiz_scores (progress tracking)

- **FR-034**: System MUST deploy FastAPI backend to Railway.app Free Tier (500 hours/month)

- **FR-035**: System MUST achieve total hosting cost of $0/month (excluding OpenAI API usage estimated at $3-8/month)

- **FR-036**: Summary content MUST be pre-generated during build (not on-demand) using summary-generator skill

- **FR-037**: Personalized content generation MUST complete in under 5 seconds for first request (then cached)

- **FR-038**: Translation generation MUST complete in under 5 seconds for first request (then cached)

### Key Entities

- **User**: Represents an authenticated learner with OAuth identity (Google/GitHub/Discord), software_background (yes/no/some), hardware_experience (yes/no/some), signup timestamp, profile update timestamp

- **Lesson**: Represents a single lesson page with module identifier, chapter number, lesson number, markdown content, pre-generated summary, list of key concepts, difficulty level (A1-A2, B1-B2, C1-C2), related code examples with test log links

- **Conversation**: Represents OLIVIA chat history with user reference, page identifier, role (user/assistant), message text, timestamp, vector embedding for semantic search

- **PersonalizedContent**: Represents cached personalized lesson with user reference, page identifier, adapted content, proficiency level applied, generation timestamp, cache expiration (30 days)

- **Translation**: Represents cached translation with page identifier, target language code, version (original/personalized), translated content, generation timestamp

- **QuizScore**: Represents quiz attempt with user reference, chapter identifier, score (0-100), passed status (score >= 70), attempt number, completion timestamp

- **Module**: Represents course module with module number (1-4), title, description, week range, list of chapters

- **Chapter**: Represents chapter within module with chapter number, title, list of lessons, quiz reference, prerequisites (previous chapters)

## Success Criteria *(mandatory)*

### Measurable Outcomes

**User Experience**

- **SC-001**: Anonymous users can access and read all 13 weeks of curriculum content without authentication

- **SC-002**: Users can switch between FULL LESSON and SUMMARY tabs in under 100ms (perceived as instant)

- **SC-003**: Users receive OLIVIA responses to questions within 2 seconds from message send

- **SC-004**: Authenticated users receive personalized content within 5 seconds on first request (subsequent loads under 200ms from cache)

- **SC-005**: Authenticated users receive translations within 5 seconds on first request (subsequent loads under 200ms from cache)

**Educational Effectiveness**

- **SC-006**: 70% of students pass chapter quizzes on first attempt (indicating effective teaching)

- **SC-007**: Students complete the 13-week curriculum with measurable progression through 4-layer framework (Manual → AI Collaboration → Intelligence Design → Spec-Driven)

- **SC-008**: 100% of code examples execute successfully (verified by committed test logs in repository)

- **SC-009**: 100% of factual claims include citations to authoritative sources (ROS 2 docs, NVIDIA docs, research papers)

**Technical Performance**

- **SC-010**: System handles 100 concurrent users without response time degradation (< 2 second OLIVIA responses maintained)

- **SC-011**: RAG search returns relevant results for 90% of user queries (measured by user satisfaction feedback)

- **SC-012**: Vector database supports 100K embeddings (entire textbook + conversation history) within Qdrant Cloud Free Tier limits

- **SC-013**: Total hosting infrastructure cost remains $0/month (excluding OpenAI API usage)

**Hackathon Scoring**

- **SC-014**: System achieves 100/100 base points: Docusaurus book + RAG chatbot + GitHub Pages deployment + free-tier infrastructure

- **SC-015**: System achieves 200/200 bonus points: Better Auth (40) + Personalization (40) + Multi-language (40) + Quizzes (40) + Reusable Agents (40)

- **SC-016**: System achieves total hackathon score of 300/300 points

**Content Quality**

- **SC-017**: Every lesson ends with ONLY "Try With AI" section (zero violations of lesson ending protocol)

- **SC-018**: Personalized content adapts correctly to all 9 proficiency combinations (software: yes/no/some × hardware: yes/no/some)

- **SC-019**: Translations preserve 100% of code blocks unchanged (no syntax corruption)

- **SC-020**: Translations maintain technical terminology in English with target language explanations

## Assumptions

- OpenAI API access is available with sufficient rate limits for embedding generation (text-embedding-3-small) and chat completions (gpt-4-turbo)
- Qdrant Cloud Free Tier (100K vectors) is sufficient for entire textbook content + conversation history embeddings
- Neon Serverless Postgres Free Tier (0.5GB) is sufficient for 5 tables with expected user base during hackathon demo
- Railway.app Free Tier (500 hours/month) provides adequate uptime for FastAPI backend
- GitHub Pages has no bandwidth restrictions for textbook traffic during hackathon
- Better Auth library supports OAuth 2.0 for Google, GitHub, Discord without additional configuration
- Docusaurus 3.9 supports MDX components and custom tab implementations via Material-UI
- OpenAI ChatKit SDK integrates with Docusaurus sidebar for persistent chat widget
- UV package manager successfully installs all Python dependencies for FastAPI backend
- Test logs for code examples can be committed to companion repository without violating size limits

## Out of Scope

- Mobile native apps (iOS/Android) - textbook is web-responsive only
- Offline mode or Progressive Web App (PWA) functionality
- Video lectures or multimedia content beyond static images and diagrams
- Interactive code playgrounds or Jupyter notebook integration
- Real-time collaboration features (shared notes, group study)
- Discussion forums or community features
- Instructor dashboard or student analytics (beyond personal quiz scores)
- Certificate generation or completion badges
- Integration with Learning Management Systems (LMS like Moodle, Canvas)
- Payment processing or premium content tiers
- Content versioning or rollback for personalized pages
- A/B testing framework for educational content
- Advanced accessibility features beyond WCAG 2.1 AA (e.g., screen reader optimization)
- Content recommendation engine based on learning patterns
- Gamification elements (points, leaderboards, achievements)
- Email notifications for quiz results or new chapters

## Dependencies

- **External Services**:
  - OpenAI API (embeddings, chat completions) - paid service ($3-8/month estimated)
  - Qdrant Cloud (vector database) - free tier dependency
  - Neon Serverless Postgres (relational database) - free tier dependency
  - Railway.app (backend hosting) - free tier dependency
  - GitHub Pages (frontend hosting) - free tier dependency
  - OAuth providers: Google, GitHub, Discord - free tier APIs

- **Libraries & Frameworks**:
  - Docusaurus 3.9 (requires Node.js 20+)
  - React 19.2
  - OpenAI ChatKit SDK
  - Better Auth library
  - FastAPI (Python async framework)
  - OpenAI Agents SDK (for OLIVIA agent implementation)
  - Material-UI (for tab components)
  - UV package manager (Python dependencies)

- **Skills & Agents** (Claude Code):
  - summary-generator skill (pre-generate summaries during build)
  - quiz-generator skill (create chapter-end assessments)
  - content-implementer agent (write lesson content with tested code)
  - educational-validator agent (validate accuracy + citations)
  - ai-ml-engineer agent (build OLIVIA agent with OpenAI Agents SDK)
  - backend-architect agent (build FastAPI with SSE streaming)
  - ai-ui-specialist agent (build 4-tab system + ChatKit sidebar)

## Notes

- This specification follows Constitution v2.0.0 principles (8 core principles including Specification Primacy, Educational Excellence First, Unified Agent Architecture, Test-First Development)
- The 4-layer pedagogical framework (Manual → AI Collaboration → Intelligence Design → Spec-Driven) is applied across the 13-week curriculum
- Progressive complexity levels (A1-A2, B1-B2, C1-C2) are based on panaversity's CEFR-inspired proficiency framework
- Lesson ending protocol strictly enforces "Try With AI" only (no meta-commentary)
- Factual accuracy standards require committed test logs and authoritative citations
- Quiz requirements mandate 5-10 questions per chapter with 70% passing score
- Unified OLIVIA agent architecture uses OpenAI Agents SDK (agentic, not static API)
- Tab-based UI pattern matches panaversity ai-native book (same URL, query parameter switching)
- Free-tier infrastructure optimization achieves $0/month hosting (excluding OpenAI API)
- Hackathon scoring: 100 base points + 200 bonus points = 300 total
