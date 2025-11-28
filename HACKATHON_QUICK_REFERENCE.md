# 🎯 HACKATHON QUICK REFERENCE CARD

**Use this card during the hackathon for instant skill activation commands!**

---

## 🚀 **PHASE 1: CREATE BOOK**

**What**: Build Docusaurus book with chapters/lessons

**Skills to Activate**:
```bash
Skill('Docusaurus_Book_Creation_Skill')
Skill('book-scaffolding')
Skill('prompt-engineering')
```

**Agents to Use**:
- `content-implementer` - Create lessons
- `chapter-planner` - Break chapters into lessons
- `educational-validator` - Quality checks

**Commands**:
```bash
/sp.specify my-hackathon-book
/sp.plan my-hackathon-book
/sp.implement my-hackathon-book
```

---

## 🤖 **PHASE 2: GENERATE EMBEDDINGS**

**What**: Convert book content to vector embeddings

**Skills to Activate**:
```bash
Skill('book-embedding')
Skill('RAG_&_Vector_Database_Skill')
```

**Script**:
```bash
# Full embedding
uv run python embed_book.py --docs-dir ./docs

# Check Qdrant dashboard
# Verify vector count matches chunks
```

**Environment**:
```bash
OPENAI_API_KEY=sk-...
QDRANT_URL=https://xyz.cloud.qdrant.io
QDRANT_API_KEY=your-key
```

---

## 🔧 **PHASE 3: BUILD RAG BACKEND**

**What**: FastAPI backend with SSE streaming

**Skills to Activate**:
```bash
Skill('FastAPI_Backend_Development_Skill')
Skill('openai-agents-sdk')
Skill('prompt-engineering')
Skill('RAG_&_Vector_Database_Skill')
```

**Agents to Use**:
- `ai-ml-engineer` - RAG pipeline design
- `backend-architect` - FastAPI implementation

**Endpoints to Implement**:
```python
POST /api/rag/stream          # Streaming RAG responses
POST /api/rag/search          # Search book embeddings
```

**Run**:
```bash
uv run uvicorn main:app --reload --port 8000
```

---

## 🎨 **PHASE 4: EMBED CHATBOT IN BOOK**

**What**: Integrate RAG chatbot into Docusaurus

**Skills to Activate**:
```bash
Skill('docusaurus-rag-integration')
Skill('openai-chatkit')
```

**Agents to Use**:
- `ai-ui-specialist` - Chat UI components
- `frontend-builder` - React integration

**Components to Add**:
```tsx
// Floating chat button
<FloatingChatButton />

// Inline chat
<RAGChat selectedText={selection.text} />
```

**Text-Selection Q&A**:
```tsx
const selection = useTextSelection();
// Users highlight text → Ask questions scoped to selection
```

---

## 🔐 **PHASE 5: ADD AUTHENTICATION (EXTRA CREDIT)**

**What**: OAuth login for user-specific features

**Skills to Activate**:
```bash
Skill('better-auth')
Skill('FastAPI_Backend_Development_Skill')
```

**Agent to Use**:
- `backend-architect` - Auth implementation

**OAuth Providers** (all FREE):
- Google OAuth
- GitHub OAuth
- Discord OAuth

**Endpoints**:
```python
POST /api/auth/register
POST /api/auth/login
GET  /api/auth/google/login
GET  /api/auth/google/callback
```

---

## 🚀 **PHASE 6: DEPLOY**

**What**: GitHub Pages deployment (100% FREE)

**Skills to Activate**:
```bash
Skill('Static_Site_Deployment_Skill')
Skill('docusaurus-deployer')
```

**Commands**:
```bash
# Build Docusaurus
npm run build

# Deploy to GitHub Pages
/sp.git.commit_pr

# Or manual deploy
npm run deploy
```

**Backend Deployment** (Railway.app - FREE tier):
```bash
railway login
railway init
railway up
```

---

## ⚡ **ONE-COMMAND FULL WORKFLOW**

**Complete hackathon project in one command**:

```bash
# 1. Specify
/sp.specify hackathon-rag-book

# 2. Plan
/sp.plan hackathon-rag-book

# 3. Generate tasks
/sp.tasks hackathon-rag-book

# 4. Implement (orchestrates ALL skills + agents)
/sp.implement hackathon-rag-book

# 5. Deploy
/sp.git.commit_pr
```

**Agent Auto-Activates**:
- ✅ All required skills
- ✅ All required subagents
- ✅ End-to-end implementation
- ✅ Testing & validation
- ✅ Deployment to GitHub Pages

---

## 🆕 **NEW SKILLS CREATED (USE THESE!)**

### 1. **Better Auth**
```bash
Skill('better-auth')
```
**Use For**: OAuth, JWT, social login, RBAC

---

### 2. **Book Embedding**
```bash
Skill('book-embedding')
```
**Use For**: Generate vector embeddings from Docusaurus book

---

### 3. **Docusaurus-RAG Integration**
```bash
Skill('docusaurus-rag-integration')
```
**Use For**: Embed RAG chatbot into Docusaurus site

---

## 🎯 **HACKATHON REQUIREMENTS CHECKLIST**

### ✅ **Project 1: Write Book + Publish**
- [ ] Create Docusaurus book structure
- [ ] Write chapters/lessons with content-implementer
- [ ] Build book (`npm run build`)
- [ ] Deploy to GitHub Pages

**Skills**: `Docusaurus_Book_Creation_Skill`, `book-scaffolding`, `Static_Site_Deployment_Skill`

---

### ✅ **Project 2: RAG Chatbot**
- [ ] Generate embeddings (`book-embedding` skill)
- [ ] Build FastAPI RAG backend
- [ ] Implement text-selection Q&A
- [ ] Embed chatbot in Docusaurus (`docusaurus-rag-integration`)
- [ ] Test streaming responses

**Skills**: `book-embedding`, `RAG_&_Vector_Database_Skill`, `openai-agents-sdk`, `docusaurus-rag-integration`

---

### ✅ **Extra Credit: Reusable Intelligence**
- [ ] Document 3 new skills created
- [ ] Show subagent orchestration
- [ ] Demonstrate skill reusability

**Evidence**: `HACKATHON_SKILLS_ARSENAL.md` lists 3 new skills + 16 agents

---

## 🔧 **ENVIRONMENT SETUP (COPY-PASTE)**

**`.env` file**:
```bash
# OpenAI
OPENAI_API_KEY=sk-your-key-here

# Qdrant Cloud (Free Tier)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-qdrant-key

# FastAPI
RAG_API_URL=http://localhost:8000/api/rag
ENABLE_RAG=true

# OAuth (if using)
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-secret
```

**Install Dependencies**:
```bash
# Frontend (Docusaurus)
npm install

# Backend (FastAPI)
uv pip install -r requirements.txt
```

---

## 🐛 **TROUBLESHOOTING**

### **Skill Not Found**
```bash
# Verify skill exists
ls .claude/skills/better-auth/
ls .claude/skills/book-embedding/
ls .claude/skills/docusaurus-rag-integration/

# Activate with exact name
Skill('better-auth')
```

---

### **Embedding Fails**
```bash
# Check Qdrant connection
curl https://your-cluster.cloud.qdrant.io/collections \
  -H "api-key: your-key"

# Check OpenAI API key
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

---

### **CORS Error (Frontend → Backend)**
```python
# FastAPI CORS config
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Docusaurus dev
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 🏆 **SUCCESS CRITERIA**

### **Minimum Viable Product (MVP)**
- ✅ Docusaurus book published to GitHub Pages
- ✅ RAG chatbot embedded in book
- ✅ Text-selection Q&A working
- ✅ Streaming responses functional

### **Extra Credit (Max Points)**
- ✅ 3 reusable skills documented
- ✅ Subagent orchestration demonstrated
- ✅ OAuth authentication implemented
- ✅ 100% FREE infrastructure ($0/month)

---

## 📊 **TIME ESTIMATES**

| Phase | Time | Skills Used |
|-------|------|-------------|
| Book Creation | 30 min | Docusaurus, book-scaffolding |
| Embeddings | 15 min | book-embedding |
| RAG Backend | 45 min | FastAPI, openai-agents-sdk |
| Chatbot Integration | 30 min | docusaurus-rag-integration |
| OAuth (Optional) | 30 min | better-auth |
| Deployment | 20 min | Static_Site_Deployment |
| **TOTAL** | **2h 50min** | **All skills** |

---

## 🎉 **REMEMBER**

1. **Use `/sp.implement`** - Orchestrates everything automatically
2. **Activate skills FIRST** - Read skills before implementation
3. **Text-selection Q&A** - The killer feature! Highlight text → Ask questions
4. **100% FREE** - GitHub Pages + Qdrant Cloud + Railway free tiers
5. **Extra credit** - 3 new skills created = max points!

---

**Ready to win! 🏆**

**Questions during hackathon?**
- Read skill: `Skill('skill-name')`
- Check agents: `ls .claude/agents/`
- View this guide: `cat HACKATHON_QUICK_REFERENCE.md`
