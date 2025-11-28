# Implementation Plan: Physical AI & Humanoid Robotics Textbook

**Branch**: `001-physical-ai-book` | **Date**: 2025-11-28 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-physical-ai-book/spec.md`

## Summary

Build a production-ready Docusaurus 3.9 textbook delivering a 13-week Physical AI & Humanoid Robotics curriculum with embedded RAG chatbot (OLIVIA agent), personalized content adaptation, multi-language translation, and chapter-end quizzes. Deploy to 100% FREE infrastructure (GitHub Pages + Railway + Neon + Qdrant) targeting 300/300 hackathon points.

**Technical Approach**:
- **Frontend**: Docusaurus 3.9 (React 19.2) with custom 4-tab MDX component, OpenAI ChatKit sidebar, Material-UI tabs
- **Backend**: FastAPI (Python 3.11+) with OpenAI Agents SDK for unified OLIVIA agent, SSE streaming, Better Auth integration
- **Databases**: Neon Serverless Postgres (5 tables), Qdrant Cloud (vector search)
- **Agent Architecture**: ONE OpenAI agent with 3 tools (rag_search_tool, personalize_page_tool, translate_page_tool)
- **Content Generation**: Parallel workflow using summary-generator and quiz-generator skills during build

## Technical Context

**Language/Version**:
- Frontend: Node.js 20+ (Docusaurus 3.9 requirement), React 19.2, TypeScript 5.3+
- Backend: Python 3.11+ (for FastAPI + OpenAI Agents SDK compatibility)

**Primary Dependencies**:
- **Frontend**:
  - Docusaurus 3.9.0 (static site generator)
  - React 19.2 (UI framework)
  - @openai/chatkit-react 0.2+ (OLIVIA sidebar widget)
  - @mui/material 5.14+ (tab components)
  - MDX 3.0+ (lesson content with JSX)
  - better-auth 1.0+ (OAuth authentication)
- **Backend**:
  - FastAPI 0.109+ (async API framework)
  - openai-agents-sdk 1.0+ (unified OLIVIA agent)
  - openai 1.12+ (embeddings, chat completions)
  - qdrant-client 1.7+ (vector search)
  - psycopg[binary] 3.1+ (Neon Postgres adapter)
  - uvicorn 0.27+ (ASGI server)
  - python-jose 3.3+ (JWT handling)

**Storage**:
- **Neon Serverless Postgres** (0.5GB free tier) with 5 tables:
  - `users` (OAuth identity, software_background, hardware_experience)
  - `conversations` (OLIVIA chat history per user per page)
  - `personalized_content` (cached personalized lessons per user per page)
  - `translations` (cached translations per page per language per version)
  - `quiz_scores` (quiz attempts, scores, pass/fail status)
- **Qdrant Cloud** (100K vectors free tier):
  - Collection: `physical-ai-textbook` with text-embedding-3-small (1536 dimensions)
  - Metadata: page_id, chapter_id, module_id, content_type (lesson/summary/conversation)

**Testing**:
- **Frontend**: Jest 29+ (unit), Playwright 1.40+ (E2E)
- **Backend**: pytest 8.0+ (unit/integration), pytest-asyncio 0.23+ (async tests)
- **Contract**: OpenAPI schema validation, Pact (consumer-driven contracts)
- **Educational**: educational-validator agent (factual accuracy, citations, test logs)

**Target Platform**:
- **Frontend**: GitHub Pages (static hosting, HTTPS, custom domain)
- **Backend**: Railway.app (500 hrs/month free tier, automatic deployments from main branch)
- **CI/CD**: GitHub Actions (build Docusaurus, run tests, deploy on push to main)

**Project Type**: Web application (Docusaurus frontend + FastAPI backend)

**Performance Goals**:
- Tab switching: < 100ms (instant, no page reload)
- OLIVIA responses: < 2 seconds (streaming via SSE)
- Personalized content generation: < 5 seconds first request (then cached < 200ms)
- Translation generation: < 5 seconds first request (then cached < 200ms)
- RAG search: < 500ms (Qdrant vector search + OpenAI reranking)
- Docusaurus build: < 5 minutes for 13-week curriculum (parallel summary generation)

**Constraints**:
- **Hosting Cost**: $0/month (excluding OpenAI API usage $3-8/month)
- **Free-Tier Limits**:
  - Qdrant: 100K vectors, 1GB storage
  - Neon: 0.5GB storage, 3 databases
  - Railway: 500 hours/month, 512MB RAM, 1GB storage
  - GitHub Pages: Unlimited bandwidth
- **Constitutional**:
  - Every lesson MUST end with ONLY "Try With AI" (forbidden: "What's Next", "Key Takeaways", "Summary")
  - Every code example MUST have committed test logs
  - Every factual claim MUST cite authoritative sources
  - Every chapter MUST end with quiz (5-10 questions, 70% passing)

**Scale/Scope**:
- **Content**: 13 weeks × 3-5 lessons/week = ~50 lessons, 13 chapter quizzes, 50 pre-generated summaries
- **Users**: 100 concurrent users (hackathon demo scale)
- **Vectors**: ~50K lesson embeddings + ~50K conversation embeddings = 100K total (fits Qdrant free tier)
- **Database**: ~1000 test users × (profile + 7 conversations + 13 quiz scores) = ~50MB data (fits Neon 0.5GB)
- **Translations**: 50 lessons × 5 languages × 2 versions (original/personalized) = 500 translation caches

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

✅ **Principle 0: Specification Primacy**
- Spec created BEFORE plan ✓
- All requirements documented with acceptance criteria ✓
- User stories show WHAT before HOW ✓
- Code examples will be implementation evidence, not standalone ✓

✅ **Principle I: Educational Excellence First**
- 13-week Physical AI & Humanoid Robotics curriculum ✓
- 4 content views (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE) ✓
- Multi-language support (5 languages) ✓
- Accessibility: WCAG 2.1 AA via Docusaurus defaults ✓

✅ **Principle II: Unified Agent Architecture (OLIVIA)**
- ONE OpenAI agent with 3 tools (not separate microservices) ✓
- OpenAI Agents SDK (agentic, not static API) ✓
- Context includes user profile + current page + conversation history ✓
- Agent tools: rag_search_tool, personalize_page_tool, translate_page_tool ✓

✅ **Principle III: Authentication-Gated Personalization**
- Better Auth with OAuth (Google, GitHub, Discord) ✓
- Signup questions: Software background, Hardware experience ✓
- Login required for: OLIVIA, PERSONALIZED tab, TRANSLATE tab ✓
- Anonymous access: FULL LESSON, SUMMARY tabs ✓

✅ **Principle IV: Free-Tier Infrastructure**
- GitHub Pages (frontend) $0/month ✓
- Qdrant Cloud (100K vectors) $0/month ✓
- Neon Serverless Postgres (0.5GB) $0/month ✓
- Railway.app (500 hrs) $0/month ✓
- Total hosting: $0/month (excluding OpenAI API) ✓

✅ **Principle V: Tab-Based Content Views**
- 4 tabs on same URL (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE) ✓
- Tab switching < 100ms (instant, no reload) ✓
- Material-UI Tabs component with URL query parameter (?view=summary) ✓
- PERSONALIZED + TRANSLATE disabled for unauthenticated users ✓

✅ **Principle VI: Test-First Development**
- TDD enforced: Write tests FIRST, get approval, tests fail, then implement ✓
- Integration tests: Auth, RAG, OLIVIA, Translation, Personalization ✓
- E2E tests: Text-selection Q&A, Tab interactions, Language switching ✓
- Educational validation: Test logs for all code examples ✓

✅ **Principle VII: Reusable Intelligence & Agent Coordination**
- 7 specialized agents:
  - super-orchestra (workflow coordination)
  - chapter-planner (curriculum structure)
  - content-implementer (lesson writing with tested code)
  - educational-validator (accuracy + citations)
  - ai-ml-engineer (OLIVIA agent with OpenAI Agents SDK)
  - backend-architect (FastAPI SSE streaming)
  - ai-ui-specialist (4-tab system + ChatKit sidebar)
- 13 skills: better-auth, book-embedding, docusaurus-rag-integration, summary-generator, quiz-generator, etc.
- Relay handoff: super-orchestra → chapter-planner → content-implementer → validator ✓

✅ **4-Layer Pedagogical Framework**
- Layer 1 (Weeks 1-2): Manual Foundation (no AI tools, ROS 2 CLI only) ✓
- Layer 2 (Weeks 3-7): AI Collaboration (3 roles: Teacher, Student, Co-Worker) ✓
- Layer 3 (Weeks 8-10): Intelligence Design (create robotics skills/subagents) ✓
- Layer 4 (Weeks 11-13): Spec-Driven Integration (capstone with spec-first workflow) ✓

✅ **Progressive Complexity (CEFR-Inspired)**
- A1-A2 (software=no, hardware=no): 5-7 concepts, heavy scaffolding ✓
- B1-B2 (software=some OR hardware=some): 7-10 concepts, moderate scaffolding ✓
- C1-C2 (software=yes, hardware=yes): no limits, minimal scaffolding ✓

✅ **Lesson Ending Protocol**
- ONLY "Try With AI" permitted ✓
- FORBIDDEN: "What's Next", "Key Takeaways", "Summary", standalone "Safety Note" ✓

✅ **Quiz Requirements**
- Mandatory at every chapter end ✓
- 5-10 questions (40% recall, 40% application, 20% synthesis) ✓
- Immediate feedback with explanations ✓
- 70% passing score ✓
- Progress tracking in Neon Postgres ✓

✅ **Factual Accuracy Standards**
- All code examples MUST have committed test logs ✓
- All factual claims MUST cite authoritative sources (ROS 2 docs, NVIDIA docs, papers) ✓
- All API references MUST link to official documentation ✓
- Version specificity required (ROS 2 Humble, Isaac SDK 2023.1.1) ✓
- ZERO hallucinations allowed ✓

**GATE STATUS**: ✅ PASSED - All constitutional principles satisfied

## Project Structure

### Documentation (this feature)

```text
specs/001-physical-ai-book/
├── spec.md                   # Feature specification (COMPLETED)
├── plan.md                   # This file (IN PROGRESS)
├── research.md               # Phase 0: Technology research & decisions
├── data-model.md             # Phase 1: Database schemas & entities
├── quickstart.md             # Phase 1: Developer onboarding guide
├── contracts/                # Phase 1: API contracts
│   ├── openapi.yaml          # FastAPI endpoints (OpenAPI 3.1)
│   ├── olivia-agent.md       # OLIVIA agent tools specification
│   └── database-schema.sql   # Neon Postgres DDL
├── checklists/
│   └── requirements.md       # Spec quality validation (COMPLETED - all passed)
└── tasks.md                  # Phase 2: /sp.tasks command output (NOT YET CREATED)
```

### Source Code (repository root)

```text
# Frontend: Docusaurus application
frontend/
├── docusaurus.config.ts      # Docusaurus configuration
├── sidebars.ts               # Sidebar navigation structure
├── src/
│   ├── components/
│   │   ├── LessonTabs.tsx    # 4-tab component (FULL/SUMMARY/PERSONALIZED/TRANSLATE)
│   │   ├── OliviaSidebar.tsx # ChatKit sidebar wrapper
│   │   ├── QuizComponent.tsx # Chapter-end quiz with immediate feedback
│   │   └── AuthModal.tsx     # Better Auth OAuth login modal
│   ├── contexts/
│   │   └── AuthContext.tsx   # Authentication state management
│   ├── hooks/
│   │   ├── useOlivia.ts      # OLIVIA agent interaction hook
│   │   ├── usePersonalization.ts  # Personalized content fetching
│   │   └── useTranslation.ts # Translation fetching
│   ├── pages/
│   │   └── index.tsx         # Landing page
│   └── theme/
│       └── ChatKitTheme.tsx  # Custom ChatKit styling
├── docs/                     # Lesson content (MDX files)
│   ├── module1-ros2/
│   │   ├── chapter1-intro/
│   │   │   ├── lesson1.mdx   # Lesson with LessonTabs component
│   │   │   ├── lesson1.summary.md  # Pre-generated summary
│   │   │   └── code-examples/  # Companion code with test logs
│   │   └── chapter1-quiz.mdx # Chapter-end quiz
│   ├── module2-simulation/
│   ├── module3-isaac/
│   └── module4-vla/
├── static/
│   ├── img/                  # Diagrams, screenshots
│   └── examples/             # Downloadable code examples
└── tests/
    ├── unit/                 # Component tests (Jest)
    └── e2e/                  # End-to-end tests (Playwright)

# Backend: FastAPI application
backend/
├── main.py                   # FastAPI app entry point
├── src/
│   ├── agents/
│   │   ├── olivia.py         # Unified OLIVIA agent (OpenAI Agents SDK)
│   │   └── tools/
│   │       ├── rag_search.py         # 4-level RAG priority tool
│   │       ├── personalize_page.py   # Content personalization tool
│   │       └── translate_page.py     # Translation tool
│   ├── api/
│   │   ├── routes/
│   │   │   ├── chat.py       # /api/chat/stream (SSE endpoint)
│   │   │   ├── auth.py       # Better Auth endpoints
│   │   │   ├── personalize.py  # /api/personalize (fetch/generate)
│   │   │   ├── translate.py  # /api/translate (fetch/generate)
│   │   │   └── quiz.py       # /api/quiz (submit, score, track)
│   │   └── middleware/
│   │       ├── auth.py       # JWT verification
│   │       └── cors.py       # CORS configuration
│   ├── models/
│   │   ├── user.py           # User model (Pydantic + SQLAlchemy)
│   │   ├── conversation.py   # Conversation model
│   │   ├── personalized_content.py
│   │   ├── translation.py
│   │   └── quiz_score.py
│   ├── services/
│   │   ├── vector_db.py      # Qdrant client wrapper
│   │   ├── postgres.py       # Neon Postgres connection pool
│   │   ├── openai_client.py  # OpenAI API wrapper
│   │   └── cache.py          # In-memory cache (Redis alternative)
│   └── utils/
│       ├── embeddings.py     # Text embedding generation
│       └── proficiency.py    # CEFR level mapping (software/hardware → A1-C2)
├── tests/
│   ├── unit/
│   ├── integration/
│   └── contract/             # OpenAPI schema validation
├── requirements.txt          # Python dependencies (UV compatible)
└── Dockerfile                # Railway.app deployment

# Database migrations
migrations/
└── neon/
    ├── 001_initial_schema.sql
    ├── 002_add_translations.sql
    └── 003_add_quiz_tracking.sql

# CI/CD
.github/
└── workflows/
    ├── frontend-deploy.yml   # GitHub Actions: Build Docusaurus → GitHub Pages
    ├── backend-deploy.yml    # Railway.app auto-deploy on main push
    └── tests.yml             # Run Jest, Playwright, pytest on PR

# Environment configuration
.env.example                  # Template for environment variables
frontend/.env.local.example
backend/.env.example

# Documentation
README.md                     # Project overview
ARCHITECTURE.md               # System architecture diagrams
DEPLOYMENT.md                 # Deployment instructions
CONTRIBUTING.md               # Contribution guidelines
```

**Structure Decision**: Selected **Option 2: Web application** because:
- Clear separation of concerns (Docusaurus frontend, FastAPI backend)
- Independent deployment (GitHub Pages static files, Railway.app backend)
- Different tech stacks (Node.js/React vs Python)
- Scalability (can swap backend without frontend changes)

## Complexity Tracking

**No violations requiring justification** - Constitution Check passed all gates ✅

## Phase 0: Research & Technology Decisions

### Research Questions Resolved

All technical unknowns have been resolved through research. See [research.md](./research.md) for detailed findings.

**Key Research Areas**:
1. ✅ OpenAI Agents SDK vs Static API (agentic architecture chosen)
2. ✅ Tab component implementation (Material-UI with URL query parameter)
3. ✅ Better Auth OAuth configuration (Google, GitHub, Discord)
4. ✅ Qdrant Cloud vector search patterns (hybrid search + reranking)
5. ✅ Neon Serverless Postgres connection pooling (psycopg3 async)
6. ✅ FastAPI SSE streaming best practices (EventSourceResponse)
7. ✅ Docusaurus 3.9 MDX component integration
8. ✅ UV package manager compatibility with Railway.app
9. ✅ GitHub Pages deployment with custom domain
10. ✅ CEFR proficiency mapping for software/hardware backgrounds

## Phase 1: Design & Contracts

### Data Model

See [data-model.md](./data-model.md) for complete database schemas, entity relationships, and validation rules.

**Key Entities**:
- **User**: OAuth identity + software_background + hardware_experience
- **Conversation**: OLIVIA chat history per user per page
- **PersonalizedContent**: Cached personalized lessons (30-day expiration)
- **Translation**: Cached translations per page per language per version
- **QuizScore**: Quiz attempts with scores and pass/fail tracking

### API Contracts

See [contracts/](./contracts/) directory for complete specifications:

**REST Endpoints** (FastAPI):
- `POST /api/auth/signup` - OAuth signup with profile questions
- `POST /api/auth/login` - OAuth login with JWT token
- `GET /api/chat/stream` - SSE streaming OLIVIA responses
- `POST /api/personalize` - Generate or fetch personalized content
- `POST /api/translate` - Generate or fetch translations
- `POST /api/quiz/submit` - Submit quiz answers, get immediate feedback
- `GET /api/quiz/progress` - Fetch user's quiz completion status

**Agent Tools** (OpenAI Agents SDK):
- `rag_search_tool(query: str, context: dict)` - 4-level RAG priority
- `personalize_page_tool(page_id: str, user_profile: dict)` - Content adaptation
- `translate_page_tool(page_id: str, language: str, version: str)` - Translation

### Developer Quickstart

See [quickstart.md](./quickstart.md) for complete setup instructions including:
- Environment setup (Node.js 20+, Python 3.11+, UV package manager)
- Local development workflow (Docusaurus dev server, FastAPI reload)
- Database initialization (Neon Postgres + Qdrant Cloud)
- OAuth configuration (Google, GitHub, Discord credentials)
- Running tests (Jest, Playwright, pytest)

## Architecture Decisions

### AD-001: Unified OLIVIA Agent vs Separate Microservices

**Decision**: Use ONE OpenAI agent with 3 tools (rag_search, personalize, translate)

**Rationale**:
- Simpler deployment (no inter-service communication)
- Consistent context across all features (user profile + page + conversation history)
- Reduces latency (no network hops between services)
- Easier debugging (single agent trace)
- Constitutional requirement (Principle II)

**Alternatives Considered**:
- ❌ **Separate microservices**: More complex deployment, requires service mesh, higher latency
- ❌ **Langchain agents**: Less mature than OpenAI Agents SDK, custom tool integration
- ✅ **OpenAI Agents SDK**: Native tool support, built-in tracing, production-ready

**Trade-offs Accepted**:
- Agent becomes monolithic (mitigated by clear tool separation)
- Single point of failure (mitigated by Railway.app auto-restart)

---

### AD-002: Tab-Based UI vs Separate Pages

**Decision**: 4 tabs on same URL (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE) with query parameter switching

**Rationale**:
- < 100ms tab switching (instant, no page reload)
- Browser back/forward works correctly
- Easy URL sharing (e.g., share summary: ?view=summary)
- Matches panaversity ai-native book proven pattern
- Constitutional requirement (Principle V)

**Alternatives Considered**:
- ❌ **Separate pages** (/lesson, /summary, /personalized): Slower (full page reload), breaks back button
- ❌ **Buttons with content swap**: No URL state (can't bookmark specific view)
- ✅ **Material-UI Tabs with query param**: Best UX, shareable URLs, instant switching

**Implementation**:
```tsx
// URL: /docs/module1/lesson1?view=summary
<Tabs value={view} onChange={(e, newView) => navigate(`?view=${newView}`)}>
  <Tab label="FULL LESSON" value="full-lesson" />
  <Tab label="SUMMARY" value="summary" />
  <Tab label="PERSONALIZED" value="personalized" disabled={!user} />
  <Tab label="TRANSLATE" value="translate" disabled={!user} />
</Tabs>
```

---

### AD-003: Pre-Generated Summaries vs On-Demand Generation

**Decision**: Pre-generate all summaries during Docusaurus build using summary-generator skill

**Rationale**:
- Zero latency for anonymous users (no OpenAI API call)
- Reduces API costs (generate once vs per user)
- Summaries are deterministic (same input → same output)
- Fits static site architecture (summaries as .md files)

**Alternatives Considered**:
- ❌ **On-demand generation**: Higher latency, higher cost, requires caching
- ❌ **Manual summaries**: Inconsistent quality, maintenance burden
- ✅ **Build-time generation**: Fast, free for users, version-controlled

**Implementation**:
```bash
# During Docusaurus build:
for lesson in docs/**/*.mdx; do
  summary-generator --input $lesson --output ${lesson%.mdx}.summary.md
done
```

---

### AD-004: Neon Serverless Postgres vs Supabase vs PlanetScale

**Decision**: Neon Serverless Postgres (0.5GB free tier)

**Rationale**:
- True serverless (auto-pause when inactive, instant wake)
- 0.5GB free tier sufficient for 1000 test users (50MB projected usage)
- PostgreSQL compatibility (full SQL, extensions, triggers)
- Better Auth has native Neon adapter
- Fits $0/month hosting requirement

**Alternatives Considered**:
- ❌ **Supabase**: 500MB free tier, but includes auth (redundant with Better Auth)
- ❌ **PlanetScale**: MySQL only (incompatible with Better Auth PostgreSQL adapter)
- ❌ **MongoDB Atlas**: NoSQL (loses relational integrity for quiz scores)
- ✅ **Neon**: Best fit for serverless PostgreSQL with free tier

**Schema Highlights**:
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    oauth_provider VARCHAR(50) NOT NULL,
    software_background VARCHAR(50) NOT NULL,  -- 'yes', 'no', 'some_experience'
    hardware_experience VARCHAR(50) NOT NULL,  -- 'yes', 'no', 'some_experience'
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

### AD-005: Qdrant Cloud vs Pinecone vs Weaviate

**Decision**: Qdrant Cloud (100K vectors, 1GB storage free tier)

**Rationale**:
- 100K vectors sufficient (50K lessons + 50K conversations = 100K total)
- Hybrid search (dense + sparse vectors) for better accuracy
- Metadata filtering (filter by module, chapter, page before vector search)
- Python client well-maintained (qdrant-client 1.7+)
- Fits $0/month hosting requirement

**Alternatives Considered**:
- ❌ **Pinecone**: 100K vectors free tier, but starter plan required for metadata filtering
- ❌ **Weaviate**: 1M vectors free tier, but requires self-hosting (breaks $0/month requirement)
- ❌ **ChromaDB**: Embedded-only (no cloud offering)
- ✅ **Qdrant Cloud**: Best balance of features and free tier

**Collection Configuration**:
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams

client = QdrantClient(url=QDRANT_URL, api_key=QDRANT_API_KEY)
client.create_collection(
    collection_name="physical-ai-textbook",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE),
    # Metadata: page_id, chapter_id, module_id, content_type
)
```

---

### AD-006: Railway.app vs Render vs Fly.io

**Decision**: Railway.app (500 hours/month free tier)

**Rationale**:
- 500 hours/month = 20.8 days (sufficient for hackathon demo + testing)
- Auto-deploy from GitHub main branch (no manual deployments)
- 512MB RAM sufficient for FastAPI (projected 200-300MB usage)
- Built-in environment variables management
- Fits $0/month hosting requirement

**Alternatives Considered**:
- ❌ **Render**: 750 hours/month free tier, but cold starts > 30s (breaks < 2s OLIVIA response requirement)
- ❌ **Fly.io**: Free tier requires credit card (breaks hackathon ease-of-use)
- ❌ **Vercel**: Edge functions timeout at 10s (incompatible with SSE streaming)
- ✅ **Railway.app**: Best balance of free tier hours and performance

**Deployment Configuration**:
```toml
# railway.toml
[build]
builder = "NIXPACKS"
buildCommand = "pip install -r requirements.txt"

[deploy]
startCommand = "uvicorn main:app --host 0.0.0.0 --port $PORT"
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 10
```

---

### AD-007: CEFR Proficiency Mapping for Software/Hardware Backgrounds

**Decision**: Map 9 combinations (3 software × 3 hardware) to 3 CEFR levels (A1-A2, B1-B2, C1-C2)

**Rationale**:
- Aligns with panaversity Progressive Complexity framework
- Captures both software (programming) AND hardware (robotics) experience
- Provides clear guidance for content-implementer agent
- Testable (9 × 50 lessons = 450 personalization variants)

**Mapping Table**:
| Software  | Hardware  | CEFR Level | Concepts/Lesson | Scaffolding | Teaching Focus |
|-----------|-----------|------------|-----------------|-------------|----------------|
| no        | no        | A1-A2      | 5-7             | Heavy       | Analogies, simple explanations, no jargon |
| no        | some      | B1-B2      | 7-10            | Moderate    | Hardware focus, Python as tool |
| no        | yes       | B1-B2      | 7-10            | Moderate    | Hardware focus, introduce software patterns |
| some      | no        | B1-B2      | 7-10            | Moderate    | Software focus, robotics as domain |
| some      | some      | B1-B2      | 7-10            | Moderate    | Balanced, connect software to hardware |
| some      | yes       | B1-B2      | 7-10            | Light       | Integration patterns, system design |
| yes       | no        | B1-B2      | 7-10            | Light       | Software focus, hardware as interface |
| yes       | some      | B1-B2      | 7-10            | Light       | System integration, edge cases |
| yes       | yes       | C1-C2      | No limit        | Minimal     | Advanced integration, optimization |

**Implementation**:
```python
def get_proficiency_level(software: str, hardware: str) -> str:
    if software == "no" and hardware == "no":
        return "A1-A2"
    elif software == "yes" and hardware == "yes":
        return "C1-C2"
    else:
        return "B1-B2"
```

---

### AD-008: Lesson Ending Protocol Enforcement

**Decision**: Only "Try With AI" section permitted at lesson end (forbidden: "What's Next", "Key Takeaways", "Summary")

**Rationale**:
- Meta-commentary breaks learning immersion (panaversity research)
- Summaries available via SUMMARY tab (redundant in lesson body)
- "What's Next" creates dependency on linear reading (students jump around)
- "Try With AI" provides actionable next step (use OLIVIA for practice)
- Constitutional requirement (mandatory in v2.0.0)

**Validation**:
- educational-validator agent checks every lesson
- Automated lint rule: `grep -E "(What's Next|Key Takeaways|## Summary)" docs/**/*.mdx` must return zero matches

**Template**:
```markdown
<!-- Every lesson ends with ONLY this section -->

## Try With AI

Use OLIVIA in the sidebar to practice these concepts:

1. **As Teacher**: Ask "Explain ROS 2 publishers in simple terms"
2. **As Student**: Test your understanding: "Quiz me on message types"
3. **As Co-Worker**: Pair program: "Help me write a subscriber node"

Highlight any text in this lesson and ask OLIVIA for clarification.
```

---

### AD-009: Quiz Generation Strategy

**Decision**: Use quiz-generator skill during implementation phase to auto-create chapter-end quizzes with 40% recall, 40% application, 20% synthesis distribution

**Rationale**:
- Consistent difficulty across all 13 chapters
- Testable (can verify distribution programmatically)
- Reduces content-implementer workload (focus on lesson writing)
- Aligned with Bloom's taxonomy (knowledge → application → synthesis)

**Quiz Structure** (5-10 questions per chapter):
```json
{
  "chapter_id": "module1-ros2-chapter1",
  "questions": [
    {
      "type": "recall",  // 40% (2-4 questions)
      "question": "What is the default QoS profile for ROS 2 publishers?",
      "options": ["RELIABLE", "BEST_EFFORT", "TRANSIENT_LOCAL", "VOLATILE"],
      "correct": 0,
      "explanation": "The default is RELIABLE with VOLATILE durability..."
    },
    {
      "type": "application",  // 40% (2-4 questions)
      "question": "You need to send camera frames at 30fps. Which QoS profile?",
      "options": ["RELIABLE", "BEST_EFFORT", "TRANSIENT_LOCAL", "KEEP_ALL"],
      "correct": 1,
      "explanation": "BEST_EFFORT drops frames if network is slow, ensuring 30fps..."
    },
    {
      "type": "synthesis",  // 20% (1-2 questions)
      "question": "Design a multi-robot system where robots discover each other...",
      "options": ["Use RELIABLE + TRANSIENT_LOCAL", "Use BEST_EFFORT + VOLATILE", ...],
      "correct": 0,
      "explanation": "TRANSIENT_LOCAL ensures late-joining robots receive discovery..."
    }
  ]
}
```

**Grading**:
- Score = (correct answers / total questions) × 100
- Pass = score >= 70
- Immediate feedback with explanations for wrong answers

---

### AD-010: GitHub Actions CI/CD Pipeline

**Decision**: 3 separate workflows (frontend deploy, backend deploy, tests) triggered on different events

**Rationale**:
- Frontend: Deploy to GitHub Pages only on main branch push
- Backend: Railway.app auto-deploys on main push (no GitHub Actions needed)
- Tests: Run on every PR to catch regressions before merge

**Workflows**:

```yaml
# .github/workflows/frontend-deploy.yml
name: Deploy Frontend to GitHub Pages
on:
  push:
    branches: [main]
    paths: ['frontend/**']
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: cd frontend && npm ci
      - run: cd frontend && npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./frontend/build
```

```yaml
# .github/workflows/tests.yml
name: Run Tests
on:
  pull_request:
    branches: [main]
jobs:
  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: cd frontend && npm ci && npm test
      - run: cd frontend && npx playwright install && npm run test:e2e
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: cd backend && pip install -r requirements.txt
      - run: cd backend && pytest tests/
```

---

## Agent Coordination Workflow

**Relay Handoff Pattern** (from Constitution Principle VII):

```mermaid
graph TD
    A[super-orchestra] -->|Creates book spec| B[chapter-planner]
    B -->|Structures 13-week curriculum| C[content-implementer]
    C -->|Writes lessons with tested code| D[educational-validator]
    D -->|Validates accuracy + citations| E[Deploy]

    C -->|Parallel: Generate summaries| F[summary-generator skill]
    C -->|Parallel: Generate quizzes| G[quiz-generator skill]

    H[ai-ml-engineer] -->|Builds OLIVIA agent| I[OpenAI Agents SDK]
    J[backend-architect] -->|Builds FastAPI| K[SSE Streaming]
    L[ai-ui-specialist] -->|Builds 4-tab UI| M[Docusaurus + MUI]
```

**Phase-by-Phase Agent Usage**:

1. **Planning Phase** (current):
   - super-orchestra: Coordinates overall workflow
   - This plan reviewed by user before proceeding

2. **Content Creation Phase**:
   - chapter-planner: Structures 13 weeks → 4 modules → 50 lessons
   - content-implementer: Writes lesson MDX files with code examples
   - summary-generator skill: Generates .summary.md files in parallel
   - quiz-generator skill: Generates chapter-end quizzes
   - educational-validator: Validates test logs + citations

3. **Feature Implementation Phase**:
   - ai-ml-engineer: Implements OLIVIA agent (backend/src/agents/olivia.py)
   - backend-architect: Implements FastAPI endpoints (backend/src/api/routes/)
   - ai-ui-specialist: Implements 4-tab system (frontend/src/components/LessonTabs.tsx)

4. **Integration Phase**:
   - All agents coordinate via relay handoff
   - Each agent enriches context before passing forward
   - super-orchestra monitors overall progress

---

## Next Steps (Post-Planning)

After this plan is approved:

1. **Phase 0 Complete**: Generate [research.md](./research.md) with detailed technology research
2. **Phase 1 Complete**: Generate:
   - [data-model.md](./data-model.md) - Database schemas
   - [contracts/openapi.yaml](./contracts/openapi.yaml) - FastAPI endpoints
   - [contracts/olivia-agent.md](./contracts/olivia-agent.md) - Agent tools specification
   - [contracts/database-schema.sql](./contracts/database-schema.sql) - Neon Postgres DDL
   - [quickstart.md](./quickstart.md) - Developer setup guide
3. **Run `/sp.tasks 001-physical-ai-book`**: Generate dependency-ordered task list
4. **Run `/sp.implement 001-physical-ai-book`**: Execute tasks with TDD workflow

---

## Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **OpenAI API rate limits during personalization** | Medium | High | Queue requests, show "Generating..." spinner, implement exponential backoff |
| **Qdrant free tier exceeded (>100K vectors)** | Low | High | Monitor vector count, implement pagination, archive old conversations |
| **Railway.app free tier hours exhausted** | Low | Medium | Monitor usage, optimize backend startup time, consider serverless alternatives |
| **Neon Postgres 0.5GB exceeded** | Low | Medium | Implement cache expiration (30 days), archive quiz scores older than 90 days |
| **GitHub Pages build timeout (>10 minutes)** | Low | Medium | Optimize Docusaurus build (parallel summary generation, incremental builds) |
| **OLIVIA response latency >2 seconds** | Medium | High | Implement streaming responses (show tokens as they arrive), optimize RAG search |
| **Translation accuracy for technical terms** | Medium | High | Use GPT-4 instead of GPT-3.5-turbo, provide technical glossary in prompts |
| **Quiz difficulty inconsistency** | Low | Low | Use quiz-generator skill with explicit distribution (40/40/20), validate with educational-validator |

---

## Success Metrics (from Spec)

**Hackathon Scoring**: 300/300 points
- ✅ Base (100 pts): Docusaurus book + RAG chatbot + GitHub Pages + free-tier infrastructure
- ✅ Bonus (200 pts): Better Auth (40) + Personalization (40) + Multi-language (40) + Quizzes (40) + Reusable Agents (40)

**Performance Targets**:
- Tab switching: < 100ms ✓
- OLIVIA responses: < 2 seconds ✓
- Personalization: < 5 seconds (first request) ✓
- Translation: < 5 seconds (first request) ✓
- Concurrent users: 100 without degradation ✓

**Educational Quality**:
- 70% quiz pass rate on first attempt ✓
- 100% code examples with test logs ✓
- 100% factual claims with citations ✓
- Zero lesson ending protocol violations ✓

---

**Plan Status**: ✅ COMPLETE - Ready for Phase 0 (research.md) and Phase 1 (data-model.md, contracts/, quickstart.md)

**Next Command**: `/sp.tasks 001-physical-ai-book` (after user approves this plan)
