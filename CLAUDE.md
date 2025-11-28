# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**Physical AI & Humanoid Robotics Textbook - AI-Powered Educational Platform**

This is a complete AI-driven development system for building a production-ready Docusaurus textbook on Physical AI & Humanoid Robotics with an embedded AI tutor (OLIVIA) that provides:
- **4-Tab Content System**: FULL LESSON, SUMMARY, PERSONALIZED, TRANSLATE (all on same URL)
- **OLIVIA AI Tutor**: Unified OpenAI agent with RAG, personalization, and translation capabilities
- **Text-Selection Q&A**: Highlight text → Ask question → Get contextual answer (4-level RAG priority)
- **User Authentication**: Better Auth OAuth for personalized features (Software/Hardware background questions)
- **Adaptive Learning**: Detects confusion, adapts teaching based on user profile, provides streaming responses
- **Multi-Language Support**: Russian, Chinese, German, Spanish, Urdu
- **100% FREE Infrastructure**: GitHub Pages, Qdrant Cloud, Neon Serverless Postgres, Railway.app free tiers

**Course Topic**: 13-week Physical AI & Humanoid Robotics curriculum
- Module 1 (Weeks 1-5): ROS 2 Fundamentals
- Module 2 (Weeks 6-7): Gazebo & Unity Simulation
- Module 3 (Weeks 8-10): NVIDIA Isaac Platform
- Module 4 (Weeks 11-13): Vision-Language-Action (VLA) & Conversational Robotics

**Capstone Project**: Autonomous humanoid robot (voice command → object identification → path planning → navigation → manipulation)

**Total Hosting Cost**: $0/month (excluding OpenAI API: ~$3-8/month)

---

## Core Architecture

### Unified OLIVIA Agent (ONE Agent, 3 Tools)

**Critical**: OLIVIA is ONE unified OpenAI agent (NOT separate microservices) built with OpenAI Agents SDK (agentic architecture, NOT static API).

**Agent Definition**:
```python
from openai import Agent

agent = Agent(
    name="OLIVIA",
    model="gpt-4-turbo",
    instructions="""You are OLIVIA, an expert tutor for Physical AI & Humanoid Robotics.

    Use rag_search_tool for answering questions about book content (4-level priority).
    Use personalize_page_tool when user clicks PERSONALIZED tab.
    Use translate_page_tool when user clicks TRANSLATE tab.

    Adapt teaching based on user profile:
    - Software background: Focus on ROS 2 software stack, Python APIs, algorithms
    - Hardware experience: Emphasize sensors, actuators, URDF, physics simulation, real robots
    - Both: Balanced approach with system integration (software + hardware interface)
    - Neither: A1-A2 level with heavy scaffolding, analogies, simple explanations
    """,
    tools=[rag_search_tool, personalize_page_tool, translate_page_tool],
    context={
        "user_profile": get_user_profile(),  # From Better Auth signup
        "current_page": get_current_page_content(),
        "conversation_history": get_last_7_messages()
    }
)
```

**Agent Tools** (3 total):
1. **rag_search_tool**: 4-level RAG priority
   - Level 1: Highlighted text (if user selected text)
   - Level 2: Current page content
   - Level 3: Current chapter content
   - Level 4: Entire book corpus (Qdrant Cloud)
2. **personalize_page_tool**: Generates personalized content
   - Uses user profile (software/hardware background)
   - Caches per user per page in Neon Postgres
3. **translate_page_tool**: Translates content
   - Asks: "Translate Original or Personalized?"
   - User selects language (Russian, Chinese, German, Spanish, Urdu)
   - Caches per page per language per version

---

## UI Architecture: 4-Tab System (Same URL Pattern)

**Critical**: All 4 tabs accessible on the SAME URL (NOT separate pages, NOT buttons on different pages).

### Tab Structure

**URL Pattern**: `/docs/module1-ros2/chapter1-intro?view=summary`
- No separate `/summary` or `/personalized` URLs
- Tab state managed by URL query parameter
- Browser back/forward buttons work with tab switching

**4 Tabs**:
1. **FULL LESSON** (default)
   - Original complete content
   - Written by content-implementer with tested ROS 2/Gazebo/Isaac code + citations
   - Anonymous access (no login required)

2. **SUMMARY**
   - Pre-generated condensed version (30% of original, 200-400 words)
   - Generated during build by `summary-generator` skill
   - Anonymous access (no login required)
   - Loads < 200ms (static file)

3. **PERSONALIZED** (🔒 Login Required)
   - Content adapted to user's software/hardware background
   - Generated on-demand by OLIVIA agent when user clicks tab
   - Cached per user per page in Neon Postgres
   - First-time: < 5s (agent generation)
   - Cached: < 500ms (database read)

4. **TRANSLATE** (🔒 Login Required)
   - Multi-language dropdown (Russian, Chinese, German, Spanish, Urdu)
   - OLIVIA asks: "Translate Original or Personalized?"
   - Generated on-demand, cached per page per language per version
   - First-time: < 3s (agent translation)
   - Cached: < 500ms (database read)

**Tab Switching Performance**: < 100ms (instant, no page reload)

### Implementation (Docusaurus Custom Component)

```tsx
// src/components/LessonTabs.tsx
import React, { useState } from 'react';
import { Tabs, Tab } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import PersonalizedContent from './PersonalizedContent';
import TranslateContent from './TranslateContent';

export function LessonTabs({ pageId, originalContent, summaryContent }) {
  const [activeTab, setActiveTab] = useState('full-lesson');
  const { user } = useAuth();

  return (
    <div className="lesson-tabs-container">
      <Tabs value={activeTab} onChange={(e, newValue) => setActiveTab(newValue)}>
        <Tab label="FULL LESSON" value="full-lesson" />
        <Tab label="SUMMARY" value="summary" />
        <Tab
          label="PERSONALIZED"
          value="personalized"
          disabled={!user}
          title={!user ? "Login required for personalized content" : ""}
        />
        <Tab
          label="TRANSLATE"
          value="translate"
          disabled={!user}
          title={!user ? "Login required for translation" : ""}
        />
      </Tabs>

      <div className="tab-content">
        {activeTab === 'full-lesson' && <div>{originalContent}</div>}
        {activeTab === 'summary' && <div>{summaryContent}</div>}
        {activeTab === 'personalized' && <PersonalizedContent pageId={pageId} />}
        {activeTab === 'translate' && <TranslateContent pageId={pageId} />}
      </div>
    </div>
  );
}
```

---

## Sidebar Agent (OLIVIA ChatKit Widget)

**What**: ChatKit widget in sidebar (always visible on every page)
**Auth Required**: YES - User must login to access sidebar chat

**Components**:
- ChatKit sidebar widget (OpenAI ChatKit SDK)
- Text-selection Q&A (highlight text → automatic context in RAG query)
- Conversation memory (last 7 messages prioritized, full history in Neon Postgres)
- Streaming responses (SSE from FastAPI)
- User profile awareness (adapts to software/hardware background)
- Adaptive teaching (detects confusion: 3+ questions same topic)

**User Flow**:
1. User clicks sidebar agent icon
2. System checks authentication
   - Not logged in → Show Better Auth signup/login modal
   - Logged in → Open chat with conversation history
3. User asks questions or highlights text
4. OLIVIA uses rag_search_tool with 4-level priority (highlighted → page → chapter → book)
5. Generates contextual answer streaming in real-time via SSE

**Technical Stack**:
- Frontend: OpenAI ChatKit SDK + custom React components
- Backend: FastAPI with SSE endpoints (`/api/chat/stream`)
- RAG: Qdrant Cloud (100K vectors free tier, hybrid search + reranking)
- Memory: Last 7 messages in context, full history in Neon Postgres `conversations` table
- Auth: Better Auth (OAuth: Google, GitHub, Discord)

---

## Authentication System (Better Auth)

**Library**: Better Auth (https://www.better-auth.com/)

**OAuth Providers** (minimum 3 for hackathon bonus points):
- Google OAuth
- GitHub OAuth
- Discord OAuth

**Signup Flow**:
1. User clicks "Login" button
2. User selects OAuth provider (Google/GitHub/Discord)
3. OAuth redirect → User authorizes
4. Redirect back to app
5. **First-time signup**: Ask 2 questions
   - **Software background?** (Yes / No / Some Experience)
   - **Hardware experience?** (Yes / No / Some Experience)
6. Store user profile in Neon Postgres `users` table
7. Issue JWT tokens (30-min access, 7-day refresh)

**User Profile Mapping** (for OLIVIA personalization):
- **No software, No hardware** → A1-A2 level (beginner-friendly, heavy scaffolding)
- **Software only OR Hardware only** → B1-B2 level (intermediate, balanced)
- **Both software AND hardware** → C1-C2 level (advanced, minimal scaffolding)

**Protected Features** (require login):
- OLIVIA sidebar chat
- PERSONALIZED tab
- TRANSLATE tab

**Public Features** (anonymous access):
- FULL LESSON tab
- SUMMARY tab

**Settings Page**: User can change signup answers → Triggers regeneration of cached personalized content

---

## Database Architecture

### Neon Serverless Postgres (0.5GB Free Tier)

**Connection**: Use connection pooling (max 10 connections on free tier)

**Schema** (5 tables):

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    oauth_provider VARCHAR(50) NOT NULL,  -- 'google', 'github', 'discord'
    oauth_id VARCHAR(255) NOT NULL,
    software_background VARCHAR(50) NOT NULL,  -- 'yes', 'no', 'some_experience'
    hardware_experience VARCHAR(50) NOT NULL,  -- 'yes', 'no', 'some_experience'
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Conversations table (OLIVIA chat history)
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    page_id VARCHAR(255) NOT NULL,  -- e.g., 'module1-ros2/chapter1-intro'
    role VARCHAR(20) NOT NULL,  -- 'user' or 'assistant'
    message TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT NOW()
);

-- Personalized content cache
CREATE TABLE personalized_content (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    page_id VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    generated_at TIMESTAMP DEFAULT NOW(),
    cache_valid_until TIMESTAMP DEFAULT NOW() + INTERVAL '30 days',
    UNIQUE(user_id, page_id)
);

-- Translations cache
CREATE TABLE translations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id VARCHAR(255) NOT NULL,
    language VARCHAR(10) NOT NULL,  -- 'ru', 'zh', 'de', 'es', 'ur'
    version VARCHAR(20) NOT NULL,  -- 'original' or 'personalized'
    content TEXT NOT NULL,
    generated_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(page_id, language, version)
);

-- Quiz scores
CREATE TABLE quiz_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    chapter_id VARCHAR(255) NOT NULL,  -- e.g., 'module1-ros2/chapter3'
    score INTEGER NOT NULL,  -- 0-100
    passed BOOLEAN NOT NULL,  -- TRUE if score >= 70
    attempt_number INTEGER NOT NULL,
    completed_at TIMESTAMP DEFAULT NOW()
);
```

### Qdrant Cloud (100K Vectors, 1GB Free Tier)

**Collection**: `book_content`

**Vector Schema**:
```python
{
    "vector": [0.1, 0.2, ...],  # text-embedding-3-small (1536 dimensions)
    "payload": {
        "page_id": "module1-ros2/chapter1-intro",
        "chapter": "module1-ros2/chapter1",
        "content": "ROS 2 is a middleware for robot control...",
        "content_type": "lesson",  # or 'quiz', 'code_example'
        "module": "module1-ros2"
    }
}
```

**Search Configuration**:
- Hybrid search: Semantic (vector) + Keyword (text match)
- Reranking: Enabled (top 5 results)
- Filter support: By page_id, chapter, module

---

## Tech Stack

### Frontend
- **Docusaurus 3.9**: Static site generator (requires Node.js 20+)
- **React 19.2**: UI components for 4-tab system
- **MDX**: Markdown with JSX for rich content (code examples, diagrams)
- **OpenAI ChatKit SDK**: Drop-in chat widget for OLIVIA sidebar
- **Material-UI (MUI)**: Tab component library
- **Package Manager**: npm or pnpm

### Backend
- **FastAPI**: Python async web framework
- **SSE (Server-Sent Events)**: Real-time streaming responses from OLIVIA
- **OpenAI API**:
  - `text-embedding-3-small`: Vector embeddings ($0.02/1M tokens)
  - `gpt-4-turbo` or `gpt-4o-mini`: Chat completions for OLIVIA
- **OpenAI Agents SDK**: For building OLIVIA agent with tools
- **UV Package Manager**: Python dependency management and server execution
- **Async patterns**: All I/O async (Neon, Qdrant, OpenAI API)

### Databases
- **Neon Serverless Postgres** (0.5GB free tier)
- **Qdrant Cloud** (100K vectors, 1GB free tier)

### Authentication
- **Better Auth**: OAuth 2.0 + JWT
- **OAuth Providers**: Google, GitHub, Discord

### Deployment
- **GitHub Pages**: Frontend (FREE, unlimited bandwidth)
- **Railway.app**: Backend FastAPI (500 hrs/month free tier)
- **GitHub Actions**: CI/CD (2000 min/month free tier)

### Cost Breakdown (Monthly)
- Hosting: $0
- Databases: $0
- OpenAI embeddings: ~$0.10 (one-time for book content)
- OpenAI completions: ~$3-8 (variable: chat + personalization + translation)
- **Total**: $3-8/month (OpenAI API only)

---

## Development Workflow (Spec-Kit Plus)

**Priority**: Book FIRST → Features SECOND → Deployment THIRD

### Phase 1: Book Creation (Content Priority)

**Agents**: super-orchestra → chapter-planner → content-implementer → educational-validator

1. **super-orchestra**: Gathers context, creates book specification
   - Input: Hackathon requirements, course curriculum, constitution v2.0.0
   - Output: Complete book specification (`specs/physical-ai-book/spec.md`)

2. **chapter-planner**: Structures 13-week curriculum
   - Input: Book spec
   - Output: Chapter/lesson structure, task definitions (`specs/physical-ai-book/plan.md`)

3. **content-implementer**: Writes lessons
   - Input: Lesson outlines from planner
   - Output: MDX lessons with:
     - Tested ROS 2/Gazebo/Isaac code examples (test logs committed)
     - Citations to authoritative sources (ROS 2 docs, NVIDIA Isaac docs)
     - "Try With AI" ending section (ONLY permitted final section)
   - Triggers: `summary-generator` (parallel summary creation)
   - Triggers: `quiz-generator` (chapter-end quiz)

4. **educational-validator**: Validates accuracy
   - Checks: Test logs present, citations valid, spec alignment
   - Output: Approval or revision request

### Phase 2: Features (OLIVIA Agent + UI)

**Agents**: ai-ml-engineer + backend-architect + ai-ui-specialist

5. **ai-ml-engineer**: Builds OLIVIA agent
   - Uses: `openai-agents-sdk` skill
   - Implements: 3 tools (rag_search, personalize_page, translate_page)
   - Integrates: Qdrant RAG, Neon Postgres caching

6. **backend-architect**: FastAPI backend
   - Uses: `FastAPI_Backend_Development_Skill`, `better-auth` skill
   - Implements: SSE streaming, Better Auth OAuth, database connections
   - Endpoints: `/api/chat/stream`, `/api/personalize`, `/api/translate`, `/api/auth/*`

7. **ai-ui-specialist**: Docusaurus UI
   - Uses: `docusaurus-rag-integration`, `openai-chatkit` skills
   - Implements: 4-tab system (LessonTabs component)
   - Integrates: ChatKit sidebar widget, Better Auth login modal

### Phase 3: Deployment

**Agent**: devops/deployment specialist

8. **Deploy**: GitHub Pages + Railway.app
   - Uses: `Static_Site_Deployment_Skill`
   - Frontend: Build Docusaurus → Deploy to GitHub Pages
   - Backend: Deploy FastAPI to Railway.app
   - CI/CD: GitHub Actions workflow

---

## API Endpoints

### Authentication (Better Auth)
- `POST /api/auth/oauth/google` - Google OAuth login
- `POST /api/auth/oauth/github` - GitHub OAuth login
- `POST /api/auth/oauth/discord` - Discord OAuth login
- `GET /api/auth/session` - Get current user session
- `POST /api/auth/logout` - Logout user
- `PATCH /api/auth/profile` - Update user profile (software/hardware background)

### OLIVIA Agent (Chat)
- `POST /api/chat/stream` - SSE streaming chat endpoint
  - Body: `{ "message": "...", "page_id": "...", "highlighted_text": "..." }`
  - Response: SSE stream of tokens

### Personalization
- `POST /api/personalize` - Generate personalized content
  - Body: `{ "page_id": "...", "user_id": "..." }`
  - Response: `{ "content": "...", "cached": true/false }`

### Translation
- `POST /api/translate` - Translate content
  - Body: `{ "page_id": "...", "language": "ru", "version": "original" }`
  - Response: `{ "content": "...", "cached": true/false }`

### Quiz
- `GET /api/quiz/:chapter_id` - Get quiz questions
- `POST /api/quiz/:chapter_id/submit` - Submit quiz answers
  - Body: `{ "answers": [...] }`
  - Response: `{ "score": 85, "passed": true, "feedback": [...] }`

---

## Content Standards (from Constitution v2.0.0)

### Specification Primacy (Principle 0)
**Every lesson MUST have specification FIRST, then implementation.**

Ask: "Does the student know WHAT before seeing HOW?"

Example lesson structure:
```markdown
# Lesson 1.2: Publishing ROS 2 Messages

## Specification
You will create a ROS 2 node that:
- Publishes string messages to `/hello_topic` at 1 Hz
- Uses the `std_msgs/String` message type
- Runs continuously until interrupted (Ctrl+C)

Expected behavior:
- Terminal shows: "[INFO] Publishing: Hello ROS 2 #1"
- Each message increments counter
- `ros2 topic echo /hello_topic` shows published messages

## Implementation
[Code example with test log]

## Try With AI
[Practice prompts]
```

### Factual Accuracy (NON-NEGOTIABLE)
**All code MUST have test logs. All claims MUST cite sources.**

✅ Good:
```python
# ROS 2 publisher (tested in ROS 2 Humble on Ubuntu 22.04)
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

# Test log (committed to tests/module1/chapter1/publisher.log):
# $ ros2 run my_package publisher
# [INFO] [1732812345.123]: Publishing: Hello ROS 2 #1
# [INFO] [1732812346.234]: Publishing: Hello ROS 2 #2
```

✅ Good (with citation):
"According to [ROS 2 Humble documentation](https://docs.ros.org/en/humble/...), topics use a publisher-subscriber model..."

❌ Bad (no test log):
```python
# This code publishes messages (NOT TESTED)
```

❌ Bad (no citation):
"ROS 2 uses topics for communication."

### Lesson Ending Protocol
**ONLY permitted final section: "Try With AI"**

❌ FORBIDDEN:
- "What's Next" (sidebar navigation handles this)
- "Key Takeaways" (SUMMARY tab serves this)
- "Summary" (redundant)
- Standalone "Safety Note" (belongs in "Try With AI")

✅ REQUIRED:
```markdown
## Try With AI

Practice implementing a ROS 2 subscriber with OLIVIA's help.

**Prompts to try**:
1. "Help me create a subscriber that receives messages from /hello_topic"
2. "Explain why we use rclpy.spin() in ROS 2 nodes"
3. "Debug this error: ModuleNotFoundError: No module named 'rclpy'"

**Safety reminder**: Always test ROS 2 code in simulation (Gazebo/Isaac Sim) before deploying to physical robots. Verify topic names match between publisher and subscriber.
```

### Quiz Requirements
**Every chapter MUST end with quiz (5-10 questions).**

Generated by `quiz-generator` skill automatically when content-implementer finishes chapter.

Example quiz structure:
```markdown
# Chapter 1 Quiz: ROS 2 Fundamentals

## Question 1: ROS 2 Nodes
What is a ROS 2 node?
A) A physical robot
B) An independent process in the ROS 2 graph
C) A configuration file
D) A sensor

**Answer**: B

**Explanation**: Nodes are independent processes that perform computation. They communicate via topics, services, and actions.

**Learn more**: [Lesson 1.1: Introduction to ROS 2](/docs/module1-ros2/chapter1/lesson1)

[... 4-9 more questions ...]
```

Passing score: 70% (retakes unlimited)
Progress saved in `quiz_scores` table

---

## Environment Setup

### Required Files

**`.env` (Backend)**:
```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Qdrant Cloud (Free Tier)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-api-key
QDRANT_COLLECTION=book_content

# Neon Serverless Postgres (Free Tier)
DATABASE_URL=postgresql://user:password@host.neon.tech/dbname?sslmode=require

# Better Auth
AUTH_SECRET=your-secret-key-here
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
DISCORD_CLIENT_ID=...
DISCORD_CLIENT_SECRET=...

# FastAPI
BACKEND_URL=http://localhost:8000
CORS_ORIGINS=http://localhost:3000,https://yourusername.github.io

# JWT
JWT_SECRET=your-jwt-secret-key
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=30
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7
```

**`.env.local` (Frontend - Docusaurus)**:
```bash
BACKEND_URL=http://localhost:8000
ENABLE_RAG=true
ENABLE_PERSONALIZATION=true
ENABLE_TRANSLATION=true
```

### Running the Project

**Backend (FastAPI)**:
```bash
# Install dependencies (using UV package manager)
uv pip install -r requirements.txt

# Run development server
uv run uvicorn main:app --reload --port 8000

# Run with hot reload
uv run fastapi dev main.py
```

**Frontend (Docusaurus)**:
```bash
# Install dependencies
npm install
# or
pnpm install

# Start development server
npm start
# or
pnpm start

# Build for production
npm run build
# or
pnpm build

# Generate summaries (using summary-generator skill)
npm run generate-summaries
```

---

## Project Structure

```
Physical-AI-Humanoid-Robotics-Book/
├── .specify/
│   ├── memory/
│   │   └── constitution.md              # Constitution v2.0.0 (800 lines)
│   └── templates/
│       ├── spec-template.md
│       ├── plan-template.md
│       └── tasks-template.md
│
├── .claude/
│   ├── agents/                          # 7 specialized subagents
│   │   ├── super-orchestra/
│   │   ├── chapter-planner/
│   │   ├── content-implementer/
│   │   ├── ai-ml-engineer/
│   │   ├── backend-architect/
│   │   ├── ai-ui-specialist/
│   │   └── educational-validator/
│   └── skills/                          # 13 project skills
│       ├── better-auth/
│       ├── book-embedding/
│       ├── docusaurus-rag-integration/
│       ├── summary-generator/
│       ├── quiz-generator/
│       └── ...
│
├── specs/                               # Feature specifications
│   └── physical-ai-book/
│       ├── spec.md                      # Book specification
│       ├── plan.md                      # Implementation plan
│       └── tasks.md                     # Task breakdown
│
├── docs/                                # Docusaurus content
│   ├── module1-ros2/
│   │   ├── chapter1-intro/
│   │   │   ├── lesson1.md               # FULL LESSON content
│   │   │   ├── lesson1.summary.md       # Pre-generated SUMMARY
│   │   │   └── lesson2.md
│   │   └── chapter1-quiz.md             # Chapter-end quiz
│   ├── module2-gazebo/
│   ├── module3-isaac/
│   └── module4-vla/
│
├── src/
│   ├── components/
│   │   ├── LessonTabs.tsx               # 4-tab UI component
│   │   ├── PersonalizedContent.tsx      # PERSONALIZED tab
│   │   ├── TranslateContent.tsx         # TRANSLATE tab
│   │   └── ChatKitSidebar.tsx           # OLIVIA sidebar
│   └── contexts/
│       └── AuthContext.tsx              # Better Auth context
│
├── backend/
│   ├── main.py                          # FastAPI app
│   ├── agents/
│   │   └── olivia.py                    # OLIVIA agent (OpenAI Agents SDK)
│   ├── routes/
│   │   ├── chat.py                      # /api/chat/* endpoints
│   │   ├── auth.py                      # /api/auth/* endpoints (Better Auth)
│   │   ├── personalize.py               # /api/personalize endpoint
│   │   └── translate.py                 # /api/translate endpoint
│   └── services/
│       ├── qdrant.py                    # Qdrant Cloud client
│       ├── neon.py                      # Neon Postgres client
│       └── openai_client.py             # OpenAI API client
│
├── tests/                               # Test logs (committed to repo)
│   ├── module1/
│   │   └── chapter1/
│   │       └── publisher.log            # ROS 2 code test output
│   └── ...
│
├── history/
│   ├── prompts/
│   │   ├── constitution/                # Constitution PHRs
│   │   ├── physical-ai-book/            # Feature PHRs
│   │   └── general/
│   └── adr/                             # Architecture Decision Records
│
├── .env                                 # Backend environment variables
├── .env.local                           # Frontend environment variables
├── .gitignore
├── CLAUDE.md                            # This file
├── README.md
├── package.json                         # Frontend dependencies
└── requirements.txt                     # Backend dependencies
```

---

## Key Principles (from Constitution v2.0.0)

### 0. Specification Primacy
Show WHAT before HOW. Every lesson starts with specification, then implementation.

### I. Educational Excellence First
Physical AI & Humanoid Robotics curriculum (13 weeks, 4 modules). Technical accuracy + pedagogical clarity.

### II. Unified Agent Architecture
ONE OpenAI agent (OLIVIA) with 3 tools. No microservices. Agentic architecture (OpenAI Agents SDK).

### III. Authentication-Gated Personalization
Better Auth OAuth. Software/Hardware signup questions. Login required for PERSONALIZED + TRANSLATE tabs.

### IV. Free-Tier Infrastructure
$0/month hosting (GitHub Pages, Qdrant, Neon, Railway). Only cost: OpenAI API (~$3-8/month).

### V. Tab-Based Content Views
4 tabs on same URL (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE). Tab switching < 100ms.

### VI. Test-First Development
TDD strictly enforced (Red-Green-Refactor). All code tested before deployment.

### VII. Reusable Intelligence & Agent Coordination
7 specialized agents, 13 skills, relay handoff pattern (super-orchestra → chapter-planner → content-implementer → validator).

---

## Success Metrics

**Hackathon Scoring** (300 points total):
- Base (100 pts): Docusaurus book + RAG chatbot + deployment
- Bonus (50 pts): Reusable intelligence (7 agents, 13 skills)
- Bonus (50 pts): Better Auth signup/signin
- Bonus (50 pts): Personalization (PERSONALIZED tab)
- Bonus (50 pts): Translation (TRANSLATE tab with 5 languages)
- Bonus (50 pts): Quiz system (chapter-end assessments)
- Bonus (50 pts): Summary system (pre-generated summaries)

**Performance Targets**:
- Page load: < 2s
- Tab switching: < 100ms
- RAG search: < 500ms
- OLIVIA streaming: < 1s first chunk
- Build time: < 3min
- Deployment: < 2min

---

## Next Steps

1. ✅ Constitution v2.0.0 complete
2. ✅ CLAUDE.md updated
3. **Create book specification** using `/sp.specify Physical-AI-Humanoid-Robotics`
4. **Plan chapters** with super-orchestra + chapter-planner
5. **Implement book** with content-implementer
6. **Build OLIVIA agent** with ai-ml-engineer
7. **Deploy** to GitHub Pages + Railway.app

---

**Built with**: Claude Code + Spec-Kit Plus + OpenAI Agents SDK + Panaversity Pedagogical Framework
**Constitution**: v2.0.0
**Architecture**: Unified OLIVIA Agent + 4-Tab System + Free-Tier Infrastructure
**Ready**: YES! 🚀
