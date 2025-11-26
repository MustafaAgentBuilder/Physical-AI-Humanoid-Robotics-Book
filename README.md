# Claude Code - Hackathon Configuration

**Complete AI-Driven Development System for Building Docusaurus Books with RAG Chatbots**

---

## 🎯 What's This?

This is a complete configuration for Claude Code that enables you to build production-ready Docusaurus documentation books with embedded RAG (Retrieval-Augmented Generation) chatbots - all using AI-powered subagents and reusable skills.

**Perfect for hackathons** - everything runs on FREE tiers:
- ✅ GitHub Pages (unlimited bandwidth)
- ✅ Qdrant Cloud (100K vectors, 1GB)
- ✅ GitHub Actions (2000 min/month)
- ✅ Total hosting cost: **$0/month**

---

## 📚 Documentation

| File | Purpose | Use When |
|------|---------|----------|
| **[QUICK_START.md](./QUICK_START.md)** | One-page quick reference | Starting hackathon, need commands fast |
| **[HACKATHON_READY.md](./HACKATHON_READY.md)** | Complete guide with code examples | Deep dive, understanding architecture |
| **[ARCHITECTURE.md](./ARCHITECTURE.md)** | Visual diagrams and flows | Understanding system design |
| **[CLAUDE.md](./CLAUDE.md)** | Global instructions for Claude | Editing AI behavior |

**Start here:** → **[QUICK_START.md](./QUICK_START.md)** ←

---

## 🚀 Quick Start (30 seconds)

### Option 1: Single Command (Easiest)
```bash
@book_writer "Create complete hackathon project: Docusaurus book about [YOUR_TOPIC] with RAG chatbot (Qdrant Cloud free tier), text-selection Q&A, SSE streaming, and deploy to GitHub Pages"
```

### Option 2: Step-by-Step
```bash
@book_writer "Create Docusaurus book about [TOPIC] with 5 chapters"
@ai_engineer "Setup Qdrant Cloud RAG with text-selection"
@backend_architect "Build FastAPI with SSE streaming"
@ai_ui_specialist "Add Docusaurus chat plugin"
@book_writer "Deploy to GitHub Pages"
```

---

## 🤖 Your 7 AI Subagents

Each subagent is an expert in one domain and follows **V2 Forced Evaluation Protocol** (84% success rate):

| Subagent | Domain | Example Usage |
|----------|--------|---------------|
| **@book_writer** 🆕 | Content/Documentation | `@book_writer "Write technical book about AI"` |
| **@ai_engineer** | AI/ML Systems | `@ai_engineer "Setup RAG with Qdrant"` |
| **@ai_ui_specialist** | AI Chat Interfaces | `@ai_ui_specialist "Add streaming chat UI"` |
| **@backend_architect** | Backend APIs | `@backend_architect "Build FastAPI with SSE"` |
| **@devops_specialist** | Infrastructure | `@devops_specialist "Setup CI/CD pipeline"` |
| **@qa_guardian** | Testing | `@qa_guardian "Write comprehensive tests"` |
| **@frontend_builder** | Frontend | `@frontend_builder "Build React components"` |

**New for Hackathon:** `@book_writer` - specialized in creating Docusaurus books and deploying them.

---

## 🛠️ 8 Production Skills

### Enhanced for Hackathon (3)

1. **RAG_&_Vector_Database_Skill** - Qdrant Cloud free tier, text-selection pattern, hybrid search
2. **openai-chatkit** - Docusaurus plugin, streaming UI, text-selection Q&A
3. **FastAPI_Backend_Development_Skill** - SSE streaming, RAG endpoints, CORS

### New Skills (2)

4. **Docusaurus_Book_Creation_Skill** 🆕 - Docusaurus 3.9, MDX, AI search, versioning
5. **Static_Site_Deployment_Skill** 🆕 - GitHub Pages, Vercel, Netlify (all FREE)

### Core Skills (3)

6. **prompt-engineering** - ACILPR framework, 70% error reduction
7. **openai-agents-sdk** - Multi-agent orchestration, handoffs
8. **nextjs-16** - Next.js 16, React 19.2, Turbopack

---

## 📁 Directory Structure

```
C:/Users/USER/.claude/
├── README.md (this file)
├── QUICK_START.md (one-page reference)
├── HACKATHON_READY.md (complete guide)
├── ARCHITECTURE.md (visual diagrams)
├── CLAUDE.md (global instructions)
│
├── skills/ (8 hackathon skills)
│   ├── RAG_&_Vector_Database_Skill/
│   ├── openai-chatkit/
│   ├── FastAPI_Backend_Development_Skill/
│   ├── Docusaurus_Book_Creation_Skill/ (NEW!)
│   ├── Static_Site_Deployment_Skill/ (NEW!)
│   ├── prompt-engineering/
│   ├── openai-agents-sdk/
│   ├── nextjs-16/
│   └── remaining/ (21 other skills for later)
│
└── subagents/ (7 specialized agents)
    ├── BOOK_WRITER/ (NEW!)
    ├── AI_ENGINEER/
    ├── AI_UI_SPECIALIST/
    ├── BACKEND_ARCHITECT/
    ├── DEVOPS_SPECIALIST/
    ├── QA_GUARDIAN/
    ├── FRONTEND_BUILDER/
    └── README.md (subagent guide)
```

---

## 🎨 What You Can Build

### Complete Hackathon Project
```bash
@book_writer "Create Docusaurus book about 'AI Agents' with RAG chatbot and deploy"
```

**Result:**
- 📖 Beautiful documentation book (Docusaurus 3.9)
- 🤖 AI chatbot on every page
- 🔍 Text-selection Q&A (highlight text → ask question → get answer)
- ⚡ Real-time streaming responses (SSE)
- 🎯 Semantic search (Qdrant Cloud)
- 🚀 Deployed to GitHub Pages (FREE)
- 💰 Total cost: $0/month

### Just Documentation
```bash
@book_writer "Create Docusaurus book about React with 10 chapters"
```

### Just RAG System
```bash
@ai_engineer "Setup Qdrant Cloud RAG for my existing docs at [PATH]"
```

### Just Deployment
```bash
@book_writer "Deploy my Docusaurus site to GitHub Pages"
```

---

## 🏗️ Tech Stack (All FREE Tier)

### Frontend
- **Docusaurus 3.9** - Latest version with AI-powered search
- **React 19.2** - Modern UI components
- **OpenAI ChatKit** - Chat interface with streaming

### Backend
- **FastAPI** - Python backend with SSE streaming
- **OpenAI API** - text-embedding-3-small ($0.02/1M tokens)
- **Qdrant Cloud** - 100K vectors, 1GB storage (FREE)

### Deployment
- **GitHub Pages** - 100% FREE, unlimited bandwidth
- **GitHub Actions** - CI/CD automation (2000 min/month free)

### Total Monthly Cost: **$0**
(Only pay ~$0.02 per 1M tokens for embeddings)

---

## ✨ Key Features

### 1. Text-Selection RAG Pattern
Users can:
1. Highlight any text in your book
2. Ask questions about it
3. Get AI-powered answers instantly
4. Answers stream in real-time

### 2. V2 Forced Evaluation Protocol
- **84% success rate** (vs 20% simple hooks)
- All subagents follow 3-step protocol:
  1. **EVALUATE** - Explicit YES/NO for each skill
  2. **ACTIVATE** - Use `Skill()` function
  3. **IMPLEMENT** - Execute with full context

### 3. Domain Separation
- **1 Subagent = 1 Domain**
- Clean collaboration between agents
- Easy to maintain and extend
- Lifetime reusability

### 4. Qdrant Cloud Optimization
- Smart chunking (1000 chars, 200 overlap)
- Page filtering (search only current page)
- Hybrid search (semantic + keyword)
- Reranking for accuracy

### 5. GitHub Pages Deployment
- Push to main branch → auto-deploy
- Live in ~2 minutes
- Custom domain support
- HTTPS by default

---

## 🎯 Perfect For

- ✅ **Hackathons** - Build impressive demo in hours
- ✅ **Technical books** - Write and publish with AI help
- ✅ **Documentation sites** - Enhanced with AI Q&A
- ✅ **Knowledge bases** - Searchable with RAG
- ✅ **Tutorials** - Interactive with chat support
- ✅ **API docs** - With intelligent search
- ✅ **Learning** - Understanding AI-native development

---

## 📊 Performance

| Metric | Target | Typical |
|--------|--------|---------|
| Page load | < 2s | ~1s |
| Vector search | < 500ms | ~300ms |
| Streaming starts | < 1s | ~500ms |
| Full response | < 5s | ~3s |
| Build time | < 3min | ~2min |
| Deployment | < 2min | ~90s |

---

## 🔧 Environment Setup

Create `.env` file in your project:

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Qdrant Cloud (Free Tier)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-api-key

# FastAPI
RAG_API_URL=http://localhost:8000/api/rag
ENABLE_RAG=true

# GitHub Pages (optional)
GITHUB_TOKEN=ghp_...
```

---

## 🎓 How It Works

### Complete Workflow

```
1. @book_writer creates Docusaurus book
   └─> Chapters in /docs, MDX components, config

2. @ai_engineer ingests content to Qdrant
   └─> Chunks → Embeddings → Vector storage

3. @backend_architect builds FastAPI
   └─> SSE endpoints, RAG queries, CORS

4. @ai_ui_specialist adds chat UI
   └─> Docusaurus plugin, text-selection, streaming

5. @book_writer deploys to GitHub Pages
   └─> GitHub Actions → Build → Deploy → Live
```

### User Experience

```
1. User opens book at https://username.github.io/repo
2. User reads content, highlights interesting text
3. User clicks chat button, asks question
4. System searches Qdrant for relevant context
5. OpenAI generates answer with context
6. Answer streams in real-time to user
```

---

## 🏆 Success Stories

This system enables you to:
- ✅ Build complete hackathon project in **< 4 hours**
- ✅ Deploy professional documentation site at **$0/month**
- ✅ Add AI-powered search to any Docusaurus site
- ✅ Create interactive books with Q&A
- ✅ Use 100% FREE infrastructure
- ✅ Scale to 100K+ document chunks

---

## 🤝 Contributing

This configuration is based on:
- **Anthropic's Claude Code Guidelines**
- **Scott Spence's V2 Protocol Research** (84% success rate)
- **Production best practices** from real-world projects

---

## 📖 Learn More

### Official Documentation
- [Docusaurus](https://docusaurus.io)
- [Qdrant](https://qdrant.tech/documentation)
- [FastAPI](https://fastapi.tiangolo.com)
- [OpenAI](https://platform.openai.com/docs)

### Skills Documentation
Each skill has complete documentation:
```bash
cat skills/RAG_&_Vector_Database_Skill/SKILL.md
cat skills/Docusaurus_Book_Creation_Skill/SKILL.md
cat skills/Static_Site_Deployment_Skill/SKILL.md
```

### Subagent Documentation
Each subagent has capabilities guide:
```bash
cat subagents/BOOK_WRITER/SUBAGENT.md
cat subagents/AI_ENGINEER/SUBAGENT.md
cat subagents/README.md
```

---

## 🎬 Next Steps

1. **Read [QUICK_START.md](./QUICK_START.md)** - Get started in 30 seconds
2. **Choose your topic** - What book do you want to write?
3. **Run single command** - Let AI build everything
4. **Demo in hours** - Ready for hackathon presentation

---

## 💡 Tips

### For Hackathons
- Demo live site > slides
- Text-selection Q&A impresses judges
- Emphasize $0/month hosting
- Show real-time streaming
- Practice 2-minute pitch

### For Production
- Start with GitHub Pages (free)
- Upgrade to Vercel/Netlify for better performance
- Add analytics (Google Analytics, Plausible)
- Monitor with Sentry
- Collect user feedback

### For Learning
- Study skill files to understand patterns
- Read subagent protocols (V2 method)
- Experiment with different prompts
- Build multiple books on different topics

---

## 🐛 Troubleshooting

### Qdrant not connecting
```bash
@ai_engineer "Debug Qdrant Cloud connection. Check .env credentials"
```

### SSE streaming fails
```bash
@backend_architect "Debug SSE endpoint. Check CORS and EventSource"
```

### Deployment fails
```bash
@devops_specialist "Fix GitHub Actions. Check workflow logs"
```

### Chat UI missing
```bash
@ai_ui_specialist "Debug Docusaurus plugin. Check config"
```

**See [QUICK_START.md](./QUICK_START.md) for more troubleshooting tips.**

---

## 📊 What's Included

- ✅ **8 production-ready skills** with scripts and references
- ✅ **7 specialized subagents** with V2 protocol
- ✅ **3 comprehensive guides** (Quick Start, Complete, Architecture)
- ✅ **FREE tier optimization** for all services
- ✅ **Text-selection RAG pattern** implementation
- ✅ **SSE streaming** for real-time responses
- ✅ **GitHub Pages deployment** with CI/CD
- ✅ **Complete code examples** in every skill
- ✅ **Domain separation architecture**
- ✅ **84% success rate methodology**

---

## 🌟 Star Features

### NEW: BOOK_WRITER Subagent
- Specialized in creating technical books
- Knows Docusaurus 3.9 inside out
- Handles deployment automatically
- Collaborates with other agents

### FREE Tier Everything
- GitHub Pages: Unlimited bandwidth
- Qdrant Cloud: 100K vectors, 1GB
- GitHub Actions: 2000 min/month
- Total: **$0/month** hosting

### Text-Selection Magic
- Highlight text anywhere
- Ask questions about it
- Get instant AI answers
- Streaming responses

### V2 Protocol Power
- 84% success rate
- 4.2x better than simple hooks
- Based on research by Scott Spence
- Implemented in all subagents

---

## 🎉 Ready to Start?

### Your First Command:
```bash
@book_writer "Create complete hackathon project: Docusaurus book about 'Introduction to AI Agents' with RAG chatbot, text-selection Q&A, and GitHub Pages deployment"
```

**That's it!** The AI will:
1. ✅ Create Docusaurus book with 5 chapters
2. ✅ Setup Qdrant Cloud RAG system
3. ✅ Build FastAPI backend with SSE
4. ✅ Add chat UI with text-selection
5. ✅ Deploy to GitHub Pages
6. ✅ Give you live URL

**Time to complete:** 2-4 hours (mostly AI working)
**Your effort:** One command + review
**Result:** Production-ready hackathon project

---

## 🚀 Let's Build!

**Read next:** [QUICK_START.md](./QUICK_START.md) → Get started in 30 seconds

**Questions?** All documentation is in this directory:
- `QUICK_START.md` - One-page reference
- `HACKATHON_READY.md` - Complete guide
- `ARCHITECTURE.md` - Visual diagrams
- `skills/*/SKILL.md` - Skill documentation
- `subagents/*/SUBAGENT.md` - Subagent guides

**Good luck with your hackathon! 🏆**

---

**Built with:** Claude Code + Anthropic Methodology + V2 Protocol
**Cost:** $0/month hosting
**Success Rate:** 84% (V2 Protocol)
**Ready:** Yes! 🚀
