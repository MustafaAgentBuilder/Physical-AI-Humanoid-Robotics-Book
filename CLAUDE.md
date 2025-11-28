# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**TutorGPT - AI-Powered Learning Platform for Docusaurus Books**

This is a complete AI-driven development system for building production-ready Docusaurus documentation books with an embedded AI tutor (OLIVIA) that provides:
- **3-Tab Content System**: Original, Summary (pre-generated), Personalized (user-specific)
- **OLIVIA AI Tutor**: Autonomous sidebar agent with RAG, conversation memory, and adaptive teaching
- **Text-Selection Q&A**: Highlight text → Ask question → Get contextual answer
- **User Authentication**: Mandatory OAuth for personalized features (Better Auth)
- **Learning Journey Tracking**: Detects confusion, tracks mastery, adapts teaching pace
- **100% FREE Infrastructure**: GitHub Pages, Qdrant Cloud, Railway.app free tiers

**Total Hosting Cost**: $0/month

---

## Project Architecture

### Two Major Features

#### Feature 1: Sidebar Agent (OLIVIA/TutorGPT) 🤖
**What**: ChatKit widget in sidebar with action buttons and text-selection Q&A
**Auth Required**: YES - User must login to access sidebar agent

**Components**:
- ChatKit sidebar widget (always visible when logged in)
- 4 Action Buttons: Summary, Explain, Main Points, Example, Ask Tutor
- Text-selection Q&A (highlight text → automatic explanation)
- Conversation memory (last 7 messages prioritized, full history available)
- Streaming responses (SSE from FastAPI)
- User profile awareness (adapts to learning style/experience)

**User Flow**:
1. User clicks sidebar agent icon
2. System checks authentication
   - Not logged in → Show signup/login modal
   - Logged in → Open chat with conversation history
3. User asks questions or highlights text
4. OLIVIA searches book content via RAG (Qdrant)
5. Generates contextual answer streaming in real-time

**Technical Stack**:
- Frontend: OpenAI ChatKit SDK + custom React components
- Backend: FastAPI with SSE endpoints
- RAG: Qdrant Cloud (100K vectors free tier)
- Memory: Last 7 messages in context, full history in DB
- Auth: Better Auth (OAuth + JWT)

---

#### Feature 2: 3-Tab Personalized Content 📝
**What**: Every lesson page has 3 tabs with different content views
**Auth Required**: YES - Only for Personalized tab

**Tab System**:

1. **Original Tab** (Default)
   - Full book content as written
   - No login required
   - Everyone can access

2. **Summary Tab**
   - Pre-generated summary (200-400 words)
   - Generated BEFORE deployment (one-time for all pages)
   - No login required
   - Loads instantly (<200ms)

3. **Personalized Tab** (Requires Login!)
   - Content adapted to user profile
   - Generated on-demand when first clicked
   - Cached per user per page
   - First generation: 3-5 seconds
   - From cache: <500ms

**Personalization Questions** (Asked during signup):
1. Programming experience? (None/Beginner/Intermediate/Expert)
2. AI experience? (None/Beginner/Intermediate/Expert)
3. Learning style? (Visual/Hands-on/Theoretical/Mixed)
4. Preferred language? (English/Spanish/Urdu/Hindi)

**User Flow**:
1. User clicks "Personalized" tab
2. System checks authentication
   - Not logged in → Show signup/login modal
   - First-time signup → Ask 4 personalization questions
   - Returning user → Check cache
3. Generate or load personalized content
4. Display adapted to user's profile

**Content Adaptation**:
- **Beginners**: More analogies, step-by-step, simple language
- **Experts**: Architectural decisions, trade-offs, best practices
- **Visual learners**: Diagrams, structured layouts, formatting
- **Hands-on learners**: Code examples, practice exercises
- **Theoretical learners**: Conceptual frameworks, theory-first

---

### Authentication Flow (Shared by Both Features)

**When Required**:
- User clicks "Personalized" tab → Must login
- User clicks "Sidebar Agent" → Must login
- User clicks Action Buttons → Must login
- User uses Text-Selection Q&A → Must login

**Signup Flow** (One-time):
1. User clicks protected feature
2. Show signup/login modal
3. Signup: Email, Password, Full Name
4. Ask 4 personalization questions
5. Create user profile
6. Grant access to both sidebar agent AND personalized content

**Login Flow**:
- Email + Password
- JWT token for session management
- Persist session across browser restarts
- OAuth optional (Google/GitHub/Discord)

**What Users Can Do Without Login**:
- ✅ Read book (Original tab)
- ✅ View summaries (Summary tab)
- ✅ Navigate all pages
- ❌ Cannot use Personalized tab
- ❌ Cannot use Sidebar Agent
- ❌ Cannot use Action Buttons

---

## Tech Stack

### Frontend
- **Docusaurus 3.9** - Static site generator (requires Node.js 20+)
- **React 19.2** - UI components
- **MDX** - Markdown with JSX components
- **OpenAI ChatKit** - Sidebar chat widget
- **Better Auth** - Authentication library

### Backend
- **FastAPI** - Python backend with async support
- **OpenAI API** - text-embedding-3-small for embeddings, GPT-4 for responses
- **Qdrant Cloud** - Vector database (free tier: 100K vectors, 1GB)
- **PostgreSQL** - User profiles, session data, cached personalized content
- **Better Auth** - OAuth, JWT, session management

### Deployment
- **GitHub Pages** - Static site hosting (100% FREE)
- **Railway.app** - FastAPI backend (500 hrs/month free)
- **GitHub Actions** - CI/CD automation

### Development
- **UV package manager** - For Python dependencies and backend server
- **npm** - For Node.js dependencies (Docusaurus)

---

## Available Skills (10 Total)

### Existing Skills (Use These)
1. **Docusaurus_Book_Creation_Skill** (global) - Build Docusaurus books, MDX, AI search
2. **book-scaffolding** (project) - Cognitive load management, lesson planning
3. **better-auth** (project) 🆕 - OAuth, JWT, user profiles, RBAC
4. **book-embedding** (project) 🆕 - Vector embeddings automation, Qdrant integration
5. **docusaurus-rag-integration** (project) 🆕 - ChatKit embedding, 3-tab UI, text-selection
6. **RAG_&_Vector_Database_Skill** (global) - Qdrant Cloud, text-selection patterns
7. **openai-agents-sdk** (global) - OLIVIA agent design, autonomous agents
8. **openai-chatkit** (global) - ChatKit widget, streaming UI
9. **FastAPI_Backend_Development_Skill** (global) - SSE streaming, RAG endpoints, CORS
10. **Static_Site_Deployment_Skill** (global) - GitHub Pages, Vercel, Netlify

### Do NOT Create New Skills
All necessary skills exist. Map existing skills to agents instead.

---

## Skill-to-Agent Mapping

### Phase 1: Book Creation & Deployment
| Task | Skills | Agent | Workflow |
|------|--------|-------|----------|
| Create book structure | `Docusaurus_Book_Creation_Skill`, `book-scaffolding` | `chapter-planner` | `/sp.specify`, `/sp.plan` |
| Write lessons | `book-scaffolding`, `content-evaluation-framework` | `content-implementer` | `/sp.implement` |
| Quality check | `content-evaluation-framework` | `educational-validator` | Auto during implementation |
| Deploy to GitHub Pages | `Static_Site_Deployment_Skill`, `docusaurus-deployer` | Automated | `/sp.git.commit_pr` |

### Phase 2: Vector Embeddings & Summaries
| Task | Skills | Agent | Workflow |
|------|--------|-------|----------|
| Generate embeddings | `book-embedding`, `RAG_&_Vector_Database_Skill` | `ai-ml-engineer` | `uv run python embed_book.py --docs-dir ./docs` |
| Pre-generate summaries | `book-embedding`, `prompt-engineering` | `ai-ml-engineer` | `uv run python generate_summaries.py --docs-dir ./docs` |

### Phase 3: OLIVIA Agent & RAG Backend
| Task | Skills | Agent | Workflow |
|------|--------|-------|----------|
| Design OLIVIA agent | `openai-agents-sdk`, `prompt-engineering` | `ai-ml-engineer` | Agent design with RAG tool, memory, adaptive teaching |
| Build RAG system | `RAG_&_Vector_Database_Skill`, `book-embedding` | `ai-ml-engineer` | Qdrant search, 4-level priority, reranking |
| Build FastAPI backend | `FastAPI_Backend_Development_Skill` | `backend-architect` | Endpoints: `/api/chat`, `/api/action`, `/api/highlight`, `/api/session` |
| Personalized content generation | `openai-agents-sdk`, `prompt-engineering` | `ai-ml-engineer` | On-demand generation based on user profile |

### Phase 4: Authentication & User Management
| Task | Skills | Agent | Workflow |
|------|--------|-------|----------|
| User signup/login | `better-auth`, `FastAPI_Backend_Development_Skill` | `backend-architect` | OAuth + JWT, 4-question personalization quiz |
| User profiles | `better-auth` | `backend-architect` | Store preferences, learning journey, caching |
| Session management | `better-auth`, `FastAPI_Backend_Development_Skill` | `backend-architect` | JWT tokens, persist across restarts |

### Phase 5: Frontend Integration
| Task | Skills | Agent | Workflow |
|------|--------|-------|----------|
| 3-tab UI | `docusaurus-rag-integration` | `ai-ui-specialist` | Original, Summary, Personalized tabs on every page |
| Sidebar ChatKit | `docusaurus-rag-integration`, `openai-chatkit` | `ai-ui-specialist` | Embed ChatKit widget, action buttons |
| Text-selection Q&A | `docusaurus-rag-integration` | `ai-ui-specialist` | Detect highlights, send to OLIVIA |
| Auth modals | `docusaurus-rag-integration`, `better-auth` | `ai-ui-specialist` | Signup/login UI, personalization questions |
| Profile settings | `docusaurus-rag-integration`, `better-auth` | `ai-ui-specialist` | UI to change personalization answers |

---

## Specialized Agents

### 1. `chapter-planner` Agent
**Uses**: `book-scaffolding`, `Docusaurus_Book_Creation_Skill`
**Responsibilities**:
- Break book into parts/chapters/lessons
- Define lesson outline
- Create chapter structure

### 2. `content-implementer` Agent
**Uses**: `book-scaffolding`, `content-evaluation-framework`
**Responsibilities**:
- Write lesson content (markdown)
- Create code examples
- Generate quizzes/exercises

### 3. `ai-ml-engineer` Agent ⭐ **MOST IMPORTANT**
**Uses**: `openai-agents-sdk`, `RAG_&_Vector_Database_Skill`, `book-embedding`, `prompt-engineering`
**Responsibilities**:
- Design OLIVIA agent architecture (autonomous agent with RAG, memory, adaptive teaching)
- Implement RAG tool (search_book_content with 4-level priority)
- Build conversation memory (last 7 messages prioritized, full history available)
- Implement confusion detection (3+ questions on same topic = confused)
- Create adaptive teaching logic (adjust depth/pace based on user behavior)
- Streaming response handling (SSE)
- Pre-generate summaries for all pages
- Generate personalized content on-demand (adapt to user profile)

**OLIVIA Agent Features**:
- ✅ Text-selection Q&A
- ✅ Sidebar chat
- ✅ Conversation memory
- ✅ User profile awareness
- ✅ RAG search (4-level priority: highlighted text > current lesson > current chapter > entire book)
- ✅ Adaptive teaching (detects confusion, celebrates mastery, suggests next steps)
- ✅ Streaming responses

### 4. `backend-architect` Agent
**Uses**: `FastAPI_Backend_Development_Skill`, `better-auth`
**Responsibilities**:
- Build FastAPI backend
- Create API endpoints:
  - `POST /api/auth/signup` - User registration + 4 questions
  - `POST /api/auth/login` - User login
  - `GET /api/auth/profile` - Get user profile
  - `PUT /api/auth/profile` - Update personalization answers
  - `POST /api/chat` - Chat messages (streaming SSE)
  - `POST /api/action` - Action button responses (Summary, Explain, etc.)
  - `POST /api/highlight` - Text-selection Q&A
  - `GET /api/session` - Session management
  - `GET /api/content/summary/{page_id}` - Get pre-generated summary
  - `POST /api/content/personalized/{page_id}` - Generate personalized content
  - `GET /api/content/personalized/{page_id}` - Get cached personalized content
- SSE streaming setup
- CORS configuration
- OAuth integration (Google/GitHub/Discord)
- User profile storage
- Personalized content caching

### 5. `ai-ui-specialist` Agent
**Uses**: `docusaurus-rag-integration`, `openai-chatkit`
**Responsibilities**:
- Embed ChatKit sidebar in Docusaurus
- Create 3-tab interface (Original, Summary, Personalized) on every page
- Create 4 action buttons (Summary, Explain, Main Points, Example)
- Implement text-selection detection
- Create signup/login modal (blocks Personalized tab and sidebar when not authenticated)
- Create 4-question personalization form (during signup)
- Create profile settings page UI (change answers)
- Style hover effects
- Mobile-responsive design
- Connect frontend → backend API
- Loading states (while generating personalized content)

### 6. `educational-validator` Agent
**Uses**: `content-evaluation-framework`
**Responsibilities**:
- Validate lesson quality
- Check technical accuracy
- Ensure pedagogical effectiveness

---

## Development Workflow

### Step 1: Create Book 📚
```bash
/sp.specify [book-title]    # chapter-planner uses book-scaffolding
/sp.plan [book-title]       # Detailed lesson plan
/sp.implement [book-title]  # content-implementer writes all lessons
```
**Result**: Docusaurus book with all content

### Step 2: Generate Summaries & Embeddings 📝
```bash
# Pre-generate summaries (BEFORE deployment)
Skill('book-embedding')
Skill('prompt-engineering')
uv run python generate_summaries.py --docs-dir ./docs

# Generate vector embeddings
Skill('book-embedding')
uv run python embed_book.py --docs-dir ./docs
```
**Result**:
- All summaries saved as `.summary.md` files
- All content embedded in Qdrant Cloud

### Step 3: Build OLIVIA Agent 🤖
```bash
Skill('openai-agents-sdk')
Skill('prompt-engineering')
Skill('RAG_&_Vector_Database_Skill')
# ai-ml-engineer designs OLIVIA with:
# - RAG tool (search_book_content)
# - Conversation memory (last 7 msgs)
# - Confusion detection
# - Adaptive teaching
# - Streaming responses
```
**Result**: OLIVIA autonomous agent ready

### Step 4: Build FastAPI Backend ⚙️
```bash
Skill('FastAPI_Backend_Development_Skill')
Skill('better-auth')
# backend-architect creates:
# - Auth endpoints (signup, login, profile)
# - Chat endpoint (SSE streaming)
# - Action endpoints (Summary, Explain, etc.)
# - Content endpoints (summary, personalized)
# - Session management
# - CORS configuration
```
**Result**: Complete backend with all endpoints

### Step 5: Build Frontend 🎨
```bash
Skill('docusaurus-rag-integration')
Skill('openai-chatkit')
# ai-ui-specialist creates:
# - 3-tab UI (Original, Summary, Personalized)
# - ChatKit sidebar widget
# - 4 action buttons
# - Text-selection detection
# - Signup/login modal
# - Personalization form
# - Profile settings page
```
**Result**: Full TutorGPT UI integrated

### Step 6: Deploy 🚀
```bash
Skill('Static_Site_Deployment_Skill')
# Frontend → GitHub Pages
npm run build
npm run deploy

# Backend → Railway.app
railway login
railway init
railway up
```
**Result**: Live website with TutorGPT!

---

## Environment Variables

Create `.env` file:

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Qdrant Cloud (Free Tier)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-api-key

# Database (PostgreSQL)
DATABASE_URL=postgresql://user:pass@localhost/tutorgpt

# FastAPI
RAG_API_URL=http://localhost:8000/api
ENABLE_RAG=true
CORS_ORIGINS=http://localhost:3000,https://username.github.io

# Authentication (Better Auth)
JWT_SECRET=your-super-secret-key-min-32-chars
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# OAuth (Optional)
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-secret

# GitHub Pages (for CI/CD)
GITHUB_TOKEN=ghp_...  # Optional
```

---

## Running the Project

### Frontend (Docusaurus)
```bash
# Install dependencies
npm install

# Development server
npm run start  # http://localhost:3000

# Build for production
npm run build

# Deploy to GitHub Pages
npm run deploy
```

### Backend (FastAPI)
```bash
# Install dependencies
uv pip install -r requirements.txt

# Run development server
uv run uvicorn main:app --reload --port 8000

# Generate summaries (before deployment)
uv run python generate_summaries.py --docs-dir ./docs

# Generate embeddings
uv run python embed_book.py --docs-dir ./docs

# Incremental embedding update (only changed files)
uv run python embed_book.py --incremental
```

---

## API Endpoints

### Authentication
```
POST /api/auth/signup          - Register + 4 personalization questions
POST /api/auth/login           - Login (email/password)
POST /api/auth/logout          - Logout
GET  /api/auth/profile         - Get user profile
PUT  /api/auth/profile         - Update personalization settings
GET  /api/auth/google/login    - OAuth Google login
GET  /api/auth/google/callback - OAuth callback
```

### Content
```
GET  /api/content/summary/{page_id}         - Get pre-generated summary
POST /api/content/personalized/{page_id}    - Generate personalized content
GET  /api/content/personalized/{page_id}    - Get cached personalized content
```

### OLIVIA Agent
```
POST /api/chat       - Chat messages (SSE streaming)
POST /api/action     - Action button responses (Summary, Explain, Main Points, Example)
POST /api/highlight  - Text-selection Q&A
GET  /api/session    - Get/create session
```

---

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR UNIQUE NOT NULL,
    hashed_password VARCHAR NOT NULL,
    full_name VARCHAR,
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP
);
```

### User Profiles Table
```sql
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    programming_experience VARCHAR,  -- none, beginner, intermediate, expert
    ai_experience VARCHAR,           -- none, beginner, intermediate, expert
    learning_style VARCHAR,          -- visual, hands-on, theoretical, mixed
    preferred_language VARCHAR,      -- english, spanish, urdu, hindi
    current_page_path VARCHAR,
    completed_chapters TEXT[],
    mastered_concepts TEXT[],
    struggling_concepts TEXT[],
    learning_pace VARCHAR,           -- slow, medium, fast
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Chat Sessions Table
```sql
CREATE TABLE chat_sessions (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    page_path VARCHAR,
    conversation_history JSONB,  -- Last 50 messages
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active TIMESTAMP
);
```

### Personalized Content Cache Table
```sql
CREATE TABLE personalized_content (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    page_id VARCHAR,
    content TEXT,
    generated_at TIMESTAMP,
    token_count INTEGER
);
```

---

## OLIVIA Agent Architecture

### RAG Tool (search_book_content)
**4-Level Priority**:
1. **Level 4**: Highlighted text (if user selected text)
2. **Level 3**: Current lesson
3. **Level 2**: Current chapter
4. **Level 1**: Entire book

**Search Process**:
```python
async def search_book_content(query: str, context: dict):
    # Extract context
    highlighted_text = context.get("highlighted_text")
    current_lesson = context.get("current_lesson")
    current_chapter = context.get("current_chapter")

    # Priority-based filtering
    if highlighted_text:
        # Search only in highlighted text
        filter = {"content": {"match": highlighted_text}}
    elif current_lesson:
        # Search only in current lesson
        filter = {"lesson": current_lesson}
    elif current_chapter:
        # Search only in current chapter
        filter = {"chapter": current_chapter}
    else:
        # Search entire book
        filter = None

    # Qdrant search
    results = qdrant.search(
        collection="book_content",
        query_vector=embed(query),
        filter=filter,
        limit=5,
        score_threshold=0.7
    )

    return results
```

### Conversation Memory
**Structure**:
- **Priority**: Last 7 messages (always in context)
- **History**: Full conversation (available on-demand)
- **Storage**: PostgreSQL (chat_sessions table)

**Context Window Management**:
```python
def get_conversation_context(session_id: str):
    # Get full history
    session = db.query(ChatSession).filter_by(id=session_id).first()
    messages = session.conversation_history

    # Prioritize last 7 messages
    recent_messages = messages[-7:]

    # Add full history for reference
    return {
        "priority_context": recent_messages,
        "full_history": messages
    }
```

### Adaptive Teaching

**Confusion Detection**:
```python
def detect_confusion(user_id: str, current_topic: str):
    # Get recent questions
    recent_questions = get_recent_questions(user_id, limit=10)

    # Count questions about current topic
    topic_questions = [q for q in recent_questions if current_topic in q]

    if len(topic_questions) >= 3:
        # User asked 3+ questions about same topic = confused
        return True
    return False

def adjust_teaching_pace(user_id: str, confused: bool):
    if confused:
        # Simplify explanations
        return {
            "depth": "simple",
            "use_analogies": True,
            "add_examples": True,
            "slower_pace": True
        }
    else:
        # Normal teaching
        return {
            "depth": "normal",
            "use_analogies": False,
            "add_examples": False,
            "slower_pace": False
        }
```

---

## Slash Commands

All commands located in `.claude/commands/`:

1. `/sp.specify [feature-name]` - Create feature specification
2. `/sp.plan [feature-name]` - Execute implementation planning
3. `/sp.tasks [feature-name]` - Generate dependency-ordered tasks
4. `/sp.implement [feature-name]` - Execute implementation
5. `/sp.clarify [feature-name]` - Identify underspecified areas
6. `/sp.analyze [feature-name]` - Cross-artifact consistency check
7. `/sp.checklist [feature-name]` - Generate custom checklist
8. `/sp.adr [decision-title]` - Create Architecture Decision Record
9. `/sp.phr [title]` - Create Prompt History Record
10. `/sp.constitution` - Create/update project constitution
11. `/sp.git.commit_pr` - Intelligent Git workflow execution

---

## Key Principles

### 1. Spec-Driven Development Flow
Always follow: Specify → Plan → Tasks → Implement → Commit

### 2. Test-First Approach (NON-NEGOTIABLE)
- Write tests FIRST, get user approval
- Tests must FAIL initially
- Implement until tests PASS
- Red-Green-Refactor cycle

### 3. Prompt History Records (PHR)
Agent automatically creates PHRs after:
- Implementation work
- Planning/architecture discussions
- Spec/task/plan creation

### 4. Architecture Decision Records (ADR)
Agent suggests ADRs when decisions meet ALL criteria:
- Impact: Long-term consequences
- Alternatives: Multiple viable options
- Scope: Cross-cutting, influences system design

### 5. Human as Tool Strategy
Invoke user for:
- Ambiguous requirements
- Unforeseen dependencies
- Architectural uncertainty
- Completion checkpoints

---

## Important Notes

### Authentication is MANDATORY
- Users MUST login to access:
  - Sidebar Agent (TutorGPT)
  - Personalized content
  - Action buttons
  - Text-selection Q&A
- Anonymous users can ONLY access:
  - Original tab
  - Summary tab

### Content Generation Strategy
- **Summaries**: Pre-generated for ALL pages BEFORE deployment
- **Personalized Content**: Generated ON-DEMAND when user clicks, cached per user per page

### Free Tier Limits
- **Qdrant Cloud**: 100K vectors, 1GB storage
- **GitHub Pages**: Unlimited bandwidth
- **Railway.app**: 500 hours/month
- **Total Cost**: $0/month (only pay for OpenAI API usage ~$1/month)

---

## Reference Repositories

Existing code examples:
- https://github.com/MustafaAgentBuilder/ai-native-software-development/tree/main/Tutor
- https://github.com/MustafaAgentBuilder/ai-native-software-development-Tutor

Use these for implementation patterns.

---

## Documentation Files

- `HACKATHON_SKILLS_ARSENAL.md` - Complete skills inventory
- `HACKATHON_QUICK_REFERENCE.md` - Quick command reference
- `READY_FOR_HACKATHON.md` - Full readiness guide
- `ARCHITECTURE.md` - Visual system diagrams
- `README.md` - Project overview

---

## Success Metrics

- ✅ Users can read Original + Summary without login
- ✅ Users must login for Personalized content and Sidebar Agent
- ✅ Summaries load in <200ms
- ✅ Personalized content generates in 3-5 seconds (first time), <500ms (cached)
- ✅ Chat responses stream in <4 seconds
- ✅ Text-selection Q&A works within 2 seconds
- ✅ Conversation history persists across sessions
- ✅ OLIVIA detects confusion and adapts teaching
- ✅ All features work on mobile
- ✅ 100% FREE infrastructure deployment

---

This project is optimized for hackathons and production deployment using AI-driven development workflows and 100% free infrastructure.
