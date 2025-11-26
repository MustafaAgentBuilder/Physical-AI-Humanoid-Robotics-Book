# Hackathon Architecture - Visual Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                      HACKATHON PROJECT                               │
│                                                                      │
│  Docusaurus Book + RAG Chatbot + GitHub Pages Deployment            │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌───────────────┐         ┌───────────────┐       ┌───────────────┐
│   FRONTEND    │         │    BACKEND    │       │  VECTOR DB    │
│               │         │               │       │               │
│ Docusaurus 3.9│◄───────►│ FastAPI       │◄─────►│ Qdrant Cloud  │
│ + React 19.2  │  SSE    │ + SSE Stream  │ Vector│ (Free Tier)   │
│ + ChatKit UI  │ Stream  │ + CORS        │ Search│ 100K vectors  │
│               │         │               │       │ 1GB storage   │
└───────────────┘         └───────────────┘       └───────────────┘
        │                         │                         │
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
                                  ▼
                        ┌───────────────────┐
                        │  GitHub Pages     │
                        │  (FREE Hosting)   │
                        │  + GitHub Actions │
                        │  (CI/CD)          │
                        └───────────────────┘
```

## Subagent Architecture (Domain Separation)

```
                    ┌─────────────────────────────┐
                    │   HACKATHON COORDINATOR     │
                    │   (You - Claude)            │
                    └──────────────┬──────────────┘
                                   │
                                   │ Delegates to 7 Specialized Subagents
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼
┌───────────────┐          ┌───────────────┐        ┌───────────────┐
│ BOOK_WRITER   │          │ AI_ENGINEER   │        │AI_UI_SPECIALIST│
│               │          │               │        │               │
│ Domain:       │          │ Domain:       │        │ Domain:       │
│ Content/Docs  │          │ AI/ML         │        │ AI Chat UI    │
│               │          │               │        │               │
│ Skills:       │          │ Skills:       │        │ Skills:       │
│ • Docusaurus  │          │ • RAG & Vec DB│        │ • ChatKit     │
│ • Deployment  │          │ • OpenAI SDK  │        │ • Vercel AI   │
│ • Prompting   │          │ • Prompting   │        │ • Modern UI   │
└───────┬───────┘          └───────┬───────┘        └───────┬───────┘
        │                          │                        │
        │                          │                        │
        ▼                          ▼                        ▼
┌───────────────┐          ┌───────────────┐        ┌───────────────┐
│BACKEND_ARCHI  │          │DEVOPS_SPECIAL │        │ QA_GUARDIAN   │
│               │          │               │        │               │
│ Domain:       │          │ Domain:       │        │ Domain:       │
│ Backend APIs  │          │Infrastructure │        │ Testing       │
│               │          │               │        │               │
│ Skills:       │          │ Skills:       │        │ Skills:       │
│ • FastAPI     │          │ • Docker      │        │ • Testing     │
│ • Database    │          │ • GH Actions  │        │ • E2E Tests   │
│ • Auth        │          │ • Cloud       │        │ • Perf Tests  │
└───────────────┘          └───────────────┘        └───────────────┘
                                   │
                                   ▼
                           ┌───────────────┐
                           │FRONTEND_BUILD │
                           │               │
                           │ Domain:       │
                           │ Frontend      │
                           │               │
                           │ Skills:       │
                           │ • Next.js 16  │
                           │ • React 19    │
                           │ • Modern UI   │
                           └───────────────┘
```

## V2 Forced Evaluation Protocol Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER SENDS TASK                               │
│  "@book_writer Create Docusaurus book about AI"                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: EVALUATE                                                │
│  ┌──────────────────────────────────────────────────┐            │
│  │ 🔍 SKILL EVALUATION FOR THIS TASK:               │            │
│  │                                                   │            │
│  │ 1. Docusaurus Book Creation: YES                 │            │
│  │    Reason: Need to create book structure         │            │
│  │                                                   │            │
│  │ 2. Static Site Deployment: YES                   │            │
│  │    Reason: Need to deploy to GitHub Pages        │            │
│  │                                                   │            │
│  │ 3. Prompt Engineering: YES                       │            │
│  │    Reason: Need to write quality content         │            │
│  └──────────────────────────────────────────────────┘            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: ACTIVATE                                                │
│  ┌──────────────────────────────────────────────────┐            │
│  │ Skill('Docusaurus_Book_Creation_Skill')          │            │
│  │ Skill('Static_Site_Deployment_Skill')            │            │
│  │ Skill('prompt-engineering')                      │            │
│  └──────────────────────────────────────────────────┘            │
│                                                                  │
│  ✅ Skills loaded into context                                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: IMPLEMENT                                               │
│  ┌──────────────────────────────────────────────────┐            │
│  │ Creating Docusaurus book structure...            │            │
│  │ • docusaurus.config.js                           │            │
│  │ • 5 chapters in /docs                            │            │
│  │ • MDX components                                 │            │
│  │ • Algolia search config                          │            │
│  │ • GitHub Pages deployment                        │            │
│  └──────────────────────────────────────────────────┘            │
│                                                                  │
│  ✅ Task completed with 84% success rate                         │
└─────────────────────────────────────────────────────────────────┘
```

## Text-Selection RAG Flow

```
┌────────────────────────────────────────────────────────────────┐
│  USER INTERACTION IN DOCUSAURUS BOOK                            │
└───────────────────────────┬────────────────────────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │ 1. User highlights text on page       │
        │    "Vector databases store embeddings"│
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 2. User asks question                 │
        │    "What are embeddings?"             │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 3. Frontend sends to FastAPI          │
        │    POST /api/rag/query                │
        │    {                                  │
        │      query: "What are embeddings?",   │
        │      context: "Vector databases...",  │
        │      page_url: "/docs/chapter1"       │
        │    }                                  │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 4. Backend creates embedding          │
        │    OpenAI text-embedding-3-small      │
        │    1536 dimensions                    │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 5. Search Qdrant with filter          │
        │    Filter: page_url = "/docs/chapter1"│
        │    Top 5 results                      │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 6. Generate answer with OpenAI        │
        │    System: "Context: [Qdrant results]"│
        │    User: "What are embeddings?"       │
        │    Stream: True (SSE)                 │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 7. Stream response to frontend        │
        │    data: "Embeddings are"             │
        │    data: " numerical representations" │
        │    data: " of text..."                │
        │    data: [DONE]                       │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 8. Display answer in real-time        │
        │    User sees answer streaming         │
        └───────────────────────────────────────┘
```

## Deployment Flow (GitHub Pages)

```
┌────────────────────────────────────────────────────────────────┐
│  DEVELOPER WORKFLOW                                             │
└───────────────────────────┬────────────────────────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │ 1. Write content in Docusaurus        │
        │    docs/chapter1.md                   │
        │    docs/chapter2.md                   │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 2. Commit and push to GitHub          │
        │    git add .                          │
        │    git commit -m "Add chapter 1"      │
        │    git push origin main               │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 3. GitHub Actions triggered           │
        │    .github/workflows/deploy.yml       │
        │    - Checkout code                    │
        │    - Setup Node.js 20                 │
        │    - Install dependencies             │
        │    - Build Docusaurus                 │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 4. Upload build artifact              │
        │    ./build → GitHub Pages artifact    │
        └───────────────┬───────────────────────┘
                        │
                        ▼
        ┌───────────────────────────────────────┐
        │ 5. Deploy to GitHub Pages             │
        │    https://username.github.io/repo    │
        │    ✅ Live in ~2 minutes              │
        └───────────────────────────────────────┘
```

## Skill Organization

```
skills/
├── 🎯 HACKATHON SKILLS (8)
│   │
│   ├── RAG_&_Vector_Database_Skill/
│   │   ├── SKILL.md (Qdrant Cloud free tier)
│   │   ├── scripts/
│   │   │   ├── setup_qdrant_cloud.py
│   │   │   ├── ingest_docusaurus.py
│   │   │   ├── query_rag.py
│   │   │   └── hybrid_search.py
│   │   └── references/
│   │       ├── qdrant-cloud-optimization.md
│   │       ├── chunking-strategies.md
│   │       ├── hybrid-search.md
│   │       └── reranking.md
│   │
│   ├── openai-chatkit/
│   │   ├── SKILL.md (Docusaurus plugin)
│   │   ├── scripts/
│   │   │   ├── setup_docusaurus_plugin.js
│   │   │   ├── text_selection_qa.tsx
│   │   │   └── sse_client.ts
│   │   └── references/
│   │       ├── docusaurus-plugin-architecture.md
│   │       └── text-selection-ux.md
│   │
│   ├── FastAPI_Backend_Development_Skill/
│   │   ├── SKILL.md (SSE streaming)
│   │   ├── scripts/
│   │   │   ├── run_sse_server.py
│   │   │   └── rag_endpoints.py
│   │   └── references/
│   │       └── sse-streaming-patterns.md
│   │
│   ├── Docusaurus_Book_Creation_Skill/ (NEW!)
│   │   ├── SKILL.md (Docusaurus 3.9)
│   │   ├── scripts/
│   │   │   ├── create_book.sh
│   │   │   ├── add_chapter.sh
│   │   │   └── setup_algolia.js
│   │   └── references/
│   │       ├── docusaurus-3.9-features.md
│   │       ├── mdx-best-practices.md
│   │       └── book-structure.md
│   │
│   ├── Static_Site_Deployment_Skill/ (NEW!)
│   │   ├── SKILL.md (GitHub Pages + Vercel + Netlify)
│   │   ├── scripts/
│   │   │   ├── deploy_github_pages.yml
│   │   │   └── deploy_vercel.sh
│   │   └── references/
│   │       └── deployment-comparison.md
│   │
│   ├── prompt-engineering/ (ACILPR framework)
│   ├── openai-agents-sdk/ (Multi-agent orchestration)
│   └── nextjs-16/ (Next.js 16 + React 19.2)
│
└── 📦 OTHER SKILLS (21)
    └── remaining/ (moved here for now)
```

## Data Flow: Complete Cycle

```
┌─────────────────────────────────────────────────────────────────┐
│                  COMPLETE HACKATHON DATA FLOW                    │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
    ┌────────────────────────────────────────────────┐
    │ PHASE 1: Content Creation                      │
    │ @book_writer creates Docusaurus book           │
    │ → 5 chapters in /docs                          │
    │ → MDX components                               │
    │ → Algolia search config                        │
    └──────────────────┬─────────────────────────────┘
                       │
                       ▼
    ┌────────────────────────────────────────────────┐
    │ PHASE 2: RAG Setup                             │
    │ @ai_engineer ingests content to Qdrant         │
    │ → Chunk each page (1000 chars, 200 overlap)   │
    │ → Create embeddings (text-embedding-3-small)  │
    │ → Upload to Qdrant Cloud (100K vectors)       │
    └──────────────────┬─────────────────────────────┘
                       │
                       ▼
    ┌────────────────────────────────────────────────┐
    │ PHASE 3: Backend Development                   │
    │ @backend_architect builds FastAPI              │
    │ → SSE streaming endpoint                       │
    │ → RAG query handler                            │
    │ → CORS for Docusaurus                          │
    └──────────────────┬─────────────────────────────┘
                       │
                       ▼
    ┌────────────────────────────────────────────────┐
    │ PHASE 4: Frontend Integration                  │
    │ @ai_ui_specialist adds chat UI                 │
    │ → Docusaurus plugin                            │
    │ → Text-selection component                     │
    │ → SSE client for streaming                     │
    └──────────────────┬─────────────────────────────┘
                       │
                       ▼
    ┌────────────────────────────────────────────────┐
    │ PHASE 5: Deployment                            │
    │ @book_writer deploys to GitHub Pages           │
    │ → GitHub Actions workflow                      │
    │ → Build and deploy                             │
    │ → Live at https://username.github.io/repo      │
    └────────────────────────────────────────────────┘
```

## Cost Analysis

```
┌─────────────────────────────────────────────────────────────────┐
│                      COST BREAKDOWN                              │
└─────────────────────────────┬───────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ GitHub Pages  │     │ Qdrant Cloud  │     │ GitHub Actions│
│               │     │               │     │               │
│ $0/month      │     │ $0/month      │     │ $0/month      │
│               │     │               │     │               │
│ Free tier:    │     │ Free tier:    │     │ Free tier:    │
│ • Unlimited   │     │ • 100K vectors│     │ • 2000 min/mo │
│   bandwidth   │     │ • 1GB storage │     │ • Enough for  │
│ • Custom      │     │ • 1536 dims   │     │   daily builds│
│   domain      │     │ • Full API    │     │               │
│ • HTTPS       │     │   access      │     │               │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ OpenAI Embeddings │
                    │                   │
                    │ ~$0.02/1M tokens  │
                    │                   │
                    │ text-embedding-   │
                    │ 3-small           │
                    │                   │
                    │ Typical hackathon:│
                    │ $0.10 - $0.50     │
                    └───────────────────┘

TOTAL HOSTING COST: $0/month
TOTAL SETUP COST: <$1 (embeddings only)
```

## Success Metrics

```
┌─────────────────────────────────────────────────────────────────┐
│                    PERFORMANCE METRICS                           │
└─────────────────────────────┬───────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ V2 Protocol   │     │ Domain        │     │ Cost          │
│               │     │ Separation    │     │ Efficiency    │
│ 84% success   │     │               │     │               │
│               │     │ 7 subagents   │     │ $0/month      │
│ vs 20% simple │     │ 1 domain each │     │ hosting       │
│ hook          │     │               │     │               │
│               │     │ Clean collab  │     │ FREE forever  │
│ 4.2x better   │     │ Easy maintain │     │               │
└───────────────┘     └───────────────┘     └───────────────┘
```

---

## Quick Start Commands

### Single Command (Recommended)
```bash
@book_writer "Create complete hackathon project: Docusaurus book about AI with RAG chatbot (Qdrant Cloud free tier), text-selection Q&A, SSE streaming, and deploy to GitHub Pages"
```

### Multi-Command (Step by Step)
```bash
@book_writer "Create Docusaurus book about AI with 5 chapters"
@ai_engineer "Setup Qdrant Cloud RAG with text-selection"
@backend_architect "Build FastAPI with SSE streaming"
@ai_ui_specialist "Add Docusaurus chat plugin"
@book_writer "Deploy to GitHub Pages"
```

---

**All systems ready for hackathon! 🚀**
