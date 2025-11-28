---
name: docusaurus-rag-integration
description: |
  Embed RAG chatbots into Docusaurus books using OpenAI ChatKit SDK, FastAPI SSE streaming,
  and text-selection Q&A functionality. Implements drop-in chat widgets, custom React components,
  floating chat buttons, and real-time streaming responses. Supports full-page Q&A, text-selection
  context queries, and mobile-responsive chat interfaces. Use this skill when integrating a RAG
  chatbot into a Docusaurus documentation site or book. Optimized for hackathons with minimal
  configuration and 100% FREE infrastructure.
version: "1.0.0"
constitution_alignment: "v4.0.1"
---

# Skill: Docusaurus-RAG Integration - Embed RAG Chatbots in Books

**Purpose**: Seamlessly integrate RAG chatbots into Docusaurus books using OpenAI ChatKit SDK and FastAPI streaming endpoints.

**Constitution Alignment**: v4.0.1 emphasizing:
- **Principle 1**: Specification Primacy (clear integration contracts)
- **Principle 6**: Minimal Viable Change (drop-in components)
- **Nine Pillars** (Section I): AI-First (RAG chatbot), Cloud-Native (free tiers)

**Status**: Reusable skill for all Docusaurus + RAG projects
**Application**: Any Docusaurus book requiring embedded chatbot, Q&A, or semantic search

---

## Core Principles

### 1. Drop-In Component Architecture
❌ **DON'T**: Require complex setup, modify Docusaurus core, break theme compatibility
✅ **DO**: Use Docusaurus plugin system, React component swizzling, CSS modules for isolation

**Why**: Drop-in components = minimal integration effort. No breaking changes to existing book structure.

### 2. Text-Selection Q&A (Critical Feature)
❌ **DON'T**: Only support full-page Q&A, ignore user selection context
✅ **DO**: Detect text selection, send selected text as context, scope RAG search to selection

**Why**: This is the killer feature! Users can highlight a paragraph and ask "What does this mean?" - RAG searches ONLY that context.

### 3. Streaming UX (Real-Time Responses)
❌ **DON'T**: Wait for full response, show loading spinners, block UI
✅ **DO**: Stream tokens as they arrive, show typing indicators, allow cancellation

**Why**: Streaming = better UX. Users see responses appear word-by-word (like ChatGPT).

---

## Integration Architecture

### Pattern 1: OpenAI ChatKit Widget (Recommended for Hackathons)
**Best for**: Quick integration, minimal code, production-ready UI
**FREE Tier**: ✅ 100% client-side (no hosting cost)
**Complexity**: Low

**Installation**:
```bash
npm install @openai/chatkit
```

**Docusaurus Integration** (`src/components/RAGChatWidget.tsx`):
```tsx
import React from 'react';
import { ChatWidget } from '@openai/chatkit';
import '@openai/chatkit/styles.css';

export default function RAGChatWidget() {
  return (
    <ChatWidget
      apiUrl={process.env.RAG_API_URL || 'http://localhost:8000/api/rag/stream'}
      placeholder="Ask me anything about this book..."
      position="bottom-right"  // Floating button in corner
      theme="auto"             // Respects Docusaurus dark mode
      maxHeight="600px"
      enableTextSelection={true}  // 🔥 Enable text-selection Q&A
    />
  );
}
```

**Add to Docusaurus** (`docusaurus.config.js`):
```js
module.exports = {
  // ...
  themeConfig: {
    // ...
  },
  plugins: [
    function RAGChatPlugin(context, options) {
      return {
        name: 'rag-chat-plugin',
        injectHtmlTags() {
          return {
            postBodyTags: [
              {
                tagName: 'script',
                attributes: { type: 'module', src: '/js/rag-chat-init.js' }
              }
            ]
          };
        }
      };
    }
  ]
};
```

### Pattern 2: Custom React Component (Full Control)
**Best for**: Custom UX, advanced features, tight integration
**FREE Tier**: ✅ Self-hosted
**Complexity**: Medium

**Custom Chat Component** (`src/components/RAGChat/index.tsx`):
```tsx
import React, { useState, useRef, useEffect } from 'react';
import styles from './styles.module.css';

interface Message {
  role: 'user' | 'assistant';
  content: string;
}

export default function RAGChat({ selectedText = '' }) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  const sendMessage = async () => {
    if (!input.trim()) return;

    const userMessage: Message = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setIsStreaming(true);

    try {
      const response = await fetch('/api/rag/stream', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          query: input,
          context: selectedText,  // 🔥 Text-selection context
          stream: true
        })
      });

      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let assistantMessage = '';

      // Stream response tokens
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const chunk = decoder.decode(value);
        const lines = chunk.split('\n').filter(line => line.startsWith('data: '));

        for (const line of lines) {
          const data = line.replace('data: ', '');
          if (data === '[DONE]') continue;

          const parsed = JSON.parse(data);
          assistantMessage += parsed.token;

          // Update message in real-time
          setMessages(prev => {
            const newMessages = [...prev];
            if (newMessages[newMessages.length - 1]?.role === 'assistant') {
              newMessages[newMessages.length - 1].content = assistantMessage;
            } else {
              newMessages.push({ role: 'assistant', content: assistantMessage });
            }
            return newMessages;
          });
        }
      }
    } catch (error) {
      console.error('RAG query failed:', error);
    } finally {
      setIsStreaming(false);
    }
  };

  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  return (
    <div className={styles.chatContainer}>
      {selectedText && (
        <div className={styles.contextBanner}>
          📌 Searching in selected text: "{selectedText.slice(0, 50)}..."
        </div>
      )}

      <div className={styles.messages}>
        {messages.map((msg, i) => (
          <div key={i} className={styles[`message-${msg.role}`]}>
            <strong>{msg.role === 'user' ? 'You' : 'Assistant'}:</strong>
            <p>{msg.content}</p>
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div className={styles.inputArea}>
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
          placeholder={selectedText ? "Ask about selected text..." : "Ask anything..."}
          disabled={isStreaming}
        />
        <button onClick={sendMessage} disabled={isStreaming}>
          {isStreaming ? '⏳' : '📤'}
        </button>
      </div>
    </div>
  );
}
```

**Styles** (`src/components/RAGChat/styles.module.css`):
```css
.chatContainer {
  display: flex;
  flex-direction: column;
  height: 500px;
  border: 1px solid var(--ifm-color-emphasis-300);
  border-radius: 8px;
  overflow: hidden;
}

.contextBanner {
  background: var(--ifm-color-primary);
  color: white;
  padding: 8px 16px;
  font-size: 0.9rem;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.message-user {
  background: var(--ifm-color-primary-lightest);
  padding: 12px;
  margin: 8px 0;
  border-radius: 8px;
}

.message-assistant {
  background: var(--ifm-color-emphasis-100);
  padding: 12px;
  margin: 8px 0;
  border-radius: 8px;
}

.inputArea {
  display: flex;
  padding: 16px;
  border-top: 1px solid var(--ifm-color-emphasis-300);
}

.inputArea input {
  flex: 1;
  padding: 10px;
  border: 1px solid var(--ifm-color-emphasis-300);
  border-radius: 4px;
  margin-right: 8px;
}

.inputArea button {
  padding: 10px 20px;
  background: var(--ifm-color-primary);
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.inputArea button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

---

## Text-Selection Q&A Implementation

**Feature**: Users highlight text → Ask question → RAG searches ONLY that text.

### Frontend: Text Selection Handler

**Hook** (`src/hooks/useTextSelection.ts`):
```ts
import { useState, useEffect } from 'react';

export function useTextSelection() {
  const [selection, setSelection] = useState<{
    text: string;
    context: string;
  } | null>(null);

  useEffect(() => {
    const handleSelection = () => {
      const selectedText = window.getSelection()?.toString().trim();

      if (selectedText && selectedText.length > 10) {
        // Get surrounding context (100 chars before/after)
        const range = window.getSelection()?.getRangeAt(0);
        if (!range) return;

        const container = range.commonAncestorContainer.parentElement;
        const fullText = container?.textContent || '';

        const startIdx = Math.max(0, range.startOffset - 100);
        const endIdx = Math.min(fullText.length, range.endOffset + 100);
        const context = fullText.slice(startIdx, endIdx);

        setSelection({ text: selectedText, context });
      }
    };

    document.addEventListener('mouseup', handleSelection);
    return () => document.removeEventListener('mouseup', handleSelection);
  }, []);

  return selection;
}
```

**Component Integration**:
```tsx
import { useTextSelection } from '@site/src/hooks/useTextSelection';
import RAGChat from '@site/src/components/RAGChat';

export default function Page() {
  const selection = useTextSelection();

  return (
    <div>
      <article>
        {/* Book content here */}
      </article>

      {selection && (
        <RAGChat selectedText={selection.text} />
      )}
    </div>
  );
}
```

### Backend: Text-Selection RAG Endpoint

**FastAPI Route** (`app/api/rag.py`):
```python
from fastapi import APIRouter, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from app.services.rag import search_with_context, generate_rag_response

router = APIRouter()

class RAGRequest(BaseModel):
    query: str
    context: str = ""  # User-selected text
    stream: bool = True

@router.post("/rag/stream")
async def rag_stream(request: RAGRequest):
    """
    RAG endpoint with text-selection context support

    If context is provided, search is scoped to selected text.
    Otherwise, search entire book.
    """

    # Search Qdrant with optional context filter
    results = await search_with_context(
        query=request.query,
        selected_text=request.context if request.context else None
    )

    if not results:
        raise HTTPException(status_code=404, detail="No relevant content found")

    # Generate streaming response
    async def stream_tokens():
        async for token in generate_rag_response(request.query, results):
            yield f"data: {json.dumps({'token': token})}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        stream_tokens(),
        media_type="text/event-stream"
    )
```

**RAG Service** (`app/services/rag.py`):
```python
from qdrant_client import QdrantClient
from openai import AsyncOpenAI
import os

qdrant = QdrantClient(url=os.getenv("QDRANT_URL"), api_key=os.getenv("QDRANT_API_KEY"))
openai_client = AsyncOpenAI(api_key=os.getenv("OPENAI_API_KEY"))

async def search_with_context(query: str, selected_text: str = None) -> list[dict]:
    """
    Search Qdrant with optional text-selection filter
    """

    # Generate query embedding
    response = await openai_client.embeddings.create(
        input=query,
        model="text-embedding-3-small"
    )
    query_embedding = response.data[0].embedding

    # Build search filter
    search_filter = None
    if selected_text:
        # Filter to chunks matching selected text
        search_filter = {
            "must": [
                {
                    "key": "content",
                    "match": {"text": selected_text[:200]}  # Partial match
                }
            ]
        }

    # Search Qdrant
    results = qdrant.search(
        collection_name="docusaurus_book",
        query_vector=query_embedding,
        query_filter=search_filter,
        limit=5,
        score_threshold=0.7
    )

    return [
        {
            "content": hit.payload["content"],
            "metadata": hit.payload.get("metadata", {}),
            "score": hit.score
        }
        for hit in results
    ]

async def generate_rag_response(query: str, context_chunks: list[dict]):
    """
    Generate streaming response using RAG context
    """

    # Build context from retrieved chunks
    context = "\n\n".join([
        f"[Source: {chunk['metadata'].get('title', 'Unknown')}]\n{chunk['content']}"
        for chunk in context_chunks
    ])

    # Create prompt
    prompt = f"""You are a helpful assistant answering questions about a book.

Context from the book:
{context}

User question: {query}

Answer the question based ONLY on the context provided. If the answer is not in the context, say so.
"""

    # Stream response
    stream = await openai_client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )

    async for chunk in stream:
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
```

---

## Floating Chat Button (Always Visible)

**Component** (`src/components/FloatingChatButton.tsx`):
```tsx
import React, { useState } from 'react';
import RAGChat from './RAGChat';
import styles from './FloatingChatButton.module.css';

export default function FloatingChatButton() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      {isOpen && (
        <div className={styles.chatModal}>
          <div className={styles.chatHeader}>
            <h3>💬 Book Assistant</h3>
            <button onClick={() => setIsOpen(false)}>✖️</button>
          </div>
          <RAGChat />
        </div>
      )}

      <button
        className={styles.floatingButton}
        onClick={() => setIsOpen(!isOpen)}
        aria-label="Open chat"
      >
        💬
      </button>
    </>
  );
}
```

**Styles** (`src/components/FloatingChatButton.module.css`):
```css
.floatingButton {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--ifm-color-primary);
  color: white;
  font-size: 24px;
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  z-index: 9999;
  transition: transform 0.2s;
}

.floatingButton:hover {
  transform: scale(1.1);
}

.chatModal {
  position: fixed;
  bottom: 100px;
  right: 24px;
  width: 400px;
  height: 600px;
  background: var(--ifm-background-color);
  border: 1px solid var(--ifm-color-emphasis-300);
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
  z-index: 9998;
  display: flex;
  flex-direction: column;
}

.chatHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  border-bottom: 1px solid var(--ifm-color-emphasis-300);
  background: var(--ifm-color-primary-lightest);
}

.chatHeader h3 {
  margin: 0;
  font-size: 1.1rem;
}

.chatHeader button {
  background: transparent;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
}

@media (max-width: 768px) {
  .chatModal {
    width: calc(100vw - 32px);
    height: calc(100vh - 150px);
    right: 16px;
  }
}
```

**Add to Docusaurus Layout** (`src/theme/Layout/index.tsx`):
```tsx
import React from 'react';
import OriginalLayout from '@theme-original/Layout';
import FloatingChatButton from '@site/src/components/FloatingChatButton';

export default function Layout(props) {
  return (
    <>
      <OriginalLayout {...props} />
      <FloatingChatButton />
    </>
  );
}
```

---

## MDX Component Integration

**Inline Chat in MDX** (`docs/example.mdx`):
```mdx
---
title: Example Page
---

# Example Page

This is some content.

<RAGChat />

You can also embed the chat widget anywhere in your MDX content!
```

**Register Component** (`docusaurus.config.js`):
```js
module.exports = {
  // ...
  markdown: {
    mermaid: true,
  },
  themes: ['@docusaurus/theme-mermaid'],
  plugins: [
    function customMDXPlugin(context, options) {
      return {
        name: 'custom-mdx-plugin',
        configureWebpack(config, isServer, utils) {
          return {
            resolve: {
              alias: {
                '@site/src/components/RAGChat': path.resolve(__dirname, 'src/components/RAGChat')
              }
            }
          };
        }
      };
    }
  ]
};
```

---

## Environment Configuration

**Docusaurus** (`.env`):
```bash
# RAG API endpoint
RAG_API_URL=http://localhost:8000/api/rag/stream

# Enable/disable RAG features
ENABLE_RAG=true
ENABLE_TEXT_SELECTION=true
```

**Docusaurus Config** (`docusaurus.config.js`):
```js
module.exports = {
  customFields: {
    ragApiUrl: process.env.RAG_API_URL || 'http://localhost:8000/api/rag/stream',
    enableRag: process.env.ENABLE_RAG === 'true'
  }
};
```

**Access in Components**:
```tsx
import useDocusaurusContext from '@docusaurus/useDocusaurusContext';

export default function RAGChat() {
  const { siteConfig } = useDocusaurusContext();
  const apiUrl = siteConfig.customFields.ragApiUrl;

  // Use apiUrl for fetch calls
}
```

---

## CORS Configuration (FastAPI)

**Critical for Frontend Integration**:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",     # Docusaurus dev server
        "https://yourbook.github.io" # Production GitHub Pages
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

---

## Deployment Considerations

### Development (Local)
- **Docusaurus**: `npm run start` (port 3000)
- **FastAPI**: `uv run uvicorn main:app --reload --port 8000`
- **CORS**: Allow `localhost:3000`

### Production (GitHub Pages + Railway)
- **Docusaurus**: GitHub Pages (`https://username.github.io/book`)
- **FastAPI**: Railway.app (free tier: 500 hrs/month)
- **CORS**: Allow `https://username.github.io`

**Railway Deployment**:
```bash
# Install Railway CLI
npm install -g @railway/cli

# Deploy FastAPI backend
railway login
railway init
railway up
```

---

## Testing & Debugging

**Test Text-Selection**:
```tsx
// Add debug console logging
const handleSelection = () => {
  const selectedText = window.getSelection()?.toString();
  console.log('Selected text:', selectedText);

  // Test RAG query with selection
  fetch('/api/rag/stream', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      query: "What does this mean?",
      context: selectedText
    })
  });
};
```

**Test Streaming**:
```bash
# Test FastAPI SSE endpoint
curl -X POST http://localhost:8000/api/rag/stream \
  -H "Content-Type: application/json" \
  -d '{"query": "What is spec-driven development?", "stream": true}'
```

---

## Common Patterns & Anti-Patterns

### ✅ DO: Stream Responses
```tsx
// Stream tokens as they arrive (better UX)
const reader = response.body.getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  // Update UI with each token
}
```

### ❌ DON'T: Wait for Full Response
```tsx
// ❌ BAD: User waits 5+ seconds
const response = await fetch('/api/rag/complete');
const data = await response.json();
```

### ✅ DO: Scope to Selected Text
```python
# Search only in selected text context
search_filter = {"must": [{"key": "content", "match": {"text": selected_text}}]}
```

### ❌ DON'T: Ignore Selection Context
```python
# ❌ BAD: Searches entire book even when text is selected
results = qdrant.search(query_vector=query_embedding)
```

---

## Quick Start Checklist

**Setup Phase**:
- [ ] Install `@openai/chatkit` or create custom component
- [ ] Add RAGChat component to Docusaurus
- [ ] Configure CORS in FastAPI
- [ ] Test text-selection handler

**Integration Phase**:
- [ ] Add floating chat button to Layout
- [ ] Implement text-selection Q&A
- [ ] Test streaming responses
- [ ] Verify CORS allows frontend origin

**Deployment Phase**:
- [ ] Deploy FastAPI to Railway (free tier)
- [ ] Deploy Docusaurus to GitHub Pages
- [ ] Update CORS to production domain
- [ ] Test end-to-end flow

---

## Summary

This skill embeds RAG chatbots into Docusaurus books:
- **Drop-in widgets**: OpenAI ChatKit or custom React components
- **Text-selection Q&A**: Highlight text → Ask questions scoped to selection
- **Streaming UX**: Real-time token streaming (SSE)
- **Floating chat**: Always-visible chat button in corner
- **Free tier**: Railway (500 hrs/month) + GitHub Pages (unlimited)

**Use this skill when**: Integrating a RAG chatbot into a Docusaurus documentation site.

**Success criteria**: Users can ask questions about the book, highlight text for scoped Q&A, and see streaming responses in real-time.
