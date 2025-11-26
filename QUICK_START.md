# Hackathon Quick Start Guide

**One-Page Reference for Rapid Development** 🚀

---

## Instant Start (Copy & Paste)

```bash
# Option 1: Single command (easiest)
@book_writer "Create complete hackathon project: Docusaurus book about [YOUR_TOPIC] with RAG chatbot (Qdrant Cloud free tier), text-selection Q&A, SSE streaming, and deploy to GitHub Pages"

# Option 2: Step-by-step control
@book_writer "Create Docusaurus book about [YOUR_TOPIC] with 5 chapters: [CHAPTER_1], [CHAPTER_2], [CHAPTER_3], [CHAPTER_4], [CHAPTER_5]"
@ai_engineer "Setup Qdrant Cloud RAG with text-selection pattern for my Docusaurus book"
@backend_architect "Build FastAPI backend with SSE streaming endpoints for RAG"
@ai_ui_specialist "Add Docusaurus chat plugin with text-selection Q&A feature"
@book_writer "Deploy Docusaurus book to GitHub Pages with automated CI/CD"
```

---

## Your 7 Subagents (Who to Call)

| Subagent | Domain | When to Use | Example |
|----------|--------|-------------|---------|
| `@book_writer` | Content/Docs | Writing books, deploying sites | `@book_writer "Create book about AI"` |
| `@ai_engineer` | AI/ML | RAG, vectors, embeddings, AI agents | `@ai_engineer "Setup Qdrant RAG"` |
| `@ai_ui_specialist` | AI Chat UI | Chat interfaces, streaming UI | `@ai_ui_specialist "Add chat plugin"` |
| `@backend_architect` | Backend APIs | FastAPI, SSE, databases, APIs | `@backend_architect "Build SSE endpoint"` |
| `@devops_specialist` | Infrastructure | Docker, CI/CD, deployment automation | `@devops_specialist "Setup GitHub Actions"` |
| `@qa_guardian` | Testing | Tests, quality assurance, debugging | `@qa_guardian "Write tests for RAG"` |
| `@frontend_builder` | Frontend | Next.js, React, UI components | `@frontend_builder "Build responsive UI"` |

---

## Tech Stack (All FREE)

### Frontend
- **Docusaurus 3.9** - Static site generator
- **React 19.2** - UI components
- **OpenAI ChatKit** - Chat interface

### Backend
- **FastAPI** - Python backend with SSE
- **OpenAI API** - text-embedding-3-small
- **Qdrant Cloud** - Free: 100K vectors, 1GB

### Deployment
- **GitHub Pages** - 100% FREE, unlimited bandwidth
- **GitHub Actions** - CI/CD (2000 min/month free)

### Cost: $0/month hosting

---

## File Locations (Quick Access)

```bash
# Skills
C:/Users/USER/.claude/skills/RAG_&_Vector_Database_Skill/
C:/Users/USER/.claude/skills/openai-chatkit/
C:/Users/USER/.claude/skills/FastAPI_Backend_Development_Skill/
C:/Users/USER/.claude/skills/Docusaurus_Book_Creation_Skill/
C:/Users/USER/.claude/skills/Static_Site_Deployment_Skill/
C:/Users/USER/.claude/skills/prompt-engineering/
C:/Users/USER/.claude/skills/openai-agents-sdk/
C:/Users/USER/.claude/skills/nextjs-16/

# Subagents
C:/Users/USER/.claude/subagents/BOOK_WRITER/
C:/Users/USER/.claude/subagents/AI_ENGINEER/
C:/Users/USER/.claude/subagents/AI_UI_SPECIALIST/
C:/Users/USER/.claude/subagents/BACKEND_ARCHITECT/
C:/Users/USER/.claude/subagents/DEVOPS_SPECIALIST/
C:/Users/USER/.claude/subagents/QA_GUARDIAN/
C:/Users/USER/.claude/subagents/FRONTEND_BUILDER/

# Documentation
C:/Users/USER/.claude/HACKATHON_READY.md (complete guide)
C:/Users/USER/.claude/ARCHITECTURE.md (visual diagrams)
C:/Users/USER/.claude/QUICK_START.md (this file)
```

---

## Common Workflows

### 1. Create Book Only
```bash
@book_writer "Create Docusaurus book about [TOPIC] with chapters: [LIST]"
```

### 2. Add RAG to Existing Book
```bash
@ai_engineer "Setup Qdrant Cloud RAG for my Docusaurus book at [PATH]"
@backend_architect "Build FastAPI with SSE for RAG at [PATH]"
@ai_ui_specialist "Add chat plugin to Docusaurus at [PATH]"
```

### 3. Deploy Existing Project
```bash
@book_writer "Deploy my Docusaurus book at [PATH] to GitHub Pages"
```

### 4. Complete Hackathon (End-to-End)
```bash
@book_writer "Create complete hackathon project: Docusaurus book about [TOPIC] with RAG chatbot, text-selection Q&A, and GitHub Pages deployment"
```

### 5. Debug and Test
```bash
@qa_guardian "Test RAG endpoints at [PATH] and fix any errors"
@devops_specialist "Check deployment logs and fix CI/CD issues"
```

---

## Environment Variables (.env)

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Qdrant Cloud (Free Tier)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-api-key

# FastAPI
RAG_API_URL=http://localhost:8000/api/rag
ENABLE_RAG=true

# GitHub Pages
GITHUB_TOKEN=ghp_... (for CI/CD)
```

---

## Key Scripts (Ready to Run)

### RAG Setup
```bash
# Setup Qdrant Cloud collection
python C:/Users/USER/.claude/skills/RAG_&_Vector_Database_Skill/scripts/setup_qdrant_cloud.py

# Ingest Docusaurus content
python C:/Users/USER/.claude/skills/RAG_&_Vector_Database_Skill/scripts/ingest_docusaurus.py

# Query RAG
python C:/Users/USER/.claude/skills/RAG_&_Vector_Database_Skill/scripts/query_rag.py
```

### Backend Server
```bash
# Run FastAPI with SSE
python C:/Users/USER/.claude/skills/FastAPI_Backend_Development_Skill/scripts/run_sse_server.py
```

### Docusaurus
```bash
# Create new book
bash C:/Users/USER/.claude/skills/Docusaurus_Book_Creation_Skill/scripts/create_book.sh

# Add chapter
bash C:/Users/USER/.claude/skills/Docusaurus_Book_Creation_Skill/scripts/add_chapter.sh
```

---

## Troubleshooting

### Issue: Qdrant Cloud not connecting
```bash
@ai_engineer "Debug Qdrant Cloud connection. Check API key and URL in .env"
```

### Issue: SSE streaming not working
```bash
@backend_architect "Debug SSE streaming endpoint. Check CORS and EventSource"
```

### Issue: GitHub Pages deployment failing
```bash
@devops_specialist "Fix GitHub Actions deployment. Check workflow logs"
```

### Issue: Chat UI not appearing
```bash
@ai_ui_specialist "Debug Docusaurus chat plugin. Check plugin configuration"
```

### Issue: Vector search returning no results
```bash
@ai_engineer "Debug vector search. Check embeddings and collection setup"
```

---

## Text-Selection RAG Pattern

**User Flow:**
1. User highlights text in Docusaurus book
2. User asks question about highlighted text
3. System searches Qdrant (filtered to current page)
4. OpenAI generates answer with context
5. Answer streams in real-time via SSE

**Code Example:**
```typescript
// Frontend (automatic - built into plugin)
const selectedText = window.getSelection().toString();
const response = await fetch('/api/rag/query', {
  method: 'POST',
  body: JSON.stringify({
    query: userQuestion,
    context: selectedText,
    page_url: window.location.pathname
  })
});
```

---

## Qdrant Cloud Free Tier Limits

- **100,000 vectors** (enough for large book)
- **1GB storage**
- **1536 dimensions** (OpenAI text-embedding-3-small)
- **Full API access**
- **No credit card required**

**Optimization Strategy:**
- Chunk size: 1000 chars (~250 tokens)
- Overlap: 200 chars
- Filter by page_url to reduce search space
- Use hybrid search (semantic + keyword)
- Rerank top 5 results

---

## GitHub Pages Deployment

**Requirements:**
1. GitHub repository
2. GitHub Actions enabled
3. Pages enabled in Settings

**Steps (automatic):**
1. Push to main branch
2. GitHub Actions builds Docusaurus
3. Deploys to gh-pages branch
4. Live at `https://username.github.io/repo`

**Workflow file:** `.github/workflows/deploy.yml` (created automatically)

---

## Success Checklist

Before hackathon demo:
- [ ] Docusaurus book loads at GitHub Pages URL
- [ ] Chat UI appears on all pages
- [ ] Text selection Q&A works
- [ ] Streaming responses appear in real-time
- [ ] Algolia search works (optional)
- [ ] Mobile responsive
- [ ] No console errors
- [ ] FastAPI backend running
- [ ] Qdrant Cloud has vectors

---

## Performance Targets

- **Page load:** < 2 seconds
- **Vector search:** < 500ms
- **Streaming starts:** < 1 second
- **Full response:** < 5 seconds
- **Build time:** < 3 minutes
- **Deployment:** < 2 minutes

---

## Hackathon Pitch Template

**"I built a [TOPIC] documentation book with AI-powered Q&A using:**
- **Docusaurus 3.9** for beautiful docs
- **Qdrant Cloud** free tier for semantic search (100K vectors)
- **OpenAI embeddings** for understanding content
- **FastAPI** with SSE streaming for real-time responses
- **Text-selection pattern** - highlight text, ask questions, get instant answers
- **GitHub Pages** for 100% FREE hosting
- **Total cost: $0/month**

**Try it:** [YOUR_GITHUB_PAGES_URL]

**Demo:** Highlight any text → Ask question → Get AI answer in real-time"

---

## Next Steps After Hackathon

### Enhancements
1. **Add more content** - Expand book chapters
2. **Improve search** - Add reranking, hybrid search
3. **Add features** - Versioning, i18n, dark mode
4. **Optimize** - CDN, caching, lazy loading
5. **Analytics** - Track usage, popular queries
6. **Feedback** - User ratings on answers

### Scale Up
1. **Upgrade Qdrant** - More vectors, faster search
2. **Custom domain** - Professional URL
3. **Vercel/Netlify** - Better performance than GitHub Pages
4. **Load balancing** - Multiple FastAPI instances
5. **Monitoring** - Sentry, LogRocket
6. **A/B testing** - Optimize UX

---

## Emergency Contacts

### Documentation
- Docusaurus: https://docusaurus.io
- Qdrant: https://qdrant.tech/documentation
- FastAPI: https://fastapi.tiangolo.com
- OpenAI: https://platform.openai.com/docs

### Support
- GitHub Issues: https://github.com/[your-repo]/issues
- Discord: (create for hackathon team)

---

## Final Pre-Launch Checklist

**30 minutes before demo:**
- [ ] Test live URL
- [ ] Test text-selection Q&A on 3 different pages
- [ ] Test on mobile device
- [ ] Check FastAPI logs (no errors)
- [ ] Check Qdrant dashboard (vectors uploaded)
- [ ] Practice demo flow (2 minutes max)
- [ ] Prepare fallback (screenshots if live demo fails)
- [ ] Check internet connection
- [ ] Charge laptop
- [ ] Prepare pitch (elevator version)

---

**You're ready! Let's win this hackathon! 🏆**

**Remember:**
- Keep it simple
- Demo > Slides
- Working > Perfect
- FREE tier > Expensive
- Real-time streaming impresses judges

**Good luck! 🚀**
